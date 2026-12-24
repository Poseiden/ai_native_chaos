# BOARD

> **本文件是 User Story 与 Acceptance Criteria 的唯一权威（Single Source of Truth）。** `SPEC.md` 不再保存 Story/AC 正文，只保留稳定 ID 的索引；Persona、Business Rules、Product Data Semantics、Non-goals、Open Product Decisions 仍归 `SPEC.md`。
>
> AC 为单句 Given-When-Then，无标题。列 = 工作状态；DoD 见文末。

## Board Contract

**权威与存续**

- 本文件中每张卡片的 Story 与 AC 正文是 Product Truth 的唯一副本；`SPEC.md` 只引用稳定 ID，不复制正文。
- 卡片只增不删：任何进入过列甬道的卡片永久保留全文（含 Released）。看板整理不得删除、合并或重写已存在卡片的 Story/AC 正文。
- Story/AC 正文只能由 **Human** 修订；每次修订必须在对应卡片的「历史」中留一条带日期的记录。已退役的标识符永不复用。

**流程**

- 每张进入 InDev 的卡片，其 Story/AC 正文冻结为审批基线，不再修改。
- 每张卡片都不能跳过甬道(Blocked 甬道除外)
- AC 必须遵守 Given-When-Then的模版
- UserStory 必须遵守 As...I want...So that 的句式

## Backlog

### US-BLOGGER-002 — Offer an optional style to Survey users (user side)

**Story**

As a public Survey user, I want to pick an available style or no style at all, so that my own real experience can be expressed in a style I like without borrowing anyone's identity or facts.

**Actor**

`PERSONA-BLOG-002`

**Business Value**

The user receives help with **how** to express their own real experience instead of **what** to say. Style changes expression only: the first-person facts, the three candidate angles, and the platform formatting stay exactly as the existing Survey Contract defines them.

**Preconditions**

- the public Survey Page is available, one platform can be selected, and no account or login is required;
- an optional style selection never gates generation: users who select no style always retain the current behavior.

**Acceptance Criteria**

- [ ] **AC-UB001-13**
      Given the public Survey Page is displayed,
      when the style selector is offered,
      then it shows a no-style option that is selected by default and is always available, selecting a style is never required to generate, and no style, no available style for the current platform, or no selection leaves the existing generation logic and user-visible behavior exactly as they are, with no additional empty state or branch.

- [ ] **AC-UB001-14**
      Given one or more profiles are published,
      when the user changes the target platform,
      then the selector offers only profiles bound to the currently selected platform, and a previously selected style that is not bound to it is no longer applied.

- [ ] **AC-UB001-15**
      Given a style is selected and generation succeeds,
      when the candidates are displayed,
      then all three candidates use that same style profile while still keeping materially different openings, dominant details, organization, and emphasis as required by `AC-US001-06`.

- [ ] **AC-UB001-16**
      Given a style is selected and generation succeeds,
      when the candidates are displayed,
      then the platform formatting Contract of `AC-US001-07` and `AC-US001-08` still holds, including the X limits of no title, at most 1 emoji, and at most 2 hashtags.

- [ ] **AC-UB001-17**
      Given any style is applied,
      when the candidates are generated,
      then no blogger identity, self-reference, biography, experience, opinion, or claim appears in the copy, and the copy is not written in the blogger's voice as a person.

- [ ] **AC-UB001-18**
      Given any style is applied,
      when the candidates are generated,
      then no specific fact taken from the read posts appears in the copy, and the existing factual-grounding Contract (`AC-US001-09`, `BR-SURVEY-006`) still holds unchanged for experience text, keywords, and images.

- [ ] **AC-UB001-19**
      Given any style is applied,
      when the candidates are generated,
      then every candidate remains the Survey user's own first-person account of that user's real experience, with the style affecting only how that experience is expressed.

