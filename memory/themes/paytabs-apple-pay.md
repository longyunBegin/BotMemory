# PayTabs Apple Pay 自建收银台对接

> 新主题文件，2026-11-30 由 Muse 夜间同步新建。记录用户自建收银台经 PayTabs Direct API（PT-2 / Own Form）接入 Apple Pay 的全套对接知识：实现逻辑、JS 取 token 流程、查单与回调、请求参数、路由配置、与 Stripe/NomuPay 的前端差异、以及发给渠道的邮件草稿。用户工作项目（HAIPAY 跨境支付，自建收银台）。引用均指库内路径。密钥、token 值、卡号永不入库。

## 2026-11-30 实现逻辑（Postman PT-2 文档只读查阅）

- (2026-11-30，Muse) 「前端拿 token、后端原样转发、PayTabs 解密扣款」：同一端点 `POST https://secure.paytabs.com/payment/request`（与普通卡支付共用），请求头 `authorization` 用 server key（PayTabs 后台 Developers > Key Management 获取，仅服务器对服务器调用、不得放浏览器）；请求体关键字段 `tran_type:"sale"`、`tran_class:"ecom"`、`return:"none"`、`payment_methods:["applepay"]`，示例仍传 `customer_details`；`apple_pay_token` 为 Apple 原生结构原样转发、后端不解密不碰真实卡号——`version:"EC_v1"`、`data`、`signature`、`header:{ephemeralPublicKey, publicKeyHash, transactionId}`。〔引用：`memory/agents/muse/2026-11-30.md`〕
- (2026-11-30，Muse) 该文档的缺口（对接不能只凭此页开工）：Apple Pay 节无响应示例（页面写 No response body）、无错误码专列、无商户域名验证/Apple Pay 会话（validate merchant）步骤、无 PayTabs 后台 Apple Pay 商户证书配置步骤；实际返回需看引言通用 Response Code 表或跑真实交易确认。〔引用：同上〕
- (2026-11-30，Muse) 测试数据结论：渠道侧 Apple Pay 测试 token 不能直接拿到——没有固定测试卡号/固定 token 可抄，Postman 示例 token 为示例/截断值、拿去调会解密失败；token 每次交易现生成，与商户证书、设备、沙箱 Apple 账号绑定。正确测试路径：先确认 PayTabs 测试 profile 已启用 Apple Pay（未启用联系 customercare@paytabs.com 或 account manager）并在 PayTabs 后台配好自有 Apple Pay 证书，再用 Sandbox Tester Apple ID 在真机登录、Wallet 加 Apple 官方沙箱测试卡，真机触发一次付款生成真实 EC_v1 token，后端转发给 PayTabs 测试 profile。省事替代：走托管支付页只传 `"payment_methods":["applepay"]`，弹框与 token 生成由 PayTabs 页面处理。PayTabs 官方口径：测试 profile 支持 ApplePay，托管页无额外要求，移动 SDK 需装与正式相同的证书但测试须用沙箱 Apple 账号。〔引用：同上〕

## 2026-11-30 JS 取 token 流程（PayTabs 官方 Technical Portal《Extract token from an authorized payment》）

- (2026-11-30，Muse) Web 端 Apple Pay 有两种方式——Apple Pay JS API 与 Payment Request API；JS 方式不是一步直接拿到 token，必须先做商户验证。三步：① `new ApplePaySession(...).begin()` 后在 `onvalidatemerchant` 回调拿到 `event.validationURL`，交后端用 Merchant Identity 证书向 Apple 换 merchant session，再 `session.completeMerchantValidation(...)` 回传；② 用户 Face ID/Touch ID 通过后走 `onpaymentauthorized`，取 `event.payment.token`；③ 后端调 PayTabs 成功/失败后须 `session.completePayment(ApplePaySession.STATUS_SUCCESS / 失败状态)` 关弹框。〔引用：`memory/agents/muse/2026-11-30.md`〕
- (2026-11-30，Muse) 关键转换：PayTabs 请求里的 `apple_pay_token` 对应的是 `event.payment.token.paymentData` 那一层（`version/data/signature/header`），不是整个 `event.payment.token`（后者还含 `paymentMethod`、`transactionIdentifier`）。JS 仍不得直接调 PayTabs `/payment/request`（需 server key），必须经商户后端转发。前置：仅 Safari + Apple 设备、页面 HTTPS 且 TLS 1.2+、域名须在 Apple 侧验证；PayTabs 后台配 Payment Processing 证书、Merchant Identity 证书用于商户会话认证，两类证书均 25 个月过期。〔引用：同上〕

