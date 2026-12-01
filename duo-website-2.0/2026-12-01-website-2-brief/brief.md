> 注：GPT 设计的新版首页概念图已收到，见本包 `homepage-concept.jpg`（1024×1536，Jie 已认可，仅作视觉参考；图中的门店名称、库存状态、应用适配状态及 Indie Apps 示例均为示意数据，不得直接写入正式网站）。

---

DuoReady Website 2.0

业务扩展、品牌升级与独立开发者生态建设

你是 DuoReady 网站的原始工程开发者。本次由你担任首席工程师、全栈开发负责人及前端实现负责人。

请在现有 DuoReady 项目基础上完成 Website 2.0 升级。

* 官网：https://getduoready.com
* 我会同时提供一张由 GPT 设计、已经获得我本人认可的新版首页概念图。
* 该概念图是本次视觉设计的主要参考。
* 本文档是本次业务逻辑、功能范围和工程验收的主要依据。

不要重新创建一个网站，不要随意替换技术栈，不要破坏当前已经稳定运行的业务、数据库、服务器及自动化更新机制。

所有工作必须建立在实际代码审查的基础上。

⸻

一、公司战略与业务背景

DuoReady 最初围绕 iPhone Duo 建立，主要提供：

* 美国 Apple Store 库存追踪。
* 美国区 App Compatibility。
* 中国区 App Compatibility。
* 应用适配信息收录与查询。
* Spotlight 应用专题。
* New to DuoReady 新增应用展示。

目前这些仍然是 DuoReady 的核心业务，必须保留。

但是，随着未来设备供应逐渐稳定，库存查询的需求可能下降。我们希望提前建立具有长期商业价值的新业务。

DuoReady 将增加一个独立开发者应用发现与分发平台。

它不是另一个 Apple App Store，不提供安装包下载，不是第三方应用商店，也不代替 Apple 的应用分发机制。

它是一个帮助消费者发现独立应用、帮助独立开发者获得曝光的双语编辑精选平台。

我们不再只开发自己的产品，也希望帮助其他独立开发者的作品被更多人发现。

新的业务增长循环：

开发者投稿 → DuoReady 审核及收录 → 生成产品详情页 → 编辑精选及分享素材 → 开发者主动分享 → 消费者发现应用 → 更多开发者投稿。

开发者可以自愿分享自己的收录页面和海报，但不得强制要求分享、点赞、评论或好评作为收录条件。

DuoReady 的长期价值应当来自：

1. 应用信息数据库。
2. 双语内容资产。
3. 消费者流量。
4. 独立开发者生态。
5. 产品发现和分发能力。
6. 未来可验证的商业推广服务。

本次属于业务扩展，不是现有主业的全面替换。

⸻

二、现有业务保留与下线清单

2.1 必须完整保留

* DuoReady 现有官方品牌 Logo。
* 现有品牌名称与域名。
* 首页大型 Hero Banner。
* 品牌主文案：Find your apps. Know what unfolds.
* iPhone Duo Live Stock Tracker。
* 现有库存服务器及数据采集任务。
* 现有库存数据库。
* 美国 Apple Store 库存查询功能。
* US App Compatibility。
* China App Compatibility。
* 美国区和中国区切换。
* 应用搜索与分类筛选。
* Spotlight。
* New to DuoReady。
* A–Z 应用目录及应用详情。
* 当前已有的适配状态、记录日期及数据来源。
* 原有 SEO 有效页面和 URL。
* 英文及简体中文网站。
* SawThis 官方产品入口。
* 现有隐私保护、Cookie Consent 和统计机制。

以上功能不得因为首页重新设计而出现回归。

2.2 明确下线的业务

YouTube Live

直播已停止运营。

删除：

* 首页直播入口。
* 直播嵌入播放器。
* 直播时间表。
* 直播相关宣传文案。
* 已确认不再使用的直播专属后台任务。

Telegram Alerts

停止 Telegram 库存通知。

删除：

* Telegram 推广入口。
* Telegram 订阅按钮。
* 库存 Telegram 通知相关页面及文案。
* 已确认仅用于 Telegram 库存通知的后台发送任务。

Email Alerts

停止库存邮件通知服务。

删除：

