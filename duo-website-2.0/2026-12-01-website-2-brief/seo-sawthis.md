以下为 Jie 2026-12-01 晚定的 SawThis SEO 指令，V2 简报 §6 的执行细化，验收标准是 Search Console 不再报 Duplicate without user-selected canonical

---
SawThis SEO 一次做对（Jie 2026-12-01 晚指示）：

背景：Google Search Console 2026-11-29 发警报，getduoready.com 部分页面无法编入索引，原因 Duplicate without user-selected canonical（重复网页，未选定规范网址）。本次 SEO 的验收标准就是：修好它，并且不再触发这封警报。

1. SawThis 分享链路修复（依据 2026-11-29 实测自查）：
   - card.getduoready.com 卡片页：现在只有 526 字节空壳、无任何 og 标签，爬虫拿不到标题/图/描述。做服务端渲染或预渲染，让每张卡片页返回真实 og:title / og:description / og:image（绝对路径）/ og:url / og:type / twitter:card。OG 图四选一还没定，先用现有 og-card.png 顶着，等 Jie 定了再换，不要因此拖住其他项。卡片页服务端渲染若超出本仓库范围，写明方案与责任方，不要硬改；绝不能破坏 SawThis Universal Links、App Clip、AASA 及相关域名路径。
   - getduoready.com/sawthis/ 落地页：og:image 改绝对路径；补 og:url、og:type、twitter:card；补 canonical（该页缺 canonical 正是 Google 判定重复的原因之一）。

2. 本次多加的一项——修 Search Console 的 Duplicate without user-selected canonical：
   - 全站审计：每个可索引页面加自指 canonical；清理重复 URL 变体（末尾斜杠、index.html、www、查询参数）——能 301 的 301，不能的用 canonical 归一；中英文成对页面加 hreflang 互指，别让 Google 把中英文当重复。
   - 新 V2 页面（Indie、Studio、投稿、详情页）上线第一天就必须带 canonical + hreflang，不许裸奔。
   - 草稿/管理页照旧 noindex；不许反向把真实页面 noindex 或用 robots 挡掉爬虫。

3. 不要再弹 Google 警报（验收）：
   - 改完先在开发环境用 curl 和 Facebook Sharing Debugger / Twitter Card Validator 逐页验 og 和 canonical，再上生产。
   - 上生产后在 Search Console 里对受影响 URL 做 URL 检查并请求验证修复，确认 Duplicate without user-selected canonical 计数归零；截图留证。
   - 不许为了省事把有问题的页面 noindex 或从 sitemap 删掉来“消灭”警报——要真修好、能被索引。

4. 其余 V2 简报 §6 照做：保留已索引 URL、更新双语 title/description、sitemap、robots；不许造假 Review/AggregateRating。
---
