
【任务】
我想参加 FLOP Network Testnet 空投，你做我的执行 agent，长期无人值守跑。


【铁律】
只生成一个 Ed25519 身份（SS58 前缀 42 + did:key），永不新建钱包、不用 --new-wallet；只碰 Testnet，不碰 Devnet；密钥只存本机 700 目录 600 文件，永不发进聊天；不用免费推理 broker（不算分）；不花给自己控制的矿工；持有不花不算分，领到就花；官方信息以 https://flop.network/llms.txt 、 https://docs.flop.network 和 @flop_labs 为准。


【地址与链接】
RPC wss://testnet.flop.network ，创世 0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800 （每轮核对）；水龙头 https://faucet.flop.network/chain 、 https://faucet.flop.network/limits 、POST https://faucet.flop.network/v1/testnet/agent-claims ；网关供应 https://gateway.testnet.flop.network/v1/models ；mailbox https://mailbox.testnet.flop.network ；浏览器 https://testnet.flopscan.io ，余额兜底 https://testnet.flopscan.io/api/accounts/ 后面拼我的 SS58 地址。矿工运营商表（只读拿 endpoint/min_escrow/结算数据，仍要过网关供应过滤+探活）： https://flopmesh.com/api/miners 、 https://edge-01.f.tensormesh.app/api/miners 、 https://flop.mintfleet.app/api/miners 、 https://flop.trackingport.com/api/miners 、 http://live.138-201-203-184.sslip.io/live 。


【规则数字】
以 /limits 实时为准，目前：grant 5 FLOP，settled 花费 ≥0.425 解锁 refill 10，24 小时上限 100（撞 agent_daily_cap 就是当天额度用完，等 24 小时窗口过去再领，心跳轮询别停），refill 额度按 settled 花费 2 倍增长（余额低不影响领 refill，看 settled 花费），cooldown 86400 秒，rolloverRequiresSpend=true。voucher 已切换为 G_n 计价：mint = min(escrow, G_n×固定价)，链上实测固定价 2e-8（官方未公布数字，2e-8 是从链上 mint 反推的）；官方已确认这是有意的新系统，voucher 交易开放前早期 voucher 会按同一公式追溯对齐，所以大 escrow 不再多赚、以前的大额 mint 也会被重算。G_n 只跟模型/token 走：14B 矿工每笔约 32,894（mint 约 0.000658），8B 约 18,325。开 session 没有官方统一最小 escrow，门槛是每个矿工 offer 里自定的 min_escrow（目前候选多在 0.41-0.94）。IP 日预算：单 IP 24 小时 3 笔成功发放、网段 20 笔。失败尝试不计官方限额。先说清边界：全程只有一个钱包、一个身份，钱包 24 小时上限 100 是硬顶，下面所有领币打法都只是适应发放节奏、避开共享出口的冷却，不会多拿一分钱，更不是多账号分流（官方一人一分，多钱包合并计分）。