* 邮件订阅入口。
* 库存邮件提醒注册表单。
* 已确认仅用于库存邮件通知的定时发送任务。
* 相关推广文案。

注意：

库存通知邮件与公司正常联系邮箱是两件事。

不得删除用于产品支持、开发者投稿联系、隐私请求、版权投诉或 SawThis 客户支持的正常邮箱。

Ask Chubby

正式下线 Ask Chubby。

删除：

* Ask Chubby 首页模块。
* Ask Chubby 导航入口。
* Ask Chubby 独立页面入口。
* 已确认仅服务于 Ask Chubby 的前端与后台逻辑。

原 Ask Chubby 所占据的位置，改为独立应用发现业务入口。

2.3 后台下线安全要求

先审查各后台任务、cron、systemd、容器、进程、环境变量及数据依赖。

区分：

* 库存采集。
* 库存数据处理。
* 库存网站展示。
* YouTube 直播。
* Telegram 消息发送。
* Email 消息发送。
* App Compatibility 更新。
* Ask Chubby。

不得为了关闭通知服务而误停共享数据采集服务。

不得未经确认删除数据库、历史记录、生产环境密钥或共享依赖。

对于已有订阅用户数据，先检查隐私政策和实际保留需求，再提出安全的数据清理方案，不得直接破坏性删除。

⸻

三、新版首页信息架构

以我提供的新版概念图为主要视觉参考。

新版首页从上至下采用以下顺序。

3.1 Navigation

保留官方 DuoReady Logo。

主导航：

* Live Tracker
* App Compatibility
* Indie Apps
* SawThis
* EN / 中文

根据实际空间安排移动端导航。

删除 Ask Chubby、YouTube Live、Telegram Alerts 和 Email Alerts 导航入口。

3.2 Hero Banner

必须保留大型首页 Banner。

它是 DuoReady 最重要的品牌展示区域，不要把它做成普通信息卡片。

主标题：

Find your apps.
Know what unfolds.

副标题建议：

iPhone Duo stock, app compatibility, and independent apps — all in one place.

主要 CTA：

* Live Stock Tracker
* App Compatibility

视觉：

* 保留现有 DuoReady 品牌识别。
* 优先复用现有高质量设备主视觉及品牌素材。
* 高端消费科技产品广告风格。
* 奶油白、香槟金、柔和暖色光影。
* 具有空间感、光影层次和精致的设备质感。
* 不要做成普通 SaaS 模板。
* 不要使用未经确认的 Apple 官方产品渲染图。

概念图中的设备视觉只作为设计参考，不代表已经确认的真实设备外观。

如现有素材与概念图冲突，优先保证真实、合规及品牌一致性。

3.3 iPhone Duo Live Stock Tracker

这是现阶段主业之一，必须保持高优先级，紧接 Hero Banner。

标题：

Live Stock Tracker

品牌文案：

Apple-checked. Before you go.

简短介绍：

Check iPhone Duo availability at Apple Stores across the United States.

设计方向：

* 左侧为标题、简介、更新时间和查询按钮。
* 右侧为美国地图或库存概览。
* 使用现有真实库存数据。
* 保留已有门店搜索、筛选及详情查询能力。
* 明确显示数据更新时间。
* 明确区分库存充足、库存有限、缺货及未知状态。

CTA：

Check Availability

概念图中的门店名称、库存状态和地图光点仅为布局示意。

绝对禁止将概念图中的假库存数据直接写入正式网站。

如果实际数据源提供的是定期库存快照，而非严格意义上的实时数据，应准确说明数据刷新机制，不夸大实时性。

继续使用现有服务器及 Tracker 服务。

用户以后直接通过 DuoReady 网站查询库存，不再通过 YouTube、Telegram 或库存邮件接收通知。

3.4 App Compatibility

这是另一项核心业务，必须保留完整功能。

主标题：

Apps now ready for iPhone Duo

页面组成：

* United States / China 地区切换。
* 应用搜索。
* 应用分类及适配状态筛选。
* App 图标。
* 应用适配详情。
* Spotlight。
* New to DuoReady。
* A–Z 应用目录或其清晰入口。

设计要求：

参考概念图，提升视觉品质、减少页面拥挤感。

但不得为了视觉效果隐藏重要的适配信息或删减现有功能。

必须区分：