## 2026-11-30 `payment_methods: ["applepay"]` 出处核验（非编造）

- (核验·2026-11-30，Muse) PayTabs Support 官方文章《Hosted Payment Page APIs | APMs | Apple Pay payment method》（articles/60000905813）逐字核对：该写法在文中三处出现——参数规范 JSON 示例、Selecting only Apple Pay 用法、完整 Sample Request Payload；多方式写法为 `["creditcard", "applepay"]`，排除写法为 `["all", "-applepay"]`。此前回答中的该字段系抄自 Postman PT-2 文档与此官方文章，非自造。〔引用：`memory/agents/muse/2026-11-30.md`〕

## 2026-11-30 查单与回调（Apple Pay 通用，无单独接口）

- (2026-11-30，Muse) Apple Pay 没有单独的查单/回调接口，与所有 PayTabs 交易共用同一套；支付方式差异只体现在返回的 `payment_info`，不影响查单与通知逻辑。查单 Query Transaction：`POST {{domain}}/payment/query`（UAE 为 `https://secure.paytabs.com/payment/query`），请求头同用 server key；`profile_id` + `tran_ref` 或 `profile_id` + `cart_id` 二选一，两者同传报 400 `Invalid query. Only one of tranRef or cartId can be set.`；只读、不改交易状态，状态含成功 A / 拒绝 D / 取消 C 等。官方最佳实践：优先用 IPN/Callback 拿状态，查单只作兜底对账。〔引用：`memory/agents/muse/2026-11-30.md`〕
- (2026-11-30，Muse) Callback vs IPN：Callback 为一次性通知，地址随每笔支付请求以 `callback` 字段传入，支付流程结束时以服务器对服务器 POST JSON 推送一次；IPN 为后台 Developers > Payment Notification 预配地址，交易创建/变更/退款等每次事件都推。后台 Enable Callback 时两者都推，Disable Callback 时只推 callback、忽略 IPN。Return URL 不可作发货依据：`return` 仅浏览器跳转展示结果；Direct API 的 Apple Pay 示例本就传 `return:"none"`（弹框由 `completePayment` 关闭、不走跳转），故 Apple Pay 必须等 callback/IPN。另 PayTabs SDK 本身不处理 callback/IPN，须商户后端自接。〔引用：同上〕
- (2026-11-30，Muse) 验签与落地：callback/IPN 带自定义头 `Signature`，为用 profile 的 ServerKey 对整个原始请求体做 HMAC-SHA256（`hash_hmac('sha256', $payload, $serverKey)` 后与头值 `hash_equals` 比对）；IPN 地址必须 HTTPS，否则 body 为空；收到须回 200 OK，否则 PayTabs 最多重试 5 次。判定成功看 `payment_result.response_status == "A"`；IPN 可能重复推送，须以 `tran_ref` 做幂等。推荐顺序：发起时存 cart_id + tran_ref → 前端授权成功不发货 → 等 callback/IPN 验签且状态 A 才算成功 → 未收到通知再用 tran_ref 查单兜底。〔引用：同上〕

## 2026-11-30 自建收银台请求参数完整版 + 账户现状 + 路由配置

- (2026-11-30，Muse) 自建收银台 Apple Pay 请求参数完整版：通用必填 `profile_id`、`tran_type:"sale"`、`tran_class:"ecom"`、`cart_id`、`cart_description`、`cart_currency`（该 profile 用 AED）、`cart_amount`，加 Own Form 必填的 `customer_details` 全字段（name/email/phone/street1/city/state/country/zip/ip），加 Apple Pay 专属 `payment_methods:["applepay"]` 与 `apple_pay_token`（即 `event.payment.token.paymentData`）；明确不传 `card_details`、`return:"none"`、建议传 `callback`。〔引用：`memory/agents/muse/2026-11-30.md`〕
- (2026-11-30，Muse) 用户 PayTabs 账户现状（用户截图）：该账户仅支持 AED 币种；可用支付方式为 Visa、Electron、MasterCard、Maestro、Apple Pay、Samsung Pay、Jaywan（阿联酋本地卡）；Amex 与银联、Google Pay、Tabby、TouchPoints 未启用，需联系客户经理开通。〔引用：同上〕
- (2026-11-30，Muse) 支付路由配置（建议、未确认已落入代码）：用户既有配置 USD 为 `CREDIT_CARD:StripePci/Stripe/NomuPay`、TWD 为 `CREDIT_CARD:Stripe` 与 `CREDIT_CARD_TWD:Stripe`；按此格式生成的 AED 条目为 `"AED": ["CREDIT_CARD:PayTabsPci"]`，可选托管兜底再加 `"CREDIT_CARD:PayTabs"`。〔引用：同上〕

