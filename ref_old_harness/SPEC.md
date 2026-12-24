# Current Product Specification

> Owner: `SPEC.md` owns the current Product Truth for Personas and Actors, Business Rules, Product Data Semantics, External Behavior and Contracts, Explicit Non-goals, and Open Product Decisions. **User Stories and Acceptance Criteria are authoritative in `BOARD.md`** (Human decision 2026-11-10); this file cites their stable IDs only and never duplicates their text.
>
> Status labels distinguish `original requirement`, `confirmed`, `proposed`, `implemented`, and evidence levels. Human-approved behavior is not implemented unless executable evidence says so.

## 1. Product Overview

AI-Assisted Content Generation helps people who find social-media writing and sharing difficult turn a real positive experience into better Chinese sharing copy.

The first confirmed product scenario is a public Survey Page. A user selects a target platform, chooses experience keywords, writes a short account of the real experience, optionally uploads images, and generates three platform-appropriate candidates that can be copied for later use.

Current product boundary:

- target user: a public user who has a real positive experience but needs help organizing a social-media post;
- primary value: lower the writing and sharing barrier, not automate publishing;
- target platforms: X and Xiaohongshu only;
- language: Simplified Chinese only;
- no business, merchant, product, or preset scenario is bound to the Survey;
- generation inputs are only the user's selected keywords, experience text, and optional images;
- generated content remains a first-person consumer account and must not fabricate specific facts.

The protected Project Brief also contains longer-term requirements for an authenticated Management Interface, configurable contexts, plugin styles, multi-provider LLM support, observability, Prompt versioning, and A/B testing. Those requirements are not part of this first Survey scenario unless explicitly included in a future Human-approved Increment.

## 2. Current Capability Status

The closed `SURVEY-001-INC-001` candidate implements the approved Survey vertical slice across `public-web`, `bff`, `keywords-context-service`, and `content-generation-service`. At that candidate's observation point the independent evidence recorded five-project typecheck/lint/test PASS with `151/151` tests, affected Content Service focused tests 44/44 PASS, its full suite 55/55 PASS, and affected typecheck/lint/build PASS; the current five-project suite reports **278** tests (content-generation-service 133 / bff 40 / admin-web 29 / public-web 61 / keywords-context-service 15 — `PROJECT-STATE.md` §8.2, `README.md`); the `285` figure is the superseded pre-INC-002 observation, the `−16` difference at the 2026-11-06 point being the `BLOGGER-STYLE-001-INC-002` deletion of the BFF CORS specs (−11 and −12 route-level CORS cases, `+3` new no-CORS assertions) and the added admin-web `api.spec.ts` (`+4`), with a further `+9` since then from the admin-web visual-layer increments (`269` → `275` → `278`). Prior five-project build and exactly-two-path Browser E2E 2/2 evidence remains valid. Live Qwen, remote CI for the Survey path, staging, Production, and continuous-health evidence remain incomplete and are not claimed.

| Capability | Status | Current boundary |
|---|---|---|
| Public Survey Page | confirmed / implemented at current evidence scope | Human-approved Product/UX Contract in `BOARD.md` (`US-SURVEY-001`); responsive Survey journey implemented at `/` |
| Responsive Survey layout | confirmed / implemented / browser verified at current evidence scope | one coherent journey is implemented for mobile and desktop; exactly the two approved representative Browser paths pass |
| Keyword selection | confirmed / implemented at current evidence scope | fixed 15-keyword list; select 3–6; not configurable in this scenario |
| Experience input | confirmed / implemented at current evidence scope | required; 10–300 visible Chinese characters after trimming |
| Optional image input | confirmed / implemented at current evidence scope | 0–4 JPG/PNG source files; each at most 5 MB; automatic local preparation below 1,000,000 bytes per transmitted image; preview/remove included |
| Platform selection | confirmed / implemented at current evidence scope | X or Xiaohongshu; one is required; X is selected by default on first load (the user may switch to Xiaohongshu) |
| Three candidate generation | confirmed / implemented at current evidence scope | `highlight`, `scene`, `feeling`; materially different content angles |
| X copy style | confirmed / implemented at current evidence scope | no title; concise body; at most 1 emoji and 2 hashtags under the current Prompt Contract |
| Xiaohongshu copy style | confirmed / implemented at current evidence scope | title, body, and 3–5 hashtags; complete-card copy behavior |
| Image-grounded generation | confirmed / implemented at current evidence scope | images may contribute only directly observable details; uncertain details are omitted; live Qwen evidence remains absent |
| Copy result | confirmed / implemented at current evidence scope | result is not editable; each complete candidate can be copied |
| Qwen multimodal generation | Human-approved technical constraint / implemented at current evidence scope | pinned adapter for `qwen3.7-plus-2026-05-26` with `enable_thinking: false`; deterministic adapter evidence exists, but no live Qwen verification is claimed |
| Authenticated Management Interface | original requirement / not implemented / excluded from this scenario | retained for a future lifecycle |
| Configurable keywords and Prompts | original requirement / not implemented / excluded from this scenario | current keywords and two platform Prompts are hardcoded |
| Prompt versioning and A/B testing | original requirement / not implemented / excluded from this scenario | explicitly deferred |
| Dynamic style plugins | original requirement / not implemented / excluded from this scenario | explicitly deferred |
| Analytics and product metrics | original requirement / not implemented / excluded from this scenario | no analytics dashboard or KPI instrumentation in this scenario |
| Blogger Style Feature — style distillation and optional style selection | Human-approved Product Definition / management side implemented (Code Review APPROVED 2026-11-03 and visual layer Code Review APPROVED 2026-11-07); Human closure completed 2026-11-07; user side not implemented | one X account per profile: the administrator uploads an export produced outside the system with `twitter-cli`, and one synchronous request distils and publishes the profile (`CYCLE-018 / BLOGGER-STYLE-001`: `US-BLOGGER-001` / `US-BLOGGER-002` and `AC-UB001-01` – `AC-UB001-21` in `BOARD.md`; `BR-BLOGGER-01` – `BR-BLOGGER-22` and section 6.1 below); the user-side selector is optional and limited to published X profiles; no KOL account master data exists beyond the profile's own identity fields (`platform`, `accountId` taken from the uploaded export), no in-system retrieval of X or any other external social content, and no identity imitation (`BR-BLOGGER-15`); the management side is implemented and locally verified — automated-test and real local Docker PostgreSQL integration evidence for the product flow, plus a local stub-backed `browser verified` capture set for the visual layer (`PROJECT-STATE.md` §8.2) — while the user-side selector and style injection, and the management-side trial generation, remain unimplemented; no deployed-site Browser, container, remote-CI, deployment, staging, Production, or live-Provider evidence is claimed |
| Third-party sharing or publishing | explicitly excluded from this scenario | copy only; publishing is a future scenario |
| CI/CD and five-unit runtime shell | implemented at current local/automated-test evidence scope | The bounded `CICD-004` realization recognizes exactly the three approved governance-support paths, runs the delivery/governance verification bundle in Detect, preserves genuine-unknown fail-closed behavior, and uses the existing all-five `package.json` shared effective input for the current recovery candidate; no Product behavior changes or remote recovery evidence are claimed; evidence history is owned by `REVIEW.md` |

