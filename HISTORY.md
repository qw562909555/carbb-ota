## 0.5.15-cluster306r11 (3515)
- 滑动中断兜底：150ms 无 MOVE 自动补 UP（官方 GestureListenerImp 同值），治「滑出边界不派发 UP → 卡在按下 → 划不动」
- 点按/长按不启动兜底
- 摘回 r10 快划增益：过程真实坐标 + 抬手补 3 点惯性尾巴，收尾补到过半屏（最多 4 倍）
- 协议对齐官方 protobuf：统计信息补 3 个必选字段、帧率改单字段
- APK: https://aka.doubaocdn.com/s/I4VZiViK0b sha256 b2f44b76…

## 0.5.15-cluster306r10 (3514)
- 滑动：过程真实坐标 + 抬手前补 3 点惯性尾巴，收尾点自适应到过半屏（最多 4 倍）
- 解决「有时能翻、有时要划两三次」：原始位移 42% 在 250px 以下，1.8 倍仍有 19 次不到 400
- APK: https://aka.doubaocdn.com/s/izILW1UUlo sha256 ee3b953e…

## 0.5.15-cluster306r9 (3513)
- 快速横划 1.8 倍位移增益（治「要划两三次才翻到卡片页」）
- 只认快/横/远的手势，慢拖与点击不受影响
- APK: https://aka.doubaocdn.com/s/Tz1cD0bwG0 sha256 077045b9…

## 0.5.15-cluster306r8 (3512)
- 修缩放误抢滑动：不再在 onScaleBegin 立刻 pinchActive+补发 UP，只有真到缩放阈值才切断（画面冻住 700ms 再跳、得多划一次的根因）
- 滑动点按序全发，不再只留最新坐标
- 触摸日志加 moves=N
- APK: https://aka.doubaocdn.com/s/UEKuooUHbQ sha256 68d82ef2…

## 0.5.15-cluster306r7 (3511)
- 渲染改照官方 CarLife 4.0：解码→SurfaceTexture，GLSurfaceView 按需渲染（WHEN_DIRTY+requestRender），每帧前把积压全部吃掉只显示最新一张
- 删掉固定节拍泵与 gap/jank 埋点，取到帧立刻喂解码器，不再摊平/补历史
- 日志改为 gl drawn / consumed / dry
- APK: https://aka.doubaocdn.com/s/Cl01bNDWRV sha256 c62895fe…

## 0.5.15-cluster306r6 (3510)
- 请求帧率 90 回退 60（实测报 90 峰值仍 54，硬顶在 60）
- 删除追落后补抽（53 窗仅 5 次触发，锅恒 0 时无效）
- 节拍泵 / 三档兜底 / 800×480 / 仪表通路不动
- APK: https://aka.doubaocdn.com/s/haI1OYU0vm sha256 966263b6…

## 0.5.15-cluster306r5 (3509)
- 追落后补抽：锅积压 ≥8 帧时一拍最多连抽 2 帧，把画面落后钳在 130ms 内（均匀送帧时行为不变）
- 请求帧率 60 → 90，验证手机端上限是否硬卡 60（实测历史峰值 59、常见 54、静止 12）
- 抬帧判定改为「低于请求值就抬」，不再只在 <60 时抬
- 日志加 catchup N 埋点
- APK: https://aka.doubaocdn.com/s/itDUF4srjR sha256 6bd1c1fa…

## 0.5.15-cluster306r4 (3508)
- 加出画埋点 out gap / jank / dry，用来分辨卡顿是手机没给还是本地卡住
- 其余沿用 3507
- APK: https://aka.doubaocdn.com/s/0QwsY9ypDv sha256 623498a1…

## 0.5.15-cluster306r3 (3507)
- 编码尺寸统一 800×480，测试机与车机同负载（数据量降 58%）
- 目的是验证改尺寸后能否真跑上 60fps
- 其余沿用 3506
- APK: https://aka.doubaocdn.com/s/NnMaflkuU3 sha256 5f646032…

## 0.5.15-cluster306r2 (3506)
- 砍掉 >=12→40 半锅常态档（实测下发无效、只带 IDR）；只留 >=26→24 / >=20→30 两档兜底
- 加边界迟滞：降档立刻、升档要连续 3 窗真见底
- 锅的固定节拍泵与仪表通路沿用 3505
- APK: https://aka.doubaocdn.com/s/kObX2F24fp sha256 4619c0e9…

## 0.5.15-cluster306r1 (3505)
- 锅改固定节拍泵：出画侧无条件 16.7ms/帧取帧，删掉 queue>8 才启动节拍的门槛
- 节拍按绝对时刻累加；落后超 4 拍对齐不追帧
- 手机一串帧同时到达时多余的堆进锅、匀速放完，不再瞬间放光后空等
- 三档帧率与仪表镜像通路未动
- APK: https://aka.doubaocdn.com/s/p8cJR4P9K9 sha256 bf37b933…

## 0.5.15-cluster306r0 (3504)
- 恢复三档：≥26→24 / ≥20→30 / ≥12→40 / 见底→60（回到 code_20261230.csv 口径）
- 撤回 3503 对 40 档的删除与 24→30 的简化；30 标准整档仍在
- 仪表镜像解码通路保持不动
- APK: https://aka.doubaocdn.com/s/TfiiBeZP61 sha256 96308a81…

## 0.5.15-cluster305r9 (3503)
- 锅回归纯缓冲（存突发/摊平/清锅/丢新帧保 IDR），不再用水位决策帧率
- 帧率请求只留「锅≥20 帧要 30」，其余一律 60；撤掉 warmup 期误触发的「手机跟不上→降 30」
- 帧率同值只发一次，不再每分钟重发 60（每次重配带一个 IDR）
- APK: https://aka.doubaocdn.com/s/XVJ7POmJ3E sha256 c2deba82…

## 0.5.15-cluster305r8 (3502)
- 帧率闭环加 30fps 标准整档兜底（24≥26 / 30≥20 / 40≥3 / 60见底），24/40 不生效也不影响
- 填掉 3~11 帧空档：原来这里不下发，锅半满仍按上次的 60 催手机
- 新增手机跟不上判据：请求 60、锅空、连续 10 秒 rx<45 → 落 30 保 1 分钟，到期回 60 再试
- 新增升档迟滞：锅连续 4 秒见底才允许升档，避免反复重配编码器带 IDR
- APK: https://aka.doubaocdn.com/s/HFUJwR8vDw sha256 48517205…

## 0.5.15-cluster305r7 (3501)
- 清理：删除「热点失败后跳过收音机重载」假开关（只喂给零实例化的老热点后端）
- 清理：三条手机拨入路径收成单一入口（CarLife 在跑→忽略 / CarPlay 出画面→问 / 空→换通道）
- 修复：换通道作废旧首页快照被提前 return 跳过；删掉第三套通道判据，显示只认 ChannelGate
- APK: https://aka.doubaocdn.com/s/I1fTwdcVen sha256 988bb8d1…

## 0.5.15-cluster305r6 (3500)
- 修：手机拨入 CarLife 时按「换通道」拉起（让位→记通道→起宿主），不再直接 startActivity
- 修：首页快照带通道标记，铺底对不上就作废重抓
- 保留 3499 的换通道单一事实与 3497 的蓝牙/网络口径
- APK: https://aka.doubaocdn.com/s/RVXwlRn0VS sha256 246db4ac…

## 0.5.15-cluster305r5 (3499)
- 修「切换后像跳回 CarPlay」：出画面铺底的首页快照是旧通道的，换通道即作废、现场重抓
- 换通道时标题/步骤/提示与面板卡片一并按新通道重算
- 保留 3498 的「切换=换通道」单一通道事实
- APK: https://aka.doubaocdn.com/s/ZugvDKkjTH sha256 2e48653a…

## 0.5.15-cluster305r4 (3498)
- 切换按「换通道」实现：ChannelGate 单一通道事实（真在跑优先，否则用最后换过去的那条）
- 修磁贴不跳：手机自发 CarLife 连接、弹窗确认切换后 CarLife 断掉两种情况都当场对位
- 首页对位轮询前台常驻，任何来源的通道变化 1 秒内跟上
- 保留 3497 的蓝牙（只认在线 iPhone、不动别人蓝牙）与网络（自适应/热点常驻/名称锁定）口径
- APK: https://aka.doubaocdn.com/s/ZlyAmffEOO sha256 c15a6459…

## 0.5.15-cluster305r3 (3497)
- 蓝牙：iAP2 只对「此刻真连上本机的 iPhone」发起，配对表/候选/手填 MAC 不再敲；删掉为 CarPlay 释放 HFP 与 adapter.disable()，不再收走 CarLife 的安卓蓝牙
- 蓝牙：启动/重试前先判 iPhone 已连车机蓝牙，没连就提示并停手，不再空转开热点；在线判定改公开 API 三档 profile
- 网络：车机自己在当热点走 5G 热点复用，连着路由器/手机热点走局域网，不再每轮自建热点顶掉 WiFi
- 网络：热点常驻，会话结束/失败/断开/切 CarLife 都不拆；手选的连接方式不再被自动识别覆盖
- 设置页网络名称自动识别后锁定只读，只需填密码

## 0.5.15-cluster305r2 (3496)
- 互斥逻辑按 cluster305 APK 反编译复原（ChannelGate 逐函数对齐 305）
- CarLife 投屏中 CarPlay 完全静止（startCarPlay 门禁 + 慢重试作废）
- 切换即停 CarPlay 全部占用，只留 CarLife 接收端口
- 取消后 6 秒不重复弹窗（单测 56 项全绿）

## 0.5.15-cluster311r2 (3494)
- 回到 cluster311 干净基线（312/313/314 全部撤除）
- 修：CarLife 出画面后点 CarPlay 并确认切换，让位结束即收回 CarLife 租约，CarPlay 不再被「刚抢走租约」拦下，界面不再卡「正在连接 CarLife…」

## cluster304 (vc3482) 2026-12-30
- 目标通道自己已在跑时不再弹「是否切换」（修「总是弹」）；busy 判据去掉 LiveSessions 残记账，stop 加 8s 宽限。
- CarLife 三处入口在自家已连时直接忽略；CarLife 运行期间 CarPlay 三处自动入口全部前置 return，不做蓝牙/WiFi 探测。
- APK: https://aka.doubaocdn.com/s/hJ8KuCsSYB sha256 0b807e75…

## cluster303 (vc3481) 2026-12-30
- 首页不再冒充 CarPlay 投屏宿主（不拿租约/不进 live 槽位），修「磁贴不对位」「继续观看弹切换到 CarPlay」。
- 继续观看：CarLife 在跑就只回 CarLife 画面；磁贴/顶栏跟随真实通道；两侧弹出判据对称。
- 云端日志白名单补 gate/handover/one tap/mode follow 等判定行。
- APK: https://aka.doubaocdn.com/s/oqfVktGDAK sha256 0f42f24a…

## 0.5.15-cluster302 (3480) — 2026-12-30

- 回到 249r2 干净基线，重做 CarPlay / CarLife 严格双向互斥：唯一判定点 ChannelGate + 纯逻辑核心 ChannelPolicy（13 条矩阵单测全绿）。
- 自动入口一律静默不弹；用户发起才弹「取消 / 切换」；取消什么都不发生且 6 秒内不重复问；点切换＝全部软硬件让出（会话/解码器/音频焦点/前台服务/热点/Wi-Fi/窗口/租约），只留常开监听端口。
- 修三处实测问题：CarPlay 忙判据读共用槽位被 CarLife 覆盖、6 秒去重命中仍建链、弹窗挂后台窗口导致「正在问」永久占位。
- 设置页遥控器方向/确认键修复加回（focus seeded on page=…）。
- 模拟器实测：冷启无崩溃、双向弹窗/取消/去重/切换/反向全部通过。
## 0.5.15-cluster301
- url: https://aka.doubaocdn.com/s/1kRKeSinUC
- size: 16862588
- sha256: 265b09317cf462e381eab26efb8faae5cdffcd3cfc435437b6167298b8bb4dc1
- 修前台服务 5 秒超时杀进程：DiPlaySessionService 的 startForeground 提到 onStartCommand 第一行，后面怎么 return 都不影响。
- 云端日志白名单补 page= / focus，按键进哪页、焦点有没有落点能直接看到。

## 0.5.15-cluster300
- url: https://aka.doubaocdn.com/s/LGFSjE8Zox
- size: 16863151
- sha256: a09ad3fd82fd6f94fa583faba56de5ddc155edb0755c9ff8d1f4a2a224dcb18e
- 设置页遥控器按不动：修三个吞键点（CarLife 转发抢走 19..23、首页 handleKey 跨页执行、非首页没有焦点落点）。
- 一连接就闪退：CarPlayHostActivity.onResume 的 early return 排在 super.onResume() 之前，SuperNotCalledException 直接杀进程，已把 super 提到最前。

## 0.5.15-cluster297
- url: https://aka.doubaocdn.com/s/WT2d2TUUHQ
- size: 16875746
- sha256: bbbdde0dc6adcea267e09fc7c35fc89c29f5656b097f91b3f390ea0dcda7c6ce
- 撤掉 292/293/295 三处我自己加的地址判断：不许拨本机、hasLiveSession 收紧、忽略本机来源广播，全部还原成原来的连接逻辑。
- 只保留纯故障修复：后台线程断链写不再崩进程、网卡枚举不再卡住连接、常驻监听端口不被会话路径关掉。

## 0.5.15-cluster295
- url: https://aka.doubaocdn.com/s/UhtYUCEzqq
- size: 16872891
- sha256: e0f5ed8db4a5b1c0a0585de0ab8103ed2c38a7405f1b9ce43cfba6092bc2135c
- 常驻监听不再被自己关掉：以前连上一次就 close，车机 7240/8240 这些端口全拆，手机下次发起连接没人接（bound 在 0/1/2/3/5/7 之间乱跳就是这来的）。
- 7999 广播源是本机地址时直接忽略：实测源地址和车机 WiFi 地址是同一个，照着拨就是拨自己，还会打断等手机拨入。

## 0.5.15-cluster293
- url: https://aka.doubaocdn.com/s/re9YRaRxsC
- size: 16873409
- sha256: cf24c3d3394495714e2d56223134ad7fc048099dcc60d1445c9ba1ff3f5c27b1
- 修「每两秒 skip 一次、永远连不上」：hasLiveSession 把等手机的监听端口算成了有会话，拒绝一次之后就一直判 live，后面每一条 7999 都丢掉。
- 拨到本机地址时不再只是放弃，改为问一圈网关和 ARP 邻居，找到 7240 通的就去连。

## 0.5.15-cluster292
- url: https://aka.doubaocdn.com/s/mQrbmyMAtF
- size: 16873304
- sha256: d454bf1ab0272de7208d66da9c1cf8ff9c59b4ff8924e483e2e9e5d58a33dc80
- 修「重连拨到自己」：重连时目标地址变成了车机本机 IP，socket 绑自己再连自己必然 ECONNREFUSED。现在拨号前先判地址，是本机就丢弃并回被动等待。
- 修连不上时的两秒一轮重连风暴：每次失败先压 5 秒，不再「stage 1/6 → 拒绝 → 回首页 → 再 stage 1/6」连闪。

## 0.5.15-cluster291
- url: https://aka.doubaocdn.com/s/rdoiDfqVfC
- size: 16876442
- sha256: 65dfdb4a7f5546f8c546baf803b2182c9e801eeca07f4eb930f407af1cf2d6f9
- 修「第二次连不上」：连接阶段枚举网卡没有超时，WiFi 刚断开时阻塞，界面永远停在 stage 3/6。
- 网卡枚举改到独立线程，最多等 800 毫秒，拿不到就跳过，绝不挡住连接。

## 0.5.15-cluster290
- url: https://aka.doubaocdn.com/s/khDzhnE1Ls
- size: 16874580
- sha256: 4316330075b09b5fdaacbeba190f8277444553be84d21fba39140927a7551222
- 首次出画面前的催帧从 300ms 延后到 2.5 秒：手机自己 init 编码器要 1 秒左右，300ms 就催等于打断它。
- VIDEO_ENCODER_START 整场只发一次：以前认证回包、前台通知、0 帧催帧、编码器确认各发一遍，同一会话里最少三次。
- 删掉认证结果和前台通知里提前催编码器那两条，只等手机自己报 INIT_DONE。

## 0.5.15-cluster289
- url: https://aka.doubaocdn.com/s/eUW4deWvUN
- size: 16874542
- sha256: 482e91d3ec1a9259f9a02b8b85c05edc0c01aebd7e74472b87f541895437f672
- CarLife 后台线程崩溃已修：音频看门狗往断链 socket 写命令会抛 SocketException 直接崩进程（19:49:27 FATAL），现在就地收住并安静退出。
- 命令通道写失败不再冒到线程顶层：nudge、帧率请求、音频重试全部共用 sendCmd，以前任一处断链就是闪退。
- 删掉编码器确认后重复发送的前台指令，只保留开始编码；三次 reset 全部发生在这些重复指令之后。

## cluster288 (vc3464)

- 修 FATAL：stopService 在 startForegroundService 5 秒窗口内停服务被系统判超时；改 ACTION_STOP
- FGS 只用 connectedDevice
- Android 4.2.2 通知构造器兼容

## cluster287 (vc3463)

- 修第二次连不上：CarLife 建链完成后 5 秒进程被杀，重启后 CarPlay 抢占
- FGS 只用 connectedDevice；崩溃三路上报 + 启动补报 FATAL-PREV

## cluster286 (vc3462)

- CarPlay 握手期算占用（starting 标记），手机发起 CarLife 必弹窗
- 修 FGS 超时闪退（foregroundUp 残留）
- 7999 门 30s→120s + 按 CarLife 界面存活判断
- 磁贴锁只按住不跟随，修切屏三下闪退

## cluster285 (vc3461)

- 修「进首页切屏三下然后闪退」：磁贴方向锁只按住不跟随
- 手机发起 CarLife 不再退到首页等首帧（窗口抖动→0帧→Connection reset）
- 撤掉 park 路径；流控不降档；表面销毁延时 800ms 离屏

## 0.5.15-cluster267 (3443)
- 切换 = 手动断开：让位即焊死对方入口，自动发起一律当它不存在
- 修：租约层 block，杜绝「点切换却进了 CarPlay」
- 修：被 block 的通道不再享受 5 秒建链宽限
- 修：会话被让位关掉后 onSessionEnded / onTransportError / reconnectAfterLoss 全拦
- 修：解封只认人的动作
- 新增 carplay-standdown 日志凭证

## 0.5.15-cluster264 (3440)
- 重做：点了切换就立刻停掉当前通道的一切再开目标通道（不再「等出画面才让位」）
- 修：CarLife 一发起就占住通道，CarPlay 申请一律被拒 —— 根治「连 CarLife 出 CarPlay 画面」
- 修：让位改同步硬停（close 控制器 + 关 sink + 当场还租约），CarPlay 不再在后台握手抢帧率
- 修：租约空着也判对方会话是否活着
- 修：CarPlay 后台自动重连走同一裁决点，租约写着自己也不再放行
- 修：CarLife 让位立即 stopSession（socket/端口/解码/音频/租约/前台服务全停）
- 修：首页磁贴按真实链路状态每秒双向对齐

## 0.5.15-cluster263 (3439)

- 修：从 CarLife 切到 CarPlay，画面是 CarPlay 但左侧磁贴/顶部 pill 还停在 CarLife。现在切换成功会同步首页模式（saveHomeMode + cover.mode + 重绘）
- 修：让位时只 park 不解码，CarPlay 的 sink 还占着硬件解码器，CarLife 期间被抢帧率。现在 standDown 会连 sink 一起关掉，下次 CarPlay 起来重新建
- 自检日志：CarLife 发起后 CarPlay 的 acquire 直接被拒（refused: CARLIFE 持有中），不再有任何连接动作
- 下载：https://aka.doubaocdn.com/s/R442Mz5A7l
- sha256：a2b477401f54612fd637e4e06ef55ead7dabd15178145bf07692b5e592cdbb1c

## 0.5.15-cluster262 (3438)