## 2026-11-30 与 Stripe/NomuPay 的前端差异 + 通用 Apple Pay 前端 + 托管路线

- (2026-11-30，Muse) Stripe 与 NomuPay 都提供前置组件——Stripe 为 Stripe.js/Payment Element，NomuPay 为 COPYandPAY widget，Apple Pay 在 widget 内、token 由 NomuPay 网关侧处理，商户侧无需 Apple 开发者账号/证书；PayTabs 在 Direct API/Own Form 模式下没有 Web 前端组件，只给后端 `POST /payment/request`，前端 Apple Pay 须商户自写。PayTabs 仅托管支付页（配好后自动带 Apple Pay）与移动 SDK（`startApplePayPayment`）有现成前端。〔引用：`memory/agents/muse/2026-11-30.md`〕
- (2026-11-30，Muse) 通用 Apple Pay 前端（Apple 官方 Apple Pay JS API，与渠道无关）：加载官方 SDK `https://applepay.cdn-apple.com/jsapi/1.latest/apple-pay-sdk.js` + `<apple-pay-button>`、`ApplePaySession.canMakePayments()` 判断、`new ApplePaySession(3, request)`、`onvalidatemerchant`、`onpaymentauthorized` 取 token、`completePayment()` 关弹框；参考为 Apple 官方文档（Apple Pay JS API、Displaying Apple Pay Buttons Using JavaScript）与 CM.com 通用示例。换渠道只改两处后端：商户验证用谁的 Merchant Identity 证书、token 发给哪家后端。〔引用：同上〕
- (2026-11-30，Muse) 样例口径：PayTabs 官方只给后端样例——Apple Pay Direct Payment Request 文档里的请求/响应 payload 样例与托管支付页专用请求样例，无可跑的前端 demo；可跑的前端样例来自 Apple：Apple Pay on the Web Demo（applepaydemo.apple.com）与 Apple 的 EmporiumWeb 示例（CodePen 有镜像）。Postman 样例 token 为截断值、不能直接拿去调。托管路线：Hosted Payment Page 下商户以 POST /payment/request 建支付后跳转到 PayTabs 页面，profile 里启用后 Apple Pay 自动出现，无需商户侧 Apple Pay JS 或商户验证。〔引用：同上〕

## 2026-11-30 发给渠道的邮件草稿（未确认已发送）

- (2026-11-30，Muse) 用户让助理起草一封发给 PayTabs 渠道的邮件，问 PayTabs 是否提供类似 Stripe.js 的 Apple Pay 前端组件/JS SDK（Direct API、AED 交易），以处理 Apple Pay 按钮、商户验证与 token 生成；草稿已交付，未确认已发送。草稿用 PayTabs profile ID 106600，主题前缀为 "106600-DEEPLINK SOFTWARE DEVELOPMENT - PCI DSS SAQ D requirement on PT2 Own Form - Apple Pay Frontend Component Request"。〔引用：`memory/agents/muse/2026-11-30.md`〕

## 2026-11-30 给客户的表述（已优化定版，中英）

- (2026-11-30，Muse) 给客户的表述已优化定版（中英）：前端用 Apple 官方标准方案而非 PayTabs 私有组件、按 Apple 规范实现按钮/商户验证/token 后交 PayTabs 扣款；若用 PayTabs 托管页则该流程已由 PayTabs 集成、无需另行开发。〔引用：`memory/agents/muse/2026-11-30.md`〕

## 2026-12-01 SAQ D 定稿表述 + 控制台限制