- [ ] **AC-UB001-21**
      Given a profile is published,
      when the selector is shown to a public user,
      then the user sees only `displayName` and the one-line positioning, and never the tone, catchphrases, values, sample count, low-sample label, or any other distillation metadata.

      **Related Business Rules**

      - `BR-BLOGGER-01` through `BR-BLOGGER-22`

      **Verification Strategy**

      | Acceptance Criteria | Primary planned verification layer | Additional planned evidence |
      |---|---|---|
      | `AC-UB001-01`, `AC-UB001-04`, `AC-UB001-06`, `AC-UB001-09`, `AC-UB001-11` | Domain/Application with deterministic doubles for the material channel | none required |
      | `AC-UB001-05`, `AC-UB001-10` | Domain/Application | management-side UI component |
      | `AC-UB001-08` | Application with deterministic doubles | no negative-path Browser E2E required |
      | `AC-UB001-13`, `AC-UB001-14`, `AC-UB001-21` | UI component | Browser happy path only where naturally exercised |
      | `AC-UB001-15`, `AC-UB001-16` | Provider Contract fixtures plus Application/Adapter | separately authorized live Provider verification |
      | `AC-UB001-17`–`AC-UB001-19` | Provider Contract fixtures with adversarial style material | separately authorized live Provider verification |
      | `AC-UB001-20` | Application/Adapter plus persistence-level integration evidence | none required |

      For the **management side** these verification layers are implemented and locally verified at the automated-test and real local Docker PostgreSQL integration level, with local stub-backed Browser captures for the dark visual layer (`PROJECT-STATE.md` §8.2); no deployed-site Browser verification and no live Provider verification have been performed. For the **user side** — the optional selector and style injection — and for trial generation the layers remain **planned**, because that behaviour is not implemented. No deployed-site Browser, container, remote-CI, deployment, staging, Production, or live Provider evidence is claimed for the Blogger Style Feature.

**实现清单**

- [ ] 用户端风格选择器（可选、默认无风格）
- [ ] 风格注入生成（三候选同一风格）
- [ ] 用户端只暴露展示字段

**caps**

- 待定义（进入 Ready for dev 前由 Human 批准）

**外部链接**

- 设计载体：Penpot `user-end`

**历史**

- 2026-11-09 created（由原复合 `US-BLOGGER-001` 拆出）

## In Analysis

（暂无）

## Ready for dev

（暂无）

## In Dev

（暂无）

## Ready for test

（暂无）

## In Test

（暂无）

## Blocked

（暂无）

## In UAT

### US-BLOGGER-001 — Distill a blogger's style from an uploaded export (management side)

**Story**

As an administrator running an internal tool, I want to upload an exported set of posts and turn it into a published style profile in one request, so that public Survey users can optionally write their own experience in that blogger's expression style.

**Actor**

`PERSONA-BLOG-001`

**Business Value**

One uploaded export becomes one published style profile in one synchronous request, with no in-system access to X, no credential handling, and no retention of the original post text.

**Preconditions**

- the unauthenticated internal Management Interface for the Blogger Style Feature, including its upload and style-profile views, is available;
- the administrator has an export produced outside the system with the off-system `twitter-cli` tool.

**Acceptance Criteria**

> **ID 与修订沿革**（2026-11-10 随所有权迁移自 `SPEC.md` §4B；详细决策记录见 `REVIEW.md`）
>
> - 2026-09-15：`Discovery & Product Definition` 闭合，本 Story/AC 作为 Current Product Truth 生效。
> - 2026-10-21：以同步模型取代「准入 + 异步运行」，`AC-UB001-01` / `-05` / `-08` / `-09` / `-10` 重写，`AC-UB001-02` / `-03` / `-07` 退役。
> - 2026-10-22：改为上传 `twitter-cli` 导出（服务不再读取 X），`AC-UB001-01` / `-04` 重写；广告/抽奖帖**不**排除。
> - 2026-11-09：拆分为管理侧（本卡）与用户侧 `US-BLOGGER-002`；`AC-UB001-12`（管理端试生成）与 `BR-BLOGGER-22` 一并退役。
> - **退役标识符 `AC-UB001-02` / `-03` / `-07` / `-12` 永不复用**；本卡以现存 9 条 AC 为准。

- [x] **AC-UB001-01**
      Given an administrator has exported one X account's recent posts with the off-system `twitter-cli` tool,
      when the administrator uploads that file,
      then that single request parses and distils the posts in the file, and on success exactly one blogger style profile bound to platform X exists and is published, with its account identity taken from the file.

- [x] **AC-UB001-04**
      Given an uploaded export file,
      when the request parses its posts,
      then it considers at most the 50 most recent posts by their creation time, and considers only original text posts, excluding pure reposts and pure image/video posts. Advertising and giveaway posts are **not** excluded in this cycle, so they count as eligible material when they are original text posts.

- [x] **AC-UB001-05**
      Given at least one eligible post is available,
      when the request succeeds,
      then exactly one style profile exists for that blogger and platform with the identity fields (id, platform, accountId) — `id` being the profile's stable identifier, which is also the opaque reference offered to the user side — the display fields (displayName, one-line positioning), and the expression attributes (tone, catchphrases) and values, together with internal sample-count and distillation-time metadata that is not part of the publicly displayed profile.

- [x] **AC-UB001-06**
      Given a request produces a profile from at most 30 eligible samples,
      when the profile is produced and published,
      then it is published with the actual sample count recorded and the Management Interface labels it as a low-sample profile, and publishing is not blocked by the threshold, while a profile produced from more than 100 eligible samples is published without that label.