## 3. Personas and Actors

### `PERSONA-SURVEY-001` — Social-sharing writer

A public user who:

- has a real positive experience and may have supporting photos;
- wants to share it on X or Xiaohongshu;
- finds writing, structuring, or adapting social copy difficult;
- wants several ready-to-copy alternatives without learning copywriting techniques;
- does not need an account, draft history, editing, or direct publishing in the current scenario.

External actors relevant to later Architecture planning:

- Alibaba Cloud Model Studio / Qwen provider;
- the browser clipboard.

X and Xiaohongshu are selected output styles in this scenario, not integrated publishing systems.

### `PERSONA-BLOG-001` — Blogger Style Feature administrator

A management-side user who:

- operates the unauthenticated internal Management Interface for the Blogger Style Feature;
- produces an export of one X account's recent posts with the off-system `twitter-cli` tool and uploads that file, waiting for the single synchronous request to finish;
- unpublishes the resulting blogger style profile when it should leave the selectable set (publishing itself is automatic on success);
- may run one trial generation with a style profile to judge that profile before or after publishing;
- does not review, approve, reject, or edit profile content: the submission is the confirmation, and the profile is published on success without an approval step;
- is not authenticated in this cycle, and no administrator identity, role, or account model is defined here.

### `PERSONA-BLOG-002` — Public Survey user (Blogger Style Feature)

A public user who:

- uses the existing public Survey journey and requires no account or login;
- finds social-media writing difficult and wants help with **expression**, not with inventing experiences;
- may optionally select one available blogger style to shape how the generated candidates are written;
- may ignore style selection entirely, in which case the Survey behaves exactly as it does today;
- remains the only source of identity and facts in the copy: the candidates stay that user's own first-person account of a real experience.

External tool relevant to the Blogger Style Feature — **human-side, not a system dependency**:

- `twitter-cli` — the Human-chosen tool used **outside the system** to export an account's recent posts. The service never invokes it, never contacts X, and holds no X credentials. Its exported JSON is the upload contract (`SPEC.md` §6.1); no compatibility API, rate contract, or failure taxonomy for it is defined here.

The Blogger Style Feature treats X as its only platform in scope, but it does not restrict the existing Survey platform selection: `BR-SURVEY-002` remains unchanged, and the user-side style selector is filtered by the platform the user selects (`BR-BLOGGER-19`).

## 4. User Stories and Acceptance Criteria (index only; authoritative text in BOARD.md)

> **Ownership (2026-11-10, Human decision).** User Stories and Acceptance Criteria are authoritative in `BOARD.md`; they are not duplicated in this file. **Every `US-*` and `AC-*` identifier cited anywhere in `SPEC.md` resolves to `BOARD.md`.**
>
> The Story text, the Actor, the Business Value, the Preconditions, the Given-When-Then Acceptance Criteria, the colocated Verification Strategy, and every per-card authorization (`caps`) live on the card. This section keeps only the stable-ID index, so Product Truth stays navigable from here.