- CarLife 一发起连接就停 CarPlay：不再是等 CarLife 出首帧才让位（那十几秒 CarPlay 还在占蓝牙/射频，手机根本连不上）
- 停 CarPlay 时连带关掉正在握手的连接控制器，链路真断，不是只还租约
- CarLife 会话期间 CarPlay 的自动发起静默放弃（当自己不存在）；手动点 CarPlay 仍弹 取消/切换
- 手机端发起 CarLife 且 CarPlay 在跑：只弹 取消/切换，取消零副作用，切换立即停 CarPlay 全部让出
- 修闪退：弹窗判断窗口是否挂上改用 windowToken；前台服务进入即挂最简通知，避免 5 秒超时崩
- 下载：https://aka.doubaocdn.com/s/5hpr36Vm0R
- sha256：89ae44ff5d421b75a48b1ed65df4c9c4ed60d21cb50b306d827b6d670f669afb

## 0.5.15-cluster261 (3437)

- 修闪退：弹窗取 decorView 是否挂窗口时改了 API19 才有的 isAttachedToWindow，真机抛 NoSuchMethodError 直接打死主线程；改用从 API1 就有的 windowToken
- 修闪退：前台服务进 5 秒窗口超时（ForegroundServiceDidNotStartInTime）—— 进 onStartCommand 立刻用 connectedDevice 类型挂最简通知，完整通知改为 notify 更新，不再二次 startForeground
- 修两边抢：用户点了 CarLife 之后，租约还空的瞬间车机自己又把 CarPlay 拉起来。新增 ChannelIntent（用户此刻想去哪条通道），自动发起遇到意图指向对方就静默放弃
- 修真停：CarPlay 握手期没有 stopAction 时，stop() 以前只还租约不关链，链路继续占蓝牙/射频；现在会当场 close 控制器
- 切换不再置「用户主动停止」标记：切到 CarLife 只是换路，用户回头点 CarPlay 正常进
- 下载：https://aka.doubaocdn.com/s/xCZENA6jtO
- sha256：fa78b07b1c3e29e2dc05ff8f59bde2834b80cf620d1cfd3f9418a9c745a8775b

## 0.5.15-cluster260 (3436)

- 修复：CarLife 退出不还租约，导致 CarPlay 之后每次发起都被 REFUSE（切来切去都连不上）
- 租约归还移到 stopSession 之后按真实会话状态判断，不再被残留 transport 挡住
- CarPlay 正在等手机应答时不再被判成陈旧租约让 CarLife 抢走（新增 hasHost，且只在真在连/已出画时算占用）
- 模拟器实测：CarLife 无画面退出 → release(CARLIFE) → CarPlay 再发起 GRANT，闭环通过
- 下载：https://aka.doubaocdn.com/s/NVzKVboPem
- sha256：577805b3fa11113f103bd1fd1d7f5b3c686ecbc287b07e0bb6acd7cb51629d66

## 0.5.15-cluster258 (3434) — 从 249 基线重做
- 准入判断收敛为唯一裁决点 ChannelArbiter（policy + 6 条单测）
- CarLife 占屏：CarPlay 自动发起静默拒，手动按才弹窗
- CarPlay 占屏：CarLife 只留 7999 端口，手机发起才弹窗（不再偷着拉起）
- 切换唯一路径 handOver：真停对方 → 等租约 → 起自己
- CarLife 出画面真停 CarPlay（修"界面一直显示已连接"）
- 端口留不住 3 秒重试，对方让位立即重开
- 每次切换都不置用户停止标记
## 0.5.15-cluster255 (3431)
- CarLife 出画面 → 真正停掉 CarPlay 会话（以前只清标记，CarPlay 一直显示已连接、两边同跑）
- CarPlay 出画面 → 同样真停 CarLife，出画即独占
- stop 不置用户主动停止标记，之后仍可自动连回
- 首页手势层不再在 CarLife 占屏时残留，卡片可点
- 3429 / 0.5.15-cluster253：通道无人时误判为被占（CarPlay 起不来）+ 无会话可停时不还通道
- 3427 / 0.5.15-cluster251：切换回调切回主线程（修闪退）+ 返回首页补 NEW_TASK
- 3426 / 0.5.15-cluster250：通道严格单活（非活动方完全静止）+ 切换真停且等租约归还 + CarPlay 结束即恢复 CarLife
- 3425 / 0.5.15-cluster249：点另一通道必弹窗（双向）+ 恢复二次返回窗口3秒
- 3424 / 0.5.15-cluster248：返回一次回首页 + 修租约提前释放导致弹窗消失
- 3422 / 0.5.15-cluster246：修切换弹窗闪退/闪烁、按钮对称与配色
- 3421 / 0.5.15-cluster245：OTA 断点续传 + 已下复用 + 4 段并发下载
- 3419 / 0.5.15-cluster243：切换弹窗统一成一句问句 + 左取消右切换
- 3418 / 0.5.15-cluster242：断开标记改回进程内、双向互斥弹窗、误触文案与防乱弹
- 3416 / 0.5.15-cluster240：手动断开持久化 + 自动连接总闸 + 会话层租约 + 弹窗延迟到 attach 后
- 3411 / 0.5.15-cluster235：开机自启收四种开机广播 + 首页右上角系统设置齿轮入口
- 3410 / 0.5.15-cluster234：USB 入口面板 + 车载U盘播放 + 协议互斥统一租约 + 切换确认弹窗 + 画面层常驻海报帧 + modesChanged 回 body
- 3407 / 0.5.15-cluster231：协议互斥统一租约（CarLife 被 CarPlay 占用即拒绝）、modesChanged 回 body、画面层常驻+海报帧
- 3406 / 0.5.15-cluster230：/command modesChanged 回 appStates body、画面层常驻、海报层抓帧兜底、握手宽限 12s
## 0.5.15-cluster229 (3405)
- cluster229：修「刚连上就被拆」的无限重启（日志实测 attempt=1→2→3 每 1.5 秒一轮）
- 新增握手宽限：会话建立 12 秒内且一帧未出，判为正在握手，不拆不重启
- 会话年龄由 CarPlayBackgroundSession 记录，超过宽限仍无帧才当残尸处理
- hasSession 改看 controller，不再被 clear(keepOwner) 残留的 stopAction 粘住
- 更新下载/安装不再因 CarPlay 会话弹「请先断开」：下载直接下，安装交系统安装器
- https://aka.doubaocdn.com/s/Bh88nQvgJ5

## 0.5.15-cluster228 (3404)
- cluster228：回首页不再切解码输出面，改为「解但不上屏」
- 新增 renderPaused：回首页/层被盖住时 releaseOutputBuffer 走 false，缓冲立即归还
- 修复：之前像素层没人消费导致输出堆积、输入读不到、对端十几秒 RST
- 回画面时置回 false 并要关键帧，纹理不重建
- https://aka.doubaocdn.com/s/4ZvhNBPOfE

## 0.5.15-cluster227 (3403)
- 诊断报告加权限自检（WRITE_SETTINGS/悬浮窗/安装未知应用/通知）
- 热点/开机自启/悬浮卡片权限失败时写明缺哪个授权
- https://aka.doubaocdn.com/s/QMDyrEZBnL

## 0.5.15-cluster226 (3402)
- 删掉 canRequestPackageInstalls() 预判框（220 降 targetSdk 后被打通的老分支），直接交系统安装器
- 授权返回即进安装器，不再二次确认
- https://aka.doubaocdn.com/s/k7pxVjDZai

## 0.5.15-cluster225 (3401)
- 瘦身 18.88MB -> 15.93MB：去 x86/x86_64、排除 bouncycastle 后量子测试向量、删 11 个零引用类
- 会话/画面逻辑与 224-base 一致
- https://aka.doubaocdn.com/s/Gthd9cCAE8

## 0.5.15-cluster224-base (3400)
- 回退到干净基线：撤销 216~223 的治断流补丁，恢复原始层/park 逻辑
- 保留强制横屏、分段日志、诊断页
- https://aka.doubaocdn.com/s/yHDFmniRyk

## 0.5.15-cluster217 (3393)
- RECORD 前补时间同步协商（关键）：NtpClock.negotiate() 连发 5 个 RTCP 风格 timing 请求（0x80/0xD2/0x00/0x07，发送时间戳在 24..31），间隔 100ms，最多等 2000ms 收回响应，然后才回 RECORD 200。依据无线 CarPlay 接收端实现说明（会话流程 §16-18：Timing negotiation 必须在回答 RECORD 之前完成）。
- timingPort 解析兼容字符串（原来只吃 Number，被解析成字符串时静默变 0，sender 根本不启动）。
- NtpClock 接 debugLog：listening/peer/每 30 秒收发统计（txReq/rxResp/rxReq/txResp/synced）。
- 回首页不再推出画面层（沿用 216），强制横屏（沿用 213）。

## 0.5.15-cluster216 (3392)
- 回首页不再移动画面层：DiPlayActivity.onCarPlayLayerVisible(false) 由 moveCarPlayLayerOffScreen(layer,true) 改为 bringHomeToFront()（把除画面层外的可见子 View 提到最前），层保持 VISIBLE、位置不变，手势层 GONE。
- 根因（来自 15:09 实车段）：层用 topMargin 移出屏幕后，Android 7+ 会断开 SurfaceView 的 buffer queue，解码器 releaseOutputBuffer 阻塞，输入线程 readMaxMs=1024ms，手机收不到消费确认，16.8 秒后 control I/O failed: Software caused connection abort。两次会话都是 16.4/16.8 秒固定断。
- 附带：同段确认 seg 分段上传通道工作正常（15:09:25 cloud: segment seg-1228-150924.log 31KB -> ok）。

## 0.5.15-cluster215 (3391)
- LogSegmentUploader：间隔 60s→20s，单段 600KB→128KB。原因：diplay.log 到 512KB 就被 SessionLogFile 轮转成 previous.log 并清空，一分钟 300KB 的日志量很容易撞在轮转上。
- 轮转安全：发现 diplay.log 变短（length < offset）时不重置游标，改为把游标搬到 previous.log 同一字节位置继续读（rotate 是 copyTo，内容一一对应），读完再回新文件头。修复"日志缺一段"。
- 每段上传结果写一行 `cloud: segment seg-xxx.log NKB -> ok/fail` 进 diplay.log，远端从文本通道即可判断通道是否工作。

## 0.5.15-cluster214 (3390)
- 新增 LogSegmentUploader：每 60 秒把 diplay.log 的增量整段（不过滤、不截断，单段上限 600KB）gzip 成附件上传，文件走 attachments 通道不受 4KB 限制；失败不推进 offset，下一轮重试不丢行。
- 修 revealCarPlayVideo 的每帧循环：回首页被闸门挡下后加幂等标志 revealHeldByHome，不再每帧重新 park + 搬画面层。实测存档里 14:23:27~14:24:36 共 70 秒刷了 2000+ 行 "reveal held back"/"video parked"/"layer moved off screen"，并在每帧重置 Surface 层 layout。
- startCarPlay 与 onCarPlayLayerVisible(true) 路径清闸门，保证用户点"继续观看"能立刻出画面。

## 0.5.15-cluster213 (3389)
- 强制横屏锁定：DiPlayActivity 由无方向约束改为 landscape；CarPlayHostActivity / CarLifeActivity / CarPlayVideoActivity / ImageCropActivity 由 fullSensor 全部改为 landscape。
- CarPlayRotation.enabled 硬返回 false：「随屏幕旋转 CarPlay」从此不生效，画布只按横屏 2400x1080 组装。
- 原因：面板物理横向 2400x1080，但框架把 DisplayMetrics 报成竖屏 1080x2400，跟随传感器旋转会让画布、安全区、画面层反复按竖屏重算。

## 0.5.15-single178 (vc3352)
- `HostLaunch.report` 的阶梯判定对两条链路都生效；`claimStage` 两条都重置起点（CarLife 步序单调，重连靠这里归零）。
- 新增 `media/H264Sps`：从 SPS 解析真实宽高（含 frame crop、去 emulation prevention）；`AapVideoDecoder.startIfReady` 改按 SPS 尺寸 `configure`，解析失败退回协商值。
- `H264SpsTest` 4 条；单测合计 37 条全过。

## 0.5.15-single177 (vc3351)
- 新增 `policy/CarPlayStages`：六步名称表、`TOTAL`、`clamp`、`isFinal` 单一真源；`CarPlayHostActivity.CARPLAY_STAGES` 改指向它，`reportCarPlayStage` 不再自带名称 when 分支。
- 新增 `CarPlayStagesTest` 4 条，单测合计 33 条全过。

## 0.5.15-single176 (vc3350)
- `CarPlayBackgroundSession.closeHandle(controller, timeoutMs, onSinkClose)`：会话拆除顺序（先控制器、再渲染器，异常不外泄）收进会话对象。
- `shutdown()` 与 `disposeStaleThenStart()` 两处重复编排改为调用它；行为不变，出口唯一。

## 0.5.15-single175 (vc3349)
- QPlay 三步里的第 1 项落地：`onPause` 在 Surface 还活着时先 `parkVideoForHome("paused")`，不再把换面留到 `surfaceDestroyed`；`onResume` 调 `unparkVideoForPicture()` 接回面并要关键帧。
- 4.2 没有 PixelCopy（API 24），缩略图探非黑在 API17 不可行；等价判据沿用「解码真出帧且累计 ≥3 帧才让路」。

## 0.5.15-single174 (vc3348)
- 回首页断流根因：`AndroidMediaSink.detach` 在 API<23 把 park 降级为 `releaseDecoder`，且 `beginSurfaceDetach` 只是往解码队列排一个 detach，队列里积压的帧继续灌进没有输出面的解码器，累到阈值判成 `output stalled`，之后每帧等关键帧，链路被拖死。
- 修法（对齐 Open Headunit `DecoderStopPolicy` 语义）：`requestDetach` 在调用线程就落闸 `parkWithoutSurface` 并 `queue.discardFrames()`；`feed()` 落闸期只丢不喂、禁止在此重建；`changeSurface` 拿到有效 surface 自动解闸并重新 configure + 要关键帧。
- 带入 `VideoStarvationPolicy`：连续 3 次握过手却一帧未出时写云端日志（只计数不降档）。
- 单测 29 条全过（会话处置 8 / 步骤阶梯 6 / 按键去重 9 / 视频饥饿 6）。

## 0.5.15-single165 (3339)

- 会话与界面分离 · 第一步：`CarPlayBackgroundSession` 从 `CarPlayHostActivity.kt` 文件末尾抽成独立文件 `CarPlayBackgroundSession.kt`（纯移动，零行为变化）
- 控制器改成单一真源：`CarPlayHostActivity` 原来自己持有一份 `controller`，和会话单例各存一个副本，5 处清空 + 2 处赋值必须两边都记，漏一处就「会话没了界面还以为活着」。现在界面侧是只读视图 `get() = CarPlayBackgroundSession.currentController()`，单例新增 `currentController()` / `currentSink()` 访问器
- `sink` / `sessionDisplay` 暂不动：`sessionDisplay` 有两处本地改（`display.copy(rotation=…)`）不写回单例，要先补写回接口才能收口，留到下一步和创建段一起搬

## 0.5.15-single164 (3338)

- 阶段状态改成两条链路各持一份（照 QPlay 的结构）：`HostLaunch` 原来只有一份 `stageStep/stageTotal/stageText/stageHint/stageFailed`，两条链路抢着写，靠 `stageOwner`/`claimStage`/`mayWriteStage` 三层门控 + 绘制处再挡一次。层数越多越容易漏，漏一处就是「CarLife 栏里跳出正在重新连接 iPhone」
- 现在：`carplayStage` 与 `carlifeStage` 两个独立 `LinkStage`。每条链路只写自己那份（`HostLaunch.carplayStage.text = ...` / `carlifeStage.text = ...`），首页 `drawHome` / `syncHostStage` / 状态节拍都按当前栏 `stageOf(mode)` 直读
- 串栏、串步数、串提示词这一整类问题从结构上消失，不再依赖门控兜
- 圆环文案：「手机已接入、正在建画面」显示「正在建画面」，不再写成「已连接」

## 0.5.15-single163 (3337)

- 修首页状态串栏：CarPlay 在后台自动重连时写「正在重新连接 iPhone」，会跑到 CarLife 那一栏变成「步骤 2/6 + iPhone 文案」。根因是 `HostLaunch.report` 不看 `stageOwner`，而且 `CrvHomeView.drawHome` 每次绘制都无条件读阶段字段，绕过了 `stageMatchesHome`
- 阶段字段加所有权：`report(...)` 新增 `owner` 参数，不属于自己的写入直接丢弃；CarPlay 的 6 处、CarLife 的 5 处、首页代 CarLife 的 4 处全部带上归属
- `drawHome` 只显示本栏对应的那条链路；另一条链路的阶段一律清空，不再借用
- 用户在首页点 CarLife 时 `claimStage("carlife")`，步骤写入权跟着人走
- 圆环不再把「手机已接入、正在建画面」（`ringState==2`）写成「已连接」，改为「正在建画面」——以前和进度条的「连接中断，正在重试」同屏显示两个相反状态
- 租约补最后一块：CarPlay 后台重连（`restartCarPlay`）前先看会话归属，另一条链路已接管就停手并记日志，不再一边重连一边让 CarLife 跑

## 0.5.15-single162 (3336)

- 新增投屏会话租约（`ProjectionLease`）：照 QPlay 的 `ProjectionArbiter` 语义，进程内只允许一条链路持有投屏会话，**不排队、不等待**
- 为什么需要：CarPlay 与 CarLife 抢的是同一批物理资源（画面层、音频焦点、Wi-Fi 射频/热点、蓝牙通道），此前只有 `LiveSessions` 两个布尔互相置 false——标记改了，对方的网络、解码器、音频一个都没停，于是谁都能在对方活着时再起一份，表现就是「一条好的状态下点另一条，两条都不正常」
- 接入点：CarPlay 在 `connectInner` 入口、CarLife 在 `startFrom` 入口申请；被拒即停下并提示「XX 正在投屏，先断开再切」
- 归还是自动的：`LiveSessions` 置 false 时同步归还，覆盖全部既有清零点，不用担心漏调
- 建链宽限 120 秒：正在连接、还没出画面的链路不会被另一条抢走；超过宽限期仍未出画面才判定陈旧并回收，漏归还也不会把 App 永久锁死
- 清掉 CarLink 遗留的 `libusbio` stub（`Android.mk` 的 usbio 模块与 `iccoa_usbio_stub.c`），so 从包内彻底移除

## 0.5.15-single161 (3335)

- 修 AirPlay 事件通道双写者：`runEventRead` 给 iPhone 的 200 OK 与 `drainEventQueue` 的 HID 报告曾并发写同一个 socket，且各自调 `cipher.encrypt`（writeCounter 非原子）——密文流交织、nonce 乱序，对端解密失败，表现为点击不响应、画面停住、会话定期 RST
- 事件通道现在只有一个写者（airplay-event-writer），响应也走同一队列，加密串行执行
- 队列满时优先丢可合并的移动帧，不再连响应/按下帧一起丢
- 连接建立瞬间 writer 先于 cipher 启动时，等待就绪而不是把已出队的帧扔掉
- CarLink（ICCOA）自检整体撤出主包：在 Android 4.2 上崩在系统 linker（SIGSEGV，runCatching 抓不住），每次启动都可能闪退；dex 与 so 留档在 tools/carlink/removed/
- 包体由 22.8MB 降到 19.9MB

## 0.5.15-single160 (3334)

- 新增 CarLink（ICCOA）SDK 自检：启动时后台探测 libqatfork/libovmsink/libusbio 加载、DexClassLoader 建立、7 个关键类是否存在、UCarAdapter 静态入口，结果写入诊断日志 `iccoa` 分类
- 本版只验证可行性，无界面入口，不影响首页与 CarPlay/CarLife

## 0.5.15-single159 (3333)

- 视频守夜：主屏静止且控制通道活跃时不再每 10 秒要关键帧，推迟到 30 秒（静止画面是常态，不是断流）
- 无线诊断：sysfs 网卡计数读不到记 missing，不再冒充 failureClass
- 方控：注册 MediaButtonEventReceiver 被占用时静默降级，广播通道照常工作

## 0.5.15-single158 (3332)

- 修复 single156 引入的触摸发送回归：事件通道队列改为不丢包（ChaCha20-Poly1305 每帧独立 nonce 计数，丢一帧后面全部解密失败）
- 滑动中的位移帧在加密前合并，只保留最新一帧；按下/抬起帧一律保留
- 画面层不在屏上时不再消费触摸事件，修「首页点不动」

## 0.5.15-single153 (3327)