* 已确认适配。
* 部分适配。
* 尚未确认。
* 现有系统支持的其他真实状态。

所有适配评分、适配结论、记录时间和证据来源必须继续来自现有数据系统。

不要根据概念图虚构 Microsoft Outlook、Notion、Instagram、YouTube、WeChat 等应用的适配状态。

3.5 Indie App Discovery

这是本次新业务的核心。

建议使用以下名称：

Indie Apps

中文：

独立应用

首页模块标签：

INDIE APP DISCOVERY

主标题：

Great apps deserve to be found.

介绍：

A curated space for independent developers. Discover unique, creative, and thoughtful apps from around the world.

中文核心文案：

让认真做产品的人，被世界看见。

模块组成：

* Discover Indie Apps。
* 独立应用精选展示。
* Weekly Pick。
* Submit Your App。

首页展示少量精选应用。

完整应用库在独立页面展示。

初期不要把这个模块放在 Tracker 和 App Compatibility 前面。

随着未来业务数据变化，我们再决定是否提高其首页优先级。

3.6 Weekly Pick

建立每周独立应用精选入口。

视觉参考：

* 编辑杂志风格。
* 高质量应用图片。
* 简短产品故事。
* 开发者介绍。
* 精选理由。
* Explore 按钮。

初期每周精选1—5款应用即可。

由人工决定精选内容。

不得在没有真实审核和体验依据的情况下自动生成推荐评分。

3.7 SawThis 官方 Banner

保留 SawThis 品牌的独立大型宣传模块。

SawThis 是 DuoReady 自己开发的第一款商业 iOS App。

必须使用我提供的官方品牌素材、App Icon 和 Lumi 吉祥物。

禁止重新设计或替换 Lumi 的外观。

主标题：

Saw this. Thought of you.

介绍：

Turn photos and screenshots into personal invitations and surprises.

品牌关系：

Our first app.
Made by DuoReady.

中文品牌文案：

一拍即行，邀你同行。

CTA：

Discover SawThis

保留已有 SawThis 官方页面和真实 App Store 链接。

SawThis 的官方宣传应与第三方应用编辑精选明确区分。

不得因为 SawThis 是自家产品，就在独立应用榜单中给予虚假的高分或排名。

3.8 Footer

保留：

* DuoReady 官方品牌。
* Live Tracker。
* App Compatibility。
* Indie Apps。
* SawThis。
* About。
* Contact。
* Privacy。
* 英文与简体中文切换。
* Cookie Consent 相关设置。
* 适当的独立平台声明。

删除已停止运营服务的入口和相关宣传。

⸻

四、Indie Apps 独立应用平台 MVP

本次只做能够立即运营的 MVP，不要把它建设成复杂的大型平台。

优先复用现有应用目录和详情页系统的可复用部分，但将独立应用收录记录与设备适配记录明确区分。

独立应用被收录，不代表该应用已适配 iPhone Duo。

4.1 独立应用列表页

建议路由：

/en/indie-apps/
/zh/indie-apps/

实际路径遵循当前项目的路由和多语言规范。

列表支持：

* 应用名称搜索。
* 分类筛选。
* 最近收录。
* 编辑精选。
* Weekly Pick。
* 应用详情入口。

初期分类建议：

* Productivity / 效率工具
* Lifestyle / 生活方式
* Creativity / 创作工具
* Photo & Video / 摄影与视频
* Health & Fitness / 健康与健身
* Social & Relationships / 社交与情感
* Games / 游戏
* Utilities / 实用工具
* Other / 其他

初期以 iOS 应用为主。

数据结构可以预留其他平台扩展能力，但暂时不开发 Android、macOS、Windows 等复杂平台管理功能。

4.2 应用展示卡片

每个应用卡片包含：

* 真实 App Icon。
* 应用名称。
* 简短产品介绍。
* 开发者名称。
* 分类。
* 已确认的支持平台。
* 收录日期。
* 真实 App Store 链接或详情页入口。
* 可选的编辑精选标识。

避免重复、机械化的卡片排列。

参考 Apple App Store 编辑推荐与高端数字杂志的设计语言。

不要使用未经授权的竞品图片。

没有真实评分时，不显示数字评分。

4.3 应用详情页

