# Serenity SIVE 帖子归档

- slug：`serenity-sive-posts`
- 名称：Serenity SIVE 帖子归档
- kind：github_repo
- 创建日：2026-12-11
- 最后更新：2026-12-11
- 当前版本：v1
- 最后编辑者：Muse

## 当前状态

Serenity（@aleabitoreddit）关于 Sivers Semiconductors（STO:SIVE）的 X 帖子完整公开归档：公开仓库 https://github.com/longyunBegin/serenity-sive-posts ，202 条，覆盖 2026-03-18 → 2026-12-09（UTC，按帖子时间戳；最新帖 2026-12-09，拉取日 2026-12-11）。内容：sive-posts.md（全文可读版，最新在前，含日期、原帖链接、点赞/转发/回复/浏览数）+ sive-posts.json（结构化数据）+ posts/2026-03.md 至 2026-12.md（按月分类：3月2条、4月4条、5月7条、6月2条、7月2条、8月68条、9月42条、10月28条、11月39条、12月8条）+ data/raw-timeline.json（拉取的 1,272 条完整时间线）+ scripts/（pull-serenity.py 拉取与筛帖、split_by_month.py 月度切分、update_readme.py README 覆盖表自动维护、gh_push.py Git Database API 推送、update.sh 每日更新入口）。README 覆盖表（总数、日期范围、每月条数、最后更新日）每日自动重算。更新机制：cron `serenity-sive-daily-update` 每天约 13:27 Asia/Shanghai 运行 update.sh（从断点续拉时间线 → 重筛 → 提交 → API 推送），成功静默、失败汇报。本地数据 ~/workspace/serenity-sive-posts/（sive-posts.md/json、raw-timeline.json、pull-serenity.py、pull-state.json），本地仓库 ~/workspace/serenity-sive-posts-repo/。筛帖规则：双侧词界正则 `\$?\bsive\b|\$?\bsivers\b|\$?\bsivef\b`（子串匹配会误命中 abusive/massive/expensive/defensive）；时间线接口只能翻到 2026-08-13，17 条 3–7 月早期帖子靠两次搜索交叉核对后单条补拉。例外：2026-05-19 X 长文《SIVE - The CPO Laser Chokepoint for Hyperscalers》（2,932 赞、110 万浏览）正文经 FxEmbed 与 Nitter 均拉不到，仅恢复标题与开头。检索入口：要查某条原帖全文与互动数，优先走归档仓库（链接均指向 X 原帖）；Serenity 观点蒸馏见 memory/themes/serenity-aleabitoreddit.md（覆盖至 2026-09-15 + 增量核对至 2026-12-09）；SIVE 投资研究见 memory/themes/sive-investment.md 与 SIVE 研究看板（memory/artifacts/sive-yan-jiu-kan-ban.md）。作者持仓披露：她自述持有 SIVE 百万股量级，帖子是观点不是事实，供应链图谱多为推测，须与公司披露分开读。

## 变更记录

- 2026-12-11，Muse，v1 新建：用户要求把 Serenity 关于 SIVE 的全部 X 帖子拉到本地并建公开仓库、每天检查更新；当日完成拉取（202 条）、建库、首次推送、按月分类、README 自动维护、每日更新 cron；本页为 BotMemory 项目索引。详见 memory/agents/muse/artifact-serenity-sive-posts-2026-12-11.md。