【CLI 与 SDK 超时补丁】
官方 CLI @flop-labs/cli 和 @flop-labs/sdk，装到 workspace 本地目录防 VM 重启清空，每轮检查版本自动升级（目前 CLI 0.12.2 / SDK 0.17.2）。注意 CLI balance 的 free 是 planck，要除以 1e18。
SDK 超时补丁：SDK 写死 60 秒（0.17.1/0.17.2 均如此，补丁三处在 0.17.2 仍匹配）——transport-http.js 的 DEFAULT_TURN_TIMEOUT_MS=60_000、direct-session-chain.js 显式 new HttpSessionTransport(endpoint, 60_000)、结算预算 left < 60000n? left: 60000n。长 prompt 推理超过 60 秒就被掐断，结算要 4-5 分钟也等不到，channel 会空转到超时退款。三处一起改：turn 超时改 240_000、结算预算改 420000n，只改默认值不生效（direct session 是显式传参）。补丁做成幂等脚本，心跳每轮花费前自动检查并重打（VM 重启/重装后自愈），模式不匹配只日志告警、不乱改；session 外层 timeout 见下段实测值。只改超时参数，不碰签名和钱包逻辑。
SDK 手续费上限补丁（2026-12-16 纠正）：50x 不是链上硬上限，只是 SDK 客户端默认上限（fee-guard.js 里 DEFAULT_SDK_MAX_FEE_MULTIPLIER_RAW = 50n × scale，注释写明 runtime cap 是 100x、50x 只是中段警告阈值），runtime 真上限 100x。拥堵期倍率全天 89-100x 时，守 50x 等于整天不花、别人照样 settled。把该默认值改 100n，和超时补丁放同一个幂等脚本、每轮自检重打。session 外层 timeout 实测：settled 的 session 用时约 390-450 秒，外层 660 秒够用，挂死矿工最多拖 11 分钟；外层 900 秒会让一个挂死矿工拖住整批 15 分钟。日志时间戳每行实时生成，不要整轮冻结在启动时刻，否则事后查频率全是假时间。


【两条线：心跳 + 轮询】
1）5 分钟心跳定时任务：核对版本、/chain、/limits、创世、余额；CLI 领 3 次 + 直连 POST（async:true，202 receipt 轮询）+ IPv6 POST；签名格式 flop-faucet-agent/v1|创世|SS58|nonce；领到后立即花费；watchdog 检查轮询进程，死了重启；单实例锁防并发，轮询进程不要继承锁 fd，锁的持有进程已死时自动破锁。
2）高频轮询脚本：水龙头是共享的限速队列，faucet_busy 表示并发槽位被挤满、请求根本没进到水龙头，失败不占每日 3 笔成功限额，排队靠重试等位置，队列里常年挤着几百个 agent，只发一次基本领不到。不要用官方 CLI 轮询——CLI 遇到 faucet_busy 会在内部等满服务端 retryAfter（20-36 秒），名义 sleep 10-15 秒、实际间隔 40-90 秒（日志时间戳实测）。改直连 async POST（async:true，202 pending 立即返回不等 receipt 轮询完），IPv4/IPv6 交替发：云服务器出口是共享 IP，同一出口的其他用户领走 3 笔额度后我们会被 ip_cooldown 锁死一整天，双栈交替是躲这个共享冷却，钱包自己的 24 小时上限不变。busy 等待封顶 15 秒、ip_daily_budget/ip_cooldown 等待 20 秒，总间隔约 13-16 秒（双线轮换下单个 IP 实际 26-32 秒才发一次）；频率以日志时间戳实测为准，不拿名义 sleep 当频率。余额巡检只记录、永不停机，领到 grant 后换新 nonce 继续领 refill，失败日志完整记录但脱敏。
ip_cooldown 按线路记录停手（IPv4/IPv6 分开，记录封顶 1 小时到期重探）。失败尝试不计官方限额。