每款正式收录的应用应有独立、稳定、可分享的详情页。

包含：

* App Icon。
* 应用名称。
* 开发者名称。
* 应用介绍。
* 核心功能。
* 应用截图。
* 开发者故事。
* 应用分类。
* 支持平台。
* 官方网站链接。
* 真实 App Store 链接。
* 收录日期。
* 分享按钮。
* 产品信息来源。
* 最近更新时间。
* 反馈或纠错入口。

英文和中文介绍可以分别维护。

如果某个语言版本暂未完成，使用明确的语言回退策略，不伪造翻译完成状态。

如果开发者提供的资料不完整，可以隐藏对应模块。

4.4 Developer Submission

建立独立开发者投稿入口。

建议路由：

/en/indie-apps/submit/
/zh/indie-apps/submit/

投稿页面核心文案：

Built something worth sharing?

Let more people discover your work.

中文：

让你的作品，被更多人发现。

收集以下资料：

必填：

* 应用名称。
* 开发者或工作室名称。
* 联系邮箱。
* App Store 链接。
* 应用分类。
* 简短产品介绍。
* 主要功能或差异化特色。
* 授权及投稿声明。

选填：

* 官方网站。
* 社交媒体链接。
* App Icon。
* 产品截图。
* 宣传图片。
* 开发者故事。
* 英文介绍。
* 中文介绍。
* 希望用户了解的其他内容。

初期支持已经正式发布的应用。

尚在开发或 TestFlight 阶段的应用可以暂时进入待审核记录，但不能被误标为正式上架应用。

所有投稿必须经过人工审核。

不得投稿后直接公开展示。

必须有明确的资料使用授权声明：

投稿人确认自己有权提供相关图片、文字和品牌素材，并授权 DuoReady 在应用收录、编辑介绍及相关推广场景中使用这些资料。

保留纠错、更新及申请撤下的联系方式。

联系方式默认不公开。

4.5 投稿技术实现

先审查当前技术栈和后端能力。

优先使用已有数据库、已有管理工具和已有存储机制。

不为了投稿功能引入昂贵的第三方服务。

如果现有后端适合接收表单，则实现最小安全提交接口。

如果当前网站主要为静态架构，则优先设计轻量、可维护的服务端投稿流程。

禁止将数据库密钥、管理密钥或邮件发送凭据暴露给客户端。

必须具备：

* 服务端字段验证。
* 基础防垃圾提交。
* 输入长度限制。
* URL 协议验证。
* 上传文件大小限制。
* MIME 类型及文件内容检查。
* XSS 防护。
* 路径穿越防护。
* 安全的错误处理。
* 私密联系信息与公开产品信息隔离。

如支持外部图片抓取，必须防止 SSRF 和任意内部地址访问。

初期不做开发者注册、登录、密码找回和个人后台。

⸻

五、内部审核与内容管理

DuoReady 需要能够方便地运营，而不需要每天手动修改大量前端代码。

请先检查现有项目是否已有合适的管理后台、数据库管理方式或内容更新机制。

如果有，优先复用。

如果没有，使用最小化、安全且可维护的内部管理方式，不要新建一个庞大 CMS。

建议投稿状态：

* Pending：等待审核。
* Needs Information：需要补充资料。
* Approved：审核通过。
* Published：已经公开。
* Rejected：不符合收录要求。
* Archived：已撤下或停止维护。

运营人员应该能够：

* 查看投稿。
* 修改产品公开介绍。
* 审核上传素材。
* 设置应用分类。
* 管理英文与中文内容。
* 发布或撤下应用。
* 设置首页展示。
* 设置 Weekly Pick。
* 设置编辑精选理由。
* 更新 App Store 链接。
* 查看基本数据来源及更新时间。

编辑精选资格应当与基础收录状态分开。

基础收录不等于已经实际测试，也不等于推荐。

⸻

六、开发者分享与自然增长机制

这是新业务非常重要的一部分。

每个正式收录应用都应当拥有可分享的专属页面。

至少实现：

* Copy Link。
* 正确的 Open Graph Metadata。
* 社交平台分享时的标题、描述及预览图片。
* 独立的 Canonical URL。
* 页面级访问统计能力，遵循现有隐私设置。

分享素材建议支持：

