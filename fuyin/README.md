# 福音 App 服务器同步（szxfuyin.com）

创始人 Song Fuyin 官方同步目录。福音APK（com.songfuyin.fuyin）与网页版通过官网域名下行同步：

- `daily.json` — 每日10分类视频清单（标题/分类/作者/语言/playUrl站内直链/pageUrl原平台链接/日期）。每天早上由官方运营更新，不重复，中文或英文配中文字幕；第三方平台只给原链接，保留署名水印，不下载不去水印。
- `announcements.json` — 官方公告同步。
- `version.json` — APK最新版本与更新说明，App启动自动检查。

说明：静态站只能下行同步内容，不能保存账号。账号/评论/客服云端同步需后端API（Supabase方案已备，待开通后接入）。官网现有页面不受本目录影响。
