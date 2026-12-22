# Passkey 排查（Windows PIN 与 Google Passkey 冲突）

> 新主题文件，2026-12-01 由 Muse 夜间同步新建。记录用户自建 Passkey 功能在 Windows 上遇到的 Google Passkey 弹不出问题：单变量实测、官方核查边界、深度调研结论、三类存法与版本门槛、用户侧变通与开发者参数。用户自有项目（Passkey 功能已做完并测试完）。引用均指库内路径。

## 2026-12-01 现象与单变量实测（用户定性：Windows Hello 配置问题、非代码问题）

- (2026-12-01，Muse) 用户自述：其 Passkey 功能已做完并测试完；用 Google 云同步创建时没问题；本地 Windows 电脑 PIN 打开后，Passkey 验证时 Google Passkey 输入按钮弹不出来；该现象只在部分电脑上存在。〔引用：`memory/agents/muse/2026-12-01.md`〕
- (2026-12-01，Muse) **单变量实测**：同一台电脑、同一 Passkey 只切换 PIN 一个变量——关闭电脑 PIN 后 Google Passkey 能弹出来；PIN 一开，之前保存在 Google 的密钥在验证时就弹不出来。用户定性为 Windows Hello 配置问题、非代码问题。截图佐证：画面右上为 Windows 系统 Passkey 选择白框、持续转圈且未列出密钥；页面自身的「通行密钥验证」弹窗在等待结果；Passkey 记录显示创建时间 2026-12-01 18:38:51、状态「已绑定」；DevTools 中 `getinfo` 与 `passkey?t=...` 请求重复出现。〔引用：同上〕

## 2026-12-01 Windows 设置表述更正 + 本地排查清单

- (更正·2026-12-01，Muse) Windows「高级选项」里只会出现 1Password、Bitwarden 等第三方 Passkey 管理器，Google Password Manager 不会出现在该处；未装第三方管理器时，「将通行密钥保存到此 Windows 设备」默认开启且为灰色、不可关。Windows 设置只列本地 Windows Hello 存储的 Passkey，Google 云同步的 Passkey 只能在 Chrome 的 `chrome://settings/passkeys` / Google 密码管理工具中查看——因此在 Windows 设置里看不到 Google 的 Passkey 属正常现象。**此更正取代此前「看 Windows 有没有把自己设成默认 Passkey 提供方」的说法。** 示例图已交付（GeekRewind / ElevenForum 教程链接与关键截图）；中文版原图未找到，已交付英文原图 + 中文标注的对照图，并明说中文版只是布局相同、文字不同。〔引用：`memory/agents/muse/2026-12-01.md`〕
- (2026-12-01，Muse) 本地排查清单已交付用户：`winver` 看 Windows 11 版本、设置 > 帐户 > 登录选项看 PIN 是否已设置、`ms-settings:savedpasskeys` 直达通行密钥页、`chrome://settings/passkeys` 看 Google 同步 Passkey、`chrome://password-manager/settings` 看自动填充验证开关。〔引用：同上〕

## 2026-12-01 官方核查边界（用户明确要求「不能猜」）

- (2026-12-01，Muse) Yubico 官方支持文档确实记录了此类提供方冲突——Windows 11 + Chrome 下，当某网站的 Passkey 存在 Google Password Manager 里时，系统（Windows Hello）的提供方选择框不会出现、无法改选其他 Passkey，且只影响 Chrome、Firefox/Edge 不受影响；其列出的出现条件包含「Windows Hello 已正确配置（已设置 PIN）」。边界：Google Chrome 帮助与 Microsoft Learn 官方文档只写明 Passkey 可分别存于设备/Windows Hello 与 Google Password Manager、两边解锁方式不同，未找到一句原话写明「PIN 一开 Google 的 Passkey 就弹不出来」；该具体表现目前只有用户本机实测支撑，不得表述为官方原话结论。〔引用：`memory/agents/muse/2026-12-01.md`〕

## 2026-12-01 深度调研结论（已完成；完整中文报告与逐源笔记见 `memory/agents/muse/2026-12-01.md`）

