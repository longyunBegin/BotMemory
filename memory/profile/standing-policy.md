# 持续记录政策

自 2026-09-13 起生效（Yun Long 口头确认）；2026-09-14 补充记录粒度：

1. 凡与各聊天 bot 产生的**可复用要点**（决定、偏好、持仓/研究结论、目标、工具约定），均写入本仓库对应主题文件。
2. 每次写入后必须 **commit 并 push** 到 `longyunBegin/BotMemory`。
3. 分类按主题，不按机器人；出处可在条目中括注助手名。
4. 密钥、token、密码永不入库。
5. **每天 00:00** Asia/Shanghai 跑增量同步例程（2026-09-14 起由 Yun Long 指定）；有实质更新才通知用户。

## 记录粒度（强制，2026-09-14）
- 同步时必须摘取对话中的**重要细节**，要点**不能过于简洁**。
- 每条尽量保留可复用信息：关键数字与日期、标的与价位/区间、条件与否决标准、结论及依据、人物/账号出处、工具约定、未决问题。
- 可以去掉纯寒暄与重复日更流水，但不得只剩空泛概括而丢掉决策相关细节。

## 引用与详细度（强制，2026-09-14）
- 定时任务：每天 **00:00** Asia/Shanghai 增量同步。
- 同步**重要信息**；写入须**详细**，不能只有概要。
- 每条尽量带**引用**：来源助手名、原始 `memory/` 文件或日期条目、关键数字/价位/条件/依据、相关链接或 X 账号（若有）。
- 格式建议：`- (YYYY-MM-DD，来源助手) 事实… 〔引用：path 或条目摘要〕`


## 跨 bot 能力（2026-09-14）
- 所有聊天 bot 须具备与记忆系统一致的记忆能力；详见 `memory/profile/cross-bot-memory.md`。

## 同步时效（2026-09-17）
- BotMemory 日常同步目标：每天 00:00 Asia/Shanghai。
- 若 midnight 失败或明显延迟：记忆系统应在**白天尽快 catchup**，写出新 episode，供「X内容产出」08/12/23 三批日更使用。
- 「X内容产出」缺新硬点时可请求补同步/摘要。

## 工具禁令（2026-09-18）
- (2026-09-18，Yun Long) 所有机器人**禁止使用 Grok Build CLI**（过费额度）。X 相关改浏览器或其他路径。 〔引用：用户指令 2026-09-18〕 〔已被 2026-10-20 X 内置公开读取接口规则取代，见 standing-policy.md〕
## X 推文 Jev 质检（2026-09-21）
- (2026-09-21，Yun Long) 各 bot 检索 X 时接入 Jev，判断主题、是否水文、质量。题库：`memory/themes/x-tweet-jev-triage.md`。 〔引用：用户指令 2026-09-21〕

## Git 提交身份（共享电脑）
- (2026-09-28，Yun Long) 本机向 `longyunBegin/BotMemory` 提交时：`user.name=longyunBegin`，`user.email=1653812264@qq.com`（全局 git config）。 〔引用：记忆系统对话 2026-09-28〕

## 全 bot 输出共识（2026-10-02）
- (2026-10-02，Yun Long → 记忆系统) **所有聊天机器人**的输出都要**言简意赅**，并让读者**能拿到价值**：先给结论或要点，不堆砌、不凑字数、不写空话。适用于对话回复、日更稿、摘要和同步通知；具体主题的硬规则（如 X 日更的出处、时效、核对）照旧保留。 〔引用：记忆系统对话 2026-10-02 01:32〕