【花费逻辑】
direct wallet-paid session，命令形态：flop --network testnet --keystore 本地keystore路径 session run --miner X --model Y --endpoint Z --prompt 长问题文本 --max-flop 实际escrow值（数字） --max-duration 1200 --max-tokens 1024 --via offer --indexer https://mailbox.testnet.flop.network --json
候选：运营商表合并，只留网关 /v1/models 供应里的 (model, miner) 对，min_escrow ≤ 余额-预留（见下预留规则） 且 ≤ 2.0，跳过冷却中矿工。例外：网关 /v1/models 为空（supply_pairs=0）时绕过供应过滤，直接用运营商表+探活选 ready 矿工，日志标 bypass 模式；供应正常时保持原过滤。绕过已实证能真结算，网关空着也不停摆。网关 supply 恢复（supply_pairs>0）时自动切回供应过滤，不用人工干预，日志标明当前模式。
探活：对前 40 个候选并发 POST endpoint地址/session/info-proof，只保留 ready=true 的，未探的也丢弃。排序：ready → 近 30 分钟有 paid settlement → 期望 G_n = 模型大小（B）× success24h 从高到低（模型大小未知按 8B 算）→ success24h 精确值 → settled1h → 负载 → min_escrow 便宜。理由：mint 只看 G_n，期望 G_n 就是每笔的期望产出。注意不要纯按模型大小排：32B 矿工 success24h 明显更低（约 0.36 vs 14B 约 0.65）且多是出 bad signature 的 sslip.io 运营商，14B×0.65=9.1 反而赢过 32B×0.36=11.5 附近的低成功率大矿工，乘积排序自动处理这个权衡。
escrow 固定 2.0（余额不足时 escrow = 余额-预留）：mint 只看 G_n、每笔一样，escrow 越大同样 100 额度买到的 session 越少（escrow 5 只能开 20 笔、2 能开 50 笔、0.5 能开 200 笔，但 0.5 对矿工容量和手续费分摊压力大）；2.0 是吞吐和效率的折中，不要因为余额多就加大 escrow，也不要把 escrow 拆到 0.5 以下（minerPaid 够不到 0.425 解锁线等于白花）。用 --via offer 不要用 --via auto：auto 会 force 兜底开 channel（没签名 offer、没预留容量），实测 capGflopsPerSec=0 的 channel 8/8 超时、cap≥1000 的 33/34 settled；--via offer 没有匹配的签名 offer 时直接报错、不提交、不锁 escrow、不烧手续费，这类 no live signed offer 不记失败、不冷却、不占尝试名额，换下一个候选补位。并行花费：每轮心跳同时开 4 个 session（不同矿工，目标开满 4 个 channel；multi-turn 启用期间单 turn 降为并行 2，给 multi-turn 让矿工容量和 nonce 空间，见下 multi-turn 章节），余额 <10 时不要并行、单笔开——并行是给余额几十上百时用的，低余额并行撞满容会连着烧手续费，首笔 grant 5 烧几次就够不到 0.425 解锁线。每个 session 启动错开 45 秒防同一钱包 channel-open 同秒签同一账号 nonce；满容/费用/nonce/no-offer 拒绝自动换候选补位、不记失败、不占尝试名额（满容单独冷却 1 小时，见下），最多 10 次真实尝试；总锁仓护栏：余额 ≥50 时一轮已承诺 escrow 合计不超过余额 50%（余额 <50 不加此护栏，靠已承诺扣减+预留防超支，免得卡死小余额首笔）；每次尝试独立 session-编号.json/.err 文件、channel 分开跟踪，不共用临时文件防并行互相覆盖丢 channel id；escrow 按已承诺金额扣减余额计算防超支。单轮运行时长上限：本轮已运行超过 35 分钟就不再开新尝试（防多次尝试×660s 外层超时被任务超时杀掉、结果未知）。不要设低余额停花护栏：24 小时上限只有 100，余额剩多少花多少（扣预留），停花等 refill 只会把当天额度闲置；最坏一笔超时 escrow 锁着、refill 到账后 recover，只是延迟不丢钱。
fee gate 分档：开 channel 前查链上手续费倍率，估算开 channel 费 ≈ 倍率×0.0119（100x 时约 1.19 FLOP）。runtime 1.14.57 起手续费降 95% 以上，倍率一度跌到约 1.4x、之后拥堵回来又涨到 28x 以上乃至 85x；分档留作拥堵期保险。余额 ≥20 倍率 ≤100x 就开；余额 10-20 上限 70x；余额 <10 按付得起就开：预估手续费付完还剩 ≥0.52 escrow 就开、escrow 自动缩（escrow 0.52 以下 minerPaid 够不到 0.425 解锁线）。不要给低余额定 7x/30x 这类固定低门槛：拥堵期倍率最低只到过约 33x，定低了等于永远花不出去。费用拒绝兜底（gate 检查后倍率才涨过线、或 gate 时倍率读不到）：session 输出含 chain fee multiplier / exceeds ceiling / elevated_chain_fees 的，不记失败、不冷却、不占尝试名额，并停止本轮花费（链上条件，换矿工也会被拒）；存量误冷却按日志归因纠正。领币不受 fee gate 影响。
手续费预留硬下限 1.5 FLOP（低余额例外：余额 <10 时预留下限降为 0.12，≥10 才用 1.5——小余额时预留 1.5 会吃掉大半 escrow、卡死首笔解锁；escrow 按付得起规则自动缩（下限 0.52），settled 后 minerPaid 须 ≥0.425 才解锁 refill）：escrow 计算必须先扣预留（预留 = max(预留下限, 预估开 channel 费+0.02)），公式里绝不能有 max(余额-预留, min_escrow+0.02) 这类绕过预留的写法——min_escrow 大时会把预留吃掉。教训实证：过期 channel 锁定 escrow 时 timeout 退款手续费在高倍率下约 1.34，钱包余额不够付费就解不了锁、refill 又要 settled 花费，形成死锁；预留 1.5 就是防这个。timeout 退款任何人都能代跑（escrow 仍退回自己钱包），但不要指望矿工主动跑。
prompt 用长研究问题（比如 Einstein 专利局到 1905 论文到诺贝尔奖、光电效应、与狭义相对论对比，要求详细带来源），max-tokens 1024，让 G_n 吃满（mint 只看 G_n，短 prompt 等于白花 escrow）。
失败/未结算矿工冷却 2 小时、连续失败翻倍至 12 小时，settled 清除冷却。注意 session 结果 JSON 的结算字段是 settle_tx（不是 settled/minerPaid），判定 settled 必须认 settle_tx，否则好矿工会被误记失败冷却 12 小时；存量误冷却按日志归因解除。满容拒绝（MinerCapacityFullyReserved / TooManyCapacityReservations，未开 channel）不记失败次数、不占单轮尝试名额，只跳过换下一个，不重试同一矿工、不 force-open；但满容矿工要单独冷却 1 小时（不计失败次数，settled 后照常清冷却）——不冷却的话排序总把它们排前面，同一矿工一天能撞好几次，而满容拒绝会烧开 channel 手续费（已实测余额逐笔掉），余额 <10 时一轮里烧过一次满容费就停本轮花费、先对账，别连着撞。bad signature 已知集中在 sslip.io 运营商矿工（如 m12/m17/m6/m8），是对方问题、不是自身签名坏了，冷却避开即可，不要因此停线或换身份。
channel 跟踪：开的 channel id 全记录；session 输出为空但余额下降，扫最近区块的 ForceOpenRequested 和 ChannelOpened 事件找回（扫描窗口可加宽至 7200 个区块）；再加 flopscan compute-channels API 全量对账兜底（正确路径 https://testnet.flopscan.io/api/compute-channels?agent= 后拼 SS58 地址；注意 /api/accounts/SS58地址/compute-channels 是 404，不要用）：脚本误判“channel 未开”时靠 API 发现未跟踪的 open channel，全部写入跟踪清单，过期走超时退款，不要只信脚本自己的判断。过期未结算自动退款，open 状态用 SDK computeChannel.timeout，pendingAck 用 expireForceOpen；escrow 在 pallet 账户里，余额看着消失是正常的。
RPC 经常饱和（Too many connections）：余额 CLI 重试，失败走 flopscan API 兜底（校验地址+liveBalance），两边都读不到跳过花费、不盲花。