- [x] **AC-UB001-08**
      Given the uploaded file is invalid, or the request fails at any step for any reason,
      when the failure is reported,
      then no style profile is created or altered by that request, the failure is presented with a stable admin-facing code, and no protected implementation detail is exposed.

- [x] **AC-UB001-09**
      Given a request failed, or a profile already exists for that blogger and platform,
      when the administrator uploads an export for that account again,
      then the same single submission action is used with no separate retry entry, and on success exactly one current profile remains — the previous content, including a previously published one, is replaced and no historical version is retained or viewable.

- [x] **AC-UB001-10**
      Given a request has succeeded,
      when the profile is produced,
      then it is published immediately as part of that same upload request, without a draft state, an approval step, a review state machine, a rejection path, or a separate confirmation action.

- [x] **AC-UB001-11**
      Given a profile is published,
      when the administrator unpublishes it,
      then it is no longer part of the subsequently selectable user-facing style set, while already generated candidates and in-flight requests remain unaffected.

- [x] **AC-UB001-20**
      Given posts were read during a run,
      when the run completes, whether it succeeded or failed,
      then no copy of the original post text is saved as product data, and the Management Interface offers no delete action for such material because none is retained.

**实现清单**

- [x] 上传 JSON 解析（200 条 / 2 MB，仅内存）
- [x] 蒸馏 + 单聚合落库（`content-generation-service` 唯一写者）
- [x] 管理端列表 / 详情 / 下架
- [x] admin-web 同源 rewrite 传输
- [x] 管理端深色视觉层（VISUAL-001 → -002）

**caps**

- 可改：`apps/admin-web/**`
- 可新建：`apps/admin-web/app/blogger-style/admin-rail.tsx`
- 可加依赖：`@fontsource/exo-2`、`@fontsource/roboto`、`@fontsource/open-sans`
- 禁止：`apps/bff/**`、`apps/content-generation-service/**`、`next.config.ts`、`.github/**`

> 这是 VISUAL-002 那一轮的授权；若再次进入 In Dev，需重新批准。

**外部链接**

- 设计载体：Penpot `mgmt-portal`

**历史**

- 2026-11-03 created（planner）
- 2026-11-03 → Ready for dev（human：UI 验收通过、技术设计已确认、契约批准）
- 2026-11-03 → In Dev（developer）
- 2026-11-06 → In Test（developer：verify:static PASS、285 tests、8/8 集成）
- 2026-11-06 → In UAT（reviewer：Code Review R2 APPROVED）
- 2026-11-07 → In Dev（human：新增传输与视觉增量）
- 2026-11-08 → In Test（developer：278 tests、10/10 自动截图）
- 2026-11-09 → In UAT（reviewer：R2 APPROVED、9/9 条有效 AC 完成）

## Released

### US-SURVEY-001 — Generate platform-appropriate social copy

**Story**

As a user who finds social-media writing difficult, I want to generate platform-appropriate candidates from my real experience, selected keywords, and optional images, so that I can share better content with less writing effort.

**Actor**

`PERSONA-SURVEY-001`

**Business Value**

The user receives usable alternatives without needing to understand platform copywriting conventions or write from a blank page.

**Preconditions**

- the public Survey Page is available;
- one of the two target platforms can be selected;
- no account or login is required.

**Acceptance Criteria**

- [x] **AC-US001-01**
      Given the user is on the Survey Page,
      when the platform selector is shown,
      then the user must choose exactly one of X or Xiaohongshu before generation is available.

- [x] **AC-US001-02**
      Given the fixed 15-keyword list is shown,
      when the user selects keywords,
      then at least 3 and at most 6 may be selected, and attempting a seventh selection is prevented with an understandable limit message.

- [x] **AC-US001-03**
      Given the user enters experience text,
      when leading and trailing whitespace is ignored,
      then the input must contain 10–300 visible Chinese characters before generation is available.

- [x] **AC-US001-04**
      Given the user chooses supporting images,
      when the images are validated,
      then zero to four JPG/PNG source images are accepted, each source image is no larger than 5 MB, every accepted image can be previewed and removed, and the system automatically prepares each transmitted image below 1,000,000 bytes before generation.

      If local image preparation has not completed or cannot satisfy the upload contract without crossing the approved clarity guardrail, generation remains unavailable for that image and the user can remove or replace it. The original source image is never transmitted.

- [x] **AC-US001-05**
      Given all required inputs are valid,
      when the user selects Generate,
      then the current inputs are locked, duplicate submission is prevented, and exactly one generation request is initiated for that user action.