- (2026-12-01，Muse) HAIPAY 自建收银台经 PayTabs Direct API 接 Apple Pay：用户授权后 Apple 生成加密 Token，前端拿到后经后端传给 PayTabs 解密扣款；PayTabs 只给收 Token 接口，前端组件须按 Apple 标准自建；Own Form 最低须 PCI DSS SAQ D，卡号经自有服务器转发、不存不记日志。用户 2026-12-01 确认该表述无误。〔引用：`memory/agents/muse/2026-12-01.md`〕
- (2026-12-01，Muse) PayTabs 控制台不能自助改 PCI 级别或 IP 白名单：SAQ D 不是控制台开关（须完成问卷、季度 ASV 扫描、提交 Attestation of Compliance）；降级须改集成方式（托管页或 Managed Form）；改白名单出口 IP 须经 account manager 或 customercare@paytabs.com。〔引用：同上〕

## 2026-12-01 托管 Apple Pay 路线

- (2026-12-01，Muse) 后端调 `/payment/request` 只传订单信息（不传 apple_pay_token 与卡号），PayTabs 返回 redirect_url，用户跳到 PayTabs 支付页、Apple Pay 按钮出现，PayTabs 处理商户验证、token 捕获、解密与扣款；付完跳回 return_url、后端经 Callback/IPN 获知；须先在 PayTabs profile 启用 Apple Pay，可传 `"payment_methods": ["applepay"]` 只显示 Apple Pay；仅 Safari + Apple 设备可用，iFrame 模式不支持。〔引用：`memory/agents/muse/2026-12-01.md`〕

## 2026-12-01 IP 白名单邮件与工单 337113（ASV 扫描，未定）

- (2026-12-01，Muse) IP 白名单邮件草稿已交付（用户索取、未确认已发送）：请 PayTabs 把 HAIPAY 服务器出口 IP 8.212.61.52 加白（profile 106600，DEEPLINK SOFTWARE DEVELOPMENT），只新增、不删已有白名单 IP，并请教 SAQ D 合规流程。〔引用：`memory/agents/muse/2026-12-01.md`〕
- (2026-12-01，Muse) 工单 337113：客服 Bassel Alsayegh 要求提供出口 IP 8.212.61.52 的扫描文件后才给加白；工单标记 pending，48 小时无回复自动关闭。截图无时间戳，按用户 2026-12-01 16:35（北京时间）发截图估算，48 小时最晚约至 2026-12-03 16:35，实际可能更早。术语更正：邮件里写的是「AVS」，PCI 正式说法是 ASV（Approved Scanning Vendor，PCI SSC 认可的扫描厂商）；必须用上榜 ASV 出的通过报告，自己用免费工具扫的不算。原因：该 IP 加白后即进入 Own Form 收卡的 PCI 范围，PayTabs 需先确认该服务器干净、合规。〔引用：同上〕
- (2026-12-01，Muse) ASV 价格核实（2026-12-01 网页检索）：Clone Systems（PCI SSC 认可 ASV）公开价 185 美元/年/1 个 IP，包季度扫描、免费重扫与 Attestation of Scan Compliance，当天可开始扫；转售渠道 pcicompliance.com Starter 149 美元/年/1 个 IP，扫描同样由 Clone Systems 执行、含 4 次季度扫描与无限重扫，付款前须在 PCI SSC 的 ASV 名单上核对执行方确为 Clone Systems；对比 SecurityMetrics 单独扫描约 150 美元/年/目标，Qualys 第三方报价约 995 美元/IP/年。服务器干净约 1–2 天可出通过报告，扫出高危漏洞需先修再重扫。〔引用：同上〕
- (2026-12-01，Muse) 保活邮件草稿已备好并于 2026-12-01 18:39 左右交付用户确认（尚未发送给 PayTabs，待用户点头）：Subject「Re: Ticket 337113 – ASV Scan for IP 8.212.61.52 (Profile 106600)」，正文称正在经 PCI SSC 认可 ASV 安排扫描、通过报告就绪即发，并请 PayTabs 确认两点——单 IP 通过报告是否足以加白、此次加白适用于测试 profile、生产 profile 还是两者，同时重申只新增该 IP、不删除已有白名单 IP。注意：回信能重置 48 小时倒计时只是按工单常规理解，PayTabs 未明文承诺，不得当作保证。截至 19:45 用户仍未回复保活邮件的选项，ASV 厂商未定、未下单付款。用户同日向内部人员询问：之前申请 PayTabs PCI 时有没有填过生产端出口 IP、测试环境 PCI 模式下发现有 IP 限制；尚无内部答复记录；8.212.61.52 究竟是测试还是生产出口 IP、公司此前用过哪家 ASV，均未确认（续费可能比新开便宜）。〔引用：同上〕