- (2026-12-01，Muse) 最接近的已核实记载仍是 Yubico 厂商支持文章，但方向与用户实测相反——Yubico 写的是 GPM 里的密钥挡住安全密钥等其他密钥，用户这台是 GPM 自己的密钥在 PIN 启用时不出现；对用户这个精确表述，多轮检索未找到任何官方文档、Chromium Bug 或厂商页面直接证实，**不能定性为已确认的 Chromium/Microsoft Bug，也无对应 Issue 编号与修复时间线**（检索返回的若干编号均为无关议题，不得引用为本冲突编号）。〔引用：`memory/agents/muse/2026-12-01.md`〕
- (2026-12-01，Muse) 机制（已核实部分）：W3C 2025-07-17 会议纪要称 Windows 上有三种平台验证器——Windows Hello、仅 Chrome on Windows 可用的 Google Password Manager、第三方通行密钥提供方，且操作系统持有凭据列表、Chrome 拿不到；Chromium 源码中平台验证器可用性取决于原生 Win API flag 与 Windows Hello 验证器是否可用，对话框状态机含条件式 UI（不弹窗、只在自动填充提供）、机制选择、GPM 选中/GPM PIN 输入等状态。由此推断（未实测证实）：PIN 开关改变平台验证器可用性从而改变 Chrome 路由；「没弹框」可能分别对应走了条件式 UI、模态流程跳过机制选择、或 GPM 流程覆盖 Hello 对话框，排查时须先区分。三个 PIN 须分开：Windows Hello PIN、Google Password Manager PIN、安全密钥 PIN。〔引用：同上〕
- (2026-12-01，Muse) 三类存储与版本门槛：Windows Hello 为设备绑定、本机存储、不支持同步/备份、丢失或重装无法恢复；GPM 为云同步、跨 Chrome/Android 设备、靠 GPM PIN/Android 锁屏解锁；第三方插件管理器（1Password/Bitwarden）走 Windows 插件模型，须 24H2/25H2 并在设置 > 账户 > 通行密钥 > 高级选项启用，且安装形态有要求（1Password 需 MSIX、Bitwarden 需 Microsoft Store/.appx 版），22H2/23H2 无插件入口；插件模型不解决 Chrome 内 GPM 优先拦截，因 GPM 是 Chrome 内置验证器、不经 Windows 插件注册表。另 24H2 起应用访问通行密钥前有隐私同意（设置 > 隐私和安全 > 通行密钥访问），拒绝也会导致不工作，属独立排查项。〔引用：同上〕
- (2026-12-01，Muse) 变通（按证据强度）：Yubico 原文支持的包括改用 Firefox/Edge、为同一网站再注册一个 Windows Hello 凭据、刷新看自动填充的「Use passkey from another device」、用无用户名流程、停 Chrome 密码/通行密钥同步或用未登录 Google 账号的新配置文件；关闭「Use Windows Hello when filling passwords」仅为社区报告针对密码填充的办法，Google 官方将其限定于密码，不得当作通行密钥已证实修复；移除 PIN 只是改变路由条件的绕过、降级安全性，不推荐作修复。开发者侧（MDN/W3C）：验证时 `allowCredentials: []` 走可发现/无用户名流程、勿只传单个 GPM 凭据 ID，创建时勿写死 `authenticatorAttachment: "platform"`，`userVerification` 默认 `preferred` 而 `required` 在验证器无法完成 UV 时直接失败，同时提供条件式自动填充与显式模态按钮。中文一手来源未发现，此缺口已在报告中注明。〔引用：同上〕

## 2026-12-01 详解页已交付

- (2026-12-01，Muse) 静态长页《Passkey 冲突详解》（slug `passkey-chong-tu-xiang-jie`）已建成并交付用户，内容全基于上述报告并分开标注，含用户截图逐项读数、机制流程、三类存法对照、用户侧变通 U1–U11、开发者参数表与本地检查清单；构建方审计为 pass。详见 `memory/agents/muse/artifact-passkey-chong-tu-xiang-jie-2026-12-01.md`。〔引用：`memory/agents/muse/2026-12-01.md`〕

## 2026-12-11 上线通知三版（Muse；计划 2026-12-12 周六上线，未确认）

- (2026-12-11，Muse) 用户给出原句“passKey功能上线（考虑到改动及影响面较大 特意安排在周六上线 上线完毕还需进行数据观察 保障上线、功能顺利）”，要求优化表述。按用户原句所称，Passkey 功能计划于本周六（2026-12-12）上线；因改动及影响面较大特意选周六，上线后需观察数据。助理提供了工作群通知、正式公告/邮件和简短版三种改写，推荐版为：“Passkey 功能定于本周六（12 月 12 日）上线。本次改动较大、影响面较广，特意安排在周六上线；上线后会持续观察数据，确保上线平稳、功能正常。”截至本条记录，用户尚未确认采用哪一版，也未确认实际上线结果；不得记为已上线。〔引用：`memory/agents/muse/2026-12-11.md`〕

## 2026-12-12 上线日（Muse；观察文件已交付，上线未确认）

- (2026-12-12，Muse) Passkey 定于今日（周六）上线，上线是否已完成、观察数据如何，截至 09:28 未得到用户确认，不得记为已上线完成。09:28 已交付上线日观察文件：上线前确认项（回滚、旧登录方式保留）、上线后 30 分钟/2 小时/当晚三次观察记录表、三条群通报模板（上线完成、阶段观察、异常时）。提醒口径：失败拆为用户取消、设备不支持、服务端校验失败三类，只有第三类是事故信号；同时盯存量用户登录成功率是否被新入口误伤。已问用户是否把第一批观察数据发来整理成群通报，用户尚未回复；已安排 2026-12-13 15:00 上线后问候。〔引用：`memory/agents/muse/2026-12-12.md`〕

## 2026-12-13 上线后（Muse；问候已发，结果仍未反馈）

- (2026-12-13，Muse) 上线日观察记录文件已发给用户（含上线前确认、30 分钟/2 小时/当晚观察表、三类群通报模板），用户未回复是否需要代写群通报；2026-12-13 15:00 上线后问候已发送，跟踪项已关闭。截至本次记录用户仍未反馈周六上线结果或数据稳定性，不得声称上线成功。此条更新 2026-12-12「上线未确认」状态（旧行不删）。〔引用：`memory/agents/muse/2026-12-13.md`〕

## 2026-12-22 被踢下线无提示（Muse）

- (2026-12-22，Muse) 用户说 HAIPAY 系统上周测 Passkey 时发现被踢下线没有任何提示、直接回到登录页，无法判断是被顶下线还是登录超时；他拟提出加弹窗区分两种情况的优化需求，并表示没问题的话该需求开发可以指给他。是否已提出或被指派未确认。〔引用：`memory/agents/muse/2026-12-22.md`〕
