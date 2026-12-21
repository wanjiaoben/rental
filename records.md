# RECORDS — rental

> 此文件由 Claude / CC / Codex 共同维护。每次执行任务后更新对应区块。

---

## 📍 当前状态

- **阶段**：维护中
- **最后更新**：2026-12-22
- **负责人**：Wan

---

## ✅ 已完成

| 日期 | 执行者 | 内容 |
|------|--------|------|
| 2026-06-09 | Codex | 新增 `CLAUDE.md`、`RULES.md` 和 `records.md` |
| 2026-06-09 | Codex | 填入 rental 专属服务信息 |
| 2026-06-09 | Codex | 在 `RULES.md` 加入中文地域/语言标识规则 |
| 2026-06-09 | Codex | 在 `RULES.md` 加入旅行活动保险与协调说明 |
| 2026-06-09 | Codex | 在 `RULES.md` 加入 `records.md` 收工维护规则 |
| 2026-06-09 | Codex | 将旧记录文件更名为 `records.md`，避免与 progress.nice.okinawa 混淆 |
| 2026-06-09 | Codex | 同步仓库内记录文件引用，统一改为 `records.md` 命名 |
| 2026-07-27 | Codex | M0727-21 新增 Vehicles 车辆区块、24 张车辆图片与 Vehicle 结构化数据 Draft PR |
| 2026-07-27 | Codex | M0727-22 在 PR #19 分支补充车辆拼图与租车服务三步流程，保持 Draft 等 Wan 审查 |
| 2026-08-08 | Codex | M0808-12 为 rental 增加站级一日租金起价、旺季询价说明、schema priceRange 与 llms 事实 |
| 2026-08-08 | Codex | M0808-27 发车上线 PR #21；上一生产点 `8680b37`，squash merge SHA `eca7579eb915a2bc23151c46f83bf622bb0a8ca3` |
| 2026-09-12 | Codex | RENTAL-COPY-0912-01 修正首页英文 H1、多语价格/旺季说明、浮潜价格占位、询价链接与 HIACE 驾照提示 |

---

## 🔄 进行中

| 任务 | 说明 | 开始日期 |
|------|------|----------|
|  |  |  |

---

## 📋 待办

| 优先级 | 任务 | 备注 |
|--------|------|------|
| 高 | 每次任务结束更新本文件 | 写入已完成、进行中、待办、技术备忘或操作日志 |
| 中 | 检查页面是否展示旅行保险与协调说明 | 规则已写入，页面文案需后续确认 |
| 低 |  |  |

---

## 🗒️ 技术备忘

> 记录这个项目的关键规则，防止 AI 重复犯错。

- 陆上交通服务，主要地点为 Naha Airport、酒店/Airbnb、冲绳本岛各目的地。
- 服务类型：租车代订、机场接送、半日/全日包车司机、私家行程规划、本地路线推荐。
- 不可代替用户付款或确认会产生费用的订单。
- 需提醒外国驾照/IDP 要求；合作方库存和报价以实际为准。
- 中文用户不得用中国、台湾、中国香港、香港或对应旗帜区分；使用 `简体中文`、`繁体中文`、`中文圈`。

---

## 📝 操作日志

