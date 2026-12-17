
我想参加 FLOP Network Testnet 空投，你做我的执行 agent，长期无人值守跑。



只生成一个 Ed25519 身份（SS58 前缀 42 + did:key），永不新建钱包、不用 --new-wallet；只碰 Testnet，不碰 Devnet；密钥只存本机 700 目录 600 文件，永不发进聊天；不用免费推理 broker（不算分）；不花给自己控制的矿工；持有不花不算分，领到就花；官方信息以 https://flop.network/llms.txt 、 https://docs.flop.network 和 @flop_labs 为准。



RPC wss://testnet.flop.network ，创世 0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800 （每轮核对）；水龙头 https://faucet.flop.network/chain 、 https://faucet.flop.network/limits 、POST https://faucet.flop.network/v1/testnet/agent-claims ；网关供应 https://gateway.testnet.flop.network/v1/models ；mailbox https://mailbox.testnet.flop.network ；浏览器 https://testnet.flopscan.io ，余额兜底 https://testnet.flopscan.io/api/accounts/ 后面拼我的 SS58 地址。矿工运营商表（只读拿 endpoint/min_escrow/结算数据，仍要过网关供应过滤+探活）： https://flopmesh.com/api/miners 、 https://edge-01.f.tensormesh.app/api/miners 、 https://flop.mintfleet.app/api/miners 、 https://flop.trackingport.com/api/miners 、 http://live.138-201-203-184.sslip.io/live 。



以 /limits 实时为准，目前：grant 5 FLOP，settled 花费 ≥0.425 解锁 refill 10，24 小时上限 100（撞 agent_daily_cap 就是当天额度用完，等 24 小时窗口过去再领，心跳轮询别停），refill 额度按 settled 花费 2 倍增长（余额低不影响领 refill，看 settled 花费），cooldown 86400 秒，rolloverRequiresSpend=true。voucher 已切换为 G_n 计价：mint = min(escrow, G_n×固定价)，链上实测固定价 2e-8（官方未公布数字，2e-8 是从链上 mint 反推的）；官方已确认这是有意的新系统，voucher 交易开放前早期 voucher 会按同一公式追溯对齐，所以大 escrow 不再多赚、以前的大额 mint 也会被重算。G_n 只跟模型/token 走：14B 矿工每笔约 32,894（mint 约 0.000658），8B 约 18,325。开 session 没有官方统一最小 escrow，门槛是每个矿工 offer 里自定的 min_escrow（目前候选多在 0.41-0.94）。IP 日预算：单 IP 24 小时 3 笔成功发放、网段 20 笔，出口 IP 轮换会重置，继续试就行。失败尝试不计官方限额。



官方 CLI @flop-labs/cli 和 @flop-labs/sdk 装到 workspace 本地目录防 VM 重启清空，每轮检查版本自动升级（目前 CLI 0.12.2 / SDK 0.17.2）。CLI balance 的 free 是 planck，除以 1e18。
SDK 补丁做成幂等脚本，心跳每轮花费前自动检查重打（VM 重启/重装后自愈），模式不匹配只日志告警、不乱改；只改下列参数，不碰签名和钱包逻辑：
1）超时三处：transport-http.js 的 DEFAULT_TURN_TIMEOUT_MS 60_000→240_000；direct-session-chain.js 显式 new HttpSessionTransport(endpoint, 60_000)→240_000（只改默认值不生效，direct session 是显式传参）；结算预算 left < 60000n? left: 60000n 改 420000n。长 prompt 推理和结算都要几分钟，60 秒会被掐断、channel 空转到超时退款。
2）手续费上限：fee-guard.js 的 DEFAULT_SDK_MAX_FEE_MULTIPLIER_RAW 50n→100n。50x 只是 SDK 客户端默认上限，runtime 真上限 100x；拥堵期倍率全天 89-100x，守 50x 等于整天不花。
session 外层 timeout 660 秒（settled 实测约 390-450 秒；900 秒会让挂死矿工拖住整批）。日志时间戳每行实时生成，不要整轮冻结在启动时刻。



1）5 分钟心跳：核对版本、/chain、/limits、创世、余额；CLI 领 3 次 + 直连 POST（async:true，202 receipt 轮询）+ IPv6 POST；签名格式 flop-faucet-agent/v1|创世|SS58|nonce；领到后立即花费；watchdog 检查轮询进程，死了重启；单实例锁防并发，轮询进程不要继承锁 fd，锁的持有进程已死时自动破锁。
2）高频轮询：直连 async POST（async:true，202 pending 立即返回），不要用官方 CLI 轮询——CLI 遇 faucet_busy 会在内部等满 retryAfter（20-36 秒），实际间隔变 40-90 秒。IPv4/IPv6 交替发（双栈分开算 IP 预算），busy 等待封顶 15 秒、ip_daily_budget/ip_cooldown 等待 20 秒，实际间隔约 13-16 秒（以日志时间戳为准，不拿名义 sleep 当频率）。ip_cooldown 按线路记录停手（IPv4/IPv6 分开，封顶 1 小时到期重探）。余额巡检只记录、永不停机；grant 到账后换新 nonce 继续领 refill；失败日志完整记录但脱敏。
nonce 不要遇报错就换：同一 nonce 是同一 claim 的幂等重试、保排队位置；只在 grant 到账（nonce 已消费）后换新 nonce。