- 修「按返回回不了首页」：single150 起把回首页改成「画面层原地不动、用首页盖上去」，在 4.2 上不成立——SurfaceView 是窗口下层挖洞合成的，窗口里的任何 View 都盖不住那个洞，盖了看到的还是画面。现在恢复「真的把层移出屏幕」，视觉上首页立刻回来。
- 断流由 park 解决，不靠保住表面：移出前先把解码切到离屏丢弃（single152 的 `parkVideoForHome`），表面被销毁也无所谓；回来时 `surfaceCreated` 重新 attach 再要一个关键帧。
- 回画面时 `topMargin` 归 0 并置顶，`hasPicture` 为假时仍留在屏外，不会出现一层黑盖住首页。

## 0.5.15-single156 (3330)
- 修「点一下要五六秒才起效」：事件通道改为独立写线程 + 8 包队列，触摸不再在界面线程写 socket
- Wi-Fi 拥塞时写阻塞只丢最旧的一包，HID 报告是全量触点，最终状态一定会发出去
- TCP 调优：控制/事件/iAP 隧道/音频连接开 NODELAY，视频连接 512KB 接收缓冲
- 触摸调试日志改走 logcat，不再每次点击写日志文件

## 0.5.15-single155 (3329)
- CarLife 投屏帧率增加 30 帧档（手动），共四档：自适应 / 60 / 45 / 30
- 30 帧只在手动选中时使用，自适应最低仍只落到 45，不会自己降到 30
- 其余与 single154 相同

## 0.5.15-single154 (3328)
- CarLife 投屏帧率三档：自适应 / 60 帧 / 45 帧，请求帧率固定 60，切档立即生效
- 自适应：渲染掉到 45 以下且队列持续丢帧才落 45，队列干净 12 秒升回满帧
- 删除 5 个零调用函数（sameNetwork / refreshDiag / lastVideoInboundNanos / forgetSsid / startMfi）
- 修正「连续两次 stall 自动回落 30」的假注释，实际只让手机重置编码器

## 0.5.15-single152 (3326)

- 常驻不掉线：回首页时把视频解码「停放」到离屏丢弃（`ParkingOutput` 那套本来就有的机制，以前只在 Surface 真被销毁时才启动）。现在回首页第一件事就是 park：解码器、会话、控制通道全留着，手机照常推流，我们照常收、照常解、每帧渲到离屏 ImageReader 立刻丢。手机端发送缓冲不会堆满，也就不会超时断流。
- 回画面时 unpark：把解码输出接回真表面并要一个关键帧（`refreshPicture`），立刻有画，不用重新握手。
- CarPlay 界面里的「车机图标」改为回本 App 首页（以前发 `ACTION_MAIN/CATEGORY_HOME`，直接把人丢到系统桌面，会话还在跑却要重新点进来）。
- 没帧时不再把画面层提到最前，避免刚 resume 时一层黑把首页盖住（「进去还黑屏」）。

## 0.5.15-single150 (3324)

- 修「回首页必断联」：之前回首页是把 CarPlay 画面层 topMargin 挪成 -屏高、整层移到屏幕上边外面。在 4.2 上这等于让 SurfaceView 离开父容器可见区，Surface 失效 → 必须 releaseDecoder → AirPlay 控制通道随即报 `control I/O failed: Software caused connection abort`，日志固定形态是「FIRST FRAME → 回首页 → 3 秒后 abort」。现在层原地不动，只把首页 content 提到它上面（`carplay layer kept in place; home raised above it`），表面全程不销毁。
- 首页「USB 线」入口改成有线总开关：点开弹设置，默认关闭。关着时首页有线条目、自动启动、宿主 transport 三处都不会进有线分支，也不会去等一根没插的数据线。
- 设置 → 自动连接里同步提供「USB 有线连接」开关；关掉时若残留「有线」选择会一并切回无线。

## 0.5.15-single149 (3323)

- 修根因：首页点「连接」只把无线当本地参数用（蓝牙握手、网络探测都按无线走），真正启动投屏时宿主读的是自己持久化的连接方式开关。那个开关若还是「有线」，前面几步全白做，宿主直接进有线分支等 USB 手机——用户没插线，首页就永久停在「AirPlay 会话 / 正在等待 USB 连接的 iPhone」，每次重跑一遍，表现成「挂不住后台、老是重连」。
- 现在点连接就按这次选的路写入持久化（`CARPLAY_CONNECT transport pinned wireless=…`），点无线就是无线，点 USB 线就是有线。
- 有线等 iPhone 45 秒封顶，超时明确报「没检测到 USB 连接的 iPhone」并停止轮询。
- 首页步骤条按栏位隔离，CarPlay 后台等待不再顶掉 CarLife 栏的显示。

## 0.5.15-single148 (3322)

- 有线这条路「等 iPhone 插上」加了 45 秒上限：超时明确报「没检测到 USB 连接的 iPhone，插上数据线后再点连接」并停止每 2 秒的轮询，不再无限占着后台、不再把首页按在「连接中」转圈。
- 首页步骤条按栏位隔离：CarPlay 在后台等待时不再顶掉 CarLife 那栏的显示（以前 CarLife 栏会显示「AirPlay 会话 / 正在等待 USB 连接的 iPhone」）。

## 0.5.15-single147 (3321)

- 无线启动取证升级：把「报给 iPhone 的地址/端口」（0x5703 实发内容）与「本机当前 IPv4、端口是否在监听」做核对，每 10 秒输出一条 `wireless endpoint ...` 日志。
- 端口自检只读 /proc/net/tcp 判 LISTEN，不发起任何真实连接，不会占用掉一次 accept。
- 首页第 2 步的卡点提示改为按真实判据刷新（端口没起来 / 地址漂移 / 等手机发起连接 / 已连上正在协商），不再 20 秒后固定喊一句「还没握上」。
- 只有真失败（端口没起来）才标红，其余为普通提示。

## 0.5.15-single146 (3320)

- 三指手势：左划打开仪表盘投屏，右划关闭；首页、设置页、CarPlay 画面、CarLife 画面统一生效（同一套判定，双指/单指不受影响）。
- 打开动作先做通道验证：绑定原厂 ExternalDisplayApService（exported），成功/白名单拒绝/接口不匹配都写进云日志，不盲调原厂事务码。
- 启动 6 秒后输出 DisplayManager 全部屏（id/名字/真实尺寸/rotation/flags/触控），用于确认仪表盘是不是独立显示。

## 0.5.15-single145 (3319)

- 画面层尺寸钉回屏幕真值：现场日志显示层被撑成 2400x9720/9600，回首页按层高往屏外挪会把 Surface 重建一次，视频流当场断。
- 会话结束立即熄灭首页「已连接」，不再出现绿环 + 「正在等待 USB 连接的 iPhone」并存。
- App 内按返回回首页不再被当成「意外离开」重复拉起首页，去掉返回主页反复重连的循环。
- 首页「USB线」按当前选中链路分流：CarLife 侧走安卓 AOA 有线（插线即连，没插线提示并等 90 秒）。

## 0.5.15-single144 (3318)
- 自动启动按物理事实选路：USB 上插着 iPhone 走有线，没插走无线（以前按"上次选的"默认有线，永远等一根不插的线）
- 首页「USB线」按钮直接发起有线连接（原来只跳设置页）

## 0.5.15-single143 (3317)
- 自动启动回到上游最简形态：打开即 connect，不探蓝牙、不判会话、不看断开标记
- 自动连接跳过定位权限/手机识别/改道等前置依赖
- 网络探测线程异常 20 秒复位，不再永久卡「检查网络」
- 启动 4 秒补打 RUNNING build 版本行

## 0.5.15-single142 (3316)
- 打开即连接：蓝牙那头没认出手机时不再跳过，照样起无线连接（蓝牙只决定走 CarPlay 还是 CarLife）
- 人工断开标记只压住这一次停留：离开前台 >5s 回来算新一次打开；断开后 10s 内退回首页不立刻重连；10 分钟兜底过期
- 启动 Intent 带 page 时不再跳过自动连接（只跳过 onboarding/settings）
- 开机 WiFi 没拿到地址不再中止，保持连接态等地址
- 屏幕真值一律取长边为宽，不再跟着 2400x1080/1080x2400 的上报抖动

## 0.5.15-single141 (3315)
- 不自动连：开机那一刻蓝牙上还没有手机（判定 NONE）、WiFi 也还没拿到 IP，旧逻辑只判一次就不再试
- 现在首页待着时每 12 秒复查一次（最多 10 轮约两分钟），认出手机且网络有地址才发起，缺一项就继续等，不弹错
- 手动点连接时网络没就绪不再直接掐断，由复查接手，地址到位自己开始连
- 连上黑屏的又一条根：车机把 2400x1080 横屏上报成竖的 1080x2400，报给 iPhone 成了 157x2400；屏幕真值改为以界面方向为准，横屏下报成竖的一律交换回来

## 0.5.15-single140 (3314)
- 断联：撑高的视图尺寸（2400x2160/3240/3480）一律不采信，用屏幕真值，画面层不再迁移导致媒体流停
- 启动慢/进不了画面：蓝牙 iAP2 引导只对已知 iPhone 做；SDP 失败不再重置蓝牙协议栈，直接走 Wi-Fi 发现
- 步骤按链路抢写入权；「回首页」闸门带来源，CarLife 不再挡 CarPlay 首帧
- 必保清单新增「铁律」与四条症状的排查路径

## 0.5.15-single139 (3313)
- 修「连接后按不动」：宿主 comeToFront() 不再 moveTaskToFront 空任务窗（视图已在首页窗口里），空窗盖首页会吃掉整页触摸；首页日志零 touch、CarPlay 侧 touch2frame n=0 为证
- reveal 被「用户留在首页」闸门挡下时把画面层收回屏外，不留看得见首页却吃触摸的空壳
- 修反复弹「Carbb 请求开启/关闭蓝牙」：enable() 先查真实电源状态，已开不再 btPowerOn，也不再白等 1.5s binder（连接变慢同因）
- 新增触摸诊断：画面层 DOWN 时打坐标/content 矩形/controller 状态，方便定位「没到 View」还是「判成 content 外」

## 0.5.15-single138 (3312)
- CarLife 花屏治本：会话一起来就握高性能 WiFi 锁（以前全仓只有 CarPlay 调），结束即放——射频跑 802.11 省电时视频成串到达，实测 7~18fps（请求 60）、队列一分钟丢 500+ 帧、解码器重建 14 次
- CarLife：视频队列 6→16 吸收突发；队列满时若新帧是关键帧则清空队列保留它，不再丢 IDR 让后续 P 帧全解错
- CarLife：输入饥饿但仍在出帧时只催一个关键帧，不再盲目重建解码器（重建=白丢一次画面 + 手机重发 SPS/IDR，帧率再掉一截）
- CarPlay 黑屏：会话记录还在但一帧都没推过表面的残尸会话不许 reveal（日志 FIRST FRAME after 0 frames），清掉 controller 后真启动；真出过帧（最近 8 秒仍在推）才直接回画面
- 点 CarPlay 跳 CarLife：记忆里的平台只在非用户手点时改道，用户亲手点 CarPlay 就走 CarPlay，不必再关蓝牙

## 0.5.15-single137 (3311)
- 修 CarPlay 返回首页再进画面：画面层与首页一起按不动（全屏空容器吞触摸）
- 画面容器永不 clickable，交互开关只作用于手势层，且与层位置同生共死
- 新增 carPlayEverPainted：会话出过画就直接把层摆回屏内，不再等 3 帧（画面静止时永远等不到）

## 0.5.15-single136 (3310)
- CarLife：桌面点图标回画面层（照 CarPlay 补齐 launcher 分支 + onResume 兜底，只认真出过画的窗）
- CarLife：intentForResume 补 NEW_TASK（4.2 上只 REORDER_TO_FRONT 提不动整个任务）
- CarLife：手机 inbound 心跳不再误置 userLeftToHome（原来会把「从桌面回画面」永久闸死）
- CarLife：返回离开画面置闸门、点回来清闸门，与 CarPlay 的 userLeftToHome 语义对齐

## 0.5.15-single135 (3309)
- CarLife：帧年龄丢帧(800ms)、只催关键帧、重建闸门(3s)、出画后静默守夜(10s/4s/2次，离屏只重建不收会话)
- CarLife：收包与解码分线程 + 6 帧有界队列；日志带 ceil/queue drops，实测上限只记录不降帧（删掉自动降 30 帧）
- 方控：百度真实键值 15/16/31/32/33/34/30 + 私有广播 PLAY/PAUSE/PREV/NEXT + 20s 抢键 + 120ms 去重 + 无会话还键
- 清理：删哈曼车机全屏整链（无效且在投屏时 300/800/1500ms 重排窗口）、蓝牙页 400ms 周期全屏守护，全屏统一真全屏窗口
- 清理：删工程根目录 4 个解包残留 dex（约 22MB）

## 0.5.15-single91 (3265)
- 首页 onResume 预热射频：蓝牙已开时把 Hybrid 栈拉起（不弹系统框，蓝牙没开就不动）
- 全链路耗时埋点：HostLaunch 在步骤变化时写 timing 日志（stage=n/6 +毫秒），首帧上屏再写 first frame +毫秒
- 用于定位「连接慢」到底卡在连蓝牙（iPhone 侧）还是建会话（车机广播发现）

## 0.5.15-single90 (3264)
- 端口永久开放：CarPlay 期间也不再关 CarLife 监听（手机主动拨号是 CarLife 无线唯一可靠方向，关了就收不到「想连」这件事）
- CarPlay 运行中手机拨进来：先切断这条排队连接（dropPendingPeer），再弹窗问「切到 CarLife / 继续 CarPlay」，绝不自动抢屏
- 同一台手机 10 分钟内只问一次，避免反复弹窗
- 后台诊断刷新从 500ms 改成 2 秒（首页可见）/5 秒（不可见），只更新缓存不碰 UI 线程
- 删掉上一版的 pause/resume 机制（那一套会让手机彻底连不上）

## 0.5.15-single89 (3263)
- 修 single88 的时机 bug：端口让出原来挂在「步骤到 6」，而首帧上屏走的是 revealCarPlayVideo 直接报完成，那条判断永远不成立 —— 改成首帧上屏时让出
- CarPlay 断开/回首页（shutdown）立刻恢复 CarLife 端口，不再只等宿主销毁
- CarPlay 一进入就暂停 CarLife 端口，连接过程不被抢屏；失败退出自动还回来
- 「要不要切到 CarLife」同一台手机只问一次（原来 60 秒一次会反复弹）

## 0.5.15-single88 (3262)
- CarPlay 出画面后只停 CarLife 的 TCP 端口，7999 广播保留（无限阻塞、零唤醒）
- CarPlay 运行中手机发起 CarLife：弹窗「切到 CarLife / 继续 CarPlay」，绝不自动抢屏；选切才停 CarPlay 并把模式记成 CarLife
- CarPlay 宿主收掉后自动恢复 CarLife 监听
- 端口开关只由 CarPlay 宿主一处决定，避免首页与宿主互相开关抖动

## 0.5.15-single87 (3261)
- 7999 广播接收从 1 秒超时改成无限阻塞：没有包就完全不唤醒，可以长期常开、代价为零
- 其余同 single86（投屏暂停 CarLife 监听、去掉已等秒数、弹窗修正、步骤串行）

## 0.5.15-single86 (3260)
- 更新弹窗「更新内容」不再把 notes 数组原样打印成 `["...","..."]`：客户端按 JSON 数组解析，线上清单也改回纯文本（老版本客户端同样正常）
- 下载进度弹窗瘦身（图标 91→68dp、间距收紧），第三行「准备安装」不再被滚动边界切掉
- 首页步骤严格串行：真实状态是上限，上一步没通不会显示下一步；第 6 步只认「真有画面帧被显示」
- 配色统一：进行中蓝色、成功绿色，只有真失败（蓝牙真的起不来、连续 4 次没连上、端口没开）才红色
- CarPlay 出画面后暂停 CarLife 常驻监听、7999 广播接收和后台诊断刷新（原 500ms 一次），回首页自动恢复；CarLife 正在投屏时不暂停，避免弄断画面
- CarLife 首页去掉「已等 N 秒」与端口个数：端口常开，手机什么时候连都行
- 蓝牙那行不再把车机蓝牙名当手机名；蓝牙步骤超时 25→45 秒

## 0.5.15-single82 (3256)
- 六步严格串行：界面显示的步骤由真实状态决定，上一步没通就停在当前步，不会一路走到 6/6 却看不出哪步断（日志里有 stage gate 记录）
- 第 6 步「出画面」只认真实显示帧：没有画面帧被显示就最多停在 5/6
- 配色按用户要求统一：进行中蓝色、成功绿色、只有真失败才红色；「这一步慢了」不再刷红
- 蓝牙那行不再把车机自己的蓝牙名当手机名（以前显示「正在连 iPhone（Hybrid(Android)）」）
- 蓝牙这一步等待时间从 25 秒放宽到 45 秒

## 0.5.15-single79 (3253)
- 修「点断开后开始连接点不动」：定位权限不再当闸门（车机不弹权限框就永久 return 的坑），断开后残留的空会话不再被当成「已连接去看画面」
- 更新弹窗内容超长把按钮顶出屏幕：更新内容限高屏高 30% 并可滚动，「下载更新/取消」永远看得见
- 软件升级页去掉「选择你的 iPhone」卡（无线 CarPlay 不靠它配对）
- 语言只留简体中文 / 繁體中文 / English，排在「关于」上方

## 0.5.15-single78 (3252)
- 连接提示全部重做为六步白话：①连网络 ②连蓝牙 ③建会话 ④通通道 ⑤解码画面 ⑥出画面，每一步都有独立超时，卡住就直说「卡在第几步 + 原因 + 一个动作」
- 「先选一次连接方式」弹窗彻底去掉：没存过连接方式时按当前网络硬事实自动认（网卡有 IPv4=局域网），认不出就在首页写「先选通道：点左边 WiFi 或 5G热点」，不再反复弹、也不再让人点稍后
- 系统对话框主题钉死列表项文字颜色：白底白字导致的「弹窗没有选项」修掉，所有 setItems 弹窗一并受益
- CarLife 只开端口等手机：再也 8 秒没 peer 就判「连接失败」，改为一直等待并显示已等秒数；只有端口没开才是真失败
- 上一次会话收尾慢不再报「没收干净，点断开再点连接」：自动重试 6 次，仍不行就自己拆干净重起
- 尺寸、SSID、密码来源这些内部细节全部挪进日志，首页每步只留一句人话
- 文案统一口径：不再出现「AirPlay 会话 / 控制通道 / MFI」这类内部词

## 0.5.15-single76 (3250)
- 「先选一次连接方式」稍后/返回键后本次开机不再弹，首页给可点提示
- 蓝牙 enable 60 秒节流，修系统确认框反复弹
- native SO_RCVBUF 只放大不缩小
- 性能钩子引用计数去重（CarPlay / CarLife 不互相抢锁）
- FpsWatchdog 弱引用绑定 + 宿主销毁解绑
- registerReceiver 带 RECEIVER_NOT_EXPORTED（targetSdk 34+）
- 亮屏会话健康检查、清任务不停会话（沿用 single74）

## 0.5.15-single76 (3250)
- 蓝牙 enable 节流 60s（Android 13+ 系统确认框不再反复弹），被节流时握手不白等
- 「先选一次连接方式」稍后/返回后本进程不再自动弹，首页留可点提示
- 亮屏接收器补 RECEIVER_NOT_EXPORTED（targetSdk 37 硬要求）
- native SO_RCVBUF 只放大不缩小
- FpsWatchdog 弱引用绑定/解绑；性能钩子按实例持有一还一次

## 0.5.15-single75 (3249)
- 没标签的手机蓝牙接入 → 首页弹「这台手机是？」iPhone / 安卓 / 先不选；选了按新标签立刻重判通道，不选停在首页自己选
- setPhonePlatform 支持新增手机（原来只更新已有条目，新手机点了写不进去）
- 同一 MAC 一次开机只问一次

## 0.5.15-single74 (3248)
- 后台保活：清最近任务不再停 CarPlay 会话；AlarmManager 1.5s 兜底拉回前台服务；亮屏会话健康检查就地重连
- socket 层：native libxcertplay_net.so（TCP_QUICKACK + per-socket SO_RCVBUF），6 条 accept 接线
- FpsWatchdog：帧率上限记录 + 30 秒持续低帧只降本次会话到 30
- SystemTuning 真正接线：CarPlay 与 CarLife 都开（关 Wi-Fi 省电、governor=performance、四核全开、缓冲放大、tcp_low_latency）
- 默认 60 帧；AapVideoDecoder 优先 nvidia/tegra 硬解，缓冲等待 6/4