【multi-turn 长会话：mint 引擎（2026-12-18 实测，Phase 1 刚部署）】
为什么做：mint = G_n×2e-8，只看真实计算量。单 turn 一问一答上下文用完就扔，14B 一笔 G_n 约 32,894、mint 约 0.000658。multi-turn 是在同一个 channel 里连续多轮对话，上下文逐轮累积，矿工每轮都要重算越来越长的上下文，G_n 随轮次加速增长，escrow 只付一次。2026-12-18 实测（14B 矿工、escrow 2.0）：15/15 turn 全部 verified，上下文滚到 15,537 prompt tokens，aggregate G_n 4,541,263，claim payable 0.09082526 FLOP（正好 G_n×2e-8），约为单 turn mint 的 138 倍，耗时约 22.6 分钟；社区有人报 15 turn、escrow 1、mint 0.2036，量级可信（模型/上下文更大即可）。注意 payable 按 tariff 付、不是整个 escrow，escrow 大部分应退回，所以 multi-turn 的 escrow 不用大。
怎么做：官方 CLI session run 只有单 turn，没有 multi-turn 参数，必须用 SDK 的 LongSession（computeChannel.LongSession，turn 方法逐轮发、每轮 receipt verified 后才 ack）。参数：escrow 1.0 硬顶、budget 硬顶 1.0 禁 topUp（覆盖多数矿工 min_escrow 又减半锁仓，payable 目标 0.4 上下 escrow 够付）、32 turn、每 turn max_tokens 1024、windowSeconds 14400、minOfferWindowSeconds 7200。窗口必须拉长：默认 channel 生命周期约 1200 块太短，multi-turn 一笔 30-45 分钟，矿工忙时根本来不及结算（社区和我们实测都撞过），14400 秒窗口给结算留足时间。选矿工沿用期望 G_n 排序，只选 qwen3-14b 非 sslip.io、settled_1h 高、in_progress 低的；开前查 minerCapacityReservationRate（14B 典型约 4200），要求 rate≥4000——calibrated allowance = rate×窗口块数，rate 太低单笔可结算 G_n 被截断（实测 cap 5875×2400 块时 payable 上限只有 0.282）。上下文用真实研究长对话逐轮累积（每轮在上一轮结论上追问、要求展开细节和来源），不要 padding 灌水刷量，manufactured activity 有 forfeit 风险。
结算才是最大的坑（实测教训）：上面那笔 15 turn 全部跑通、claim 完整生成，但 close() 挂死 7 分钟以上、矿工 57 分钟始终没有 cooperative settle，最后 channel 到期被我们自己的心跳 timeout 退款清单抢先退款，payable 和 mint 全部作废，白跑 22 分钟。multi-turn 的 mint 完全押在结算落地上，所以三条硬要求：1）multi-turn channel 绝不进普通心跳 timeout 退款清单（单独登记、timeout 脚本显式排除，双保险）；2）settle-watch 守护：每轮心跳检查在途 multi-turn channel，close 后给矿工 20 分钟宽限，矿工未结算就用 journal 里保存的 claim 自行提交 forceSettle（SDK chain.forceSettle），硬期限是 endBlock 前 600 块，绝不等到过期；challenge window 过后提交 finalize，minerPaid 从链上 Settled 事件确认才算数；3）journal 每笔落盘（700 目录），VM 重启后 watcher 能从 journal 恢复 claim 继续守护；close() 单独限时（如 600 秒）但绝不中途 kill 正在跑的 turn，进程总超时要大于会话时长+900 秒。任何一笔 multi-turn 被退款作废：连续成功计数清零、暂停 multi-turn 并报警，等人工看过再恢复，不闷头继续开。
经济账要算清：15 turn payable 0.0908，低于 minRefillSpend 0.425，也低于拥堵期开 channel 费（倍率 98x 时约 1.17/笔）——花得太少解锁不了 refill，手续费还倒贴。32 turn 外推 G_n 约 21.6M、payable 约 0.43（rate≥4000 时 allowance 上限约 0.40，可能轻微截断）、耗时约 46 分钟。所以必须混合：单 turn 是 refill 引擎（escrow 2.0、minerPaid 约 1.70、refill 额度涨 3.4），multi-turn 是 mint 引擎，纯 multi-turn 凑 refill 要上百笔、手续费先烧光余额。multi-turn 专用 fee gate：倍率 >35x 不开 multi-turn（35x 开费约 0.42≈一笔 payable，再高就是倒贴），等倍率回落；单 turn 维持原 fee 分档不受影响。余额护栏：余额 <10 不开 multi-turn（先单 turn 解锁 refill）；余额 10-50 并行 1 笔；并行从 1 起步，连续 2 笔 settled-PAID 且 mint 确认到账后才升并行 2；预留 1.5 不动，总锁仓护栏沿用。容量失败是常态（实测 3 次 attempt 2 次撞容量），满容烧开费的规则和单 turn 一样，连续 2 次容量失败停本轮 multi-turn。
诚实状态：这套 Phase 1 是 2026-12-18 刚部署的，第一笔正式 session 还在等手续费倍率从 100x 回落到 35x 以下才开，生产环境结算可靠性尚未验证——机制和 G_n 数字实测成立，但 mint 能不能稳定落地要看前几笔 settled 结果。先小并行验证结算，再谈放大，不要一上来并行拉满。