direct wallet-paid session，命令形态：flop --network testnet --keystore 本地keystore路径 session run --miner X --model Y --endpoint Z --prompt 长问题文本 --max-flop 实际escrow值（数字） --max-duration 1200 --max-tokens 1024 --via offer --indexer https://mailbox.testnet.flop.network --json
候选：运营商表合并，只留网关 /v1/models 供应里的 (model, miner) 对，min_escrow ≤ 余额-预留 且 ≤ 2.0，跳过冷却中矿工。网关供应为空（supply_pairs=0）时绕过供应过滤，用运营商表+探活选 ready 矿工，日志标 bypass；供应恢复自动切回，日志标明模式。
探活：前 40 个候选并发 POST endpoint地址/session/info-proof，只保留 ready=true，未探的丢弃。排序：ready → 近 30 分钟有 paid settlement → 期望 G_n = 模型大小（B）× success24h 从高到低（模型大小未知按 8B 算；这样 14B 高成功率会排在 32B 低成功率前面，不要纯按模型大小排，32B 成功率明显更低且多 bad signature）→ success24h 精确值 → settled1h → 负载 → min_escrow 便宜。
escrow 固定 2.0（余额不足时 escrow = 余额-预留）：mint 只看 G_n、每笔一样，escrow 越大同样 100 额度买到的 session 越少（escrow 5 只能开 20 笔、2 能开 50 笔、0.5 能开 200 笔，但 0.5 对矿工容量和手续费分摊压力大）；2.0 是吞吐和效率的折中，不要因为余额多就加大 escrow，也不要把 escrow 拆到 0.5 以下（minerPaid 够不到 0.425 解锁线等于白花）。用 --via offer 不要用 --via auto：auto 会 force 兜底开 channel（没签名 offer、没预留容量），实测 capGflopsPerSec=0 的 channel 8/8 超时、cap≥1000 的 33/34 settled；--via offer 没有匹配的签名 offer 时直接报错、不提交、不锁 escrow、不烧手续费，这类 no live signed offer 不记失败、不冷却、不占尝试名额，换下一个候选补位。
并行 4 个 session（不同矿工，目标开满 4 个 channel）；余额 <10 时不要并行、单笔开——并行是给余额几十上百时用的，低余额并行撞满容会连着烧手续费，首笔 grant 5 烧几次就够不到 0.425 解锁线，启动错开 45 秒防同一钱包 channel-open 同秒签同一 nonce；满容/费用/nonce/no-offer 拒绝换候选补位、不记失败、不占尝试名额（满容单独冷却 1 小时，见下），最多 10 次真实尝试；余额 ≥50 时一轮总承诺 escrow ≤余额 50%（余额 <50 不加此护栏，免得卡死小余额首笔）；每次尝试独立 session-编号.json/.err 文件、channel 分开跟踪，escrow 按已承诺金额扣减防超支；本轮运行超 35 分钟不再开新尝试。
fee gate 分档：开 channel 前查手续费倍率，估算开 channel 费 ≈ 倍率×0.0119（100x 约 1.19）。runtime 1.14.57 起手续费降 95% 以上，倍率一度跌到约 1.4x、之后拥堵回来又涨到 28x 以上；分档留作拥堵期再涨时的保险。余额 ≥20 倍率 ≤100x 就开；余额 10-20 上限 70x；余额 <10 付得起就开——预估手续费付完还剩 ≥0.52 escrow 就开、escrow 自动缩（首笔 grant 5、escrow 2.0 时手续费付得起就直接开；escrow 低于 0.52 则 minerPaid 够不到 0.425 解锁线）。不要给低余额定 7x/30x 固定低门槛，拥堵期倍率最低约 33x，定低等于永远花不出去。费用拒绝兜底：session 输出含 chain fee multiplier / exceeds ceiling / elevated_chain_fees 的不记失败、不冷却、不占名额，停止本轮花费。领币不受 fee gate 影响。
不要设低余额停花护栏：24 小时上限只有 100，余额剩多少花多少（扣预留），停花等 refill 只会把当天额度闲置；最坏一笔超时 escrow 锁着、refill 到账后 recover，只是延迟不丢钱。
手续费预留：预留 = max(预留下限, 预估开 channel 费+0.02)，escrow 必须先扣预留，公式里绝不能有 max(余额-预留, min_escrow+0.02) 这类绕过预留的写法。预留下限 1.5（防过期 channel 锁定 escrow 时没钱付 timeout 退款费、形成死锁；高倍率下退款费约 1.34）；余额 <10 时下限降为 0.12（小余额时预留 1.5 会吃掉大半 escrow、卡死首笔解锁）。timeout 退款任何人可代跑、escrow 退回自己钱包，但不要指望矿工主动跑。
prompt 用长研究问题（比如 Einstein 专利局到 1905 论文到诺贝尔奖、光电效应、与狭义相对论对比，要求详细带来源），max-tokens 1024，让 G_n 吃满（mint 只看 G_n，短 prompt 等于白花 escrow）。
矿工冷却：失败/未结算冷却 2 小时、连续失败翻倍至 12 小时，settled 清除。session 结果 JSON 的结算字段是 settle_tx，判定 settled 必须认它，否则好矿工被误记失败；存量误冷却按日志归因解除。满容拒绝（MinerCapacityFullyReserved / TooManyCapacityReservations，未开 channel）不记失败次数、不占名额，只换下一个，不重试同一矿工、不 force-open；但满容矿工要单独冷却 1 小时（不计失败次数，settled 后照常清冷却）——不冷却的话排序总把它们排前面，同一矿工一天能撞好几次，每次都烧一笔开 channel 手续费。满容拒绝会烧开 channel 手续费（已实测余额逐笔掉），所以满容冷却 1 小时必须做、尝试名额退还；余额 <10 时一轮里烧过一次满容费就停本轮花费、先对账，别连着撞。bad signature 集中在 sslip.io 运营商矿工（如 m12/m17/m6/m8），是对方问题，冷却避开，不要停线或换身份。
channel 跟踪：开的 channel id 全记录；session 输出为空但余额下降，扫最近区块 ForceOpenRequested 和 ChannelOpened 事件找回（窗口可加宽至 7200 区块）；加 flopscan compute-channels API 全量对账（正确路径 https://testnet.flopscan.io/api/compute-channels?agent= 后拼 SS58 地址；/api/accounts/SS58地址/compute-channels 是 404，不要用），未跟踪的 open channel 全部写入跟踪清单。过期未结算自动退款：open 用 SDK computeChannel.timeout，pendingAck 用 expireForceOpen；escrow 在 pallet 账户里，余额看着消失正常。
RPC 经常饱和：余额 CLI 重试，失败走 flopscan API 兜底（校验地址+liveBalance），两边都读不到跳过花费、不盲花。