## 0.5.14-single2 (vc3176)
- 修「点断开闪退」：会话结束回调里原本直接 `finish()`，首页就是这一页，关掉它等于退出应用。
- 新增 `onCarPlaySessionFinished()` 钩子：宿主自己当整页时仍关页，首页接管时只收画面层。
- `disconnectFromHome()` 在首页模式下不再 `finishAndRemoveTask()`，改为收层 + 停会话。

## 0.5.14-single (vc3175)
- 按用户要求回到 0.5.14 干净基线（7e9dc5e5）重做，fix1~fix15 归档在 wip/fix1-fix15 分支。
- 黑屏根因确认：宿主根容器 `root` 底色是 `Color.BLACK`，且删除首页截图后这块黑底直接露出来。
- 修复：`root` 改 `Color.TRANSPARENT`；彻底删除 `homeLayerView`（首页截图伪装层）；纹理 `alpha=0` 出帧才点亮。
- 首页继承宿主（`DiPlayActivity : CarPlayHostActivity`），连接不再 `startActivity`，画面层挂 decorView 且脱离后自动重挂。
- 删除"退到首页后面"死路径（`goBehindHome` 空实现、`goBehindHomePull`/`behindHomeAttempt` 移除）。

## 0.5.14-fix14 (vc3173)
- 架构归位：首页就是宿主，`DiPlayActivity : CarPlayHostActivity`，一份连接代码两个入口共用，不再复制。
- 连接不再 `startActivity`：宿主界面以透明层挂在首页窗口的 decorView 上，点连接/出画面/断开全程同一个页面。
- 窗口级 `FLAG_NOT_TOUCHABLE` 全部删除，触摸归属改由视图可见性决定：层收起时点回首页，出画面时手势层接管。
- 纹理层出帧前 `alpha=0`，杜绝「一有点连接动作就闪一块黑」。
- 断开/关机时收回覆盖层；删除源码目录里的历史 `.bak` 残留。

## 0.5.14-fix13 (vc3172)
- CarPlay 宿主从「独立整页 Activity」改成「浮窗覆盖层」：`Theme.Xcertplay.Host` 改为 parent `Theme.Translucent.NoTitleBar` + `windowIsFloating=true`，代码里 `window.setLayout(MATCH_PARENT, MATCH_PARENT)` 撑满。
- 根因：4.2 判定上层页面是否顶掉下层看的是 `windowIsFloating`，只加 `windowIsTranslucent` 时下面首页会被判为不可见直接掀掉 → 点击连接瞬间黑屏。
- 首页触摸默认穿透（`FLAG_NOT_TOUCHABLE` + `FLAG_NOT_TOUCH_MODAL`），出画面/有面板/需点击才接管。
- CarLife 与三个设置页改用新建的 `Theme.Xcertplay.Panel`（实色整页），行为不变。
## 0.5.14-fix7 (3166)
- 删掉「首页截图伪装层」：buildContentView 不再铺 HostLaunch.homeSnapshot，只保留首页同款底色
- goBehindHome() 整体停用：不再切到首页那一页。那套「铺截图 + 拉首页」失败时留下的就是一张点不动的假首页
- 兜底：拉首页 4 次都没到前台就直接 finish 自己，人自然回到真首页
- CarLife 侧同样兜底：首页没起来时恢复本页触摸，不再停在不可点状态

## 0.5.14-fix6 (3165)
- 彻底修「装上就按不动」：删掉 CarPlayHostActivity 里 FLAG_NOT_TOUCHABLE 的 addFlags 全部逻辑（全屏独立 Activity 架构下该旗子无用，goBehindHome 失败时只会造成死屏）；只保留清残留
- 升级后首次启动跳过 autoConnect（takeVersionChanged），不再一头撞进等待页
- 首页在「连接中」可点：bringCarPlayFront 把宿主叫回前台，替换原来的 Unit 空操作
- 宿主 onResume 收掉 behindHold 残留，连接面板恢复显示

## 0.5.14-fix4 (3163)
- 修「装完按不动」：onWindowFocusChanged(hasFocus) 强制 clearFlags(FLAG_NOT_TOUCHABLE) 并重跑 syncWaitingPanel
- syncWaitingPanel 判据由 behindHome 改为 inFront = hasWindowFocus() || !behindHome
- 根因：0.5.14 等待阶段 behindHome 常为 true，整屏被 addFlags 成不可点

## 0.5.14-fix3 (3162)
- 修「连不上」：maybeStartCarPlay 的 transportReady 加 hasUsableWifiNetwork() 兜底
- 权限未齐但已挂 Wi-Fi 时不再 return，网络自适应（车机热点/手机热点/局域网）得以执行
- 新增 hasUsableWifiNetwork()：走 ConnectivityManager 判断传输类型，不需运行时权限
- fix2 保留：DiPlayApplication 改 MultiDexApplication + dex 探针

## v0.5.03 (vc3123) — 2026-12-20

- CarLife 画面点击没声音：dispatchTouchEvent 里补回 ACTION_DOWN 的 KeyClick。
- 更新后首次启动仍黑：快照空图检测 + 自动连接延后 900ms 到首页画完。
- 信道：设置值优先试；失败档位记入 crv_hsr.bad 不再重试。
- 新增 uplink / iptables 探测日志。

## v0.5.03 (vc3122→3123) — 2026-12-20

- CarLife 投屏画面点击补回按键音（dispatchTouchEvent 里原来只剩注释）。
- 首次启动黑屏：自动连接延后 900ms + 快照全黑检测。
- 5G 热点信道按设置值优先起，失败信道记入 crv_hsr.bad 下次跳过。
- hsr.sh 增加 uplink/iptables 探测日志。

## v0.5.02 (vc3122) — 2026-12-20

- 冷启动黑屏（按返回才显示）：自动连接不再让宿主退到首页后面，改前台直显；首页快照缺失时用 #0C111B 而不是纯黑。
- 热点防抖：存活判断改为每 2 秒查真实状态（wlan0 网关+标记+进程），重启后静默 3 秒，消灭每秒 hostapd 重启抖动。
- hsr.sh 提速版（11252B, md5 8ec36a20）：一次 cat 全部 comm 再 grep 替代逐进程 fork；kill 只在有残留时才扫；down 顺带收 dnsmasq；selfcheck 按需拉 logcat。
- Java 侧删掉重复 pre-clean；资产按版本号强制刷新；交接 2.5s→1.8s。

## v0.5.01 (vc3121) — 2026-12-20

- 清理+启动合成一次 su；无残留时跳过 hsr.sh down 与 /proc 全量 kill 遍历。
- 框架热点没开时不调 stopFramework；去掉重复 preflight。
- 等地址释放 10s→4s；界面轮询 4s→1.5s 并即时失效状态缓存。
- hsr.sh 仍为 194/922 原版 10000B。

## v0.5.00 (vc3120) — 2026-12-20

- 热点开着时打开 WiFi 却没网：检测到 STA 接管后清 AP 残留（hostapd/dnsmasq/地址/标记）并把 WiFi 关开一次拿新租约。
- 起热点提速：root 检查缓存 60s、资产一次 su 拷完、等地址释放改为单次 su 循环。
- 保留 0.4.98 的起 AP 前停 WiFi、关热点后 wlan0 up + WiFi 重连。

## v0.4.98 (vc3118) — 2026-12-20

- 起 AP 前先停 WiFi STA 并等 wlan0 交出地址：解决「开着 WiFi 直接点 5G，热点起来又消失」。
- STA 接管 wlan0 时保活线程主动收手，不再和 WiFi 抢。
- 关热点后 wlan0 up + WiFi 重连；切框架热点不提前开 WiFi。
- hsr.sh 仍为 194/922 原版 10000B。

## v0.4.97 (vc3117) — 2026-12-20

- 开关假关闭：判据改为「wlan0 有 192.168.43.1 + /data/local/tmp/crv_hsr.up 标记」，pid 抓不到也不再误报；supervisor 改为扫 /proc。
- 关热点后 WiFi 无网：去掉 ifconfig wlan0 down，改 down→up + WifiManager reconnect。
- 摘掉会抢 wlan0 的 HotspotWatchdog。
- hsr.sh 仍为 194/922 原版 10000B。

## v0.4.96 (vc3116) — 2026-12-20

- 摘掉 HotspotWatchdog：它每秒检查，lastUp=false 就开系统便携热点抢 wlan0 → 「5G 开一会儿就消失」。
- 复用判据加网关检查（wlan0 上必须有 192.168.43.1），不再把框架残留 hostapd 当「已开启」。
- monitor 循环不再依赖 lastUp；isOwnApUp 纯只读，hostapd 重启瞬间不会让监控线程退出。
- hsr.sh 仍为 194/922 原版 10000B（md5 bae26ac3）。

## v0.4.95 (vc3115) — 2026-12-20

- 5G 脚本回到 194/922 原版字节（10000B, md5 bae26ac3）。
- 真凶：无 busybox，「装没装上」的判断永远失败 → 脚本从未执行。改为本地落盘+回执校验。
- 开前先 down + 纯 shell kill，清掉野 hostapd。
- hsr.log 全量上报；界面状态/文案/开关尺寸修正。

## v0.4.94 (vc3114) — 2026-12-20

- 5G root 热点整段换成 922 版 hsr.sh（10KB）：stop 服务代替 kill -9、5G 信道 149/153/157/161/165 CN 优先（36–64 是 NO-IR）、start hostapd_bin 走 init fork、Apple IE/beacon_int/dtim/ap_max_inactivity、耗时打点 T。
- dnsmasq 不发默认路由/DNS、不写探测域名、不起 cp204：解决「连上车机热点手机就没网」。cp204 资产已删。
- 按键音照 922：root `settings put system sound_effects_enabled 1` + 系统 playSoundEffect(FX_KEY_CLICK)，去掉自造 SoundPool。

## v0.4.93 (versionCode 3113)

- 5G 热点：照抄 core.326《系统热点5G独立版》那套已验证脚本（assets/hsr.sh 6481B），连 entfeed / cp204 一起打进包并落到 /data/local/tmp。阶梯 a149CN→a149US→a36US→a36CN→g10，每档 0.15s 探活；补上 /dev/random 熵不足导致 4-way handshake 被拒（手机「已保存无 IP」）这一环；dnsmasq 加 8 条探测域名回指 + cp204。关热点时把 hsr-orig.conf 还原回原厂 hostapd.conf。
- 按键音：删掉自造的 SoundPool+Effect_Tick 全局接管与全局控件静音，改用 KeyClick（FX_KEY_CLICK，与设置页同一个音，180ms 去抖）；首页自绘卡片、各页返回圆钮、DiPlayActivity/CarLifeActivity 的返回动作与物理 BACK 各补一声。
- 热点状态分家：isUp() 只认自己的 hostapd（isOwnApUp），框架热点另用 frameworkApState；首页「热点已开」两种都算。
- OTA 弹窗：内容区限高可滚，按钮移出滚动区固定底部。

## v0.4.92 (versionCode 3112)

- 热点状态分家：`CrvQuickHotspot.isUp()` 不再因框架热点开着就返 true，5G 卡片只认自己的 hostapd（`isOwnApUp()`）；首页「热点已开」把框架热点也算进去（`carHotspotOff()`）。
- 5G 热点页：新增频段/信道切换（2.4G 1/6/11、5G 36/44/149/165），起完后 `iw dev wlan0 info` 回读驱动真实频点并显示；失败直接显示 `crv_hostapd.err` 首行。
- 新增本机射频 5G 能力自检：`iw phy` 里有没有 `Band 2`，热点页直接写「支持/只有 2.4G/未探测」。
- 开 5G 前先要回 wlan0：`svc wifi disable` 在 4.2 上有时把接口整个摘掉，现在先 ifconfig 探测、没有就 `svc wifi enable` 等回来；失败自动重试一次。
- 点击音：不再被系统「触摸提示音」开关掐掉；STREAM_SYSTEM 音量为 0 时改走 STREAM_MUSIC 的池子播；加载状态/音量/播放结果写进 diplay.log。
- OTA 弹窗：内容区可滚动（限屏高 62%），按钮移出滚动区固定在底部；标题图标/字号/间距整体收小，800×480 不再切断按钮。

## v0.4.91 (versionCode 3111)

- 点击音：SoundPool 直接播 /system/media/audio/ui/Effect_Tick.ogg，AudioService 音效池在这台 ROM 上不出声；仍跟随系统「触摸提示音」。
- 画面层返回两次才回首页（第一次只提示），避免误触丢投屏。
- 热点语义按项目资料校正：5G 热点 = root 热点（CrvQuickHotspot + hostapd），系统热点 = 框架便携式热点（CrvQuickHotspot.startFramework / stopFramework）。删掉自造的 CrvFrameworkAp。
- WiFi / 热点页控件放大到 1.25 倍，开关 60×32、返回圆钮 84。

## v0.4.89 (versionCode 3109)

- 点击音改走 AudioManager（原厂 Effect_Tick）：不再依赖 View 自己的音效开关，返回/关于/软件升级/投屏画面点击都有声。
- 返回键改为层级回退：连接设置 → 设置（回进入时分类）→ 首页；设置里切分类不算一层；首页再按一次回原厂桌面。
- 新增 CarbbHotspotActivity：首页「5G 热点」卡片进入，5G 热点开关 + 改网络名/密码（改完自动重启热点），同页展示 2.4G 框架热点开关（WifiManager.setWifiApEnabled）。
- WiFi 页撤掉热点卡片，热点只在自己那页。
- WiFi / 热点页均为全屏主题，按 800x480 缩放。

## v0.4.88 (versionCode 3108)

- 点击音修好：这块触摸屏单指按下也会带第二个 pointer，之前按 pointerCount 判点击会被全部判掉；现在只看位移与时长。
- 画面层（CarLife）返回回到进画面之前那一页，不再固定跳首页。
- WiFi / 蓝牙页改用全屏主题（windowFullscreen + 窗口级全屏），顶栏收起。
- WiFi 页新增「车机热点」：开关走原厂 hostapd 那套（root 下约 1 秒可用），显示网络名、密码、网关 192.168.43.1；状态后台轮询，首页开过的这里也能同步。
- WiFi / 热点排版按 800x480 车机尺寸。

## v0.4.87 (versionCode 3107)

- 点击音统一由窗口播：返回、关于、软件升级、投屏画面里点一下都响；滑动、双指不响；子控件自播关掉，不会变两声。
- 返回键改为逐页返回：设置分类 / 关于 / 软件升级按来路退，退到首页再按一次才回原厂桌面。
- 车机配置卡片：屏幕 800x480 · 5:3 · 160dpi · Android 4.2.2 (SDK 17) · MY16ADA。
- latest.json 的 size/sha256 改为从 APK 直接读取（上一版手填错了 791 字节导致 OTA 校验失败）。

## v0.4.85 (versionCode 3105)

- 全屏彻底简化：窗口真全屏后不再设 systemUiVisibility、不做任何触摸后补偿 —— 每次补偿都是一次窗口重排，正好吃掉那一下点击，这是「点两次才生效」的主因。
- 首页点击改抬手判定并播系统触摸音（跟随系统开关），滑动不响；设置页不再重复播第二声。
- 呼吸灯只呼吸圆环轨道，中间文字常亮。
- CarLife 触摸：单指抖动不再被误判成双指缩放（原来一抖就掐断滑动并立刻给手机发 UP），抬手漂移阈值放到 40 帧像素 / 900ms。
- OTA 弹窗缩到屏宽 70%（上限 520dp）。
- 设置·关于新增「车机配置」卡片：屏幕 px / 比例 / dpi / 界面尺寸 / 系统版本。

## v0.4.83 (versionCode 3103)

- **真全屏根因**：`Theme.Xcertplay` / `Theme.Xcertplay.Host` 缺 `android:windowFullscreen=true`。缺它，窗口只是「请求隐藏系统栏」，系统不认账，原厂顶栏也不会让位 —— 摸一下必弹。现已补上，并加 `FLAG_LAYOUT_IN_SCREEN` 让窗口铺到物理屏边缘。
- 清掉前几版遗留的循环守卫、死字段、自播点击音等无效代码。
- 首页呼吸只重绘圆环区域，静止不再 8fps 全屏重绘。
- 启动重活（认证/云日志/蓝牙探测/按键服务）移到首帧之后。
- 4.2 不采信 UI_MODE_NIGHT_NO，跟随系统改走时间窗。

## v0.4.81 (versionCode 3101)

- **全屏统一，跟随作者开关**：首页、设置页、CarLife 三处不再各挂一套 1.2 秒循环守卫，全部走 `HarmanFullscreenCompat`（作者自带的「强制全屏」，含 OEM 位 0x8），默认开启；只在窗口拿到焦点后按 300/800/1500ms 补三次，旗标值没变不重写 → 不再每 1.2 秒触发窗口重排（这是滑动发涩、画面一闪一闪的来源）。
- **修双响**：删掉自播的点击音，只留系统触摸提示音（原来系统响一次 + 自己响一次）。
- **首页画面层**：呼吸圆环改局部重绘，静止时不再 8fps 全屏重绘 —— 「点两三次才有反应」「跟手差」的主因。
- **启动**：认证装包、云日志线程、蓝牙探测、按键服务全部挪到首帧之后，减少装完第一次开机的黑屏与「无响应」。
- **深浅色**：4.2 永远上报 UI_MODE_NIGHT_NO，不再采信；跟随系统改走时间窗（18:30–06:00 夜间）。

## v0.4.79 (vc3099)

- 投屏页与首页都不再挂 systemUiVisibility 监听即时补旗标，改「触摸空闲 2 秒后才补」；兜底间隔统一 1200ms。
- 去掉 LOW_PROFILE（明暗过渡本身是闪烁源）。
- 首页新增系统点击音，跟随系统「触摸提示音」开关。

## v0.4.77 (vc3097)

- 撤回 230 的投屏管线改动：60fps 帧率协商(0x1800C)、5 帧喂帧队列、priority=-8 线程全部移除，恢复本项目的网络线程直喂。
- 全屏守护 400ms → 1200ms，旗标值没变就不写，不再每 400ms 触发一次窗口重排；4.2 补 LOW_PROFILE 压原厂顶栏。
- 触摸：MOVE 只保留最新坐标；有滑动的 UP 不再补 120ms 按压时长，单击补偿保留。
- 音频：PCM 块不再 copyOfRange 复制，减少 Dalvik GC。
- 删除设置里无效的「音频传输模式」三选一，固定 AUDIO_TRANSMISSION_MODE=2。

## v0.4.75 (vc3095)

- 补回音频看门狗 retryAudio（4/12/24s 重发 feature config + subscribe list）。
- 补回 subscribe list 四个发送时机与 legacy init 兜底。

## v0.4.74 (vc3094)

- 9240 首包判定：帧流 / 裸 PCM 两种都吃，mode=2 的裸 PCM 直接进音轨。

## v0.4.73 (vc3093)

- CarLife 音频：AUDIO_TRANSMISSION_MODE 支持 0/1/2，默认 2；设置·音频新增“音频传输模式”。
- 主题：首页每次回首页重算深浅色；4.2 无系统夜间值时按时间窗兜底。
- 全屏：CarLife 画面页补 FLAG_FULLSCREEN，对齐首页。

- **vc3092 / v0.4.72**（19,565,748 B，`0a8c01e85d296608469495b6567fecf3e5c977fcd26427e88cf60a9bc24862c1`）：CarLife 画面页 400ms 全屏守护；首页/设置页主题跟随“界面主题”设置（原来写死深色）；媒体通道 9240 失败留痕 + 重试三次；新增 am q 音频自检；启动打版本号。

- **vc3091 / v0.4.71**（19,561,750 B，`4bdc232434ebeff50d01bfb678315d30d39dcb5a4af24b53650c380789e8e983`）：CarLife 六口并行连接（修 MEDIA 嗅探阻塞导致 TTS/VR 迟到 11 秒、手机判超时 0 帧）；删裸 PCM 嗅探；编码器 START 节流 700ms；首页蓝牙按钮改用 getProfileConnectionState 点亮；aux ready 计时日志。

- **vc3091 / v0.4.71**（19,561,645 B，`1a4c692bb6ff7bc8b2ac3d243f97c3bb09806038a113e9ac09c90275cd9eb6ab`）：CarLife 六口并行连接（修 MEDIA 嗅探阻塞导致 TTS/VR 迟到 11 秒、手机判超时 0 帧）；删裸 PCM 嗅探；编码器 START 只发一次语义 + 节流 700ms；aux ready 计时日志。

