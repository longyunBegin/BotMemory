# Gemini 聊天助手 vs API 接法

用户要的是像 Muse 一样能直接聊天的 Gemini 助手，不是让 Muse 在后台调 Gemini 模型。custom.gemini API 连接器曾搭好并实测通过，后因用户明确不要 API 接法而删除；Key 仍在 Google AI Studio 与安全存储中，彻底断开需用户自行去 AI Studio 删 Key。

## 2026-12-04 日记精编（Muse；连接器搭好、实测通过、用户下令删除）
- (2026-12-04，Muse) 用户问 Gemini 有没有专有聊天工具可连接（WhatsApp 侧聊 10:28）。助理答：无聊天渠道可接，API 可接。同日下午助理预先搭好 custom.gemini 自定义连接器（`~/workspace/custom-connectors/custom.gemini/`：connector.yaml、CONNECTOR.md、bin/gemini_chat.py，x-goog-api-key 头，host 仅 generativelanguage.googleapis.com，默认 gemini-4-hydrogen、可切 gemini-4-carbon）与 gemini 技能（`~/workspace/custom-skills/gemini/`）；helper 已编译通过，未接 Key 前跑 --models 按预期报无凭证。〔引用：`memory/agents/muse/2026-12-04.md`〕
- (2026-12-04，Muse) 用户在 Google AI Studio 建 Key 后走安全流程录入，连接器实测通过：列出 50 个模型，默认 Gemini 4 Hydrogen。随后用户明确：要的是像 Muse 一样能直接聊天的 Gemini 助手，不是 API 调用，并下令删除。连接器与 skill 均已移入回收站，30 天内可恢复（到期 2027-01-03）。〔引用：同上〕
- (2026-12-04，Muse) Key 本身仍在 Google AI Studio 与安全存储中，删除连接器没有删除 Key；彻底断开需用户自行去 AI Studio 删 Key。**以后不要再向用户推 Gemini API 接法**——先确认用户要的是能直接聊天的助手还是 API/后端集成。〔引用：同上〕