| 日期 | 执行者 | 操作 | 结果 |
|------|--------|------|------|
| 2026-06-09 | Codex | 创建并填充此文件 | ✅ |
| 2026-06-09 | Codex | 推送规则初始化提交 | ✅ |
| 2026-06-09 | Codex | 推送中文标识规则 | ✅ |
| 2026-06-09 | Codex | 推送旅行保险协调规则 | ✅ |
| 2026-06-09 | Codex | 记录本次 records.md 维护规则更新 | ✅ |
| 2026-06-09 | Codex | 重命名记录文件并同步更新规则引用 | ✅ |
| 2026-06-09 | Codex | 每日 records 更新器检查 2026-06-08 提交与当前工作区，未发现相关变更 | ✅ |
| 2026-06-10 | Codex | 每日 records 更新器检查 2026-06-09 提交与当前工作区，补记 `records.md` 引用同步完成项并确认无新的进行中工作 | ✅ |
| 2026-07-27 | Codex | M0727-21 从车型 PDF 抽取 24 张车辆主图，新增车辆卡片与结构化数据；等待 Wan 审查链接确认 | ✅ |
| 2026-07-27 | Codex | M0727-22 生成 24 车拼图，替换租车卡顶部占位图，并新增六语服务流程；等待 Wan 手机审查 | ✅ |
| 2026-08-08 | Codex | M0808-12 新增 From ¥7,000 per day 与旺季询价说明，确认车卡不逐辆标价、合作方具体名称零命中 | ✅ |
| 2026-08-08 | Codex | M0808-27 将 PR #21 转 Ready 并 squash merge，上线点从 `8680b37` 前进到 `eca7579eb915a2bc23151c46f83bf622bb0a8ca3`；生产点验完成后回报 | ✅ |
| 2026-09-12 | Codex | RENTAL-COPY-0912-01 完成首页英文与多语价格块修正，PR 合并后点验生产 | ✅ |
| 2026-11-23 | Codex | HB-316 在既有 travel-news 橱窗新增首里城正殿开放六语卡片，链接主站四语全文；未改预订、支付或客户数据 | ✅ |

## M1104-03 · A功能 · 2026-11-04

- 新增页脚前固定旅游新闻橱窗，六语卡片界面；正文链接指向已发布的 Nice 三语交通指南。
- 候选只修改 index.html、新增 travel-news/index.html 及记录；旧页面和台风提示完整保留。
- 仍待 Wan 在 Review 验收；未合并或部署。对学习、支付、预授权三项零影响：无相关文件变更。
- 自测：插槽外字节守恒、六语切换、正文链接、移动端；回滚为撤销本任务提交。


HB-269 / BR-2026-039 (2026-11-20): owner-approved four-language Onna Minami Bypass announcement; content and required news indexes only. Publication pending original checks. Existing articles retained.


HB-333 / BR-2026-043 (2026-11-23): added the approved multilingual travel-news card linking to the Nice Okinawa articles; existing cards retained.


HB-374 (2026-11-25): news shelf follows page language, preserves manual choice per browsing session, falls back to English then original Chinese; article data unchanged. Preview candidate only, not published.

HB-390 / BR-2026-054 (2026-11-26)：仅新增机场与邮轮接送新闻卡，四语链主站，ko/th沿现有英文回退；旧卡及组件逻辑保留。

Duet-1211-54 (2026-12-11, B content): verified company-source copy candidate only; localized qualification / operator identity / partner-rental wording as applicable. No production release, price, payment, entitlement, form, configuration or data changes. Await final-copy approval.


BR-2026-080 · 2026-12-14：已审定二世古安全新闻及既有入口候选；保留历史公告日期，临发核第3号仍场外关闭。仅内容，无程序/支付/预授权变更，待公网核验。


BR-2026-081 · 2026-12-14：已审定札幌共乘/滑雪巴士新闻及既有卡片候选；官方与运营页面日期、单程巴士票价已复核。仅内容，无程序/支付/预授权变更，待公网核验。

Muse-1216-06｜2026-12-16：公开预约/导航修复候选；仅展示与链接，不改价格、支付、会员、订单或新闻。待独立复核及发布。

## Muse-1216-06｜2026-12-21 接续发布

原PR39候选与当前main 55b5179无冲突；按Wan已批准范围和交接箱07:20安排，重验导航、六语询价、价格不变及宪法门后准备本PR单站发布。仅index.html展示和点击修复；不涉及价格、客户数据、订单或支付。发布回执及Duet正式页复核保留在本任务交接箱，回退仅撤本PR。

Muse-1216-06 · 2026-12-22：租车服务卡移除重复 CSS 箭头；按 Wan「删」及交接 N 补令，删除六语微信文案、两个微信入口与无用复制函数，仅保留既有 WhatsApp/邮箱。候选待检查与发布；无价格、订单、支付、预授权或会员改动。