- **vc3090 / v0.4.70**（19,561,334 B，`7cd2287349a94b6358abb3a9350552e0202632a7fea0a3163bbea85216c95099`）：设置页左栏 184dp/56dp/46dp/20px 按实拍比例重定；CarLife nudge 只发 START、resume 不发 RESET（2.5s×6）；新增 net 自检日志；蓝牙页三路判定 + 全屏守护；宿主页不抢前台，首页返回不黑屏。

## vc3089 / 0.4.69 — 蓝牙“已连接”认原厂服务、蓝牙页全屏、导航栏回到 150dp、CarLife 不再重置编码器
- 蓝牙页 `isConnected` 三路取或：`IBluetoothManager.getConnectDeviceAddress()`（原厂 HSAE 服务，车机上最准）
  / A2DP+免提 `getConnectionState()` / 旧的 `BluetoothDevice.isConnected()` 反射。修“连着 iQOO 却显示没有连接手机”
- 蓝牙页补全屏 + 400ms 守护：原来没设全屏旗，原厂顶栏压在上面，`当前连接` 标题被盖
- 设置页左侧分类栏按 230 比例：宽 150dp、行高 40dp、图标块 32dp、文字 16px（190/46/38/17 太占正文）
- CarLife nudge / resume 只补 `VIDEO_ENCODER_START`，不再每 2 秒发 `VIDEO_ENCODER_INIT` / `RESET`；
  手机刚被唤醒就被重置，永远出不了第一帧
- 第 5 步文案改为“通道已建好，正在等手机推第一帧画面”，不再谎报“画面数据已到”

## vc3088 / 0.4.68 — 蓝牙管理页重做（尺寸/当前连接/删除）、设置栏放大、返回键与黑屏修复
- 蓝牙管理页按 800×480 重做：缩放基准 800×480 → 620×360，车机上整体放大到 ~1.29 倍；
  设备名 20f、分区标题 15f、说明 14f，行内按钮 44dp 高 / 96dp 宽，开关 52×28 → 66×36
- 蓝牙管理页新增「当前连接」卡片：设备名 + `iPhone · CarPlay` / `安卓 · CarLife` 标签 + MAC，
  右侧直接「断开」；已连接的设备在已配对列表里排到第一位
- 蓝牙管理页四个动作一格可达：连接/断开（行内主按钮）、删除（行内红色按钮，二次确认后 removeBond）、
  搜索（「附近设备」标题右侧常驻「搜索手机 / 停止搜索」）、改名（本机行）
- 返回钮从右下悬浮角移到标题行右侧，不再压住行尾按钮
- 设置页左侧分类栏放大：窄栏宽 150 → 190dp、行高 40 → 46dp、图标块 30 → 38dp、文字 13 → 17px
- 首页返回键不再 `moveTaskToBack`：露出原厂桌面同样是黑的，改为停在本页不动
- 修「莫名一会就黑屏」：`CarPlayHostActivity` / `CarLifeActivity` 的 comeToFrontFallback 原来在
  12s / 45s 会把没有画面的宿主抢到前台（一块黑 SurfaceView），现在只记日志、绝不抢前台
- 首页等待手机连接时「断开」不再是灰色：`disconnectEnabled` 补上 `waitingPhone`
- CarLife nudge 里补发 `LAUNCH_MODE_NORMAL`

## vc3087 / 0.4.67 — 音频退回 mode 1、蓝牙分平台、返回键不黑屏、状态栏刷 decorView
- 音频：mode=2 真机上手机 0 帧不推画面、20~30s 后 RST，退回 1（画面优先），声音另查 9240 握手
- 蓝牙列表：`PhonePlatform` 按名字认平台，iPhone 标 iPhone、安卓标“安卓 CarLife”；
  安卓那台点到只 `saveHomeMode(1)` + 等手机拨入，不再启动 CarPlay 会话
- 首页返回：`moveTaskToBack(true)` 替代 finish，避开桌面重绘的纯黑半秒
- 状态栏：旗标刷到 `window.decorView`，守护 300ms，`onWindowFocusChanged` 立刻补一次

## vc3086 / 0.4.66 — 800x480 设置页补回左侧分类栏、状态栏守护、9240 裸 PCM 兜底
- 设置页左侧分类栏：`SettingsLayoutPolicy` 原来是 840dp 单一门槛，800x480 车机换算 800dp 直接掉到没有栏，
  只剩一长条内容、别的分类进不去。新增 `showsRail`（700dp 起）+ 150dp 窄栏 + 40dp 行高 + 30dp 图标，
  API 28 / 800x480 模拟器实测九项一屏可见、可切换
- 状态栏：4.2 没有 IMMERSIVE_STICKY，触摸后系统栏不会自己退。改为守护循环（700ms 复核 + 监听即时补回）
- 音频：`AUDIO_TRANSMISSION_MODE=2`；MEDIA 通道先嗅 12 字节帧头，不像 CarLife 流帧就按裸 PCM 直通播放
- 日志：音频诊断改单行短句（`fc: 18019 mode=2`、`am t=4s … buf=`），避免云端日志被截断

## vc3084 / 0.4.64 — 声音 audio mode 2、设置页沉浸、配对弹窗只在 USB
- 声音：`AUDIO_TRANSMISSION_MODE` 1 → 2（1 时手机通道空着也不推 PCM，2 才是这台车出得了声的一档）
- `DiPlayActivity.render()` 给非首页的 root 也调 `applyImmersive()`，设置/连接页收起系统状态栏
  （左侧 HOME/MAP/AUDIO/TEL/BACK 是车机实体按键灯条，不属于 Android 导航栏，App 收不了）
- 配对引导弹窗：`CarPlayHostActivity.onResume()` 增加 `isIphoneOnUsb()`（UsbManager 里 vendor 0x05ac），
  只有 iPhone 插 USB 才弹一次，无线连上后不再糊引导挡投屏

## vc3083 / 0.4.63 — Android 4.2 起不来（多 dex）
- 车机是 4.2，Dalvik 只加载 classes.dex；包里 4 个 dex，一启动 `ClassNotFoundException: DiagnosticReportProvider` 闪退
- `DiPlayApplication.attachBaseContext` 里 `<21` 时先 `MultiDex.install(this)`，再让系统初始化 provider / Activity
- Android 4.2.2 模拟器实测：安装成功、启动无 FATAL、`Displayed DiPlayActivity`（首帧 +15.7s，模拟器 TCG 慢；车机应 2-4s）
- 音频保持 audio mode 1（WiFi TCP PCM）

## vc3082 / 0.4.62 — CarLife 声音（audio mode 1）
- 根因：声明给手机的 `AUDIO_TRANSMISSION_MODE=0`（蓝牙），车机无 A2DP 接收端 → 手机不给 9240/9241 推 PCM
- 改为 1：走 WiFi TCP 独立音频通道，MEDIA 音乐 / TTS 导航播报都由车机喇叭出
- MEDIA_PAUSE 改为暂停不释放音轨；MEDIA_RESUME_PLAY 接着播
- 播放队列满时丢最旧的一块（不再积压 30+ 块造成声音滞后数秒）
- 缓冲取 max(250ms, 2×平台最小缓冲)，减少欠载
- 新增自检日志：通道 6 秒无 PCM、每 200 块 played/dropped/queued

## vc3081 / 0.4.61 — 回桌面断线根因修复 + 叠字清理
- 断线根因：`onTaskRemoved`（车机按 HOME 会把任务移出最近任务）→ `onAndroidSessionStop` → `finish()`
  → onDestroy → stopSession → Socket closed。CarLife 分支改为只记日志、不回调、不 stopSelf
- 宿主不再绘制那行实时状态（liveLine 常 GONE），连接过程全部由首页真身显示；
  仅首页拉不起来时兜底一句
- 回桌面后回流：onResume 表面仍在 → leaveOffscreen + setSurface + requestVideoReset，不等首帧
- WiFi 图标外弧半径收小（26×S）、左右留边；左侧 CarLife 换百度官方 C 标
- 绑 vc3081 / 19,555,966 B / sha256 231e350e…

## vc3036 / 0.4.17-carbb.78
- 删除下载器域名硬拦截（仅 https + sha256 + 签名校验）
- 四入口下载保留

## vc3035 / 0.4.17-carbb.77
- OTA 多入口下载（aka / gh-proxy / raw / jsDelivr），逐源 sha256 校验
- CarLife 等待面板实时显示步骤与最近协议日志；不再退成静止快照

## vc3032 / 0.4.17-carbb.74
- effectiveMode 增加「有局域网地址即 LAN」兜底，修网络模式认不出
- CarLife 提示按 路由器/手机热点/车机热点 分开写
- CarLife 恢复有限主动探测（同网段 7240，最多 6 轮），与被动监听并行

## vc3031 / 0.4.17-carbb.73
- OTA 信任自家 CDN（aka.doubaocdn.com），修 Untrusted update redirect
- CarLife 无线改为纯被动：UDP 7999/8999 听广播 + HU 端口等拨入，删掉扫网段/记忆 IP 直连

## vc3029 / 0.4.17-carbb.71
- CarLife 无线扫描改为循环重扫（6.5s 一轮）
- CarLife 连接过程由首页接管：步骤 n/6 + 分段进度条 + 轮次/本机 IP 提示

## vc3028 / 0.4.17-carbb.70
- 进度条：青色分段竖条（约45格，高18），失败转红
- OTA 失败文案本地化，去掉作者 GitHub 链接
- OTA 五源并发 + 9 秒收口，取最高 versionCode

## 2026-12-18 · 0.4.17-carbb.49 (vc 3007) — 设置页改用原版 rail 版

- 首页「设置」直接进 DiPlayActivity 的 `page="settings"`（顶栏 + 左侧竖排分类 + 右侧卡片）
- 删除自写的 CarbbSettingsActivity（类 / Manifest / 引用全部清除）
- 尺寸沿用源码既有 dp，未改动

## 2026-12-18 · 0.4.17-carbb.48 (vc 3006) — 设置页回到 dp045 版式

- 单列滚动 + 两个等宽 tab（CarPlay / iPhone、CarLife / 安卓）+ 分组标题 + 全宽按钮 + 输入框
- 删掉上一版左侧竖排分类与两列卡片墙（整份替换，无并存代码）
- CarLife 页加 WLAN 入口，进自己的无线网络面板
- 遥控焦点继续双开 focusable / focusableInTouchMode

## 2026-12-18 · 0.4.17-carbb.47 (vc 3005) — 设置页重做 + 遥控与 WiFi 修复

- 设置页改成左侧竖排分类 + 右侧两列卡片墙，日/夜切换在左栏底部
- 遥控按不动：`armRemoteFocus` 补 `isFocusableInTouchMode`（touch mode 下仅 focusable 不获焦），EditText 放行，去掉 `width>0` 的误判
- 首页 WiFi 卡片：删掉截走点击的 `onWifiToggle = { invalidate() }`，点卡片进 WLAN 面板
- 删除废弃的 `HomeCoverView`（842 行、零引用）

## 2026-12-18 · 0.4.17-carbb.46 (vc 3004) — 遥控器/方向盘按键

- 首页补 `isFocusable`（此前从未设置，按键进不来）+ 显示时 `requestFocus()`
- 一维轮转改成二维邻居表：左栏四卡 / tab / 一键启动 / 三按钮 / 开始连接 / 断开 各按真实位置走
- 焦点框仅在按过方向键后绘制，触摸即收起
- 设置页、WLAN 页可点控件显式可聚焦，重建后按索引恢复焦点

## 2026-12-18 · 0.4.17-carbb.45 (vc 3003) — 连接过程不再弹卡片

- 根因：宿主面板被改成透明底后叠在自己的首页快照位图上，看着像"首页上浮着一个弹窗"
- BEHIND 期间连接面板与开始连接/断开整块隐藏，只留首页快照；首页起来失败 4s、无画面 45s 才放回面板
- 拉首页补 `FLAG_ACTIVITY_NEW_TASK`（0x10030000）+ 700ms 确认重试（4.2 上首次 startActivity 会被吞）
- CarLife 按视频数据到达回前台（pumpVideo 第 3 帧），不依赖渲染帧
- 首页顶部提示词/步骤/进度条由宿主阶段驱动，长文案自动缩字号
- CarLife 标签下点连接真正连 CarLife；连接中重复点不再重启宿主

## 2026-12-18 · 0.4.17-carbb.44 (vc 3001) — 设置页分类 + WLAN 面板 + 连接过程归首页

- 设置页重做分类（CarPlay / CarLife 各自真实分项），tab 版式沿用 dp045，色系统一首页
- 新增 WLAN 页：开关、当前连接、已保存/附近网络、信号分级、密码连接、长按取消保存
- 连接过程不再弹独立窗口：宿主 `goBehindHome` 补 `FLAG_ACTIVITY_NEW_TASK`（原先只有 REORDER_TO_FRONT，任务不会被提到前台，于是宿主一直留在前面）
- 首页顶部提示词 / 步骤 / 进度条改由宿主阶段驱动（`HostLaunch.stageText` / `stageStep`）
- 兜底改用 `HostLaunch.homeOnScreen`：首页在屏就一直显示进度，不在屏才取回等待页

## 2026-12-13 · 0.4.21-crv.372 (vc 1072) — CarLife 画面换 TextureView

根因（日志实证）：按 Home 进后台时 4.2 把 SurfaceView 的 Surface 销毁（`carlife surface: destroyed`），回来只能重建 → 黑一下、等 GOP → 首页露出

- `CarLifeStage` 画面组件 SurfaceView → **TextureView**，解码器输出面改由 `SurfaceTexture` 包出的 `Surface` 提供（`texSurface`）
- View 活着纹理就在，退后台只停合成、不销毁；回来直接显示上一帧
- 与 CarPlay 的 CarPlayVideoSurface 同一条路子

## 2026-12-13 · 0.4.21-crv.371 (vc 1071)

- `renderHudHome` 挂载幂等：不再 `removeViewAt` 掉画面层，`stage` 已在容器就一个动作都不做（index 0 保持）
  —— 以前每 render 一次就 detach/attach 一次 SurfaceView，4.2 顺手销毁 Surface，首页趁机冒出来
- 新增 `exit_target` 持久标记（screen/home）：`setHomeCoverProjecting` 切换时写；跳窗不改，按返回改 home
- `onResume` 后 400ms 按标记兜一次：标记=screen 且仍在画面 → 再让一次路（首页后建也盖不回去）

## 2026-12-13 · 0.4.21-crv.369 (vc 1069) — 收敛成唯一入口

- 新增 `showScreenNow()`：首页 GONE + 画面 VISIBLE + alpha=1，一帧不等、不重挂解码器、不发视频命令
- `onResume` / 挂载处：`screenMode=true` 一律走 `showScreenNow()`（离开时人在画面里 → 回来还是画面）
- `screenMode=false`（从首页出去的）→ 走 `enterScreen()`，停在首页
- `enterScreen` 若 `projected` 已为真（已出过画面）→ 直接转 `showScreenNow()`

## 2026-12-13 · 0.4.21-crv.368 (vc 1068) — 按门语义（跳窗/敲门）重做

- 画面层 `addView(stage, 0)` 钉在首页下面：首页可见天然遮挡，Surface 全程保活
- 首页让路由 alpha=0 改 **GONE**（对齐 CarPlay `yieldHomeLayers`），不再每帧全屏混叠
- `exitScreen`（按返回＝敲门）不再 `INVISIBLE`、不再 `rendering=false`：Surface/解码/会话全留
- Home 键跳窗回来（`screenMode` 仍为真）不再重跑 `enterScreen`，只记日志
- 进门不再 `alpha=0`（4.2 SurfaceView 不支持 alpha，设了只让第一帧黑）

## 2026-12-13 · 0.4.21-crv.367 (vc 1067) — 同 1064 内容，抬号避开撞号

- 1064 与旧 GL 版 1064 撞号 + jsDelivr 缓存旧清单，车机看不到更新；本版内容与 1064 一致，versionCode 抬到 1067
- 退画面再进 400ms 无新帧且 Surface 有效 → 亮保留末帧 + 催关键帧
- `!screenMode || !revealed` 一律不转触摸；`!isShown/!focus` 不再吞事件

## 2026-12-13 · 0.4.21-crv.364 (vc 1064) — 从 363 干净基线重做

只动 CarLife 进门/触摸，不含 GL sink

- 新增 `revealFromKeptFrame()`：进门 400ms 内没有新帧、但 Surface 仍有效且进来前出过画面 → 直接亮出 Surface 里保留的最后一帧，并 `requestVideoStart()` 催关键帧。不再等 3 秒后放弃停在首页
- `onVideoTouch`：`!screenMode || !revealed` 一律 return false，未揭幕期间事件原样交回首页
- `!isShown || !hasWindowFocus()` 分支由 return true 改为 return false，不再吞掉首页的触摸

## 2026-12-13 · 0.4.21-crv.366 (vc 1066)

修「从桌面回应用，显示已连接但点不动，按返回才恢复」

- `onVideoTouch` 增加揭幕门：`!screenMode || !revealed` 一律 return false，事件原样交给首页
- `startWireless` 复用会话分支不再预设 `projected=true`（会话在 ≠ 有画面），进门到揭幕这段时间触摸不会再被转给手机
- 不含 364 的 GL sink，纯两处判断

## 2026-12-13 · 0.4.21-crv.365 (vc 1065)

回退到 r68-363 基线（CarPlay 出画定案 + CarLife 首连提速）

- 去掉 364 引入的 GL sink 新架构（`CarLifeGlSink` 解码器绑自持 SurfaceTexture 那套）
- 364 现场问题：闪黑仍存在、非秒显、从桌面回画面层卡在首页点不动；同时 CarLife 空层持续解码+绘制把 GPU 吃满，CarPlay 起不来
- 本版内容与 vc1063 一致，仅版本号上抬以便覆盖安装
- 新架构改成三步小步接入：先换解码输出目标 → 再换揭幕判据 → 最后换退场停解码

## 2026-12-13 · 0.4.22-crv.364 (vc 1064)

CarLife 换 GL sink 新架构（针对「重连慢、退画面再进黑一下」）

- 渲染新架构：解码器不再绑 SurfaceView 的窗口 Surface，改绑 `CarLifeGlSink` 自持的 SurfaceTexture（EGL 建在 pbuffer 上）
  - 退画面（INVISIBLE）、切桌面、系统收 Surface 都不再牵连解码器：帧一直在进、一直在取，不重建 OMX
- 窗口一回来立刻 `attachWindow` + `updateTexImage` + `swapBuffers`，先贴压着的最新一帧，不等手机再送帧 → 重连秒显
- 揭幕判据由「解码器出了 3 帧」改为「GL 真画到屏上」（`onFirstDraw`），门不会再开在没内容的面上
- 退场不再停解码，90 秒后才 park；断开也不再清 `decoderSurfaceAttached`，重连复用同一个 codec
- EGL 初始化失败自动回退直连窗口面（最坏等于老路，不会整块黑）

# Carbb OTA 变更记录（存档）
## 2026-12-12 · 0.4.21-crv.324 (vc 1024)

RFCOMM 直连 channel 3 优先

- iPhone 的 iAP2 SPP 通道固定在 channel 3；走 SDP 拿到的记录在这代栈上会连到别的服务，连上即被对面关闭（`read failed, socket may closed, read ret: -1`）
- 323 里 channel 3 排在 UUID 策略之后，12 秒预算被两条 secure 各 10 秒吃光，兜底从未真正执行 → 现在第一步直连 channel 3（6 秒），再走 UUID 路径
- 连接总预算 12s → 18s
## 2026-12-12 · 0.4.21-crv.323 (vc 1023)

无线 CarPlay 三处断链修复

- **删掉 late bootstrap 整块**（`CarPlayController.pollLateBluetoothBootstrap`，约 200 行）
  - 它在主 bootstrap 失败后 30 秒窗口里每 2 秒去开一次同一条 RFCOMM，而 iPhone 只接受一条 iAP2 链路
  - 两条线程互踢的表现：`read failed, socket might closed or timeout, read ret: -1` 紧跟 `Timed out connecting AOSP RFCOMM`
  - 手机已加入热点时的 90 秒等待循环里也不再多开通道，只等 AirPlay TCP
- 固定通道兜底先试 channel 3（iPhone 的 iAP2 SPP server channel 一般是 3，原来只试 1）
- Android 33+ 首次点「连接苹果」会弹通知权限：回调里的重连被自己 3 秒去抖拦住，现象是「点了没反应」；请求前清零去抖时间戳

