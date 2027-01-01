T0705-08 design tokens synced to RULES.md; no existing page styles changed.
T0705-04 merged T0705-04/07/08 wan-rules PRs; main is on WAN constitution v1.2 and design tokens, pending tag v2026.07.05-wan-rules-v1.2.
T0705-04 tag v2026.07.05-wan-rules-v1.2 pushed; main check_wan_constitution.sh PASS.
T0705-13 wan-rules v1.3 synced to CLAUDE.md.
T0705-15 rules slimmed: archived audit items to docs/archive, rewrote BJT entitlement/language/payment/security/architecture notes where applicable.

T0706-04 WAN 宪法 v1.4 已同步到 CLAUDE.md，MERGE_GATE 宪法版本校验保持启用；bjt 新题 mode 门禁在 bjt repo 落地。

T0706-24 WAN 宪法 v1.5 已同步到 CLAUDE.md；新增域名/API入口切换三同步与手动权益 entitlement_log 留痕红线。

T0707-14 WAN 宪法 v1.6 已同步到 CLAUDE.md，FREEZE.md 冻结区同步到仓库根目录；新增冻结区、任务三分类、CC 交付六栏规则。

M0727-22 PR #19 分支补充租车车辆拼图与六语三步服务流程，Draft 保持待 Wan 手机审查。

M0808-12 rental 增加站级 From ¥7,000 per day、旺季询价说明、Vehicle priceRange 与 llms 事实，Draft PR 待审。

RENTAL-COPY-0912-01 rental 修正首页英文 H1、多语价格/旺季说明、浮潜价格占位、询价链接与 HIACE 驾照提示，PR 合并后上线。

## M1104-03 · A功能 · 2026-11-04

- 新增页脚前固定旅游新闻橱窗，六语卡片界面；正文链接指向已发布的 Nice 三语交通指南。
- 候选只修改 index.html、新增 travel-news/index.html 及记录；旧页面和台风提示完整保留。
- 仍待 Wan 在 Review 验收；未合并或部署。对学习、支付、预授权三项零影响：无相关文件变更。
- 自测：插槽外字节守恒、六语切换、正文链接、移动端；回滚为撤销本任务提交。


HB-269 / BR-2026-039 (2026-11-20): owner-approved four-language Onna Minami Bypass announcement; content and required news indexes only. Publication pending original checks. Existing articles retained.
HB-316 / BR-2026-020-B (2026-11-23): add the approved six-language Shurijo Seiden travel-news card linking to the main-site four-language article; no booking, payment or customer-data changes.


HB-333 / BR-2026-043 (2026-11-23): added the approved multilingual travel-news card linking to the Nice Okinawa articles; existing cards retained.


HB-374 (2026-11-25): news shelf follows page language, preserves manual choice per browsing session, falls back to English then original Chinese; article data unchanged. Preview candidate only, not published.

HB-372 / BR-2026-051 (2026-11-25): approved four-language Tomigusuku Route 331 night restriction news. Official map and translations checked; 26 November remains reserve only. Content-only; no booking/payment/login/entitlement changes.

HB-390 / BR-2026-054 (2026-11-26)：仅新增机场与邮轮接送新闻卡，四语链主站，ko/th沿现有英文回退；旧卡及组件逻辑保留。

Duet-1211-54 (2026-12-11, B content): verified company-source copy candidate only; localized qualification / operator identity / partner-rental wording as applicable. No production release, price, payment, entitlement, form, configuration or data changes. Await final-copy approval.


BR-2026-080 · 2026-12-14：已审定二世古安全新闻及既有入口候选；保留历史公告日期，临发核第3号仍场外关闭。仅内容，无程序/支付/预授权变更，待公网核验。


BR-2026-081 · 2026-12-14：已审定札幌共乘/滑雪巴士新闻及既有卡片候选；官方与运营页面日期、单程巴士票价已复核。仅内容，无程序/支付/预授权变更，待公网核验。

Muse-1216-06｜2026-12-16：公开预约/导航修复候选；仅展示与链接，不改价格、支付、会员、订单或新闻。待独立复核及发布。

- Muse-1216-06｜2026-12-21：接续PR39，主线55b5179无冲突；复验桌面/手机导航及六语询价，通过后按已有批准独立上线，回执写交接箱。价格/订单/支付无变更，回退仅撤本PR。

Muse-1216-06 · 2026-12-22：租车服务卡移除重复 CSS 箭头；按 Wan「删」及交接 N 补令，删除六语微信文案、两个微信入口与无用复制函数，仅保留既有 WhatsApp/邮箱。候选待检查与发布；无价格、订单、支付、预授权或会员改动。

BR-2026-108/109 · 2026-12-22：旅行资讯加两张四语卡片（藻岩山开季、首里城遗址发掘成果展），正文在主站 PR137；Wan 12-21「1-5上新闻」，Duet 三审过。只改 news-data，回退撤本PR。

BR-2026-111/112/113、086 · 2026-12-23：旅行资讯加四张四语卡片，正文在主站；Wan 12-22「1234上」、086 为 HB-980 补发。只改 news-data，回退撤本PR。

BR-2026-116/118 · 2026-12-23：旅行资讯加两张四语卡片，正文在主站；只加内容，回退撤本PR。

BR-2026-122/124 · 2026-12-24：旅行资讯加两张四语卡片，正文在主站；只加内容，回退撤本PR。

BR-2026-126/128/129/130/131 · 2026-12-25：旅行资讯加五张四语卡片，正文在主站；只加内容，回退撤本PR。

BR-2026-134/136 · 2026-12-26：旅行资讯加两张四语卡片，正文在主站；只加内容，回退撤本PR。

BR-2026-138/139 · 2026-12-26：旅行资讯加两张四语卡片，正文在主站；只加内容，回退撤本PR。

HB-1117 · 2027-01-01：页脚加静态联系方式（info@nice.okinawa 明文和 WhatsApp 链接），让不跑脚本的抓取也读得到。价格、登录、购买、权益不动。回退：撤本 PR。
