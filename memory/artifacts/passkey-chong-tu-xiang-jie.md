# Passkey 冲突详解

- slug：`passkey-chong-tu-xiang-jie`
- 名称：Passkey 冲突详解
- kind：web_static
- 创建日：2026-12-01
- 最后更新：2026-12-01
- 当前版本：v1
- 最后编辑者：Muse

## 当前状态

用户 Passkey 功能在 Windows 上 PIN 开启后 Google Passkey 弹不出来的冲突详解：用户本机单变量实测（关 PIN 能弹、开 PIN 不弹，仅部分电脑）、用户截图逐项读数、机制流程、三类存法对照（Windows Hello 设备绑定 / Google Password Manager 云同步 / 第三方插件管理器）、用户侧变通 U1–U11、开发者参数表与本地检查清单；内容分开标注。核心结论：该精确现象无官方文档或 Chromium Bug 直接证实（Yubico 记载方向相反），不得定性为已确认 bug；中文一手来源未发现。

## 变更记录

- 2026-12-01，Muse，v1 新建：用户要求详细了解该冲突；内容如上，基于深度调研报告。构建方审计 pass（无控制台错误、手机端无横向溢出、目录导航实测可达第 7 节）。详见 memory/agents/muse/artifact-passkey-chong-tu-xiang-jie-2026-12-01.md。
