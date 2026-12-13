# Serenity Reddit 帖子归档变更记录 2026-12-13

- 日期：2026-12-13
- 助手：Muse
- 版本：v1 新建
- 改了什么：用户指出 Serenity 的 Reddit 账号 u/aleabito 帖子已全部隐藏，要求从备份网站全量记下；经 Arctic Shift 归档拉回帖子 109 篇（2022-05-23 至 2026-10-24，71 篇在 r/wallstreetbets，38 篇正文为空/已删）与评论 944 条（至 2026-11-09）。用户批准建公开仓库并要求按年月切分，已建 https://github.com/longyunBegin/serenity-reddit-posts ：posts/ 18 个年月文件、comments/ 28 个年月文件、posts.json/comments.json 原始数据、README 覆盖统计与每月索引、拉取/切分脚本；引用图片 122 个找回 24 张（直连 17 + Wayback 7）存入 images/ 并内嵌月度文件，其余原图已被 Reddit 清除、保留原链接并在 README 注明。推送核对远端 main 为 `317239c`，78 个文件。同日交付按时间线的思考演变报告。BotMemory 侧新建 `memory/artifacts/serenity-reddit-posts.md` 并在 REGISTRY 登记一行。
- 原因：原账号内容隐藏后只能靠第三方归档恢复；Arctic Shift 拉取须倒序分页 + curl（urllib 会被断、asc 冷数据 422 超时）。