| Story | Actor | Acceptance Criteria (stable IDs) |
|---|---|---|
| `US-SURVEY-001` | `PERSONA-SURVEY-001` | `AC-US001-01` – `AC-US001-14` |
| `US-BLOGGER-001` | `PERSONA-BLOG-001` | `AC-UB001-01`, `-04`, `-05`, `-06`, `-08`, `-09`, `-10`, `-11`, `-20` |
| `US-BLOGGER-002` | `PERSONA-BLOG-002` | `AC-UB001-13` – `-19`, `-21` |

`US-BLOGGER-002` is the user-side story split out of the former composite `US-BLOGGER-001` on 2026-11-09. Retired identifiers `AC-UB001-02`, `-03`, `-07`, and `-12` are recorded on the `US-BLOGGER-001` card and are never reused.

Business Rules remain in section 5 and section 5A.

## 4A. Human-approved UX Realization

The current Survey UX realization is Human-approved. This section records only
the stable, user-observable interaction Contract and the authoritative design
references; detailed frames, components, variants, annotations, and prototype
connections remain in Penpot rather than being duplicated in a Repository
handoff document.

Authoritative design references:

| Asset | Reference | Root / page |
|---|---|---|
| Responsive Survey prototype — current design carrier | Penpot file `user-end` (fileId `d8ac01df-6646-81d2-8008-a87bb93f53cc`) | `Page 1` (pageId `d8ac01df-6646-81d2-8008-a87bb93f53cd`) |
| Responsive Survey prototype — historical reference (superseded carrier) | [SURVEY-001 — Responsive Survey Prototype v2](https://www.figma.com/design/0XPmy8QQVJqoGgGeCkHTWB) | `UX-SURVEY-001 · Prototype` (`0:1`) — retained as historical reference only; no longer the current design carrier |
| User Persona | [User Persona Design](https://www.figma.com/design/mEvaKy6aHHCgkHuR44k1Mp/User-Persona) | `2:2` |
| User Journey | [SURVEY-001 — User Journey FigJam](https://www.figma.com/board/f5HG7aeomRkKAi6HmikYuo) | `1:2` |

Current design-truth source for the user-side token set, font sizes, weights,
spacing, radii, and breakpoint behavior:

- `apps/public-web/app/globals.css` (implemented) — its CSS variables and
  component classes are the single source of truth for the user-side design
  carrier.

Current observable realization:

- the public Survey page selects platform **X** by default on first load; the
  user may still switch to Xiaohongshu, and exactly one of X or Xiaohongshu is
  still required before generation is available;
- one responsive public Survey journey preserves the sequence platform →
  keywords → experience → optional images → processing disclosure → Generate
  → results;
- desktop and mobile layouts preserve the same required inputs, validation,
  result content, copy behavior, and primary actions without unintended
  horizontal page scrolling;
- the required interaction-state domain includes `EMPTY`, `INCOMPLETE`,
  `READY`, `GENERATING`, `SUCCESS_X`, `SUCCESS_XIAOHONGSHU`,
  `GENERATION_ERROR`, `COPIED`, keyword-maximum, invalid-image,
  `IMAGE_PREPARING`, and `IMAGE_PREPARATION_ERROR` behavior;
- image preparation keeps Generate unavailable until every selected image is
  ready; a preparation failure preserves the other inputs and supports
  remove/replace recovery without sending the source file;
- successful candidates remain peer alternatives, errors preserve inputs and
  expose no protected implementation detail, explicit retry is user-initiated,
  and any input mutation clears the prior result;
- logical keyboard order follows platform → keywords → experience →
  upload/removal → Generate → Copy actions; interactive targets use 44 × 44 px
  minimum guidance, focus remains visibly distinguishable, validation/error
  meaning is not color-only, disabled labels remain readable, and status/error
  feedback uses appropriate accessible announcements.

Design approval status:

- the responsive prototype, Persona, Journey, and `UX-SURVEY-001-T1` through
  `T7` were Human-approved on 2026-08-18;
- the local-image-preparation interaction amendment
  `UX-SURVEY-001-T8` was completed and Human-validated on 2026-08-21;
- no Product, Architecture, Security, Privacy, or Data decision currently
  blocks this approved UX realization.

## 4B. User Stories and Acceptance Criteria — Blogger Style Feature

> **Ownership (2026-11-10, Human decision).** The Blogger Style Feature's User Stories (`US-BLOGGER-001`, `US-BLOGGER-002`) and their Acceptance Criteria are authoritative in `BOARD.md`; the cards carry their text, provenance, and retired-identifier record. This section keeps the scope statement only; the stable-ID index is in section 4.
>
> Scope: `CYCLE-018 / BLOGGER-STYLE-001`. The Product Definition was established and Human-confirmed with the 2026-09-15 closure of the `Discovery & Product Definition` work segment; the former composite `US-BLOGGER-001` was split into management side (`US-BLOGGER-001`) and user side (`US-BLOGGER-002`) on 2026-11-09. Stable identifiers are never reused.
>
> Current implementation status is owned by section 2.

## 5. Business Rules

### `BR-SURVEY-001` — Supported language

The current Survey scenario generates Simplified Chinese only.

### `BR-SURVEY-002` — Supported platforms

The target platform is exactly one of X or Xiaohongshu.

### `BR-SURVEY-003` — Fixed keyword catalog

The current keyword catalog is fixed and contains exactly:

1. 服务热情;
2. 响应及时;
3. 专业可靠;
4. 环境舒适;
5. 氛围感好;
6. 干净整洁;
7. 品质出色;
8. 特色鲜明;
9. 细节用心;
10. 体验流畅;
11. 方便省心;
12. 性价比高;
13. 拍照出片;
14. 超出预期;
15. 值得推荐.

### `BR-SURVEY-004` — Keyword selection range

Every generation request contains 3–6 distinct catalog keywords.

### `BR-SURVEY-005` — Experience semantics

Experience is the user's own real positive experience, is required, and contains 10–300 visible Chinese characters after trimming.

### `BR-SURVEY-006` — Grounding priority

Experience supplies detailed facts, keywords supply user-declared emphasis, and images supply directly observable supporting details. When material conflicts, experience has priority; uncertain details are omitted.

### `BR-SURVEY-007` — Candidate diversity

One successful request returns exactly three candidates using the `highlight`, `scene`, and `feeling` angles. The angles change emphasis, not the selected platform style.

### `BR-SURVEY-008` — One user action, one provider request

Each Generate action initiates exactly one provider request. JSON, Contract, or provider failure does not trigger an automatic retry.

### `BR-SURVEY-009` — Copy-only result

Generated candidates are not editable in the current scenario. Users may copy a complete candidate or change inputs and generate again.

### `BR-SURVEY-010` — Transient user material

Experience text, images, candidates, and any model-facing intermediate representation are used only for the current request and do not form a user history.

### `BR-SURVEY-011` — Hardcoded current Prompt boundary

X and Xiaohongshu each use one hardcoded Prompt. Prompt configuration, version management, A/B testing, and dynamic plugins are not part of the current scenario.

### `BR-SURVEY-012` — Model boundary

The current model is the fixed Alibaba Cloud Model Studio snapshot `qwen3.7-plus-2026-05-26` with thinking disabled. It receives text and optional images in one request and returns text/JSON content.

### `BR-SURVEY-013` — Responsive experience

The current Survey provides one coherent Product journey across mobile and desktop layouts. Responsive realization must not remove required inputs, states, candidate content, or copy behavior. Exact breakpoints and visual rearrangement are owned by UX Design rather than fixed as Product semantics.

### `BR-SURVEY-014` — Backend failure status boundary

Every predictable business failure from the generation API returns HTTP `422` with one stable business error code and safe user-facing message. Every other unexpected code/runtime failure returns HTTP `500` with a generic public error response; the detailed cause is written only to protected, sanitized backend logs. The current scenario does not define a rate-limit error. Neither category triggers an automatic model retry or returns partial candidates.

### `BR-SURVEY-015` — Local image preparation boundary

The user-facing source-file limit is 5 MB per JPG/PNG image. Before transmission, each selected image is processed locally into a request-scoped upload copy below 1,000,000 bytes while preserving aspect ratio, correcting orientation, and avoiding upscaling. The initial maximum long edge is 1920 px; an input whose long edge is at least 1280 px is not reduced below 1280 px. Processing uses bounded adaptive encoding and resizing rather than unbounded quality reduction. If the byte target cannot be met within that clarity guardrail, the image fails local preparation and must be removed or replaced. The source image is not transmitted or persisted. Generation cannot start until all selected images have completed preparation successfully.

## 5A. Business Rules — Blogger Style Feature

> Scope: `CYCLE-018 / BLOGGER-STYLE-001`. Provenance classes are stated explicitly
> per rule: a rule is either **Human-confirmed** in `REVIEW.md` (2026-09-09 /
> 2026-09-10; plus the 2026-09-15 Human rulings on the sample-count boundary in
> `BR-BLOGGER-05` and on the read cap in `BR-BLOGGER-04`), or **derived** from
> those confirmed decisions as recorded in the `REVIEW.md` section
> "由已确认决定推导（明确非 Human 原话）". No rule here introduces product semantics
> that the Human has not confirmed or that does not follow mechanically from a
> confirmed decision.

### `BR-BLOGGER-01` — Platform scope

Only X is opened for the Blogger Style Feature in this cycle. Xiaohongshu style support is deferred to a later cycle. *(Human-confirmed)*

### `BR-BLOGGER-02` — Whitelist boundary *(Withdrawn 2026-10-21)*

*Withdrawn 2026-10-21 — this cycle has no whitelist. An administrator enters an X account ID/username directly and the single synchronous request reads and distils it. The residual check is account-identifier format validation only, which is not a business boundary. The identifier is retained and is not reused.*

### `BR-BLOGGER-03` — One platform per profile

Every blogger style profile is bound to exactly one platform. The same blogger on a different platform is a separate profile. *(Human-confirmed; restated 2026-10-21 — the separate "entry" concept no longer exists)*

### `BR-BLOGGER-04` — Source material is an uploaded export

The material is an export file produced **outside the system** with `twitter-cli`; the service performs no network read of X and holds no channel credentials. At most the 50 most recent posts by creation time are considered, and only original text posts: pure reposts and pure image/video posts are excluded. Advertising and giveaway posts are **not** excluded in this cycle, by explicit Human decision of 2026-10-22. *(Human-confirmed — read cap 2026-09-09, raised 100 → 200 on 2026-09-15; revised 2026-10-22: upload replaces server-side reading, the advertising/giveaway exclusion is withdrawn, and the cap is reduced from 200 to 50)*

### `BR-BLOGGER-05` — Sample threshold is a soft label

The distillation sample threshold is N = 30. A profile produced from at most 30 eligible samples may still be published, and the Management Interface labels it as having an insufficient sample. *(Human-confirmed — soft-label semantics recorded 2026-09-09 / 2026-09-10. Current values are the Human rulings of 2026-10-22: the boundary is "at most 30, including exactly 30", and the read cap in BR-BLOGGER-04 was lowered to 50 so that the label keeps its information content. Earlier values were N = 100 with a read cap of 200, set on 2026-09-15.)*

### `BR-BLOGGER-06` — Upload triggers distillation and publishing is immediate

An administrator uploads one export file, and that same request parses it, distils it, and publishes the result. A successful request publishes the profile directly: there is no draft, review, or rejection state machine, and the upload itself counts as confirmation. *(Human-confirmed; revised 2026-10-21 for the synchronous model and 2026-10-22 for the upload path)*

### `BR-BLOGGER-07` — Overwrite, no history

Re-triggering distillation for the same blogger and platform directly overwrites the existing entry. Only the current profile is kept; no historical version is retained and none is viewable. *(Human-confirmed)*

### `BR-BLOGGER-08` — Asynchronous execution and execution states *(Withdrawn 2026-10-21)*

*Withdrawn 2026-10-21 — execution is now a single synchronous request. No execution state is modelled or displayed: the request either succeeds and the profile is published, or it fails with a stable admin-facing code and writes nothing. The identifier is retained and is not reused.*

### `BR-BLOGGER-09` — Retry is re-uploading

Retry after a failure is performed by uploading an export for the same account again. No dedicated retry entry, control, or screen is added; because `BR-BLOGGER-07` already defines overwrite semantics, re-uploading is the only retry path. *(Derived; restated 2026-10-21 for the synchronous model and 2026-10-22 for the upload path)*

### `BR-BLOGGER-10` — No original post text is retained

No original post text is saved. What is retained is the style profile along with the sample count and the distillation time. The Management Interface offers no delete action, because no original material is stored. *(Human-confirmed)*

### `BR-BLOGGER-11` — Read material is never user-visible

Read posts are input to distillation only. No post content is published, displayed to public users, or otherwise made user-visible. *(Human-confirmed)*

### `BR-BLOGGER-12` — Sample metadata is management-only

The sample count and the insufficient-sample label are distillation metadata and are displayed on the management side only; they do not appear on the user side. This is consistent with the confirmed rule that distillation metadata is internal / management-display information. *(Derived)*

### `BR-BLOGGER-13` — Style affects expression only

Style influences only how the copy is expressed. It never changes what the copy says. *(Human-confirmed)*

### `BR-BLOGGER-14` — Facts remain the user's own

The copy remains the first-person expression of the Survey user's own real experience. The existing factual-grounding Contract of `AC-US001-09` and `BR-SURVEY-006` is inherited unchanged. *(Human-confirmed)*

### `BR-BLOGGER-15` — No identity or experience imitation

The system does not imitate the blogger's identity, experience, or claims. *(Human-confirmed)*

### `BR-BLOGGER-16` — No facts from the read posts

Specific facts taken from the read material are not carried into user copy. *(Human-confirmed)*

### `BR-BLOGGER-17` — Candidate diversity is preserved

The three candidates still have to remain materially different from one another, so `AC-US001-06` stays in force unchanged under any style. *(Human-confirmed)*

### `BR-BLOGGER-18` — Platform format constraints never change with style

Platform formatting is not altered by style. For X: no title, at most 1 emoji, at most 2 hashtags. *(Human-confirmed)*

### `BR-BLOGGER-19` — Style selection is an optional enhancement

Style selection is optional and defaults to the no-style option, which remains always available. When no style is available or the user selects none, the current generation logic is preserved completely and the user side gains no additional empty state or branch. *(Human-confirmed)*

### `BR-BLOGGER-20` — Selector is filtered by the target platform

The selector offers only profiles bound to the currently selected platform. *(Human-confirmed)*

### `BR-BLOGGER-21` — Unpublishing only affects the future selectable set

Unpublishing a profile affects only the set of profiles selectable afterwards. Results that were already generated follow the transient semantics of `BR-SURVEY-010` and are unaffected; requests already accepted continue to completion. *(Derived; revised 2026-10-21 — the whitelist-removal half is withdrawn together with `BR-BLOGGER-02`)*

### `BR-BLOGGER-22` — Trial-generation semantics *(Withdrawn 2026-11-09)*

*Withdrawn 2026-11-09 — the management-side trial generation was retired from Product Truth together with `AC-UB001-12`; no trial generation exists in this cycle. The identifier is retained and is not reused.*

## 6. Product Data Semantics

| Term | Product meaning |
|---|---|
| Survey Page | Public, no-login page for collecting one transient generation request |
| Platform | Required output-style selection: X or Xiaohongshu |
| Keyword | One approved positive experience descriptor from the fixed catalog |
| Experience | The user's required first-person account of a real positive experience |
| Image | Optional visual support for the same experience; never an independent source of hidden events |
| Candidate | One complete, copyable, non-editable result |
| Candidate Angle | The dominant content emphasis: `highlight`, `scene`, or `feeling` |
| Generation Error | Any backend non-success result. One stable backend error code selects the user-facing message; the Product presents a single failure state and never partial candidates |

No database identity, retained lifecycle, ordering across requests, user history, or cross-request ownership is defined for these transient values.

## 6.1 `BLOGGER-STYLE-001` Product Data Semantics

The Blogger Style Feature introduces Product-owned values that outlive a single generation request. This section defines their **product meaning only**. It deliberately does not decide whether or how they are persisted: persistence and bounded context are assigned to the Domain/Architecture stage (see section 9).

| Term | Product meaning |
|---|---|
| Blogger style profile | The single current distilled profile produced for one X account on one platform. Identity fields: `id`, `platform`, `accountId` — `id` is the profile's stable identifier and is also the opaque reference the user side sends back when a style is selected; it is not displayed. Display fields shown to public users: `displayName` (the factual account display name) and a one-line positioning generated by distillation. Internal expression fields: `tone`, `catchphrases`, `values`. |
| Blogger source material | The posts contained in one uploaded export file, used as input to distillation only. The service performs no network read of X and holds no channel credentials. The material is never stored and never shown to any user. |
| Distillation metadata | The actual sample count, the insufficient-sample label, and the distillation time. It is management-side display information only and is not part of the profile's public content fields. |
| Trial generation | One management-side sample produced with a style profile through the real Provider. It is transient, is not persisted, is not user-visible, and does not participate in the public user generation path. |

> **Revised 2026-10-21 (Human-approved Product Truth amendment).** Two terms were
> removed: **Whitelist Entry** (the admission boundary no longer exists — an
> administrator enters an account directly) and **Execution state** (distillation
> is one synchronous request, so no execution state is modelled or displayed).
> The remaining terms keep their meaning; the profile row now names `id` as the
> stable identifier and as the opaque reference sent back by the user side.
>
> **Revised 2026-10-22.** The service no longer reads X: material arrives only as
> an uploaded `twitter-cli` export, the account identity is taken from that file,
> and advertising / giveaway posts are no longer excluded. The profile,
> metadata, and trial-generation terms are unchanged.

Field-visibility boundary:

| Value | Public user side | Management side |
|---|---|---|
| `displayName` | visible | visible |
| one-line positioning | visible | visible |
| `tone`, `catchphrases`, `values` | not visible | visible |
| `id` | not displayed; returned as an opaque selection reference | visible |
| `accountId`, `platform` | not shown as profile content | visible |
| sample count / insufficient-sample label | not visible | visible |
| distillation time | not visible | visible |
| trial-generation result | not visible | visible, transient |
| original post text | never exists as stored product data | never exists as stored product data |

Retention and replacement semantics:

- a profile has no version history. Re-submitting distillation for the same blogger and platform replaces the current profile, including a currently published one (`BR-BLOGGER-07`);
- unpublishing a profile changes only the future selectable set and does not rewrite or delete any completed result (`BR-BLOGGER-21`);
- original post text is not a product data item: there is no stored copy, and therefore no deletion entry for it (`BR-BLOGGER-10`);
- no ordering across requests, no per-request user history, and no cross-request ownership is defined for these values beyond the single current profile per blogger and platform.

## 7. External Behavior and Contracts

- The Survey Page is public and requires no login.
- Generate is available only after local input requirements are satisfied.
- Inputs are locked during one in-flight request.
- Results are all-or-nothing: three valid candidates or one generation error.
- Every generation error uses one backend error code that maps to a specific safe user-facing message; low-level infrastructure detail is not exposed.
- Predictable business errors use HTTP `422`; unexpected runtime/code errors use HTTP `500` and expose no detailed cause to the client.
- The system does not automatically retry a failed model or Contract response.
- Editing any input clears prior results.
- X copy consists of the complete body and any returned hashtags.
- Xiaohongshu copy consists of title, blank line, body, blank line, and hashtags.
- The interface does not publish to X or Xiaohongshu.
- User material is sent to the selected Qwen provider for the current request; the UX must disclose this external processing boundary before submission.

Blogger Style Feature (scope `CYCLE-018 / BLOGGER-STYLE-001`; Product Definition established and Human-confirmed with the 2026-09-15 closure of the `Discovery & Product Definition` work segment; the management side is implemented with Code Review `APPROVED` on 2026-11-03 and its visual layer Code Review `APPROVED` on 2026-11-07, with Human closure completed 2026-11-07, while the user side — and the management-side trial generation — is not implemented):

- an administrator uploads a JSON export of one X account's recent posts, produced outside the system with `twitter-cli`, and that single synchronous request parses and distils it; the service itself never contacts X and holds no X credentials;
- a successful request publishes the profile directly, and a profile distilled from at most 30 eligible posts is labelled as having an insufficient sample;
- a failed request writes nothing, returns a stable admin-facing code, and leaves any existing profile unchanged;
- no execution state is displayed and no asynchronous work is started: the management side waits on the one request;
- the management side offers one trial generation per profile through the real Provider, and that result is transient and management-only;
- the public user side offers an optional style selection that defaults to no style and is filtered by the selected platform;
- when no style is available or none is selected, user-visible behavior is exactly the existing Survey behavior;
- applying a style changes only expression: platform formatting, the three distinct candidate angles, and the existing factual-grounding Contract are unchanged;
- no blogger identity, experience, claim, or specific fact from the read posts appears in user copy;
- no original post text is stored, and profile content is replaced rather than versioned.

Concrete HTTP routes, DTOs, upload transport, service/data ownership, and provider-adapter boundaries are frozen by the Human-approved `ARCHITECTURE.md` section 12A rather than by this Product Contract. Exact implementation classes, internal route names, timeout configuration, and dependency choices remain bounded Increment implementation details.

## 8. Explicit Non-goals

The following are explicitly excluded from the current Survey scenario:

- English or other languages;
- Weibo or any platform beyond X and Xiaohongshu;
- a KOL / account master-data concept beyond a profile's own identity fields (`platform`, `accountId` taken from the uploaded export) — no KOL registry, standalone KOL identifier, or account master data; no in-system retrieval of X or any other external social content (no network read, no channel credential, no in-system CLI); and no identity imitation — no blogger identity, biography, experience, claim, or person-voice, and no specific fact from the read posts, in user copy (`BR-BLOGGER-15`, `BR-BLOGGER-16`, `AC-UB001-17`). Style distillation is **not** excluded: it is defined in sections 4B, 5A, and 6.1 (`CYCLE-018 / BLOGGER-STYLE-001`) and runs only on the administrator's uploaded export (`BR-BLOGGER-04`); in-system retrieval followed by style learning is not approved;
- authenticated user accounts;
- drafts, history, saved generations, or cross-request retention;
- editing generated candidates;
- third-party sharing or automatic publishing;
- keyword or Prompt configuration;
- Prompt versions, A/B tests, and dynamic plugins;
- analytics dashboard, product KPI instrumentation, and style-popularity reporting;
- Management Interface work;
- multiple LLM providers, routing, or failover in this scenario;
- automatic provider or JSON/Schema retry;
- broad Browser E2E coverage or negative-path Browser E2E suites.

These exclusions bound the first Survey scenario. They do not delete longer-term original requirements from the protected Project Brief.

## 8.1 Explicit Non-goals — Blogger Style Feature

> Scope: `CYCLE-018 / BLOGGER-STYLE-001`. This is the Human-confirmed Excluded set
> for that cycle. It was recorded separately so that the existing section 8 text
> was left untouched until the Truth revision; that revision was executed on
> 2026-11-03 (`REVIEW.md` section 63).

Included in the cycle for contrast: the management side (uploading a `twitter-cli` export, the single synchronous distillation request, publishing/unpublishing, viewing the profile, and one trial generation) plus the public Survey side (optional style selection and style injection into generation) plus the persistence this requires.

Excluded — Human-confirmed out of scope for this cycle:

- a review / approval / rejection state machine for profiles;
- style popularity metrics or any style-level analytics;
- an online authorization flow for bloggers;
- user-defined custom styles;
- editing generated candidates;
- automatic publishing to X or any other platform;
- user accounts on either the management side or the user side;
- cross-platform universal styles;
- asynchronous execution, background workers, queues, or any execution-state display: this cycle distils inside one synchronous request;
- any in-system access to X — network reads, channel credentials, logins, or automatic fetching — and any advertising/giveaway detection: material arrives only as an uploaded export;
- any post content being visible to public users;
- preview surveys, any management-side trial generation (retired 2026-11-09), and analytics in the Management Interface;
- authentication for the Management Interface: this cycle builds an unauthenticated internal tool, so the protected Project Brief's authenticated-Management-Interface requirement remains unmet and administrator identity/authentication stays open;
- claiming any mapping between this cycle and the Project Brief's `EX-004` platform review-style plugin concept: the Human explicitly directed that no such connection is asserted, and `EX-004` / `KF-006` / `KC-007` keep their existing states.

Deferred — not excluded, and not part of this cycle:

- Prompt versioning and A/B testing;
- multiple-model routing;
- automatic periodic refresh of distillation;
- automatic profile invalidation;
- Xiaohongshu (or cross-platform) style support.

Compliance boundary recorded as a Human decision: blogger authorization is obtained offline and is not processed by this system or in any online flow; within the system, entering an account is treated as the administrator's assertion that the blogger is already authorized; and no compliance prompt is added on either the user side or the management side.

> **Revised 2026-11-03 (Human-approved Product Truth amendment).** The two conflicting exclusions recorded above in sections 2 and 8 have been reconciled with the Blogger Style Feature defined in sections 3, 4B, 5A, and 6.1: the section 2 capability row then stated the feature at `Human-approved Product Definition / not implemented` (its status has since been re-synchronized to the current state; see the row itself), and the section 8 non-goal now excludes only a KOL / account master-data concept beyond a profile's own identity fields, in-system retrieval of X or any other external social content, and identity imitation — while style distillation from an administrator-uploaded export is defined rather than excluded. Stable identifiers, Acceptance Criteria, Business Rules, and the remaining non-goals were not changed. Decision record: `REVIEW.md` section 63.

## 9. Open Product Decisions

No Product decision currently blocks the approved `SURVEY-001` scenario. The responsive UX realization and image-preparation interaction are complete and Human-approved; that fact does not upgrade Browser, Provider, Review, deployment, or Production evidence.

Longer-term Product questions remain deferred outside this scenario: Management Interface, authentication, configuration, Prompt experiments, plugins, analytics, publishing, additional platforms, and KOL capabilities beyond the Human-confirmed Blogger Style Feature defined in sections 3, 4B, 5A, and 6.1.

## 9.1 Open Product Decisions — Blogger Style Feature

> Scope: `CYCLE-018 / BLOGGER-STYLE-001`. This subsection records how the open
> items affecting this cycle are handled. It records the Human's assignment
> decision; it does **not** decide the assigned questions.

| Decision | Topic | Status | Handling |
|---|---|---|---|
| `PD-OPEN-03` | Persistence and bounded context: whether to introduce a Product database, extend `content-generation-service`, or add a bounded context — including the relationship to the frozen "avoid/no Product database" boundary in `ARCHITECTURE.md` §12A.1 / §12A.8 | Decided by the Human on 2026-10-08 as route (a), and **revised by the Human on 2026-10-21**: a Product database introduced inside an existing service, now owned by `content-generation-service` as sole writer (the earlier `keywords-context-service` owner assignment is superseded); detail in `ARCHITECTURE.md` §12D (`AD-BLOGGER-001`, §12D.14, as amended; `AD-BLOGGER-005`, §12D.18) | Section 6.1 defines product data semantics only and fixes no persistence mechanism. Resolution: the Human took the Architecture decision on 2026-10-08 (route (a); owner `content-generation-service` after the 2026-10-21 revision; user-side style-query path through the BFF; the `ARCHITECTURE.md` §12A.1 / §12A.8 clauses amended by scope qualification rather than superseded). That decision is an Architecture decision only: it is not realized and it decides no Product semantics, Acceptance Criterion, or Business Rule here. Items still open are governed by `ARCHITECTURE.md` §12D.12. |
| X material channel implementation | How an account's posts reach the system | **Resolved by the Human on 2026-10-22: they do not.** Material is exported outside the system with `twitter-cli` and uploaded; the service performs no network read, holds no credentials, and needs no pinned runtime. `AD-BLOGGER-003` (§12D.16, evidence-first server-side sampling) is **superseded** and `OD-12D-04` is void; the upload contract is `AD-BLOGGER-006` (`ARCHITECTURE.md` §12D.19) | The upload file format is fixed as the `twitter-cli` JSON export; the service validates it and derives the account identity from it. No channel API, rate contract, or failure taxonomy is defined here. |
| `PD-OPEN-04` | Management-side authentication | Human-decided for this cycle, and a continuing open item beyond it | This cycle builds an unauthenticated internal tool; `AC-UB001-01` and its preconditions assume the interface is reachable without authentication. Administrator identity/authentication (`DQ-008` / `UN-008`) stays open, and the Project Brief's authenticated-Management-Interface requirement remains unmet. |
| — | Section 2 capability table and section 8 Truth conflict | **Resolved 2026-11-03** — revision executed after the Increment Contract obtained Human approval | The two conflicting statements were reconciled with the Blogger Style Feature; the section 2 capability row then stated the feature at `Human-approved Product Definition / not implemented` (re-synchronized to the current implemented-candidate status on 2026-11-03; see the row itself), and the section 8 non-goal keeps only the residual exclusions (KOL / account master data beyond a profile's own identity fields; in-system retrieval of X or other external social content; identity imitation). Stable IDs, AC/BR, and the remaining non-goals were unchanged. Decision record: `REVIEW.md` section 63. |

An additional open item is recorded as a Product Definition gap rather than a decision: the Blogger Style Feature introduces management-side pending and failure states and trial generation, but this cycle confirms no UX/interaction Contract for them. All management-side and user-side interaction states remain owned by the UX stage. The synchronous revision of 2026-10-21 removed the asynchronous execution states, so any interaction design for them is obsolete rather than pending.

## 10. Authoritative References

- `PROJECT-BRIEF.md` (protected): original requirements and business context;
- `AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md` (protected): lifecycle and documentation intent;
- `AGENTS.md`: durable ownership and lifecycle governance;
- `BOARD.md`: authoritative User Stories and Acceptance Criteria (stable IDs), work state, and per-column DoD;
- `PROJECT-STATE.md`: current lifecycle, implementation, review, and evidence state;
- `ARCHITECTURE.md`: current solution structure and Human-approved Survey Architecture Contract;
- `REVIEW.md`: Human-approved Product decision history and rationale.