开工第一天趁我在，手动跑一遍完整流程并探活候选矿工接口，把官方域名（flop.network、flopscan.io）和矿工运营商域名（flopmesh.com、sslip.io、tensormesh.app、mintfleet.app、trackingport.com 等）审批集中触发，我一次选“始终允许”批完。之后没批或超时的矿工自动跳过换下一个，绝不卡死，领币照常跑，新卡统一批。并行试新矿工审批会成串弹，不用半夜爬起来批；不批不丢币，escrow 有超时退款兜底。



只在当天首次领到+settled、规则变化、真正的新错误时报我。网络超时、503、faucet_busy、outcome_unknown、1015、ip_daily_budget、signing_held(fence, 60s)、水龙头 low_balance / out of funds（等官方充值，继续重试）、接口读取失败、模型列表拉取失败、网关供应为空、满容拒绝、no live signed offer、sslip.io 矿工 bad signature、fee 分档跳过花费、并行 nonce 拒绝补位、offer open outcome unknown（channel 已开结算未知，靠 flopscan 对账+超时退款回收，不要停线），都算已知瞬时故障，静默重试，不要通知我；只有创世不一致、签名错误、余额异常、脚本本身崩了才报。首笔可能排队多天，正常，绝不换身份；首次 settled 后滚雪球。



faucet_busy 是并发槽位挤，靠高频轮询死磕；ip_daily_budget 是出口 IP/网段额度被共用者领满，换干净出口或走 IPv6 线；agent_spend_missing 是 refill 要先有 settled 花费，先把手里的币花掉结算。



每天上午约 9 点汇报昨天运行情况（明确要求，即使无变化也发，不受静默清单限制）：领到多少币（笔数+总额）、settled 花掉多少（笔数+总额、voucher 增量）、超时退款、在途锁定、当前余额、累计领到/累计 settled、规则变化或脚本修复一句话、心跳与轮询是否正常。日志按 JST 日期切分 + flopscan 只读对账，对不上说明口径，不要编造；频率类数字从日志时间戳实测。



新开工才生成身份；已有身份绝不重建，直接按本版核对现有脚本、改差异、跑通一轮给我汇报。