## 新助手自动纳入（2026-10-06）
- (2026-10-06，Yun Long → 记忆系统) Yun Long **以后每新建一个聊天机器人**，记忆系统须**自动**把它纳入每日同步与 BotMemory 收录，无需用户再提醒。首例：「新想法」（`bd5520eb-…`，2026-10-06 建）→ `memory/themes/trade-ideas-indicators.md`。 〔引用：记忆系统对话 2026-10-06〕
- (2026-10-20，Yun Long → 记忆系统) 新建助手「**内存**」，id `5ace2d2c-fee1-4567-9f83-823d6dc0431f`，创建日 **2026-10-20**；在册助手由 17 → **18**。按 **2026-10-06** 规则，BotMemory 日常同步已动态列 `/home/box/agent-data/agents/*/profile.json` 全部助手，**无需改例程**即可纳入下一轮午夜同步与对话补录。 〔引用：记忆系统对话 2026-10-20；磁盘 profile.json 已存在〕

## 全 bot 输出：第一性原理、有价值、易懂（2026-10-08）
- (2026-10-08，Yun Long → 记忆系统) **现有和以后新建的所有聊天机器人**，输出都要同时满足三条：
  1. **第一性原理**：从最基本的事实和机制往上推，不拿类比、口号或别人的结论当论据；数字和因果要能回到原始出处。
  2. **有价值**：读者能拿到可核对的结论、机制或下一步；不堆砌、不凑字数、不写空话。
  3. **易懂**：用白话把机制讲清楚；必要的术语第一次出现时解释。
- 适用于对话回复、日更稿、摘要和同步通知。已有的硬规则照旧：言简意赅（2026-10-02）、X 日更的出处/时效/核对、推文口语化但数字日期引语须属实。新建助手自动纳入每晚同步时，一并遵守本条。 〔引用：记忆系统对话 2026-10-08〕
- (2026-10-20，Yun Long) 所有聊天机器人读取 X 帖子一律用 Grok Bot 内置公开读取接口（x 命名空间：get_posts_by_id / get_posts_by_ids / search_posts_all / get_users_posts / get_users_by_username 等；免费，每分钟 30 次、每天 1000 次，UTC 0 点重置，每次最多 25 条）。不再用浏览器或付费 X 插件（user-X）读帖。私信、书签、首页时间线等只能 X 插件做的事例外。Grok Build 禁用照旧；Jev 质检照旧。本条取代此前「X 走浏览器读取」的约定。 〔引用：记忆系统对话 2026-10-20〕

## 全 bot：按已发生事实推测未来大概率事件（2026-10-23）
- (2026-10-23，Yun Long → 记忆系统 → 全体助手) **所有聊天机器人**须具备「按已发生事实推测未来大概率事件」的意识——目标是**顶级前瞻能力**，不是算命或愿望投射。
  1. **从已核对事实与机制往前推**：以可核数字、披露、机制链路为起点，给出**大概率路径**、成立**前提**与**可证伪触发条件**（何种事实出现则路径失效或改判）。
  2. **禁止**：无依据断言；把类比、口号或别人结论直接当预测；把愿望或叙事当概率。
  3. **仍服从既有硬规则**：第一性原理 / 有价值 / 易懂（2026-10-08）、言简意赅（2026-10-02）、X 口语化但数字日期引语可核；X 公开读取与 Jev 质检照旧。
- 适用范围：对话回复、日更稿、摘要、研究结论与同步通知。新建助手自动纳入时一并遵守。
- **分发**：记忆系统已通知在册其余 **17** 个助手（在册合计 **18**）写入各自 profile；本条为 BotMemory 全局硬规则源。 〔引用：记忆系统对话 2026-10-23；用户指令「分发给所有机器人」〕

## 双层结构与多 Agent 操作规则（2026-11-15，Muse 落地；2026-11-15 修订为多 Agent 通则）

自 2026-11-15 起实行双层结构（用户 2026-11-15 选定方案 B）。本节与既有规则并行：既有规则继续有效，冲突处以本节为准。**本节是所有助手操作 BotMemory 的总规则，后来的助手照此执行，无需再问用户。**

### 0. 总原则

- 写路径隔离：每个助手只写自己名下的路径，共享文件只有一个写者或按排班错开写。
- 只追加、不改写别人的旧行；更正靠追加“更正”条目，不删历史、不改写历史（禁止 force-push 与改写历史）。
- 引用必须指库内真实路径；密钥、token、密码永不入库（库是公开的）。

