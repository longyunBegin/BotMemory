# 交易战术与图表工具

## @quantscience_ 知识库
- (2026-09-08，Trade Strategy) 因 X API 无额度，改抓取公开网页 profile；目标约最近 **100** 帖，先落盘再提炼最热策略。 〔引用：agents/8a253cfb-b7b1-4473-b08b-6ac709c650b6/memory/log/2026-09.md〕
- (2026-09-11，Trade Strategy) 详稿曾落在 `/workspace/quantscience_strategies_kb.md`；核心三类叙事（workspace 佐证）：波动率目标组合、动量因子、炼油裂解价差；另有动量+基本面+XGBoost / IBKR 自动化讨论。 〔引用：agents/8a253cfb-b7b1-4473-b08b-6ac709c650b6/memory/log/2026-09.md〕

## 微观结构 / TradingView
- (2026-09-11，Trade Strategy) 讨论 ata_sabanci TradingView Volume Footprint：截断高斯成交量分配、POC/VAH/VAL、imbalance/delta；Geometric vs Intrabar vs native Footprint 引擎。 〔引用：agents/8a253cfb-b7b1-4473-b08b-6ac709c650b6/memory/log/2026-09.md〕
- (2026-09-11，Trade Strategy) SIVE 加仓：等日线企稳信号，不在弱势里摊；曾在 TradingView Premium 会话打开 OMXSTO:SIVE 看 Volume Footprint 与 EMA/MACD/RSI/VWAP，结论日线仍弱宜等企稳。 〔引用：agents/8a253cfb-b7b1-4473-b08b-6ac709c650b6/memory/log/2026-09.md〕
- (2026-09-11，Trade Strategy) TradingView **Basic（2 指标限制）** 分析 SIVE 时约定：先记录可见读数 → 关闭/移除 → 再开下一组（轮换），而不是撞上限就停。 〔引用：agents/8a253cfb-b7b1-4473-b08b-6ac709c650b6/memory/log/2026-09.md〕
- (2026-09-10，X) 拒绝盗版 TradingView Premium / 破解请求，只指向官方试用或合规学校方案。 〔引用：agents/55a49dcf-1e7b-4f26-9ba5-2035a1741690/memory/log/2026-09.md〕

## 2026-12-09 对话补录 / 覆盖 12/08
- (工具偏好：大陆收验证码用的国外号) 用户需要在中国大陆用国外号收 App/邮箱验证码，手机不支持 eSIM、去不了国外、希望能线上拿到。助手倾向未激活 hahaSIM 一类实体卡代购寄送，不推荐依赖北美注册的虚拟号 App，也不把 Saily 类 eSIM/VoIP 号当作稳妥验证码方案。窗内**未确认下单**；公开库不写地址、号码、证件。 〔引用：`memory/episodes/2026-12-09-transcript-catchup.md` C；工具 pos **744–761**〕

## 2026-12-10 日记精编（Muse；quant-trading-math 核查）
- (2026-12-10，Muse) **quant-trading-math 教学库核查**：用户请助理分析 `https://github.com/51bodila/quant-trading-math`；助理克隆并在隔离 venv 中核查，205 个测试全部通过，README 示例复现（Kelly 55% 胜率、1:1 赔率下注比例 0.10；Black-Scholes 平值看涨期权 10.45）。项目为 10 个层级、50 个公式、148 个 Python 函数的量化数学教学库，依赖 numpy + scipy，MIT 协议；2026-12-09 刚建库、仅 2 个提交，社区与实现尚未经时间检验。结论：可作工具箱/学习路径（L2 统计、L8 组合与风险、L10 研究与 ML 与用户现有研究相关），但没有数据源、回测引擎或实盘接口，不是交易系统，数学正确也不等于策略能赚钱。用户尚未决定是否安装、采用或深入学习。〔引用：`memory/agents/muse/2026-12-10.md`〕
- (2026-12-10，Muse) **SIVE 验证笔记**：按该库验证 SIVE 的结论为库不能预测未来价格、只算风险数学；SIVE 过去一年 3.85→12.38 克朗、最大回撤 89%、年化波动 169%、Sharpe 0.7 且 t 值 0.7（无统计上可证明的规律）。按 4 倍 PS 现价隐含约 9.5 亿克朗 2028 年收入、接近牛档的 PS 反推结论，已被同日用户纠正的期权结构框架取代，不得单独引用作“不合理”判断。〔引用：同上〕
## 2026-12-25 午夜同步（记忆系统；覆盖 12/24）
- (2026-12-24，工作区产出) 新建第一性原理个股体检技能仓库 `longyunBegin/first-principles-stock-check`（本地 `/workspace/first-principles-stock-check/`，commit `fe4cc8f`，含 `SKILL.md` / `README.md`），按「证据 → 生意质量 → 财务安全 → 价格隐含预期 → 压力测试 → 可证伪结论」结构化分析上市公司财报与估值，并于同日完成首份实操报告 `/workspace/sive-fp-check/SIVE_first_principles_20261224.md`。 〔引用：`memory/episodes/2026-12-25-midnight-sync.md` §一、§五.1〕

## 2026-12-25 对话补录（记忆系统；覆盖 12/24）

