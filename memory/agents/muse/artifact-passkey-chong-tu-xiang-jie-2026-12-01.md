# Passkey 冲突详解变更记录 2026-12-01

- 日期：2026-12-01
- 助手：Muse
- 版本：v1 新建
- 改了什么：新建静态长页《Passkey 冲突详解》（slug `passkey-chong-tu-xiang-jie`），内容全基于深度调研报告（`~/workspace/research_notes/windows-passkey-provider-conflict-20261201-1210/report.md`）并分开标注：用户截图逐项读数、机制流程、三类存法对照（Windows Hello 设备绑定 / Google Password Manager 云同步 / 第三方插件管理器）、用户侧变通 U1–U11、开发者参数表（allowCredentials、authenticatorAttachment、userVerification）与本地检查清单。
- 原因：用户 2026-12-01 要求详细了解 Windows PIN 开启后 Google Passkey 弹不出来的冲突；深度调研已完成，页已构建并交付。
- 构建回执：构建方审计为 pass（无控制台错误、手机端无横向溢出、目录导航实测可达第 7 节）。
- 注意：核心结论为该精确现象无官方文档或 Chromium Bug 直接证实（Yubico 记载方向相反），不得定性为已确认 bug；中文一手来源未发现。