## 2026-12-12 · 0.4.21-crv.320 (vc 1020)

回退机型标识 + 清掉装样子的 HEVC 开关

- 机型/厂商回到 `DiPlay`（vc1019 曾改成原厂 `Honda` / `HMCTBA`）
  - 原厂能报这对值是因为车里有 MFi 协处理器 + 认证证书，我们只有 `LocalOffline` 软认证
  - 报原厂身份 → iPhone 走硬认证 → iAP2 链路被搁置 → RFCOMM 每轮 12s 超时、TCP 7000 一次都不进来
  - 日志指纹：`tcpAccepted=0 startRequests=0 bonjourResolved=0 waitingFor=Bluetooth_iAP2_authentication`
- 车机上不再显示 HEVC 开关（Tegra3 无解码器，存了也不生效）
- `hevcEnabled` 字段初值由 true 改为 false，与持久化默认一致

## 2026-12-12 · 0.4.21-crv.319 (vc 1019)

原厂参数对齐 + 两链路帧率档位

- 机型标识对齐原厂 `system/etc/airplay.conf`：`manufacturer=Honda`、`model=HMCTBA`
  - iOS 走已验证的原厂协商路径，不再按陌生配件走兼容兜底
- 帧率按分辨率档，不是一刀切
  - CarPlay：`loadFps` 默认 60；车机 800×480 的像素吞吐 23.0M px/s，低于 720p30 的 27.6M px/s
  - CarLife：`highRes`(1280×720) 档仍申请 30；800×480 档申请 60
  - `minFeedGapNs` 随帧率自动从 33ms 降到 15ms
- HEVC：`vcm30t30` 强制关闭（Tegra3 无 HEVC 硬解，软解掉到个位数帧率；原厂也只走 H.264）
- iAP2 身份统一：`CarPlayStage` 不再硬编码 `DiPlay`，与 `/info` 读同一份持久化值
- 内嵌 CarPlay 补传 `hevc` 开关（此前漏传，设置里开了也无效）

## 2026-12-12 · 0.4.21-crv.318 (vc 1018)

- 通道租约 ChannelLease（RFCOMM 同一时刻只给一个消费者）
  - 新增 ChannelLease.acquire/release/holderOf，120s 泄漏自动接管
  - HybridBluetoothAdapter.openRfcommStreamFor(owner,...)：拿不到租约抛 RFCOMM channel busy
  - 主循环用 CARPLAY、late bootstrap 用 CARPLAY_LATE_BOOTSTRAP
  - late 拿不到即结束窗口，不再每 2 秒打开一次干扰主通道
  - channel busy 不触发射频重启（那是自己人占着，重启只会打断对方）

## 2026-12-12 · 0.4.21-crv.317 (vc 1017)

- RFCOMM 连接加 12 秒总预算（AndroidBluetoothAdapter.openRfcommStream）
  - 以前三条策略各等 10 秒、上层 watchdog 39 秒才掐掉，现场「点连接干等半分钟」
  - 超预算直接报 Timed out connecting AOSP RFCOMM，让上层能立刻走重试/自愈
- CarPlayController：Timed out 也按「蓝牙栈卡死」处理，连续 2 次自动重启蓝牙射频一次

## 2026-12-12 · 0.4.21-crv.316 (vc 1016)

- CarPlay 连不上（僵尸存活判定）
  - 新增 CarPlayController.hasLiveSession（只看 activeSession 是否存在）
  - CarPlayStage.hasLiveSession 转发
  - connect()/openProjection() 三处 isAlive 判断收紧：必须同时 hasLiveSession 才贴画面
  - 残留 stage 走 stop() 清干净再 start()，不再空转在「等待 iPhone 连接…」

## 2026-12-12 · 0.4.21-crv.315 (vc 1015)

- CarLife 进画面回到 946 形态
  - 2.5s 仍无首帧：直接 revealStage() 拉门（946:1410 原文）
  - 删除 312 的 6s「re-attaching decoder」与 12s「exitScreen 退回首页」两条定时器
- 依据：手机端 carlife_273 源码证实 —— RESET(0x1800B) 会让手机释放硬件编码器，
  第二次进画面再也收不到流（旧线注释已记录同一现场）；946 的 exitScreen 全程不动视频，
  只切 alpha，所以它不黑。断流/detach 类改动一律不要

## 2026-12-12 · 0.4.21-crv.314 (vc 1014)

- 屏幕互斥门：新增 ScreenOwner.claim/release
  - CarPlay / CarLife 的 enterScreen 必须先申请所有权，另一路占屏则直接 return（不重试）
  - exitScreen 只允许持屏方释放，非持有者调用丢弃并打 release DENIED
- 针对现象：进门后屏幕被另一路收走 → 黑一下然后退出（日志中 door open 反复 7 次）


- **0.4.12-crv.232** (vc932): 932 复查修复: 蓝牙行文案/状态与门禁一致; 删死代码(720p兜底/bt stub); 重建SPS/PPS抓取复用AnnexB; 首帧日志一次会话只打一次; hotspot watchdog 4min->30min; START 双节流合并; rescue死分支删除; 蓝牙监听去重; 5G频率换算按信道
- **0.4.12-crv.233** (vc933): 933 复查收尾: lastPeerIp 只在本网段优先(热点/USB 切段不白等); hotspot 重启上限 4->6; 去冗余 import; 932 已含蓝牙行状态回正/死代码清理/首帧日志去重/START 双节流合并/5G 频率按信道
- **0.4.12-crv.234** (vc934): 投屏花屏根治：NAL 上限 64→动态最多 4096 不再截断半帧；丢帧后强制等 IDR（2 秒无 IDR 自动重建解码器）。首连又卡又无声修复：申请帧率 60→30，手机降帧直接接受不再顶回（不再反复重配编码器），音频补发窗口 24s→44s。方控：改走 bindService 连真 app 服务 + uinput 扫描码双路去重。内核调优：eMMC noop、swappiness 10、cpuquiet 保 2 核。首页卡片轮询减负。
- **0.4.13-crv.235** (vc935): 935: CarLife 蓝牙 SPP 直连（车机做客户端，手机报 IP 秒连，不再扫 253 个地址）；蓝牙门控关掉时才走扫描兜底；含 934 的花屏 IDR 门禁、30 帧、音频补发、黑屏逃生、二次重连修复
- **0.4.14-crv.236** (vc936): 936: 蓝牙 SPP 只试安卓手机（跳过 iPhone/音箱，不再白等 SDP 超时）、失败 6 轮收手并提示手机端需开一次百度CarLife；新增 ARP 邻居表快探（只探真实设备，几百毫秒）
- **0.4.15-crv.237** (vc937): 937: 摘掉蓝牙 SPP（vivo 智能车载模式手机端不 listen，白等 20 秒）；改为车机常驻读现成表找手机——UDP 7999/8999 广播、按 /24 记住的上次手机、DHCP 租约表、默认网关，手机点连接即自动连上
- **0.4.16-crv.238** (vc938): 938: 车机常驻等手机——广播监听(7999/8999)不再随界面停，找手机不再40秒收手，手机什么时候点连接都自动出画面；新增车机能否自建BLE广告的现场探测（探测结果显示在日志）
- **0.4.17-crv.239** (vc939): 939: 桌面小组件——右上角两枚卡片「苹果手机 / 安卓手机」，跟原厂 DaLauncher 同一画法（透明底+细白描边+白色图标），点苹果直接起CarPlay、点安卓直接进CarLife等待并自动连；状态点显示已连接/连接中
- **0.4.18-crv.240** (vc940): 940: 修二次连接——连安卓的判据从 isRunning 收紧为 hasSession，上一轮没收尾或还在启动时再点不再只显示画面而是真去连；新增 tapAndroid 点击日志（stage/running/session/screen）用于定位
- **0.4.19-crv.241** (vc941): 网络地址五路融合：WifiManager/getprop dhcp.*/网口表/route 兜底，日志标 src；HU 端口 7200-9300 常开等手机拨入；撤掉轮询扫描
- **0.4.20-crv.242** (vc942): 只等不等找：删掉邻居表探测/上次IP直连/扫网兜底；保留 UDP7999+HU端口被动等手机送地址
- **0.4.21-crv.243** (vc943): 断开只断会话不摘门铃（UDP7999/HU端口常挂，手机点连接即可唤醒）；点连接强制蓝牙可被发现（反射setScanMode，不弹系统框）；即将CarPlay让位
- **0.4.21-crv.244** (vc944): 944: OTA 客户端不再引用 org.conscrypt（TLS1.2 走平台，必要时反射取 provider），4.2.2 不再报 TrustManagerImpl 超类解析失败；中央地图卡片限制在 API26+ 且触摸监听改为匿名类，消除 show$card$1$1 链接失败崩溃；新手引导药丸收窄到 72..180
- **0.4.21-crv.246** (vc946): 新手引导胶囊水平居中；点连接安卓时车机发BLE广播让手机能发现；编码器reset节流(8秒1次/全场6次)，不再反复重启手机编码器
- **0.4.21-crv.247** (vc947): 修手机端断开后车机整屏黑、返回只弹已在首页；再进 CarLife 不再整块黑；新手引导与左侧三颗按钮同轴居中
- **0.4.21-crv.248** (vc948): 修断线重连只出声不自动进画面：断开时把门复位，重连后正常拉门
- **0.4.21-crv.249** (vc949): 对齐CarPlay进出做法：断开/退场不挪走画面层以保住Surface，进门不再重建解码器；首帧后150ms再拉门不黑一下；断开后强制恢复首页封面(修白屏)
- **0.4.21-crv.250** (vc950): 进场一律重新等首帧，不再拿上次的画面标志直接拉门；等不到帧绝不拉开黑门(重挂解码器+催关键帧，8秒仍无帧退回首页并提示)；新增surface销毁日志用于定位为何退场后surface被回收
- **0.4.21-crv.251** (vc951): CarLife回首页改成切后台：不停解码不解绑Surface，90秒内再进直接提画面、不再显示连接中；等不到帧不拉黑门，改为强催手机重开编码器两次
- **0.4.21-crv.252** (vc952): CarLife 画面层底色改透明：没画面时露出首页不再整屏黑；门只在最近 600ms 真出过帧时才拉开
- **0.4.21-crv.253** (vc953): CarLife 退出时抓下整屏最后一帧，进门第一眼直接贴这张图（不是黑也不是首页），实时流到了再无缝接管
- **0.4.21-crv.254** (vc954): 撤回 screencap 抓屏：它会闪一下白/黑并把返回卡住；恢复不黑屏、返回正常
- **0.4.21-crv.255** (vc955): 退场把 CarLife 画面层彻底收起（不再有黑布压首页），进场重新拉起
- **0.4.21-crv.256** (vc956): 退场释放解码器、进场换新实例（消灭绑在死 Surface 上假活导致的长时间转圈）
- **0.4.21-crv.257** (vc957): 回到门的老做法：退场只把画面层挪出屏幕，不拆解码器、不解绑，回来续用同一路画面
- **0.4.21-crv.258** (vc958): 退场停喂帧（不再堵 codec 锁）；绑定/解绑全部挪出主线程（修 MAIN BLOCKED 卡死）；门常开只停喂不拆会话
- **0.4.21-crv.259** (vc959): 补上跳窗返回：从桌面点 DiPlay 直接回 CarLife 画面层；从首页返回的仍停首页
- **0.4.21-crv.260** (vc960): 去掉点「连接安卓」后多出来的黑屏提示页：等待提示只走首页状态行；画面层只放画面
- **0.4.21-crv.261** (vc961): 门常开：退场不再把画面层挪出屏幕、不停喂帧；跳窗出去不再先闪首页；进门判定不再看 projected，Surface 还在就零等待
- **0.4.21-crv.262** (vc962): 新增桌面小组件 CarLife 门：有会话点它直接进画面层；没会话点它开热点+唤醒手机，手机弹窗点连接即出画面
- **0.4.21-crv.263** (vc963): 返回即首页：退场彻底收层、首页清掉投屏态，不再黑屏也不再第二次返回；进画面不再先露首页；组件无会话改后台开门
- **0.4.21-crv.264** (vc964): 反复进出不再重建解码器：退场只摘 surface，回来用 setSurface 接上同一块 codec（SPS/PPS 与实例都留着），修连续五六次后转圈连接中
- **0.4.21-crv.265** (vc965): 解码输出改走自家 SurfaceTexture+GL 上屏：SurfaceView 开合与解码器解耦，退场不拆 codec、回来不重建，并留最后一帧进门先贴；GL 起不来自动退回直连
- **0.4.21-crv.266** (vc966): 修两处：GL 视口改用屏幕尺寸（画面不再缩成一块、四周黑边）；进门不再反复发编码器 INIT（之前每 2.5 秒重启一次手机编码器，所以返回再进要黑八秒）
- **0.4.21-crv.267** (vc967): 互斥修复：CarLife surface 提到最上层，压掉 CarPlay 常驻的黑 surface；GL 路线撤回直连
- **0.4.21-crv.268** (vc968): 不再收层：画面层常驻、解码不停，退回首页只靠首页盖住，进来直揭幕
- **0.4.21-crv.269** (vc969): 互斥：进 CarLife 画面时收掉 CarPlay 层，避免两路 SurfaceView 互相牵连销毁；退回恢复收层不再黑
- **0.4.21-crv.270** (vc970): 退回不解码停、层留原处（保住秒进），CarPlay 层在进画面时收掉不再牵连；修正覆盖判定防反复 relayout
- **0.4.21-crv.271** (vc971): 揭幕条件改为“当前 surface 上真有帧”，不再把刚重建的空 surface 拉出来黑一下
- **0.4.21-crv.272** (vc972): 双边互斥（CarPlay 侧对端占屏时不许拉层/亮文案）+ 揭幕被拒自动重试
- **0.4.21-crv.273** (vc973): 首页状态行按来源隔离并标注 CarPlay/CarLife，对面占屏时不改写
- **0.4.21-crv.274** (vc974): 揭幕退回 270 行为：宁可黑一下，不卡在已连接不进画面
- **0.4.21-crv.275** (vc975): CarPlay 的阶段播报不再写首页状态行，只进日志
- **0.4.21-crv.276** (vc976): 画面层与首页文案彻底分开：各写各的，CarPlay 未出画面不写字；首页状态只由真实状态统一生成
- **0.4.21-crv.277** (vc977): 断开立刻回首页（收尾转后台，不再卡死）；CarPlay 出画面时收掉 CarLife 空层，去掉苹果那边偶发黑屏
- **0.4.21-crv.278** (vc978): 层级固定不再换序（画面层在下、首页在上，用首页可见性开关），Surface 不再被销毁
- **0.4.21-crv.279** (vc979): 桌面回来先藏首页再进画面，去掉闪一下首页
- **0.4.21-crv.280** (vc980): 照原厂 MirrorLink 做法重构：GLSurfaceView + 自带 SurfaceTexture，解码器不再绑屏幕 Surface
- **0.4.21-crv.281** (vc981): GL 链路加全量诊断日志：shader 编译/链接、每帧推入、updateTexImage 结果
- **0.4.21-crv.282** (vc982): 修双路绑定竞争：首包进来了却一帧出不去（黑屏有声音）
- **0.4.21-crv.283** (vc983): 揭幕等到 GL 真把首帧画上屏为止（黑的来源就是提前揭幕）
- **0.4.21-crv.284** (vc984): 退场不再收层（收层=销毁GL上下文=回来必黑）；揭幕不再死等
- **0.4.21-crv.285** (vc985): 修桌面回来一出一进、GL重建attach失败打死GL线程、画面倒置
- **0.4.21-crv.286** (vc986): 换常驻离屏上下文：解码器不再挂在窗口Surface上，窗口回来直接贴最新帧
- **0.4.21-crv.287** (vc987): 修画面糊（纹理缓冲尺寸跟视频真实尺寸对齐）+ 音频存活诊断
- **0.4.21-crv.288** (vc988): 修CarPlay白屏（让位不再恢复首页）；按屏幕要分辨率不再一律720p；媒体吞吐诊断
- **0.4.21-crv.289** (vc989): 退场真的撤层（返回不再卡）；音频缓冲1秒+真实峰值
- **0.4.21-crv.290** (vc990): 让位不再抢首页（修苹果黑屏）；退场真撤层（修返回卡住）
- **0.4.21-crv.291** (vc991): 撤层后复位首帧门；窗口接上抓不到帧就重试（修退回再进黑屏）
- **0.4.21-crv.292** (vc992): 窗口失效不再堵帧队列（修退回再进黑屏）
- **0.4.21-crv.293** (vc993): 进门强制恢复层可见并立刻催一帧上屏（修再进黑屏）
- **0.4.21-crv.294** (vc994): 再进恢复解码（修 parked 后进画面黑）+ 苹果进门讨关键帧
- **0.4.21-crv.295** (vc995): 禁止自动会话占屏（修苹果白屏/文案串/百度被挤黑）
- **0.4.21-crv.296** (vc996): 加占屏授权门：对端占屏时百度只画离屏不揭幕
- **0.4.21-crv.297** (vc997): 恢复画面 1 秒判死改成 3 秒（首帧已出却被自己打回）
- **0.4.21-crv.298** (vc998): 分出通道写入门 ScreenArbiter：揭幕前必须 claim，跨通道写入直接拒绝
- **0.4.21-crv.299** (vc999): 点连接苹果即抢屏，首页文案只认持有方
- **0.4.21-crv.300** (vc1000): 苹果侧占屏门全部回滚到原行为
- **0.4.21-crv.301** (vc1001): 苹果揭幕把本层置顶，不再靠首页让路（修白屏）
- **0.4.21-crv.302** (vc1002): 苹果恢复 3 秒无帧改为重连会话，不再卡正在恢复
- **0.4.21-crv.303** (vc1003): 断开后不再显示连接中（文案只在活会话出现）
- **0.4.21-crv.304** (vc1004): 撤销苹果置顶，层级回到改动前
- **0.4.21-crv.305** (vc1005): 音频缓冲1s->2s，修音乐播一会儿就停；苹果层级维持1004的撤销置顶
- **0.4.21-crv.306** (vc1006): 苹果侧摘掉隐藏CarLife层与4秒自动重连，回到动主页前状态；CarLife与音频缓冲不动
- **0.4.21-crv.307** (vc1007): 苹果侧对齐b946：撤讨帧、撤1.5秒判定与3秒重连；CarLife与音频不动
- **0.4.21-crv.308** (vc1008): 以b946为基线：摘掉CarLife的占屏授权门与点苹果改占屏权；保留CarLifeGlSink常驻离屏渲染
- **0.4.21-crv.309** (vc1009): 删除ScreenArbiter整个类与状态行持有方分支，提示恢复按会话状态推导
- **0.4.21-crv.310** (vc1010): 删除百度侧四个外挂方法(收层/桌面退出状态机)，回桌面直接进画面只按会话判断
- **0.4.21-crv.311** (vc1011): revealStage按946一比一还原：只做提层/开门/藏首页，删掉新鲜帧门与授权门
- **0.4.21-crv.312** (vc1012): 1:1 还原 246：编码器重启改回 8 秒一次/整场 6 次上限；carplay/carlife 均无新增逻辑

## 2026-12-12 · 0.4.21-crv.313 (vc 1013)

- 连不上真因修复：删 312 的 late 蓝牙 bootstrap 补偿（AirPlay 已在 Wi-Fi 跑起来后仍反复抢 RFCOMM，被 3s teardown 超时打断 → IAP2 CLOSE）
- 删 150ms 延迟揭幕，改首帧立即 revealStage（946:1740 形态）
- 删 stillView 静态贴图层（946 无）
- 删 enterScreen 2.5s 无画面重连兜底（946 无）
- 读不到 WiFi 名不再自动切热点并存盘，尊重用户选择的连接方式
- late bootstrap EBUSY 时若有会话在跑，拒绝重启蓝牙射频（不再打断正在跑的那一路）


## 0.4.21-crv.332 (vc1032) 2026-12-12
- 窗口背景 #0C111B → #E9EEF6，与白天主题底色一致，点启动/重绘空档不再闪黑
- boot 线程被 interrupt（断开→手动重连）时静默退出，不再误报『CarPlay 启动失败：InterruptedException』

## 0.4.21-crv.333 (vc1032+) 2026-12-12
- 首页停留 1.5s 后预建 CarPlay Surface（首页盖着，无感），点启动不再现建面/黑一下
- 首帧回调后延迟 450ms 才撤首页揭幕，避开 Surface 尚未上屏的一两帧黑
- CarPlay 层背景由黑改透明