## 2026-12-02 工单 337113 第二次提醒（未定）
- (2026-12-02，Muse) 第二次提醒已于 2026-12-02 11:31 投递（第一次为 2026-12-01 18:39）：48 小时无回复自动关闭的截止推算为 2026-12-03 16:35（北京时间），2026-12-02 被定为最后一个能完整行动的工作日。本次未重贴保活邮件全文，只重复了主题「Re: Ticket 337113 – ASV Scan for IP 8.212.61.52 (Profile 106600)」，并附选项（就按这个发给 PayTabs / 先改一下再发 / 我自己处理）。截至本次记录，用户仍未确认保活邮件已发送、ASV 厂商未定、未见下单记录；两个待确认问题仍悬置：8.212.61.52 是测试还是生产出口 IP、公司此前用过哪家 ASV。不得假设用户已私下处理。判断（助理口径，非 PayTabs 承诺）：干净服务器出通过报告也要 1–2 天，即使 12-02 下单，通过报告也很可能赶不上 12-03 16:35；保活回信是唯一还来得及的动作，回信可能重置 48 小时倒计时但 PayTabs 未明文承诺。〔引用：`memory/agents/muse/2026-12-02.md`〕

## 2026-12-03 工单 337113 用户自理决定（已关闭）
- (2026-12-03，Muse) 工单 337113 于 2026-12-03 到期：按 48 小时自动关单算最晚当天 16:35（北京时间），实际可能更早；2026-12-03 10:46 提醒时还剩不到 6 小时，保活邮件草稿已备好可发，ASV 扫描报告需 1-2 天、肯定赶不上当天截止。用户明确回复「我自己处理，不用发」：决定自己处理工单、助理不用发保活邮件。助理未发送该邮件，此前悬置的「是否代发保活邮件」决定已关闭，后续不要再就此催发；工单后续处理由用户本人负责。〔引用：`memory/agents/muse/2026-12-03.md`〕
- (2026-12-03，Muse) 截至本日记，工单是否已关单、用户是否已自行发保活或下单 ASV 扫描，均无记录；ASV 厂商选择与 8.212.61.52 是测试还是生产出口 IP 仍悬置。〔引用：同上〕

## 2026-12-22 SAQ/ASV 已通过、加白邮件扩围（Muse）

- (2026-12-22，Muse) 用户说 PayTabs PCI 合规中 SAQ D 问卷与 ASV 扫描均已填写并申请通过（取代此前 ASV 厂商未定、SAQ 未完成的状态），但 Direct API 自有表单下单仍报需至少 SAQ D 认证；已帮他拟英文邮件，请 PayTabs 渠道侧确认认证绑定、开通 Own Form 收款，并申请加白出口 IP 共六个（五生产、一测试，含当日补充的四个生产 IP；具体地址为基础设施信息，不入公开仓库）。ELB 入口与域名只作参考、不申请加白。邮件是否已发送未确认。〔引用：`memory/agents/muse/2026-12-22.md`〕

## 2026-12-25 PayTabs 回复索要 PCI/ASV 文件（Muse）

- (2026-12-25，Muse) 用户发来 PayTabs 回复截图请助理翻译：PayTabs 要求提供与邮件所报 IP 相关的 PCI 证书和 ASV 扫描文件，工单暂标记为 pending，48 小时无活动将自动关闭；此前「加白邮件是否已发送」更新为 PayTabs 已回复。用户是否已回复并附上文件未确认。回复文件须对应申请加白的 NAT 出口 IP，ELB 入口与域名只作参考、不申请加白；ASV 实际覆盖范围未核实、不得断言。〔引用：`memory/agents/muse/2026-12-25.md`〕

## 2026-12-26 更正：PCI/ASV 文件对应 NAT 出口 IP（Muse）

- (2026-12-26，Muse) 助理在 WhatsApp 更正 12-25 翻译时的说法：PayTabs 索要的 PCI 证书和 ASV 扫描文件应对应邮件中申请加白的六个 NAT 出口 IP（五生产、一测试，具体地址不入公开仓库），不是 ELB 入口 IP；入口地址与域名仅作参考、不申请加白。ASV 报告实际覆盖哪些 IP 仍未核实、不得断言，用户是否已回复并附上文件仍未确认。〔引用：`memory/agents/muse/2026-12-26.md`〕
