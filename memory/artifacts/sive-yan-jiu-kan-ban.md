# SIVE 研究看板

- slug：`sive-yan-jiu-kan-ban`
- 名称：SIVE 研究看板
- kind：web_static
- 创建日：2026-11-15
- 最后更新：2026-12-12
- 当前版本：v34
- 最后编辑者：Muse

## 当前状态

收入模型三档总表与柱状图（集团 2026E 熊/基/牛 204/226/248、2027E 220/355/550、2028E 310/590/985，单位 SEK m；基线分部光子 69/145/330、无线 157/210/260）+ 分部拆解可切换情景（LiDAR、Jabil、CPO/ELS、NRE、ALL.SPACE、Tachyon 逐年计入）+ 盈亏平衡、现金跑道、格拉斯哥产能检验、Q2 2026 已验证基数；客户线六张状态卡（LiDAR、Jabil、Ayar、ALL.SPACE、Tachyon、SemiNex/GF/POET），区分「带金额订单」与「合作公告」；验证记录区（NINGI 做空报告核查、ImportYeti 海运复核及口径局限、瑞典官方无公司级贸易数据、年报 Note 6 分地区收入与 Ayar 42.2m 条件推算、CHIPS 拨款交叉核对、内部人买入、四条模型纠错日志、未核实清单）；末尾验证点清单（Q3 报告已发布并记录结论，下一验证点为 2027-02-25 Q4 报告）与敏感假设/证伪条件。数据截止 2026-12-11（最新价 12.72 SEK，较前收 12.94 跌 1.70%，日内开 12.36/高 12.72/低 11.91，成交量 6,434,577 股；12-10 收盘价 12.94 SEK、跌 1.75%；Q3 报告已于 11 月 30 日 18:00 CET 发布：净收入 30.8M 克朗、同比 -67%，产品收入占比 68%，现金 631.1M 克朗，管线 16 亿美元，LiDAR 180 万美元量产订单，Q4 拐点重申，前三季累计 146.4M、2026E 基线 226M 需 Q4 约 80M；FI 做空登记具名五家合计 4.52% 不变（GSA 1.73%@12-08、Arrowstreet 1.01%@12-08、Millennium International 0.69%@12-07、Cubist 0.50%@12-07、AQR 0.59%@10-06）；总量待核实：FI 总览表 12-11 显示 8.87%（持仓日 12-09）与发行人页快照 9.22% 并存，上一记录 9.16% 暂保留；午夜同步另读 FI 8.82%（持仓日 12/10，Arrowstreet 1.11%、Cubist 跌出具名线），待明日直读核对；Redeye 12-02 发布 Q3 点评，下调 2026–2028 年盈利预测，目标价/公允价值由 7.40 降至 7.20 SEK（ad-hoc-news.de 二级转述，未见原文）；Ayar×联发科 12-02 在台积电 COUPE 平台流片，未点名激光供应商；公司再次修正财报数据；12-01 DI 评论文章批评管理层在重述问题上的透明度（作者观点，未见 FI 立案）；Section 301 后续：11-26 中国商务部表态坚决反对、保留采取必要措施的权利，书面意见截至 2027-01-05、听证会自 2027-01-25 起）；公司 11 月 16 日公告成立 2027 年股东大会提名委员会（例行治理事项）；Serenity 12-09 发帖（低功率激光器需求或超预期，分析师观点）；美联储 12-09 加息 25bp 至 4.00–4.25%；标普 500 于 12-11 涨 0.28% 至 7,066.17（12-10 跌 2.0% 至 7,108.92），纳指 12-11 涨 1.09%；11 月 CPI 符合预期，美联储 12-09 加息 25bp 至 4.00–4.25% 后 1 月再加息概率约 80%（一源转述，未核实）；验证记录补入 WT Microelectronics 全球分销协议（2026-11-11 公告）；未核实项在页面上单独标注。光子线 2026-11-23 起按 0–8 层供应链重画（Sivers 第 4 层 ELS 争议卡点，第 7 层 InP 衬底为真卡点、涨价利空，验证走 3→4→5：认证、格拉斯哥爬坡、毛利率自 Q2 -36.6% 回升）；Jabil 线 2026-12-03 日间补记 CWDM4 与 NPO 探索（电话会口径、探索阶段、非订单，官方 Q3 新闻稿未提）；Jabil 1.6T 光模块 beta builds 目标 12 月完成、认证 2027 年 Q1 开始、首批生产订单预计 2027 年 Q2 末（electronicsbrief 转述 11 月项目更新，待核实公司原文）；真机视觉验收待用户在 Mac 上确认。v2 起分部拆解的光子/无线驱动表改为静态预渲染（首屏不依赖脚本填充）；v3 起图表颜色改走 CSS 类（修复 iPhone WebKit 不解析 SVG presentation attribute 里 var() 的问题）；v4 起底色与文字、图表颜色全部加字面色兜底（修复 Mac 端 WebView 文档未绘制导致的面板空白）。