* 1080 × 1350 社交平台竖版海报。
* 1200 × 630 链接分享封面。
* Listed on DuoReady 收录标识。
* Editor's Pick 编辑精选标识，仅针对真实入选应用。

第一阶段可以先使用统一模板及人工生成素材，不要求开发复杂的在线海报编辑器。

宣传文案：

Listed on DuoReady

或者：

Discovered on DuoReady

不得使用：

* Apple Certified。
* Apple Approved。
* No.1 App。
* Best App of the Year。
* 未经验证的下载排名。
* 虚构的编辑评分。
* 虚构的用户数量。

只有实际体验过，并有明确编辑审核记录的应用，才可以标记为 Tested by DuoReady。

只有真正经过编辑选择的应用，才可以使用 Editor's Pick。

⸻

七、商业化边界

第一阶段：

* 开发者免费投稿。
* 免费基础收录。
* 免费编辑精选机会。
* 免费基础分享素材。
* 不设置付费上榜门槛。

我们需要优先验证：

1. 是否有开发者愿意投稿。
2. 是否有开发者愿意主动分享。
3. 是否有真实消费者访问网站。
4. 是否有用户通过 DuoReady 发现并访问 App Store。
5. 是否有消费者回访。

未来可能发展：

* Sponsored Placement。
* 双语应用介绍服务。
* App Store 营销素材设计。
* 独立开发者官网建设。
* 产品宣传与发行支持。

本次不要开发支付系统、订阅系统、商业套餐和复杂广告系统。

如未来加入赞助内容，必须清晰标注 Sponsored，并与独立编辑精选分离。

⸻

八、视觉设计与审美验收标准

本次设计主要依据我提供的、已认可的新版首页概念图。

不要简单地把图片转成网页组件，也不要将概念图中的假数据写入正式页面。

需要理解图片背后的视觉语言，再基于真实数据实现。

8.1 总体风格

* 高端。
* 精致。
* 温暖。
* 有科技感。
* 有真实设计师的编辑审美。
* Apple-inspired，但不冒充 Apple 官方网站。
* 具有独立品牌辨识度。
* 清晰的业务层级。
* 奶油白、香槟金、柔和暖色与适当的深色文字。
* 有克制的空间感和玻璃质感。
* 保留现有 DuoReady 品牌资产。

8.2 避免典型 AI 网站风格

禁止：

* 每个板块都是相同大小的圆角卡片。
* 不必要的徽章堆积。
* 大量无意义的渐变。
* 整页统一的三列卡片。
* 为了所谓高级感而降低文字对比度。
* 无实际用途的动效。
* 大量空洞的营销词。
* 模板化的 SaaS 首页。
* 虚假的用户数量、评分和库存状态。
* 随意生成新的 DuoReady Logo。
* 随意修改 SawThis App Icon 或 Lumi。

8.3 设计节奏

每个板块应该拥有独立的视觉角色：

* Hero：大型品牌视觉。
* Tracker：可信的数据与地理信息。
* Compatibility：清晰、高效的应用查询工具。
* Indie Apps：具有杂志感的应用发现内容。
* Weekly Pick：编辑专题。
* SawThis：具有情绪感染力的品牌宣传。
* Footer：简洁、克制。

8.4 响应式设计

必须适配：

* 桌面浏览器。
* Mac。
* iPad。
* iPhone。
* 常见窄屏移动设备。

保证：

* 不出现横向溢出。
* 不裁切重要文案。
* 不压缩 Logo 和 App Icon。
* 不依赖 hover 才能操作。
* 主要 CTA 易于点击。
* 导航在移动端合理折叠。
* 中英文切换后布局正常。
* 长中文应用名称和长英文名称均可正常显示。

8.5 性能与无障碍

* 优先复用已有高质量图片素材。
* 合理压缩图片。
* 使用适合当前技术栈的响应式图片机制。
* 非首屏图片延迟加载。
* 避免大型动效库。
* 支持 prefers-reduced-motion。
* 保证文字对比度。
* 保证键盘可访问性。
* 为重要图片提供适当 alt text。
* 保证首屏加载及交互性能不明显退化。

⸻

九、SEO 与网站品牌认知更新

当前 DuoReady 的公开网站信息主要围绕 iPhone Duo Stock Tracker 和 App Compatibility。