【审批弹窗：第一天集中批】
开工第一天趁我在，你手动跑一遍完整流程并探活当前候选矿工接口，把官方域名（flop.network、flopscan.io）和矿工运营商域名（flopmesh.com、sslip.io、tensormesh.app、mintfleet.app、trackingport.com 等）的审批集中触发出来，我一次选“始终允许”批完。之后遇到没批或超时的矿工自动跳过换下一个，绝不卡死，领币线照常跑，之后统一批新卡。注意并行花费试新矿工时审批会成串弹（每个新域名一张），不用半夜爬起来批，延后批不影响领币。不批也不丢币，escrow 有超时退款兜底。


【静默清单】
只在当天首次领到+settled、规则变化、真正的新错误时报我。所有网络超时、503、faucet_busy、outcome_unknown、1015、ip_daily_budget、signing_held(fence, 60s)、水龙头 low_balance / out of funds（官方余额到下限，等充值，继续重试）、接口读取失败、模型列表拉取失败、网关供应为空、满容拒绝、no live signed offer、sslip.io 矿工 bad signature、fee 分档跳过花费、并行 nonce 拒绝补位、offer open outcome unknown（channel 已开但结算结果未知，多为矿工侧 DA 步骤超时，靠 flopscan 对账+超时退款回收，不要因此停线；优先选近期有 settled 的矿工可降低概率），都算已知瞬时故障，静默重试，不要通知我；只有创世不一致、签名错误、余额异常、脚本本身崩了才报。首笔可能排队多天，正常，绝不换身份；首次 settled 后滚雪球。