## 变更记录

- 2026-11-15，Muse，v1 新建：用户要求建 SIVE 研究看板（研究看板选项）；内容如上。构建审计通过（无控制台错误、无破损资源、手机端零横向溢出，情景切换按钮经点击探针验证生效）。
- 2026-11-15，Muse，v1 → v2 修复重发：用户反馈看板打不开；排查为已发布构建快照/客户端打开层故障（源码与已部署文件无损坏），重新构建发布替换旧快照；分部拆解驱动表改为静态预渲染，内容不变。
- 2026-11-15，Muse，v2 → v3 深层修复：v2 后用户端仍打不开，定位到 iPhone WebKit 差异——图表 22 处 SVG 颜色用 fill/stroke="var(--…)" 写法，WebKit 不解析 presentation attribute 里的 var()；另修一处旧 WebKit 会整条丢弃的 :not() 选择器列表；脚本加空值守卫与 try/catch。内容、数据、布局未改动。
- 2026-11-15，Muse，v3 → v4 Mac 面板空白修复：用户反馈 Mac 端打开看板面板一片空白；诊断为 Mac WebView 里文档根本没有绘制（截图右侧是宿主 App 空状态径向渐变底色、非页面深色背景），属加载失败而非渲染错误；底色与文字、图表颜色全部加字面色兜底（字面色在前、var() 在后），正常引擎视觉零变化；同时重新构建发布全新快照替换旧缓存。内容、数据、脚本逻辑未动。若 Mac 上仍纯黑，剩余嫌疑在客户端侧（Clash Verge 规则代理可能拦截/误路由看板网关域名，或 App 缓存了旧构建的失败加载），待用户关代理/换网络或重启 App 后复测。
- 2026-11-16，Muse，v4 → v5 每日刷新：最新价 14.30 SEK（11-13 收盘，−10.29%），数据截至改为 2026-11-13；新增 11-13 板块普跌说明（费城半导体指数跌约 6%，Q3 日期 2026-11-26 未变）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-16.md。
- 2026-11-17，Muse，v5 → v6 每日刷新：最新价 13.97 SEK（11-16 收盘，−2.31%）；新增提名委员会公告（11-16，例行治理事项）与 11-16 板块普跌说明；同版修正页脚数据截至日与页首统一为 2026-11-16。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-17.md。
- 2026-11-18，Muse，v6 → v7 每日刷新：最新价 13.51 SEK（11-17 收盘，−3.29%）；新增英伟达盘后 Q3 财报超预期与 Q4 指引上调（板块情绪）；验证记录补入 WT Microelectronics 全球分销协议（2026-11-11 公告，建板时漏记）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-18.md。
- 2026-11-19，Muse，v7 → v8 每日刷新：最新价 13.36 SEK（11-18 收盘，−1.11%）；新增英伟达财报后股价收跌 2.89%、美联储 10 月纪要偏鹰、Anthropic IPO 定价 $83/股（11-19 以 ANT 上市）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-19.md。
- 2026-11-20，Muse，v8 → v9 每日刷新：最新价 13.69 SEK（11-19 收盘，+2.47%）；新增英伟达再跌 3.30% 至 $145.98（六连跌）与 Anthropic 上市首日收 $97.17。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-20.md。
- 2026-11-21，Muse，v9 → v10 每日刷新：最新价 11.41 SEK（11-20 收盘，−16.65%）；Q3 报告改期至 11 月 30 日；新增市场暴跌背景、Millennium 做空披露（待核实）与 Seeking Alpha Sell 评级（第三方观点）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-21.md。
- 2026-11-23，Muse，v10 → v11 结构改版：光子线按 Serenity 卡点框架重画为 0–8 层供应链（Sivers 第 4 层 ELS 争议卡点，第 7 层 InP 衬底为真卡点、涨价利空，验证走 3→4→5）；原「光子 = 增长」表述替换。用户点头安装，构建方报告成功；价格与收入模型数字未动；真机视觉验收待用户确认。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-23.md。
- 2026-11-24，Muse，v11 → v12 每日刷新：最新价 13.53 SEK（11-23 收盘，+18.58%）；新增英伟达恢复黄仁勋 CEO 职务带动板块普涨一条。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-24.md。
- 2026-11-25，Muse，v12 → v13 每日刷新：最新价 11.78 SEK（11-24 收盘，-12.93%）；新增周二反弹回吐背景一条；FI 做空登记更新为总量 7.38%（主编辑先写缓存旧值 7.18%，直读 FI 官网后二次修正）；LiDAR 生产订单传闻与 Sell 评级未核实、不入库。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-25.md。
- 2026-11-26，Muse，v13 → v14 每日刷新：最新价 11.02 SEK（11-25 收盘，-6.45%）；新增 Section 301 关税提案背景一条；FI 做空登记更新为总量 7.13%（新增 Millennium Capital (DIFC) 0.53%）；ad-hoc 二手文章无新增事实、不入库。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-26.md。
- 2026-11-27，Muse，v14 → v15 每日刷新：最新价 12.10 SEK（11-26 收盘，+9.80%）；FI 做空登记更新为总量 7.29%（GSA 1.35%、Arrowstreet 0.82%、Millennium International 0.73% 均上调）；新增 Section 301 后续（中方 11-26 表态）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-27.md。
- 2026-11-28，Muse，v15 → v16 每日刷新：最新价 12.42 SEK（11-27 收盘，+2.64%）；FI 做空登记更新为总量 7.41%（GSA 1.42%、Millennium International 0.80% 均于 11-26 上调）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-11-28.md。
- 2026-12-01，Muse，v16 → v17 每日刷新 + Q3 财报：最新价 12.56 SEK（11-30 收盘，+1.13%）；Q3 净收入 30.8M 克朗、同比 -67%，产品收入占比 68%，现金 631.1M 克朗，管线 16 亿美元，LiDAR 180 万美元量产订单，Q4 拐点重申，前三季累计 146.4M、2026E 基线 226M 需 Q4 约 80M；FI 做空登记更新为总量 7.62%（Millennium International 0.91% 于 11-27 上调）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-01.md。
- 2026-12-02，Muse，v17 → v18 每日刷新：最新价 13.34 SEK（12-01 收盘，+6.21%，成交量约翻倍）；Q3 报告发布后首个完整交易日；FI 做空登记更新为总量 8.01%（11-30 仓位：Arrowstreet 0.90%、GSA 1.50%、Millennium DIFC 0.63% 上调）；验证记录新增 DI 评论文章条目（作者观点，未见 FI 立案）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-02.md。
- 2026-12-03，Muse，v18 → v19 每日刷新：最新价 11.96 SEK（12-02 收盘，-10.08%，单日跌超 10%）；12-01 收盘价按 Finnhub/StockAnalysis 历史表更正为 13.30 SEK；Redeye Q3 点评下调 2026–2028 年盈利预测（目标价未公开）；FI 做空登记更新为总量 8.25%（仓位日 12-01）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-03.md。
- 2026-12-03，Muse，v23 → v24 日间编辑（用户批准）：Jabil 线新增 Jabil 探索 CWDM4 与 NPO 一条，标注电话会口径、探索阶段（非订单），注明官方 Q3 新闻稿未提；CWDM4 为 Sivers 已有产品（FR4 CWDM DFB，400G 可插拔）、NPO 以 200mW 激光器送样；1.6T 时间表与模型数字未动。版本缺口：06:00 刷新只到 v19，本次编辑开始时 live 已是 v23，中间 v20–v23 无变更记录，备查。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-03.md 日间编辑节。
- 2026-12-04，Muse，v24 → v25 每日刷新：最新价 12.24 SEK（12-03 收盘，+2.34%）；FI 做空登记更新为总量 8.79%（仓位日 12-02，未具名桶升至 4.28%）；验证记录新增 Redeye 目标价 7.40→7.20 SEK（二级转述）、Ayar×联发科 COUPE 流片（未点名供应商）、公司再次修正财报数据。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-04.md。
- 2026-12-05，Muse，v25 → v26 每日刷新：最新价 12.61 SEK（12-04 收盘，+3.02%），成交量 19,179,384 股、约为前一日的 2.6 倍；FI 做空登记更新为总量 9.09%（仓位日 12-03；GSA 1.50%→1.61%、Millennium International 0.75%→0.89%，具名合计 4.76%）；公司无新公告。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-05.md。
- 2026-12-05，Muse，v26 → v27 同日纠正：FI 做空登记总量由当日旧快照 8.85% 更正为 9.09%（FI 总表 List updated 12-04 17:47 直读，午夜同步独立直读一致）；页脚刷新条目同步更正。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-05.md 同日纠正节。
- 2026-12-07，Muse，v27 → v28 小幅内容更新：价格与数据截至不变（仍为 12-04 收盘 12.61 SEK）；FI 做空登记总量由 9.09% 升至 9.17%（+0.08pp，发行人页直读；具名五家合计 4.76% 未变，升幅在未具名桶约 4.41%；最新具名仓位日 12-03，总表持仓日已滚到 12-04）。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-07.md。
- 2026-12-08，Muse，v28 → v29 每日刷新：最新价 12.29 SEK（12-07 收盘，-2.54%）；FI 做空登记总量维持 9.17% 不变（总表 List updated 2026-12-07 09:16，最新持仓日仍为 12-04）；Jabil 线补记 beta builds 12 月目标、认证 2027 年 Q1、首批生产订单预计 2027 年 Q2 末（转述，待核实）；公司无新公告。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-08.md。
- 2026-12-08，Muse，v29 → v30 同日纠正：FI 做空登记总量由 9.17% 更正为 8.72%（发行人页直读，List updated 2026-12-07 22:44；早间所用检索缓存为 09:16 旧快照）；具名四家合计 3.85%，DIFC 退出具名表，Millennium International 0.89%→0.75%@12-04；未具名桶约 4.87%。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-08.md 同日纠正节。
- 2026-12-09，Muse，v30 → v31 每日刷新：最新价 12.38 SEK（12-08 收盘，+0.73%）；FI 做空登记总量升至 8.77%（最新持仓日 12-07），Cubist Systematic Strategies 0.50% 新具名，Millennium International 降至 0.69%，具名五家合计 4.29%、未具名桶约 4.48%；公司无新公告。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-09.md。
- 2026-12-10，Muse，v31 → v32 每日刷新：最新价 13.17 SEK（12-09 收盘，+6.38%）；FI 做空登记总量升至 9.12%（GSA 1.73%、Arrowstreet 1.01% 上调，具名五家合计 4.52%）；验证记录新增 Serenity 12-09 低功率激光器观点（分析师观点）与美联储加息 25bp 至 4.00–4.25%；12-09 无公司新公告；同日纠正页脚补「页面版本 v32。」标识。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-10.md。
- 2026-12-11，Muse，v32 → v33 每日刷新：最新价 12.94 SEK（12-10 收盘，-1.75%）；FI 做空登记总量升至 9.16%（+0.04pp，最新持仓日 12-09；具名五家合计 4.52% 未变）；12-10 无公司新公告；新增标普 500 -2.0% 与 11 月 CPI 符合预期一行。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-11.md。
- 2026-12-12，Muse，v33 → v34 每日刷新：最新价 12.72 SEK（12-11 收盘，-1.70%）；FI 做空登记具名五家合计 4.52% 不变，总量口径矛盾（总览表 8.87% vs 发行人页快照 9.22%）未解、上一记录 9.16% 暂保留并标注待核实，午夜同步另读 8.82%（持仓日 12/10）列入明日核对；12-11 无公司新公告。详见 memory/agents/muse/artifact-sive-yan-jiu-kan-ban-2026-12-12.md。