Reddit Pro 此前也将网站识别为库存查询和消费电子服务。

本次需要扩展品牌描述，而不是丢弃已有搜索价值。

检查并合理更新：

* Homepage Title。
* Meta Description。
* Open Graph。
* 社交分享封面。
* Canonical。
* Sitemap。
* Robots.txt。
* Hreflang。
* 现有结构化数据。
* 已下线页面的处理方式。

首页标题建议：

DuoReady | iPhone Duo Tracker, App Compatibility & Indie Apps

首页描述建议：

Track iPhone Duo availability, explore US and China app compatibility, and discover remarkable apps from independent developers.

中文版本应采用自然、准确的中文介绍。

不得机械翻译。

对于现有已被索引的 URL：

* 尽可能保持原有路径。
* 确实需要迁移时建立合理重定向。
* 不将所有下线页面机械重定向到首页。
* 根据是否有合适替代内容决定使用重定向或正确的下线状态码。
* 不让草稿、待审核投稿和管理页面被搜索引擎索引。

应用详情页必须具备独立 SEO 内容。

不得生成虚假的 AggregateRating 或 Review 结构化数据。

⸻

十、数据统计与商业验证

继续遵守现有 Cookie Consent 和隐私机制。

在现有统计基础上，考虑加入必要的运营事件：

* indie_apps_view
* indie_app_detail_view
* indie_app_store_click
* indie_app_share
* developer_submission_start
* developer_submission_success
* weekly_pick_click
* sawthis_store_click
* tracker_open
* compatibility_search_used

这些只是建议事件名称，应遵循现有分析系统命名规范。

不得将联系邮箱、表单正文、应用搜索原文或其他敏感数据发送到分析系统。

必须区分：

* 投稿成功数量。
* 审核通过数量。
* 正式收录数量。
* 应用详情访问。
* App Store 外链点击。
* 分享按钮使用情况。
* 独立应用页面回访。

App Store 外链点击不等于实际下载。

不得将无法验证的点击转化为下载数据。

第一阶段商业验证目标：

* 招募首批20位独立开发者。
* 尝试收录约30款应用。
* 验证是否有至少5位开发者愿意主动分享。
* 零新增广告预算。
* 观察真实消费者访问和 App Store 跳转。

这些数字是运营实验目标，不是必须由系统生成的展示数据，也不是增长预测。

⸻

十一、本次明确不开发的内容

严格控制范围。

不要开发：

* 新的 AI Chatbot。
* 付费 AI API。
* 新的邮件营销系统。
* 新的 Telegram Bot。
* 开发者注册登录系统。
* 用户社交系统。
* 评论系统。
* 用户打分系统。
* 自动应用排行榜。
* 自动生成虚假测评。
* 复杂的推荐算法。
* 支付系统。
* 订阅系统。
* 多租户后台。
* 复杂在线图片编辑器。
* 全新移动端 App。

不要为了展示工程能力而增加没有商业验证的功能。

⸻

十二、执行方式

Phase 0：现有工程审查

首先检查：

* Git 状态及当前分支。
* 当前技术栈。
* 前端页面与路由。
* 生产环境部署架构。
* 数据库及数据模型。
* 库存服务器及共享依赖。
* 定时任务。
* Telegram、Email 和 YouTube 服务。
* Ask Chubby 相关代码。
* App Compatibility 更新机制。
* SawThis 页面及相关深度链接。
* SEO 及隐私机制。
* 官方品牌图片资源。

建立本次改造的文件影响范围。

创建独立开发分支。

建议分支名称：

feature/duoready-website-2

不要覆盖用户尚未提交的改动。

Phase 1：旧业务安全下线

移除旧业务前端入口及文案。

识别对应后台发送和直播任务。

保证 Tracker、Compatibility 及现有站点功能不受影响。

在本地或预发布环境完成验证。

涉及生产环境不可逆操作、用户数据删除或可能影响核心业务的后台停机操作，先报告具体风险和操作计划。

Phase 2：首页视觉改造

按照已认可的概念图完成新版首页。

保持现有功能真实可用。

优先完成桌面及移动端响应式效果。

提供实际浏览器截图用于视觉验收。

Phase 3：Indie Apps MVP

完成：