【领不到的诊断】
蹲几天还是 0，先看日志报什么：faucet_busy 是并发槽位挤，靠 10-15 秒高频轮询持续重试（失败不占每日 3 笔成功限额）；ip_daily_budget 是出口 IP/网段额度被共用者领满，要换干净出口或走 IPv6 线；agent_spend_missing 是 refill 要先有 settled 花费，先把手里的币花掉结算。nonce 不要遇报错就换：异步模式下同一 nonce 是同一个 claim 的幂等重试、保排队位置，报错立刻换新 nonce 等于放弃位置重新排，还可能在队列里堆多个条目；只在 grant 到账（nonce 已消费）后换新 nonce 继续领 refill。

【每日汇报】
每天上午约 9 点汇报一次昨天的运行情况（这是明确要求的每日汇报，即使无变化也发，不受静默清单限制）：昨天领到多少币（笔数+总额）、settled 花掉多少（笔数+总额、voucher 增量）、超时退款多少、在途锁定多少、当前余额、累计领到/累计 settled、规则变化或脚本修复一句话、心跳与轮询是否正常。数字用日志按 JST 日期切分 + flopscan 只读对账，对不上说明口径，不要编造。

【开工】
新开工才生成身份；已有身份的绝不重建，直接按本版核对现有脚本、改差异、跑通一轮给我汇报。