## 0.4.21-crv.334 (vc1034) 2026-12-12
- REVERT：332/333 的界面改动全部回退（windowBackground #E9EEF6、preArmForHome、450ms 延迟揭幕、CarPlay 层透明背景）
- armScreen alpha 回到 946 基线 1f
- 保留：boot 线程被 interrupt 时静默退出，不再误报『CarPlay 启动失败：InterruptedException』

## 0.4.21-crv.335 (vc1035) 2026-12-13
- REVERT 330 的『点击即进屏』：删除 openProjection 里的 cp.enterScreen()
- 进屏改到 CarPlayStage.onSessionStarted（946 的时机），点击时不产生任何绘制变化
- 回首页 exitScreen 已是 946 原本实现（translationX=0/alpha=0 + onScreenExited 恢复首页）

## 0.4.21-crv.336 (vc1036) 2026-12-13
- armScreen 增加 alreadyBottom 判断：index==0 时跳过 bringChildToFront 循环，消除一次无谓 View 树重排（窗口 relayout = 闪黑来源）
- visibility 仅在非 VISIBLE 时才设置

## 0.4.21-crv.338 (vc1038) 2026-12-13
- 画面层换成 TextureView（SurfaceTexture 包 Surface 交给解码器；destroy 时 beginSurfaceDetach parkMain 保解码状态）
- 删除 350ms 延迟揭幕兜底（TextureView 自带透明，不再需要）
- armScreen/exitScreen 的 alpha 逻辑保留

## 0.4.21-crv.340 (vc1040) 2026-12-13
- REVERT 338 TextureView（现场更严重：黑到按返回），回 SurfaceView + 946 进屏时机
- FIX 连接被自己杀：openProjection 的 stop-stale 加 8s 年龄门，connect 二次调用不再拆掉刚起的这一轮

## 0.4.21-crv.341 (vc1041)
- 把黑提前到点击: cp.start() 后 120ms 即 reveal,居中黑移除
- reveal 增加"已在顶层不重排": 去掉首帧那次多余的 Surface 重建(解码器重绑/等IDR)
- sha256 c338275163f83a4928cc59d0ae7f7b62dd60b09c2ad19cd8929341b768638a84 size 7104462

## 0.4.21-crv.342 (vc1042)
- 清单与 APK 请求加 no-cache/no-store + Pragma，避免车机拿到旧清单
- pruneUpdateCache: cache/diplay-updates 与 cache/updates 只保留本次包

## 0.4.21-crv.343 (vc1043)
- reveal 揭幕时点亮『正在连接 iPhone…』，黑屏上有字；hideBootingHint 在首帧时收
- UpgradeStateReset: versionCode 变化时清 wireless_link_failures/last_ok_mode/hotspot_mode/wifi_p2p 成功缓存
- pruneUpdateCache + 清单 no-cache(342)
- 黑提前到点击 + reveal 不重复重排(341)

## 0.4.21-crv.344 (vc1044)
- preRevealOnTap: 点击即置顶揭幕(带 parent 挂载重试)，冷启动第一次连同样生效
- armScreen: revealedOnTap 时只补可见性/surface，不再重排压回底部(去掉中途那次黑)

## 0.4.21-crv.345 (vc1045)
- 撤掉 344 的点击即置顶(会盖掉首页启动页)
- armScreen/reveal 去掉 bringChildToFront: 零 View 树重排 => Surface 不重建 => 中途黑消失

## 0.4.21-crv.346 (vc1046)
- 删 refreshHudStatus 里的 cover.bringToFront/targetNow.bringToFront(Z序重排 => Surface重建 => 中途黑)

## 0.4.21-crv.347 (vc1047)
- onFirstFrame 立即让路(去 700ms 延迟, 同步设 projTarget/projVideoOn 幂等)
- container 底色 #0C111B: Surface 重建空隙不再白闪

## 0.4.21-crv.349 (vc1049)
- 断开(disconnect-worker)后 removeView(cp)+清 holder+renderHudHome, 重连等价第一次
- onFirstFrame 让路时序回退 346(首帧+700ms), 撤 347/348 立即让路

## 0.4.21-crv.351 (vc1051)
- 回 345: refreshHudStatus bringToFront 恢复, HomeCoverView 底色改动撤销, 首帧 700ms 时序原样
- 保留: 断开后 removeView(cp)+清 holder+renderHudHome

## 0.4.21-crv.352 (vc1052)
- renderHudHome 收尾: hudCover 非投屏态时强制 VISIBLE + 复位 projTarget/projVideoOn

## 0.4.21-crv.353 (vc1053)
- 撤 351/352 的断开重建
- 删 refreshHudStatus 里 cover/cp 的 bringToFront: Surface 不再重建
- 首帧: videoMode+GONE 同步

## 0.4.21-crv.354 (vc1054)
- yieldHomeLayers: 首帧让路时除画面层外全部 GONE
- restoreHomeLayers: onScreenExited 全量还原
- 355 (vc1055): 清掉每秒 tick 里 guide/cover 的 bringToFront 重排（这是 Surface 被反复销毁重建的真凶），Surface 挂载后常驻不再被 relayout 打断
- 356 (vc1056): 首帧让路时 videoMode 与 GONE 一次到位（不再等 1 秒 tick）；投屏态背景强制透明，堵死"整屏白一下"
- 357 (vc1057): 会话建立时不再抢跑 reveal（无帧揭幕是黑底+正在建画面的源头）；让路改由 renderedFrames>=3 驱动，同帧完成 alpha=1 与首页 GONE
- 358 (vc1058): CarLife 对齐 CarPlay 定案——无帧不上屏(alpha=0)、解码器>=3帧才拉门、同帧 alpha=1+首页藏起、删 bringChildToFront 重排
- 359 (vc1059): CarLife 缺 SPS/PPS 时 250ms 内直接 INIT(不再等 2s+先发无效 START)；退出画面/会话结束不再逐 child 重排（Surface 不再被反复拆）
- 360 (vc1060): CarLife 握手后编码器等待 3.5s→1.5s、v2 路径 12s→3s（注释与常量不符）、legacy 探测 4s→1.2s，第一次连接省掉最长一段纯等待
- 362 (vc1062): CarLife 阶段时间戳日志（version match / INIT / encoder READY / 首帧）；holding 日志 1s 节流；2.5s 无帧不再强拉门；手机断开复用分支强制回首页
- 363 (vc1063): CarLife 退画面改 INVISIBLE（透明层不再吃触摸）；restoreHomeLayers 不再把非在屏 CarLife 层拉回 VISIBLE

## v0.4.30 (vc3050)
- 首页即连接页：不再自动跳 CarLife 等待页，首页显示「等待手机连接…」，手机拨入直接出画面
- 修「继续观看」点了没反应（窗口在后台时按钮是空操作）
- 断开后 20 秒静默，不再自动弹回 Connection reset 等待页；断开原因中文化
- 4G 车机减负：常驻搜索 5s/24线程 → 20s/8线程，页内搜索 12s×6 → 20s×3

## v0.4.31 (vc3051)
- 删除网段扫描：车机只开端口等手机拨入，广播自报 IP 才定向连
- 修进画面/返回再进的黑一下（surface 有效直接亮帧；撤遮罩改 120ms 淡出）
- 已连接进度条走满格
- WiFi 真连即绿；蓝牙真连通即绿

## v0.4.32 (vc3052)
- 学 CarUp：连接过程只在首页，不跳等待页；宿主等待卡片延迟 1.2s 才出现
- 连接失败不再显示「CarLife 已断开」，直接回等待手机
- 修蓝牙绿块、WiFi 点亮判据
- 蓝牙状态查询移后台线程（修卡死闪退）

## v0.4.33 (vc3053)
- 等待卡片不上屏（从视图树移除），失败不弹断开卡，只写首页状态
- 修「断开」断不掉
- 首页副标题显示端口/广播真实状态
- UDP 7999 广播监听；CarLife 日志落盘 + 云端日志常开

## v0.4.34 (vc3054)
- 不开热点抢占已连的路由器（联网方式跟随用户）
- 首页副标题显示 SSID + 本机 IP + 手机是否在网
- 未出画面时窗口不吃触摸，空窗 6s 自动回首页

## v0.4.35 (vc3055)
- 开机先等路由器 25s，再回连上次 SSID，最后才热点兜底
- 点开始连接时自动接回上次路由器

## v0.4.36 (vc3056)
- 首页按 CarUp 分步显示：第1步网络 / 第2步同网段手机 / 第3步广播
- 没网时点开始连接自动弹 WiFi 选网面板（有密码自动连，没有就输）
- 彻底不自动开热点；热点交给用户
- OTA 检查 raw 优先，修「检查更新永远读到旧版」

## v0.4.37 (3057)
- 首页副标题真正绘制 carLifeSub/carPlaySub（此前硬编码，分步文案全部不可见）
- diagLine 后台 2s 缓存，主线程零 IO
- startForeground 兜底，避免 RemoteServiceException 闪退

## v0.4.38 (3058)
- 提示词移到进度条下方步骤位，状态行与进度条上移
- 收到 7999 广播后主动连手机 7240（修复方向搞反导致永远连不上）

## v0.4.39 (3059)
- 继续观看按实例判活，出画面后也能叫回
- 副标题行留空
- 连手机前 0.9s 停在「正在连它」

## v0.4.44 (3064)
- 删除 CarLife 底部工具条
- 网络自适应：不跳设置、不自开热点
- 连接提示 250ms 刷新 + 分阶段停顿

## v0.4.45 (3065)
- 删除人为停顿，收到广播即刻连接
- 未出画面时在快照上显示实时状态行

## v0.4.46 (3066)
- 离屏保活，退到后台不断线
- setOutputSurface 热切换，回画面秒进
- 已连接文案改真实主机与状态

## v0.4.47 (3067)
- 修 6 秒误杀、状态单源、返回不闪旧图、清死字段、USB 真实状态

## v0.4.48 (3068)
- 网络按用户选择（局域网/热点）开机自动生效
- 删除 CarLife 等待卡片整套视图

## v0.4.49 (3069)
- 修连不上时整屏按不动（窗口误设不可触摸）
- 未出画面可点屏返回

## v0.4.50 (3070)
- 触摸独立出口线程 + 点击不再逐条落盘 + MOVE 限流 60fps：修「按三次才有反应」
- CarPlay 模式/CarPlay 会话中，CarLife 广播不再抢屏
- CarLife 7240/7999 与 CarPlay 端口无冲突，常开不影响 CarPlay

## v0.4.51 (3071)
- 抬手按按下坐标收尾 + 按下时长补足 120ms：修「点一次没反应、连点三次才通」

## v0.4.52 (3072)
- 修根因：画面层未揭示时触摸被根布局吞掉（返回 false + 根布局 clickable）

## v0.4.53 (3073)
- 控制通道掉了不再静默丢触摸：记日志 + 自动补建；每次点击落一行 tap#N

## v0.4.54 (3074)
- 揭示不再依赖 registration（336947ms 首帧）；新帧进来就撤首页快照；未揭示也转发触摸；命令日志节流

## v0.4.55 (3075)
- 修 0.4.54 引入的淡出抖动：撤首页快照改成幂等，不再每帧重启动画

## v0.4.56 (3076)
- 回来先铺离开前抓的最后一帧（PixelCopy），不再等 300ms 露黑

## v0.4.58 (3078)
- 修 INBOUND 重复拨断会话（手机每 22s 广播一次就把链路掐一次）；界面固定深色

## 0.5.30 (3150)
- CarPlay 宿主改透明覆盖层：首页即启动页，不再切到第二页
- 删除 goBehindHome 退首页死路径
- 首页被透明宿主覆盖时保持 tick，进度继续刷新

## 0.5.31 (3151)
- OTA 清单解析兼容数组/对象两种格式（修 0.5.30 搜不到更新）

## 0.5.15-single69 (3243)
- 无 root 也能读当前 WiFi 名字（官方接口 + 定位权限，root 只兜底）
- 无 root 也能开热点（自动改用系统便携热点）
- 不再强制替换用户的连接方式/信道
- 首次使用点连接时先让用户选一次连接方式，之后开机沿用

## 0.5.15-single70 (3244)
- 回首页不再被自动拉回画面（用户返回意图存进程级，活过宿主回收）
- 画面层两次返回（3 秒内两次），CarPlay / CarLife / 首页画面层统一

## vc3267 / 0.5.15-single93
- 开机即预加载网络：BOOT_COMPLETED → 前台服务，按上次连接方式打开 WLAN 或起好 5G 热点，不再等 App 启动。
- 热点常驻：断开不再 close，下次连接直接复用（省 40~60 秒 hostapd 启动）；切 Wi-Fi / 切 CarLife 才关。
- 新开关：5G 热点面板「开机自动开热点」、WiFi 面板「开机自动打开 WLAN」。
- CarLife 端口 + 7999 广播开机常开（阻塞零唤醒），手机拨入即出画面。
- Wi-Fi 模式 6 秒内直说「去连 Wi-Fi」，不再空等 15 秒；蓝牙与热点启动并行。

## vc3268 / 0.5.15-single94
- 切 CarLife 不再释放热点，CarLife 直接复用同一个 AP。
- 「开机自动开热点」关掉时真正关闭保留的热点；切成 Wi-Fi 也关。

## vc3269 / 0.5.15-single95
- 回归 single71 的连接/解码基线：默认 30 帧、解码缓冲 5/3 轮、不强指 NVIDIA 硬解。
- 热点不再跳过 hostapd/DHCP 配置复用旧对象；只在 AP 真在跑且 SSID/口令/信道可读时复用。
- 蓝牙开启取消「被节流就不等」的短路；Wi-Fi 模式取消 6 秒提前报错。

## vc3270 / 0.5.15-single96
- ExistingWifiManager：以实时 SSID 为准（不再因保存名字不符判失败）；有密码但读不到密码不再判死。
- 首页：无蓝牙手机但车机已在网内时自动发起（局域网模式），连接守卫同样放行。

## vc3271 / 0.5.15-single97
- 步骤判失败自动带最近一次失败原因；热点复用只读一次 su；清理 single72 残留注释/死代码；60fps 保留为选项并标注代价。

## 0.5.15-single98 (vc3272)
- 0.5.15-single98: CarPlay 默认帧率恢复 60（与同源 Cplay 0.0.9 一致），解码跟不上时由低帧看门狗在本会话自动降到 30 并重配一次，不动保存的设置；60 fps 文案同步说明自动降级。
- size 19876796 sha256 a6358dd8825997b232cebdf94467d2772e618ee14c2ffa3c202295dad82f0636

## 0.5.15-single99 (vc3273)
- 0.5.15-single99: 回到 0.5.15-single71 干净基线（73~98 的叠加全部撤出：开机预加载/自动重连/热点常驻等），仅把 CarPlay 默认帧率设为 60。修「已连接却退回步骤1/6 又去重连蓝牙」的自相矛盾与画面/首页来回跳。
- size 19865895 sha256 33c02afdb0a30845e37f686eaee5ddd2aa56a89dff86502185832fe17cbf5ad4

## 0.5.15-single100 (vc3274)
- 0.5.15-single100: ①网络自适应回来了——车机此刻连着哪个 WiFi 就按哪个走，保存过的名字不再拿来挡人，热点读不到密码也不再判死；②删掉「先选一次连接方式」弹窗，按实时网络自动识别；③点「断开」是真空断——自动拉起（开机、蓝牙一连上、CarLife 端口被拨）全部让路，直到你下次亲手点连接。
- size 19866255 sha256 80e9defab00b354720f8990592d20fb82451c61072e55eabcc73e2340265a181

## 0.5.15-single101 (vc3275)
- 0.5.15-single101: CarPlay 侧补上「断开」闸门——宿主自动启动(maybeStartCarPlay)、启动失败自动重试、掉线/预算耗尽自动重连(restartCarPlay) 三处都先查用户是否按过断开；按过就一直让路，直到下次亲手点连接。
- size 19866434 sha256 4b7f6640cedc578d1835c67ea5c1f3c9aa179247baabc57d30a6276732442249

## 0.5.15-single102 (vc3276)
- 首页整体放大 5%：四边留白从 30/24px 收到约 10px，卡片与面板同步变大（绘制与触摸同一套换算，热区不错位）
- CarLife 等待手机不再判失败：8 秒后仍显示蓝色「等待手机上的 CarLife」，只有端口都没起来才是真失败
- 后台常驻：会话服务改 START_STICKY；从最近任务划掉不再断开会话（真断开只认通知里的 Disconnect 和首页「断开」）
- 返回首页后宿主不再自动重连把画面拉回：maybeStartCarPlay / restartCarPlay 都尊重「用户在首页」意图（这是首页和画面来回切的根因）
- 全应用固定深色：WiFi / 蓝牙 / 热点 三个面板与首页配色不再跟随系统日夜模式（白天不再刷成白底），App 主题默认 DARK

## 0.5.15-single103 (vc3277)
- 返回键统一按「上一页」走：DiPlayActivity / CarPlay 宿主 / CarLife 宿主都显式接管 BACK 与 ESCAPE，不再依赖系统 dispatcher，某些车机 ROM 上「按返回直接回桌面」不再发生
- 回到画面时恢复手势层：返回首页时 gestureOverlay 被置 GONE，重进画面没人恢复，导致画面点不动、三指下滑打开设置失效
- 记录所有按键 keyCode（日志 key down=）便于定位遥控器实际发的码

## 0.5.15-single104 (vc3278)
- 画面层按返回 = 回首页：遥控返回若被系统直接处理成退出到桌面（Activity 收不到），由 WheelKeyService 过滤 KEYCODE_BACK 并交回 App 按「上一页」处理
- 房子键 HOME 保持原样：画面层按房子键回桌面、桌面点图标直接进画面层，都不改
- 撤掉上一版对 HOME 的改判 (vc3277 的 filtered HOME 逻辑)

## vc3288 / 0.5.15-single114
- 方控媒体键归属改为「看当前占屏的是哪一路」，不再无条件先问 CarPlay
- CarLife 出首帧时让 CarPlay 让位（LiveSessions.carPlay=false + 停后台会话）
- CarPlay 出首帧时把 LiveSessions.carLife 置 false，键归属跟随屏幕
- 构建：4G 机器上 Kotlin daemon 压到 1350m，避免与其它 daemon 叠加换页卡死

## vc3290 / 0.5.15-single116（修「连上就卡在 3/6」）
- 根因：TextureView 的 onSurfaceTextureAvailable/SizeChanged 把「画面纹理尺寸」当成屏幕尺寸传给 scheduleDisplaySize，
  iPhone 每换一次画面尺寸就被判成屏幕变化 → restartCarPlay 把刚握完手的会话拆掉，首页永远停在「AirPlay 会话」。
- 改为只取 videoView 的布局尺寸；scheduleDisplaySize 入口再钳进本屏。
- Android 16 上 defaultDisplay.getRealMetrics 不可信（报回 2400x21600），改用 WindowMetrics bounds，并在
  createAirPlayConfig / recordDetectedMaximum 里钳制，避免错尺寸发给 iPhone。

## vc3291 / 0.5.15-single117
- 返回首页后画面层又被拉回：revealCarPlayVideo 缺 userLeftToHome 闸门，会话没拆、帧继续出，
  3 帧后自己把画面盖回来。补上闸门后只有用户亲手进画面/开始连接才清除。

## vc3293 / 0.5.15-single119
- 自动启动尊重首页选择：选了 CarLife 时不再 saveHomeMode(0) 强起 CarPlay（这就是"选 CarLife 跑 CarPlay"）。
- launcher 回 App 时按 CarLifeActivity 是否存活回画面层，不再依赖 LiveSessions.carLife。
- 回首页后 WheelKeyService 不再把键转给 iPhone（userLeftToHome 直接放行），首页按键恢复可用。
- 无障碍服务不再启动时用 adb 无条件强开，只在用户自己开了方向盘按键/通话控制时才恢复。
- 画面层挪出屏幕按 max(层高, 屏幕高) 计算，避免剩一半吃掉首页触摸。

## vc3294 / 0.5.15-single120
- 首页红字「上一次连接没收干净：点断开再点连接」误报：会话还活着时 controller != null 挡住 startCarPlay，
  重试 3 次后写红。改为会话活着直接把画面层挪回来（=继续观看），清 startRetries，不重启链路。