- [x] **AC-US001-06**
      Given generation succeeds,
      when results are displayed,
      then exactly three candidates are shown with materially different openings, dominant details, organization, and emphasis:

      1. core highlight (`highlight`);
      2. concrete scene (`scene`);
      3. personal feeling (`feeling`).

- [x] **AC-US001-07**
      Given X is selected,
      when generation succeeds,
      then every candidate has no title, uses concise Chinese social copy, and respects the current X Prompt limits for body length, emoji, and hashtags.

- [x] **AC-US001-08**
      Given Xiaohongshu is selected,
      when generation succeeds,
      then every candidate contains a title, body, and 3–5 relevant hashtags and can be copied as one complete block.

- [x] **AC-US001-09**
      Given the system generates content,
      when it uses the supplied material,
      then experience text remains the detailed factual source, keywords remain user-selected emphasis, images contribute only directly observable information, and no unsupported names, locations, prices, people, relationships, consumption items, service events, tastes, or effects are invented.

- [x] **AC-US001-10**
      Given the backend cannot return three valid candidates for any content, provider, response-Contract, or internal reason,
      when it returns a non-success result with a stable error code,
      then no partial candidates are displayed, all inputs remain available, and the interface presents the user-facing message mapped from that code.

- [x] **AC-US001-11**
      Given any generation failure has been returned,
      when the failure is displayed,
      then the system does not retry automatically and lets the user choose whether to generate again manually with the preserved inputs.

- [x] **AC-US001-12**
      Given candidates are displayed,
      when the user selects Copy,
      then the complete candidate is placed on the clipboard and visible copy-success feedback is shown.

      For Xiaohongshu the copied order is:

      ```text
      Title

      Body

      #tag1 #tag2 #tag3
      ```

- [x] **AC-US001-13**
      Given a successful result is visible,
      when the user changes the platform, keywords, experience, or attached images,
      then the old result is cleared before a new result can be generated.

- [x] **AC-US001-14**
      Given the Survey is displayed on a supported mobile or desktop viewport,
      when the user completes any required step or views any required state,
      then the content hierarchy, controls, validation, image previews, generating state, result cards, and copy actions remain readable and operable without unintended horizontal page scrolling or inaccessible primary actions.

      **Related Business Rules**

      - `BR-SURVEY-001` through `BR-SURVEY-015`

      **Verification Strategy**

      | Acceptance Criteria | Primary planned verification layer | Additional planned evidence |
      |---|---|---|
      | `AC-US001-01`–`04` | Domain/Application plus UI component | Browser happy path only where naturally exercised |
      | `AC-US001-05` | Application/Adapter | Browser happy path |
      | `AC-US001-06`–`09` | Provider Contract fixtures plus Application/Adapter | separately authorized live Qwen verification |
      | `AC-US001-10`–`11` | Application/Adapter with deterministic doubles | no negative-path Browser E2E required |
      | `AC-US001-12`–`13` | UI component | Browser happy path |
      | `AC-US001-14` | UI component/responsive layout | the two Browser happy paths use different representative viewports |

      Browser E2E remains deliberately minimal. The following two happy-path specs pass against the stable interfaces, interactions, deterministic local services, and Provider fixture:

      - X text-only happy path;
      - Xiaohongshu one-image happy path.

**实现清单**

- [x] `public-web` Survey 页面与图片本地预处理
- [x] `bff` options / generations 路由
- [x] `keywords-context-service` 15 关键词目录与 3–6 校验
- [x] `content-generation-service` 生成用例 + Qwen 适配器
- [x] 两条 Browser E2E 路径

**caps**

（已 Released，不再约束）

**外部链接**

（无）

**历史**

- 2026-08-21 created / 契约批准（human）
- 2026-08-23 Code Review APPROVED、Final Audit PASS WITH WARNINGS
- 2026-08-24 推送 + 部署 + 人工校验通过（human-reported；历史证据，非当前 HEAD）
- 2026-08-26 closed（human）

---

## 列 DoD

| 列 | 进入条件 | 谁能移入 |
|---|---|---|
| Backlog | Story 一句话已写 | 任何人 |
| In Analysis | 随时可进入 | 任何人 |
| Ready for dev | AC 全部为 GWT；`caps` 已写；UI 设计验收通过（不涉及 UI = N/A）；技术设计已与 Planner 确认；Human 批准 | Human |
| In Dev | — | developer |
| Ready for test | 实现完成；自测通过；全量自动化测试通过；自动化浏览器截图通过（不涉及 UI = N/A） | developer |
| In Test | — | reviewer |
| In UAT | Code Review APPROVED、无 Blocking | reviewer |
| Blocked | 需要Human 确认 | Human |
| Released | Human 推送 → 部署 → 手工验收 | Human |