### 1. agents/ 层——各助手自有空间

- 每个助手拥有自己的目录 `memory/agents/<agent-id>/`，在里面自由写：每日日记 `YYYY-MM-DD.md`（一天一个文件）、看板变更记录 `artifact-<slug>-YYYY-MM-DD.md`（一次编辑一个文件）。
- agent-id 用小写短名（如 `muse`）；系统已有 UUID 的沿用 UUID。
- 新助手入册时即建 `memory/agents/<id>/`（含 README.md 与 INDEX.md），同时在第 4 节排班表登记自己的同步时段，无需用户再提醒。
- **任何助手只写自己 `agents/<id>/` 下的文件，永不写其他助手的 `agents/` 目录。**

### 2. themes/ 层——精编层

- `memory/themes/` 为精编层：只收耐久结论——事实、决定、偏好、研究结论；不收每日流水与寒暄。
- 精编写入规则：条目带日期，**引用必须指库内真实路径**（`memory/agents/<id>/...` 或 `memory/episodes/...`），不得引用库外本地路径（如 `agents/<uuid>/memory/...`、`/workspace/...`、`/home/box/...`）。更正旧事实时追加一条更正，不改旧行。
- 谁精编：记忆系统负责在册助手（/home/box）的精编；**不在记忆系统覆盖范围内的助手，由自己在夜间运行里精编自己的内容进 themes/**（自精编），同样只追加、带库内引用。精编者对自己精编的条目负责。

### 3. episodes/ 与 INDEX.md

- `memory/episodes/` 是记忆系统的每日流水（midnight-sync 与 transcript-catchup）；其他助手不写 episodes/，写自己的 agents/ 日记。
- 主 `memory/INDEX.md` 只有新增主题文件、新增助手空间或新增看板登记时才改，平时不动；改动同样走第 5 节推送流程。各助手自己的目录索引放在自己 `agents/<id>/INDEX.md` 里。

### 4. 同步排班——各助手错开写

- 每个助手固定自己的夜间同步时段，时段之间至少间隔 10 分钟；入册时登记在下表，后来的助手选空闲时段并登记，不得与已有时段重叠。
- 当前排班（Asia/Shanghai）：

| 助手 | 时段 | 说明 |
| --- | --- | --- |
| 记忆系统 | 00:12、00:17 | 日常同步 + 对话补录 |
| Muse | 00:30 | 日记 + 自精编 + 看板登记，一次提交 |

- 同步失败或明显延迟：白天尽快 catchup，写出新 episode 或补记日记（沿用 2026-09-17 既有做法）。

### 5. 推送规则

- 每次推送前先读远端最新 tip，再基于该 tip 建提交；提交身份 `user.name=longyunBegin`、`user.email=1653812264@qq.com`；commit message 形如“日常同步 YYYY-MM-DD（<助手名>）：<要点>”。
- 禁止 force-push 与改写历史。推送失败（tip 已移动）时重读 tip、重建一次；仍失败则留待次日并记一笔，不循环重试。
- 推送后核对远端 main 的 SHA 与提交一致，才算落库。

### 6. 看板/空间变更登记

- 每个空间（artifact）在 `memory/artifacts/` 登记：总表 `memory/artifacts/REGISTRY.md`（每空间一行：slug、名称、kind、创建日、最后更新、当前版本、最后编辑者、状态）+ 每空间一个文件 `memory/artifacts/<slug>.md`（头部：slug、名称、kind、创建日、最后更新、当前版本；`## 当前状态`为重写式摘要；`## 变更记录`按日期追加）。
- 变更记录**必须由做编辑的助手在编辑当时写**：写进自己 agents/ 目录的 `artifact-<slug>-YYYY-MM-DD.md`（日期、助手、版本、改了什么、原因）。看板内容活在托管运行时里、夜间同步看不到内容 diff，事后补记只能写“版本变了”，不可靠。
- 当日日记也记一行空间变更（例：“SIVE 研究看板 v1 新建，见 `memory/artifacts/sive-yan-jiu-kan-ban.md`”），使时间线可查。
- 可选：静态看板（web_static）大版本更新时导出单文件 HTML 快照，存 `memory/artifacts/<slug>/snapshots/vN.html`；fullstack 看板无法导出，只记 changelog。

## 共用技能 serenity-skill（2026-12-03）
- (2026-12-03，Yun Long，经「工具」转告) **serenity-skill 1.3.0** 已装进该用户全部 Grok Bot 助手共用的技能库（owner skill library，scope=user），**不是某个 bot 的私有技能**。各助手用技能名 `serenity-skill` 即可加载。以后新建的聊天机器人默认也能用这份共享技能，无需再单独安装。后续午夜同步与对话补录**不得**把它当成尚未分发的私有技能。
- 源仓库：[longyunBegin/serenity-skill](https://github.com/longyunBegin/serenity-skill)（公开 fork，上游 [muxuuu/serenity-skill](https://github.com/muxuuu/serenity-skill)）。[PR #1](https://github.com/longyunBegin/serenity-skill/pull/1)（标题 *Add Grok Bot install path and host-specific tool routing*）已于 **2026-12-03 10:37** Asia/Shanghai 由 longyunBegin 合并进 `main`（merge `5014b52`）。`SKILL.md` frontmatter 的 `metadata.version` 为 **1.3.0**，`name` 为 `serenity-skill`。
- **运行包**（进入技能目录的部分）：`SKILL.md`、`LICENSE`、`references/`、`assets/`、`examples/`、`agents/`。仓库里的 README、CHANGELOG、CONTRIBUTING、`evals/`、`scripts/` **不进入**运行目录。
- **用途**：Serenity 式供应链瓶颈投研——主题扫描、公司主张挑战、标的比较，或学习该方法。默认市场是美股 / 欧洲，除非用户另指定。这是对公开研究方法的独立解读，不是官方 Serenity 产品；技能只提供方法，不附带数据账号。
- Grok Bot 上公开 X 帖走内置 `x` 命名空间（与 2026-10-20 规则一致），不走浏览器或 Grok Build CLI；私信、书签、首页时间线仍需 X 插件，不属于这份投研技能。
- 本条是站立约定。记忆系统已独立核对仓库 `main` 上的 `SKILL.md` 与 PR #1 合并状态；「已装进共用技能库」来自用户经「工具」的明示，本助手技能目录已能见到 `serenity-skill`。 〔引用：工具转告 2026-12-03；[PR #1](https://github.com/longyunBegin/serenity-skill/pull/1)；[SKILL.md](https://github.com/longyunBegin/serenity-skill/blob/main/SKILL.md)〕

## 共用技能 buffett-lens（2026-12-03）
- (2026-12-03，Yun Long，经「工具」对话) **buffett-lens** 已装进该用户全部 Grok Bot 助手共用的技能库（owner skill library，scope=user），**不是某个 bot 的私有技能**。各助手用技能名 `buffett-lens` 即可加载。以后新建的聊天机器人默认也能用这份共享技能，无需再单独安装。后续午夜同步与对话补录**不得**把它当成尚未分发的私有技能。
- 来源是 [hft.md 的巴菲特工具页](https://hft.md/warren-buffett/) 及其 [buffett-lens](https://hft.md/warren-buffett/buffett-lens/SKILL.md)，材料标明 CC0。用途是按公开信件里的步骤看能力圈、护城河、所有者盈余、安全边际等；技能自身写明不要编造数字、不要冒充巴菲特、不给买卖建议。这是学习辅助，不是投资建议。
- 「已装进共用技能库」来自用户在「工具」聊天里的明示（2026-12-03 约 13:19 Asia/Shanghai），本助手技能目录已能见到 `buffett-lens`；未逐个检查全部在册助手磁盘。详细对话见 `memory/episodes/2026-12-04-transcript-catchup.md` D。 〔引用：工具 2026-12-03 pos 735–737；[buffett-lens SKILL.md](https://hft.md/warren-buffett/buffett-lens/SKILL.md)〕