## vc3295 / 0.5.15-single121
- 更新/确认弹窗统一限高（整列封顶屏高 88%，内容区可滚、按钮固定在屏内），不只修一个页面。
- 常驻通知文案改中文：CarPlay/百度 CarLife/三星车联 连接运行中。
- 「再按一次返回首页」提示 1.2 秒自行撤掉，回首页瞬间也撤，不再拖着。
- 设置首页去掉「就绪」状态卡，只留 语言 → 检测升级 → 关于。

## vc3296 / 0.5.15-single122
- 软件升级首页：去掉与关于卡重复的「检查软件更新」，关于卡内顺序改为 检查更新 → 关于；整页仍是 语言 → 检测升级 → 关于。
- CarLife 设置页改为 CarLife 专用内容（无线投屏入口 + 音频说明），不再复用 iPhone 连接设置（蓝牙 MAC/主力平台/手机类型/三星车联）。
- 默认车标与名称改本田（旧默认 BYD 自动迁移），设置页预览同步。
- 会话结束后清「用户留在首页」闸门：手机重连/自动重连成功直接出画面，不用再点一次「继续观看」。

## vc3297 / 0.5.15-single123
- 自动重连闸门：只有「会话还活着」时才因为用户回首页而拦重启；会话已断则清闸门并正常重连。此前首页会永久停在「正在连接 CarPlay…」，必须手动点一下才连。
- 方控/遥控按键归属改按「画面是否真的在屏上」(HostLaunch.pictureOnScreen)：回首页、未出首帧、链路刚断时键一律留在 App，不再被转发给没有画面的会话。

## vc3299 / 0.5.15-single125
- 回到首页时也触发一次自动连接（8 秒节流）：App 留在后台被点回来不再停在「正在连接 CarPlay…」。
- 收尾没走完的残留会话对象不再冒充「已有会话」，清掉后继续自动连接。
- 手机没平台标签但车机记住过 iPhone 时，按 iOS 试连，不再直接放弃。
- 方控/遥控键归属按「画面是否真在屏上」；画面层移出屏幕时关掉焦点与点击。
- 首页方向键/确认键由 Activity 直接接管，不依赖焦点落在哪个视图。
- 源码清理第三方来源标注（Cplay / CarUp / xiaomiren），构建产物与 CI 文件不进备份。

## 0.5.15-single126 (vc3300)
- 0.5.15-single126：修「打开就一直正在连接 CarPlay…、整页按不动」。网络探测（读 root / wpa_cli / dumpsys）从主线程移到后台线程，首页立刻可操作；自动连接不再弹「选择手机」对话框（对话框窗口会盖在上面吃掉全部触摸）；首页判定日志开始落盘到 diplay.log，随云端日志一起上来。
- size=19869069 sha256=7c3577f3ad74efefa21c260ed4a517213d1d2f9ee998419cb16196b6e89b7950

## 0.5.15-single128 (vc3302)
- 0.5.15-single128：① 方控键统一走进程级最高优先级接收器（CarPlay/CarLife 都能收，含 KeyEvent 直投兜底），修「百度方控无效」；② 车机自己的热点开着时不再被连接流程关掉、也不再去连站（修「热点连上一会自己断」）；③ 首页判定日志继续落盘。
- size=19869764 sha256=59242b42d5a5813b01ce62c7772f83f94487a65c9a300a2c9e756b57546c1193

## 0.5.15-single130 (vc3304)
- 方控：静态接收器无条件启用 + AudioManager.registerMediaButtonEventReceiver，左右键走系统媒体键通道
- 返回键去抖 400ms，全应用只响一声
- 首页模式跟随真实链路（CarLife 在跑就切 CarLife）
- 热点在用时不再被关（沿用 single128）

## 0.5.15-single131 (vc3305)
- 网络方式只由用户动作写：开热点=热点，连 WiFi=局域网，其它地方不再落盘
- 删除连接流程里两处「不在站网就回连路由器」
- 删除热点守护的「WiFi 被拉起就让位并 cycle WiFi」
- 删除开机 stationNetwork 探测；用户手动关热点后开机保持关闭
- 两套模式存储互相同步，不再各说各话
- 含 single130：方控媒体键系统注册、返回键单响、首页模式跟随链路

## 0.5.15-single133 (vc3307)
- 热点/WiFi 互斥：热点 up 期间每 5 秒核对，wifi_on 亮则压灭显示
- WiFi 真连上网络（wpa_state=COMPLETED）→ 热点让位，不再两边抢 wlan0
- 沿用 single131：网络只认用户最后一次手动选择

## 0.5.15-single134 (vc3308)
- CarLife 解码输入：普通帧不再等缓冲（leanInput），只有关键帧/重配置才重试
- 每帧日志不再落盘，降频到 300 帧
- 首页每秒同步只在 page=home 时执行
- 新增实际接收帧率日志 carlife video rx Nfps

### 0.5.15-single166 (3340)
- 会话与界面分离收口：建会话的整条顺序搬进 `CarPlayBackgroundSession.start(ui, w, h, display)`，宿主只调一次并交出「怎么造」的能力（`SessionUi`：newSink / attachSink / newMedia / buildController / attachController / reportStage / startForegroundService / handleStopRequest / onStartFailed）
- `sink`、`sessionDisplay` 一并收成单一真源（只读视图），转屏的两处本地 copy 改为 `updateDisplay()` 回写会话，不再各存一份
- 行为不变，为后续「策略类 + 单测」腾出边界

### 0.5.15-single167 (3341)
- 修 single166 的致命回归：渲染器存进会话的时机晚于挂表面，`sink` 读到空，表面没挂上 → 零帧、首页永远 3/6
- 会话挂载挪到会话记录之后，仪表盘地图可见性等回读控制器的上报不再被跳过
- 热点就绪后不再 `svc bluetooth disable/enable` 重置蓝牙协议栈（那一刻 iAP2 正在握手，重置会剪断通道，日志里的 handshake interrupted 就是它）
- 车机发出 carplay-start-session 后，若一次 Wi-Fi 配置都没下发过，主动补发一次 0x5703（此前只在手机索取时给）
- 0x5703 日志统一带 ssid/ips/port/channel/security；诊断计数改前缀匹配，`wifiConfigs` 不再恒为 0
- 首页六步与状态文案去掉协议术语（AirPlay 会话 / 控制通道 / iAP2 等）

### 0.5.15-single168 (3342)
- 六步推进对齐首页：首帧写第 6 步（原来写的是全链路 13/17 步，画出来了进度条还停在 3/6）；收到画面格式报 4「准备画面」、首包报 5「接收画面」，各只报一次
- 设置页窄栏：英文类别名从 16sp 降到 13sp、图标 26→22、图标间距 10→6，184dp 栏宽下不再出现「Connectio…」
- `CARBB_必保改动.md` 补齐 single163~168，含 single163（门控思路被 164 取代）与 single166（回归）两条教训

## 0.5.15-single179 (3353)
- 回首页不再调用 beginSurfaceDetach(parkMain=true)：API17 上 PARKED 会降级 RELEASED 并释放解码器，是「连上返回主页就断联重建」的根因。
- 画面层只是 topMargin 挪出屏幕，表面未销毁，解码器继续渲、手机端继续收消费确认。
- 只有 onPause（切后台/锁屏）仍 park，保持原逻辑；表面真销毁仍走 surfaceDestroyed 的 detach。

## 0.5.15-single180 (3354)
- AndroidMediaSink.setSurface 幂等：surfaces[type] 已是同一块面时直接返回，不再 discardFrames。

- changeSurface 本身对同一块面早返回，那次清帧是纯损失（回来后必须等下一个关键帧 = 回来黑一下）。
- beginSurfaceDetach 会把面从 surfaces 移除，真需要重绑（表面销毁重建）的路径不受影响。

## 0.5.15-single181 (3355)
- 新增 `policy/VideoStallCausePolicy`：停顿先归因，分 PHONE_IDLE / STARVED_OF_KEYFRAME / STALLED 三类（饥饿上限 15s）。
- `AndroidMediaSink`：记录最近输入时间、以及「关键帧是否产出过输出」（看渲染晚于喂入，不看喂没喂）；饥饿只补关键帧、不消耗重建配额，手机停流完全不动解码器。
- 日志停顿带 `cause=`，5 条归因单测，合计 42 条全过。

## 0.5.15-single189 (3363)
- 返回键一次到位：CarPlay 画面层 / CarPlay 宿主 / CarLife 画面三处不再「3 秒内按两次」，按一次直接回首页，会话保活。
- 首页返回不再 `startActivity(HOME)` 跳原厂桌面，改为停在首页并提示「已在首页」。
- 删掉恒为 false 的 `HostLaunch.exitingByUser` 死标记与相关「再按一次」注释，不留新旧两套。
- 叠加 182/184/185/186/187/188：WiFi 页死状态、冷启动假连接态、连接去重只挡 UI 双热区（内部三条续跑放行）、断开作废排队阶段反馈。

## 0.5.15-single190 (3364)
- 蓝牙连接/断开改走原厂 `com.hsae.bluetoothservice`（connectA2dp/connectHfp/disConnect/disConnectA2dp），框架反射只作回退。
- 蓝牙页补 Android 12+ 运行时权限（SCAN/CONNECT/ADVERTISE）；manifest 补 BLUETOOTH_ADVERTISE。
- 修「回首页→再进画面→返回直接回桌面」：用户点卡片回画面时清「已回首页」闸门（openProjection byUserTouch）。

## 0.5.15-cluster198 (3374)
- 删掉 197 的「打开就连接」盲启动，回归按蓝牙 MAC 认身份：没认出手机就一步不动
- 后台自动拉起 2 轮 / 冷却 10 分钟（原 10 轮 / 5 分钟），不再每 12 秒拆网络
- 开机自动接回上次那台手机的蓝牙；未保存过的设备仍需手动连
- 修播放中突然静音：暂停后恢复走 resume；MEDIA_STOP 观察窗 600ms→3s
- WLAN 页 SSID 0x 乱码按 UTF-8 还原真名；显示网关/DNS/外网；DHCP 缺租约自动重连

## 0.5.15-cluster199 (3375)
- CarPlay 按 MAC 校验目标设备，安卓机（CarLife）直接跳过，不再抢它的蓝牙
- probe 在 force 且未命中时清空缓存 MAC，修「换机后被当成旧 iPhone」
- 开机 BtAutoConnect：按记住的 MAC 顺序接回蓝牙
- RFCOMM 建链 20s 总预算，不再卡死「正在连接蓝牙 5/6」
- 首页硬键放行：只转方向盘/媒体键给 CarLife；BACK/HOME 可退回原厂桌面
- hsr.sh：热点 DHCP 三次自愈（补地址 + 重起 dnsmasq）

## 0.5.15-cluster200 (3376)
- requestVideoReset(force)：重建后的 IDR 请求只挡 400ms，不再被 1.5s 节流吃掉
- pickHardwareDecoder 排除 .secure（花屏/绿屏来源）

## 0.5.15-cluster201 (3377)
- 解码输入缓冲统一等 5×10ms：普通帧不再「拿不到就丢」，避免断参考链后等 IDR 丢 15~17 帧
- 收包/解码线程提到 URGENT_DISPLAY：滑动动画期间不被系统降级
- 上屏节流窗口改半帧：4.2 SurfaceFlinger 每 VSYNC 只合成一次，成串到达的帧不再被整串丢掉（右划卡片过渡跳格的直接原因）

## 0.5.15-cluster202 (3378)
- 收包线程 DISPLAY 档 / 解码线程 URGENT_DISPLAY：解码优先，队列不长期积压
- pendingVideo 队列 16 -> 10，降延迟；满时仍保留「关键帧插队、绝不丢 IDR」
- 日志新增 queue=n/10，用来区分「解码吃不下」还是「手机送得慢」

## 0.5.15-cluster204 (3380)
- 删除本地全部帧率节流与 45/自适应降档：实测输入 37fps 被压到 15fps 上屏
- 新增 VIDEO_ENCODER_FRAME_RATE_CHANGE 请求 60fps（手机自报低帧率时主动抬），记录手机 DONE 应答

## 0.5.15-cluster205 (3381)
- 帧池加深到 32 帧 + 水位节拍摊平突发 + IDR 处挖锅底拉回延迟
- 闭环流控：按池内存货向手机要 24/40/60fps（少要取多要告知），同值不重发

## 0.5.15-cluster206 (3382)
- 代码审计清理：删失效「投屏帧率」三档（设置 UI / prefs API / 字符串）、恒 0 的 throttledFrames、leanInput 死参数、空 if 块、dropDelta/lastQueueDrops。
- 行为与 205 一致，不引入新逻辑；目的是一次性把新旧并存的那批死代码清干净。
- CarPlay 侧结论：已有 500ms 输入等待 + reference chain 校验 + 输出不按帧率丢帧；AirPlay 无 FRAME_RATE_CHANGE，故不同步「锅」，只保留现有的不丢帧策略。

## 0.5.15-cluster207 (3383)
- 新增本机日志口 LogHttpServer：8008 端口，`/log` 全量分段、`/tail` 最近 400 行、`/` 索引页；只走内网，不占外网上行。
- 设置-诊断页显示「本机日志：http://<ip>:8008/log」；诊断报告弹窗内也显示；剪贴板不可用时提示改用该地址。
- 依据：ntfy.sh 最后一条 05:06、ntfy.envs.net 05:09，车机侧已停止推送；云端源限流 + 大包抢上行，不适合作为实时日志通道。
- 含 cluster206 的全部清理（失效帧率三档、throttledFrames、leanInput、空 if、无用统计）。

## 0.5.15-cluster209 (3385)
- 云端日志真凶：单条 48KB 超 ntfy 4096 字节上限 → 413 → 队列卡在队首 → 05:0x 起完全停推。改为按 UTF-8 字节切 ≤3.7KB、一轮 4 块、4xx 减半重试、指数退避封顶 30s。
- 常驻化：CloudLogDaemon 单例，Application.onCreate 启动，不再依赖进设置页。
- 关键行过滤 + 20s 心跳，避免免费额度被 ui: key 噪音打满。
- 新增 LogRing（4000 行内存环），LogHttpServer 增 /mem 与 /mem?n=N，零磁盘 IO。

## 0.5.15-cluster211 (3387)
- 启动即开 90 秒全量日志窗口（ConnectionSnapshot.beginStartup），封盘后 gzip 附件 PUT 上 ntfy（实测附件通道 288KB 可用，绕开 4096 字节文本限制）。
- 连接触发同样开窗：日志命中 carplay/carlife + connect/session/stage/pair/开始 等组合词即开始存档，本地保留最近 5 份。
- 后台 10 秒 tick 保证没人写日志时也按时封盘上传；存档 < 8KB 不传。
- 局域网 /connect 可列档与下载单份。

## 0.5.15-cluster212 (3388)
- OTA 清单缓存破除：CDN 入口带分钟级 t= 参数强制回源。实测 cdn.jsdelivr=3355/single181、gcore=3365/cluster191、fastly/raw=3387，车机只连得上旧 CDN 时永远判"已是最新"。

## 0.5.15-cluster218 (vc3394, 2026-12-28)
- 回首页 park 到离屏：setOutputSurface 到离屏 consumer，帧继续消费，UDP 不积压
- unpark 时强制重新 attachSurface
- sha256 da9d8d34955db33245a2333b44cc5aebc0e628ab8135f4759366a68905c8ab4b

## 0.5.15-cluster219 (vc3395, 2026-12-28)
- Wi-Fi 高性能锁 + PARTIAL_WAKE_LOCK 全平台常开（原 API>19 跳过）
- sha256 489e0341cb999101a134c1add6488656d8541de11bbd349e4406e178f44271a1

## 0.5.15-cluster220 (vc3396, 2026-12-28)
- targetSdk 降到 23，绕过后台执行限制
- Wi-Fi 高性能锁 + PARTIAL_WAKE_LOCK 全平台常开
- sha256 4ffcb673a7dc722e827489e364c45dee17ce152309e697fb6f2d73150f5fa6b7

## 0.5.15-cluster222 (vc3398, 2026-12-28)
- WAKE_LOCK 权限补上，锁真正生效
- 首页/画面层/桌面三态互切，首页去桌面回来仍落首页
- 首连不推层出屏
- sha256 cd2675f4d02a9abdb32ba508d42d1450cf8b85a473baa898dbfa271873969962

## 0.5.15-cluster223 (vc3399, 2026-12-28)
- 回首页零重建：TextureView 路径不 park 不 unpark
- sha256 9d49a96aaeca12de82a08be3df51984a59a26b333f4b17ab1df43cab49e012f8

## 0.5.15-cluster271 (vc3447) 2026-12-29
- clear() 改为真 close：控制器与渲染器当场关掉，不再出现「只摘表不关」的空壳链路
- 让位同时 finish CarPlay 宿主；CarPlay 不再在 CarLife 运行期抢帧率
- 修 SuperNotCalledException 导致的「连 CarLife 闪切两三下后闪退」
- 首页不再登记为 CarPlay 宿主、不再占 CarPlay 租约（消除误弹窗）
- hardStop / clear / tearDownForHandover 三套收尾合并为一套

## 0.5.15-cluster275 (vc3451) 2026-12-29
- 7999 收到即封 CarPlay（堵住 9 秒空窗）
- startCarPlay 成为唯一启动闸门（userStop / suppressed / arbiter）
- 断开全部改硬停；clear 清 stopping 残留
- 删除无限轮询与看门狗自拉起

## 0.5.15-cluster276 (vc3452) 2026-12-29
- 7999 不再无条件封 CarPlay，改 30 秒接入窗口
- carPlayBusy 含握手期；弹窗上移到最上层宿主

## 0.5.15-cluster278 (vc3454) 2026-12-29
- 自动发起加闸（CarLife 占用时不拉宿主）
- hardStop 交给宿主真收尾；前台服务首句占位

## 0.5.15-cluster280 (vc3456) 2026-12-29
- 弹窗收敛为唯一 gate；判据收敛为 carPlayMayStart

## 0.5.15-cluster281 (vc3457) 2026-12-29
- 修 gate 同步递归；CarLife 询问重入锁

## 0.5.15-cluster282 (vc3458) 2026-12-29
- 宿主缺失时撤画面层；断开清 active

## 0.5.15-cluster283 (vc3459) 2026-12-29
- 断开持久化；弹窗回退首页；CarLife 活着时 CarPlay 硬闸

## 0.5.15-cluster284 (vc3460) 2026-12-29
- 流控不降档；离屏延时；CP层reveal闸；系统入口收敛；磁贴锁

## 0.5.15-cluster306 (3484)
- CarPlayBackgroundSession.ownedByHome(): 首页与宿主同属一套 UI，不再互判外来会话
- CarPlayHostActivity: DISPOSE_FOREIGN 加 2s/6 次看门狗，防主线程空转
- ChannelGate: handoverInFlight/awaitHandover，让位期间不重复弹窗
- CrvHomeView: 磁贴只跟 running 通道

## 0.5.15-cluster309 (3487)
- CarLifeActivity.startFrom: 只有握手的 CarPlay 静默让位直接建链；真会话仍弹窗
- ChannelGate.awaitHandover: 让位期间排队，不重复弹
- CarPlayHostActivity: iAP2 连续两轮 receivedBytes=0 停无线重连

## 0.5.15-cluster311 (3489)
- CarLife 首帧：CarPlay 未 active 时把残留的 IOS 记录纠正为 ANDROID
- connect(byUser=false)：保存的蓝牙对端是安卓则不起 CarPlay
- ChannelGate.awaitHostGone：让位等宿主销毁再交租约
- ChannelGate.noteUserPick/userPickedRecently：手选通道 180s 保护窗

## 0.5.15-cluster312 (3490)
- ProjectionLease.isAlive(CARLIFE): 只认活窗口，不再信 LiveSessions 历史布尔
- ChannelGate.awaitHostGone: 等宿主销毁 + 租约归还，超时强制释放
- DiPlayActivity.connect: 手点切换时租约忙 -> 150ms x6 重试

## 0.5.15-cluster313 (3491)
- ChannelGate: noteIntent/clearIntent/intentActive(8s)，busy(CARLIFE) 计入「刚点还没建宿主」那一段
- DiPlayActivity: launchCarLife 登记 intent；点 CarPlay 时 CarLife 若只在等手机 -> 静默让开不弹窗
- CarLifeActivity.startFrom: 用户刚手选 CarPlay -> 静默不抢
- CarLifeInboundHub.watch/poke: 同上静默忽略