* 首页 Indie Apps 模块。
* 独立应用列表页。
* 应用详情页。
* 开发者投稿。
* 最小人工审核机制。
* Weekly Pick。
* 分享链接及社交预览。

没有真实第三方投稿时，应使用合理的空状态或明确的招募文案。

禁止将虚构应用作为正式收录内容发布。

Phase 4：SEO、性能及安全

完成品牌 Metadata 更新。

检查旧链接、重定向、Sitemap、隐私与统计。

执行安全检查和性能测试。

Phase 5：最终验收

完成完整回归测试。

提交代码、测试结果、截图和变更报告。

未经明确授权，不得直接将尚未验收的改版部署到正式生产环境。

⸻

十三、最终验收清单

业务验收：

* [ ]	DuoReady 官方品牌正确。
* [ ]	大型 Hero Banner 保留。
* [ ]	Live Tracker 完整可用。
* [ ]	库存数据来自现有真实服务器。
* [ ]	US App Compatibility 完整可用。
* [ ]	China App Compatibility 完整可用。
* [ ]	Spotlight 保留。
* [ ]	New to DuoReady 保留。
* [ ]	A–Z 目录及详情功能正常。
* [ ]	YouTube Live 入口已删除。
* [ ]	Telegram Alerts 入口已删除。
* [ ]	Email Alerts 入口已删除。
* [ ]	Ask Chubby 已下线。
* [ ]	Indie Apps 首页模块可用。
* [ ]	独立应用列表页可用。
* [ ]	应用详情页可用。
* [ ]	投稿流程可用。
* [ ]	未审核内容不会公开。
* [ ]	Weekly Pick 可维护。
* [ ]	产品分享功能可用。
* [ ]	SawThis 官方入口及品牌正确。

工程验收：

* [ ]	现有库存采集任务不受影响。
* [ ]	Compatibility 数据更新不受影响。
* [ ]	现有 URL 和重要深度链接不受影响。
* [ ]	SawThis 相关域名验证、Universal Links 和 App Clip 关联文件不受影响。
* [ ]	API 无明显回归。
* [ ]	无新增客户端密钥泄漏。
* [ ]	无明显安全漏洞。
* [ ]	无严重浏览器 Console 错误。
* [ ]	所有新增功能完成实际测试。
* [ ]	已验证回滚方案。
* [ ]	未引入未经授权的付费服务。

设计验收：

* [ ]	与认可的概念图具有一致的视觉方向。
* [ ]	不呈现廉价 AI 模板感。
* [ ]	页面层级明确。
* [ ]	桌面端视觉完整。
* [ ]	移动端视觉完整。
* [ ]	中英文布局正确。
* [ ]	官方 Logo 与 SawThis 素材正确。
* [ ]	没有虚构库存、应用、评分、排名或用户数据。

⸻

十四、协作及 Token 使用要求

所有沟通使用简体中文。

你是本项目原始开发者，应该充分利用已有工程知识与现有代码。

不要重复引用本文全部内容。

不要反复向我询问已经明确的业务决定。

先审查，再实施。

在已授权的安全范围内自主处理代码、测试、修复和视觉优化。

对于可逆、低风险的工程细节，自主作出合理判断。

对于生产环境停机、不可逆数据删除、付费服务接入或可能破坏现有核心业务的重大改动，明确报告并等待授权。

不要因为发现一个小问题就进行全项目重构。

不要为了证明完成了工作而生成冗长的重复报告。

最终只需要提供：

1. 完成了哪些业务改造。
2. 保留了哪些现有核心能力。
3. 哪些旧业务已安全下线，哪些生产任务仍需处理。
4. Indie Apps MVP 实际完成情况。
5. 关键工程决策。
6. 测试结果。
7. 桌面端与移动端实际截图。
8. Git 分支及 Commit。
9. 已知问题及尚未完成的事项。
10. 正式部署和回滚方案。

请以商业可运营性、现有业务稳定性、品牌视觉品质和长期维护成本为最高优先级。

我们的最终目标不是再做一个漂亮的网站，而是让 DuoReady 从一个设备相关的信息服务网站，逐步成长为一个能够帮助独立开发者、发现优质应用、积累长期流量资产的平台。

现在开始 Phase 0，完成审查后，在授权范围内继续执行。