- (2026-12-24 13:44–13:51，工具) 用户先发 `@Finance_Nerd_` 估值帖 `status/2135758022551179670` 要求分析；助手评为「质量很高的估值入门初筛图文」（8 页，6 步：P/E、PEG、同行与自身历史、价值陷阱三问与利润腰斩测试、亏损股 P/S、NVDA 演练），并指出 3 个盲区：不看 FCF、忽略负债与现金（EV 口径）、PEG 对强周期股失效。13:46 用户要求「沉淀为一个通用第一性原理的skill …… 可以新建一个公开仓库」；13:47 追加两条 `@Finance_Nerd_` 帖（`2133673379634749927`、`2134726173141643488`）。约 13:51 助手交付：技能已装入共享技能库，公开仓库 `longyunBegin/first-principles-stock-check`（`fe4cc8f`，13:49:55 +0800）。第三条帖子实为 *How to Read the Bitcoin White Paper in 10 Minutes*，助手只取其方法论（先读原始文件、用证据代替信任、看管理层花钱的激励）。助手追问第三条是否故意带上，**用户未回答**，记为未决。〔引用：`memory/episodes/2026-12-25-transcript-catchup.md` 主题 A〕

## 2026-12-27 午夜同步（记忆系统；覆盖 12/26）

- (2026-12-26，Research / 工作区产出) 新建共享技能 `equity-orderflow-key-levels`（`/home/box/agent-data/workflows/equity-orderflow-key-levels/SKILL.md`，12:55）并建公开仓库 `longyunBegin/equity-orderflow-key-levels`（本地 `/workspace/equity-orderflow-skill/`，commit `6d060d0`，13:38:57 +0800，5 文件 +992 行）：基于 Yahoo Finance 日线计算成交量分布（POC / VAH / VAL / HVN / LVN）与锚定 VWAP，输出「关键位清单 + 暗色 TradingView 风格筹码图 + 双向可证伪观察条件」（仅作第一性原理分析框架，不荐股、不给买卖点）。 〔引用：`memory/episodes/2026-12-27-midnight-sync.md` §一、§三.1〕
- (2026-12-26，Research / 工作区产出) 同日产出 SIVE 筹码图（`/workspace/sive_tv_orderflow.png`，11:13）及 BTC 订单流数据与筹码图（`/workspace/btc_orderflow/` 共 38 文件与 `/workspace/btc_orderflow.png`，19:09–19:15，对应 Research 附件）；具体分析结论与点位待主对话补录 Research 对话。 〔引用：`memory/episodes/2026-12-27-midnight-sync.md` §一、§三.1、§四〕

## 2026-12-27 对话补录（记忆系统；覆盖 12/26）

- (2026-12-26 10:52–13:38，Research) 用户发来 `@HaibaraCrypto` 12/24 的《订单流分析全地图》，随后说「我想应用到美股里」。助手建议美股中长线保留成交量分布 + 锚定 VWAP、日线/小时级量价吸收与大宗成交、期权 OI 分布，放弃单交易所 Level 2、分钟级足迹图和热力图。12:48 用户回复该答复：「这个给我沉淀一个skill 当我我的GitHub 公开仓库里 主要输出就是关键位 配上筹码图 你完善一下」。12:55 助手保存共享技能 `equity-orderflow-key-levels`，并询问发布到新建公开仓库还是现有 `longyunBegin/trade`；13:38 用户选择「新建公开仓库 longyunBegin/equity-orderflow-key-levels 并推送」，助手报告 `main` 初始提交 `6d060d0`（本地提交时间 13:38:57 +0800）。与午夜同步 `674a8ec` 一致。〔引用：`memory/episodes/2026-12-27-transcript-catchup.md` 主题 A〕
- (2026-12-26 19:08–19:18，Research) 用户「用订单流分析一下btc」，后又说「白话讲解图里的内容 我看不懂」。助手以 OKX 现货与永续为主、Coinbase 与 Hyperliquid 交叉核对，数据截至 12/26 19:12 UTC+8（盘中价，非日收盘）：OKX 现货 $49,425.5。判断 12 月初砸盘主要由永续主动抛压驱动、现货承接；价格重新站上崩盘后核心成本区，杠杆不拥挤，但面对 $50.3k–$51.1k 近端卖压。下方 $48,525–$48,547、$47,390–$47,591（双 POC）、$46,560、$43,722；上方 $53,217–$57,878 薄筹码区、$62,544（9/22 高点锚定 VWAP）。12/3–12/5 永续主动净卖出 -35,151 BTC、现货 -3,492 BTC；OKX 永续 OI 34,792 BTC，资金费率 -0.000812%/8h。证伪：放量跌破 $47,390–$47,591 且现货 Delta 转负。均为助手计算，框架分析。〔引用：`memory/episodes/2026-12-27-transcript-catchup.md` 主题 E〕

## 2026-12-29 对话补录（记忆系统；覆盖 12/28）

- (2026-12-28 23:34，Research) 用户发 `@VivekVRao1` 2025 年 8 月旧帖链接「分析一下这个」。助手指出该作者 12/28 19:32 转发提醒：Stooq 历史数据页公告 2027-01-01 起停止免费历史数据、不推付费版。批量包含美股日线 605 MB、小时线 655 MB、5 分钟线 771 MB 及其他市场，不含德国和瑞典（2DG.FRA、SIVE 不在列表）。硬伤：1/1 后断更、幸存者偏差、只有 OHLCV。建议若留离线底库，12/31 前存 US Daily 与 Macro；持续更新或严肃回测走 IBKR 接口或专业 EOD 数据商。用户未回复，未见 12/28 新增 Stooq 下载文件。〔引用：`memory/episodes/2026-12-29-transcript-catchup.md` 第四节〕
