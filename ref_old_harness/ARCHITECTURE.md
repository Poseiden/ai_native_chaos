# Current Architecture

> Owner: `ARCHITECTURE.md` is the single authoritative current solution structure for AI-Assisted Content Generation.
> Architecture status: the Human-approved `SURVEY-001` Architecture Contract is realized by the current four-unit Survey candidate within the existing five-unit topology. Fresh independent Survey evidence includes five-project typecheck/lint/test PASS, affected Content Service focused tests PASS, its full suite PASS, and affected typecheck/lint/build PASS; prior five-project build and exactly-two-path Browser E2E 2/2 evidence remains valid. Live Qwen, remote CI for the Survey path, staging, Production, and continuous-health evidence remain incomplete. The neutral five-unit runtime shell and delivery control plane remain implemented at their existing evidence scope. `AD-CICD-004` through `AD-CICD-008` are Human-approved (AD-CICD-008 refines AD-CICD-007 with P1 quality-gated build, P2-B test-input full-chain, and P3 skeleton-preservation semantics) and realized by the current two-workflow candidate: `.github/workflows/delivery-frontend.yml` owns `public-web`, `admin-web`, and `bff`; `.github/workflows/delivery-backend.yml` owns `keywords-context-service` and `content-generation-service`; predecessor `.github/workflows/delivery.yml` is retired. The candidate preserves current-push isolation, independent group queues/conclusions, per-unit freshness, rename/removal ownership, known-no-delivery, genuine-unknown fail-closed, test-safe diagnostics, and the bounded CICD-004 governance-input/Detect-verification behavior. Developer-owned evidence records `pnpm verify:workflow` PASS with delivery `109/109`, governance `34/34`, and the focused structural negative fixtures, plus independently reproduced five-project lint/typecheck PASS, the full test suite PASS (current counts: `PROJECT-STATE.md` §8.2; repository overview: `README.md`), and five builds PASS. The repository-wide aggregate format phase (`pnpm format:check`) passes at the 2026-11-03 point in time; the earlier reservation came from a concurrent out-of-scope untracked file that has since left the working tree, so that cause is removed. This is local/static and automated-test evidence only. Historical runs `#10`, `#11`, and `#14` retain their predecessor/pre-repair scopes; no remote execution of the current two-workflow candidate, affected-application deployment/health, provider-console, staging, Production, Release, rollback, or continuous-health evidence exists. The five independent application deployment units and provider targets remain unchanged.

## 1. Architecture Status

A Domain and Architecture Contract for `CYCLE-018 / BLOGGER-STYLE-001` exists in section 12D. The Human **approved it as a whole on 2026-10-22** at its revised state; the approval is decision-level only, nothing in it is realized, and the Blogger Style Feature remains at zero implementation. **Amended 2026-11-03 (Owner Sync).** That last clause is superseded in exactly one respect: the **management side** of the §12D.6 / §12D.7 positions is now realized in source as an implementation candidate, and its transcription into §6.2 / §7.1 / §6.3 is recorded there; the **user-side style selector and style injection remain unimplemented** and management trial generation is excluded from the increment. This changes no Architecture decision and no §12A / §12D text, and it is not implementation acceptance, not a lifecycle closure, not a release, and not a deployment or browser/container/remote-CI/staging/Production claim. On 2026-10-08 the Human approved its persistence route and data-ownership decisions `OD-12D-01` / `OD-12D-02` (`AD-BLOGGER-001`, §12D.14): route (a), a Product database inside an existing service, with the user-side style-query path through the BFF, and the §12A.1 / §12A.8 Survey clauses treated as amended by scope qualification rather than superseded (applied at §12A.1, §12A.8, §6.2, and §7); the same day the Human resolved `OD-12D-03` (POC-scope acceptance that account-identifier encryption and backup are not required, with the storage form recorded as an inference — `AD-BLOGGER-002`, §12D.15), `OD-12D-04` (evidence-first channel path, prerequisites unmet and nothing verified — `AD-BLOGGER-003`, §12D.16), and `OD-12D-06` / `OD-12D-08` / `OD-12D-09` (`AD-BLOGGER-004`, §12D.17). **On 2026-10-21 the Human revised that Contract** (`AD-BLOGGER-005`, §12D.18): ownership and sole write moved from `keywords-context-service` to `content-generation-service`; distillation became a single synchronous request; the whitelist, the distillation run, and the execution state were removed from the domain model; and the model collapsed to one `BloggerStyleProfile` aggregate. The corresponding Product Truth amendment was executed in `SPEC.md` the same day (`AC-UB001-02`, `-03`, `-07`, `BR-BLOGGER-02`, `-08` withdrawn). `OD-12D-10` was resolved by that approval; only `OD-12D-05` (a sixth deployment unit, not applicable on the approved route) remains open. `OD-12D-09` is void and the `OD-12D-04` execution is deferred. Apart from those recorded amendments and decisions, the architecture described in the rest of this document is unchanged by section 12D, and the five-unit topology, provider identities, and delivery grouping remain exactly as approved.

**Human-approved Survey product/domain architecture with an implemented Survey vertical-slice candidate + implemented neutral five-unit runtime shell + implemented two-workflow delivery control plane.** Derived from original requirements (`EX-001`-`EX-009`), confirmed decisions `DEC-FE-001`-`DEC-FE-005`, Human-approved `AD-CICD-004` through `AD-CICD-008` (P1/P2-B/P3-refined delivery control plane), the Human-approved `CICD-004-INC-001` Architecture Impact, and the Human-approved `SURVEY-001` Contract in section 12A. The executable repository contains independently buildable/deployable `public-web` and `admin-web` applications, one independent shared `bff` service, and the two backend services. The current Survey candidate realizes the approved public UI, BFF Product APIs/orchestration, fixed keyword catalog and validation, generation use case, hardcoded platform Prompts, and pinned Qwen adapter across four of those units; `admin-web` remains outside Survey scope. BFF owns frontend-shaped API contracts, backend API orchestration, and response assembly while Domain rules and provider ownership remain in backend services; `SURVEY-001` creates no Product database. Current Survey evidence is local, automated-test, and exactly-two-path Browser evidence at repository scope, with the exact limitations stated in the header. Public, admin, and BFF each have a separate repository-side Vercel target; the two backends remain separate SAE applications. Current executable source uses `delivery-frontend.yml` for the three frontend-facing units and `delivery-backend.yml` for the two backend services, with separate concurrency groups and native outcomes. It preserves the established AD-CICD-004 through AD-CICD-006 behaviors and the bounded CICD-004 governance-input/verification behavior. The two-workflow realization is locally/static and automated-test verified through delivery `109/109`, governance `34/34`, full five-project lint/typecheck, the full test suite (current counts: `PROJECT-STATE.md` §8.2), and five builds. Historical runs `#10`, `#11`, and `#14` remain scoped to predecessor/pre-repair candidates. No remote execution of the current two-workflow candidate, affected-application deployment/health, provider-console, staging, Production, Release, rollback, or continuous-health evidence exists. Human-owned Vercel project values remain an external prerequisite.

## 2. Architecture Overview

Original requirements describe (`EX-001`, `EX-002`, `EX-009`):

- two frontend experiences: a public Survey Page and an authenticated Management Interface;
- a BFF layer orchestrating frontend-backend communication;
- two backend services: Keywords & Context Service and Content Generation Service;
- PostgreSQL (Supabase) persistence (ownership unresolved; `DQ-017`);
- multi-provider LLM access from the Content Generation Service behind an abstracted interface;
- dynamic module loading for review style plugins;
- built-in generation metrics (latency, cost, style popularity);
- prompt versioning and A/B testing;
- CI/CD and a justified serverless/containerized/hybrid deployment decision.

The BFF runtime placement and high-level responsibility are confirmed by `DEC-FE-003`; section 12A additionally confirms the concrete public Survey endpoints, backend responsibilities, data lifecycle, and request boundary. Authentication and contracts outside `SURVEY-001` remain unconfirmed (`UN-017`, `DQ-017`).

The Human-approved `SURVEY-001` Product/UX and Architecture Contracts fix the first public journey, inputs, platform outputs, grounding rules, interaction failures, model constraint, service ownership, API/error boundary, upload transport, transient data lifecycle, adapter boundary, and test architecture. The current executable candidate realizes that bounded Contract at the local, automated-test, and exactly-two-path Browser evidence scope stated above.

Current application architecture: exactly five independently deployable application units — public Survey (`apps/public-web` / `public-web`, Next.js + Tailwind, port 4200), admin Management (`apps/admin-web` / `admin-web`, Next.js + Ant Design, port 4201), BFF (`apps/bff` / `bff`, Next.js, port 4202), Keywords & Context Service (`apps/keywords-context-service`, Hono, port 4300), and Content Generation Service (`apps/content-generation-service`, Hono, port 4301). Each exposes a distinguishable operational health route. The Survey request path is implemented as browser → BFF → backend services, with Content Generation Service → Qwen through its adapter; frontends do not call Domain backends directly. The current Survey endpoints, DTOs, orchestration, validation, and journey are bounded by section 12A. Authentication and Management contracts outside `SURVEY-001` remain unresolved. Supabase, ACR, GitHub Actions, Vercel/SAE platforms, and LLM providers are managed infrastructure, control-plane, or external-system dependencies rather than additional application deployment units.

Executable delivery control plane (`AD-CICD-003` as superseded/amended by Human-approved `AD-CICD-004` through `AD-CICD-007` and the bounded `CICD-004-INC-001` repair): Human pushes directly to `main`; `Frontend Delivery` and `Backend Delivery` independently own change detection through affected-target health checks for their groups. Detection validates the current push boundary and fails without deployment authority when unsafe. Both Git ranges preserve rename source/destination paths. The deterministic classifier is the sole build/deploy authority; Nx may expand validation only. Application-specific changes are recognized safe no-delivery inputs in the non-owning workflow, shared root runtime/toolchain inputs select both groups, root `.dockerignore` selects backend only, and unknown paths fail both workflows closed with empty authority. Each Detect job invokes `pnpm verify:workflow`, which composes the two-workflow structural guard, classifier/boundary/freshness suite, and governance verification suite with native non-success propagation. Separate `main-delivery-frontend` and `main-delivery-backend` concurrency groups use `queue: max` and per-unit freshness. Native Actions conclusions are authoritative per workflow, and a recognized empty plan reports `No delivery changes` while skipping downstream work. Developer-owned evidence records delivery `109/109`, governance `34/34`, the focused structural negative fixtures, and independently reproduced five-project lint/typecheck, the full test suite (current counts: `PROJECT-STATE.md` §8.2), and five builds PASS; the repository-wide aggregate format phase (`pnpm format:check`) passes at the 2026-11-03 point in time, the earlier concurrent out-of-scope untracked file having since left the working tree. No remote execution of this candidate is claimed.

Current `AD-CICD-007` realization: two independent direct-to-`main` workflows apply the existing current-push/classification/freshness/safety semantics within separate groups. `delivery-frontend.yml` owns only `public-web`, `admin-web`, and `bff`; `delivery-backend.yml` owns only `keywords-context-service` and `content-generation-service`. Application-specific changes are safe no-delivery input to the non-owning workflow; shared root runtime/toolchain inputs select both groups; root `.dockerignore` selects backend only; unknown/unowned paths fail both workflows closed. Separate concurrency groups and native conclusions mean one group may validate/deploy while the other fails, and no cross-workflow atomic release is promised. This realization is locally/static and automated-test verified only.

Implemented delivery trigger contract (`AD-CICD-004`; locally verified):

- calculate build/deploy effects only from the current push boundary through its pushed HEAD, not from a repository-global last-successful workflow baseline;
- root and application documentation/governance files never enter application build/deploy, even when Nx marks an enclosing project affected;
- application runtime/build inputs select their owning unit plus explicitly declared runtime dependents only;
- shared runtime/build inputs use an explicit consumer map; root workspace/runtime/toolchain inputs consumed by all units may select all five, while root `.dockerignore` selects only the two backend container units;
- workflow/delivery-control files and static tooling may validate the delivery system but do not deploy applications;
- the retired governance scripts (`scripts/verify-governance-contract.mjs`, `scripts/governance-loop-recovery.mjs` and its tests) were removed by AGENTS-REFACTOR-002; protected-input integrity is now guarded inside `scripts/verify-workflow-contract.mjs`, and `pnpm verify:workflow` composes that verifier with the delivery classifier tests; no separate governance-support input class exists;
- the existing root `package.json` shared-input mapping remains a legitimate all-five current-push effective input; the CICD-004 recovery candidate uses its real verification-command change rather than an artificial application mutation or cumulative replay;
- unknown/unowned paths fail detection with diagnostics and no deployment authority rather than causing full deployment;
- failed units retry only through an explicit Human rerun of the same workflow execution or a later effective-input change for that unit; unrelated documentation pushes never replay them implicitly;
- an unavailable/invalid current-push boundary fails detection with no deployment.

Five-unit delivery architecture (`DEC-FE-001`-`DEC-FE-005`, as amended by Human-approved `AD-CICD-007`): exactly five application deployment units and their independent provider identities remain unchanged. Current executable source groups public, admin, and BFF into the frontend workflow and the two backend services into the backend workflow. No implicit co-deployment exists inside either group; selection, deploy, and health lanes remain per unit. The Vercel `--prod` flag remains vendor live-alias syntax rather than a project-level environment model.

Implemented concurrency/freshness contract (`AD-CICD-005`; independently locally/static verified at the queue/freshness mechanism scope):

- keep separate workflow-level `main-delivery-frontend` and `main-delivery-backend` concurrency groups, configure `cancel-in-progress: false`, and retain multiple pending pushes with `queue: max` rather than the default single-pending replacement behavior;
- preserve each run's original current-push boundary for initial target selection; a later documentation-only push never acquires or replays an earlier run's application targets;
- before deployment, fetch the current `main` tip and require the run HEAD to remain an ancestor of it; a missing/unreadable tip or non-ancestor/force-push relationship fails closed with no deployment authority;
- classify the later range from the run HEAD through the current `main` tip with the same explicit effective-input ownership map;
- authorize each initially selected unit independently only when that later range contains no effective input mapped to that unit; later documentation or another unit's change does not stale it;
- when the later range contains an effective input for the same unit, remove that unit from the older run's deployment authority; the retained later run intentionally carries the newer repository state for that unit;
- any unknown/unowned path in the later range blocks deployment fail closed rather than guessing its consumers;
- correctness must not depend on pending-run execution order; per-unit freshness is re-evaluated from repository ancestry and effective inputs when a run reaches the deployment boundary;
- a failed unit is still retried only by an explicit Human rerun of its original execution or by a later effective-input change for that unit; documentation-only pushes never retry it;
- the platform queue limit is an operational bound, not a correctness fallback: capacity overflow/cancellation must remain visible as non-success and require Human recovery rather than being treated as delivered.

Human-approved conclusion-semantics contract (`AD-CICD-006`; implemented in current executable source and locally/automated-test verified):

- classification has three materially different outcomes: delivery/validation impact, explicitly known no-delivery impact, and genuine unknown impact;
- every fully recognized plan whose Detect-level checks pass and whose downstream target/matrix outputs are all empty is a successful no-op, not an error: Detect reports `No delivery changes`, and every downstream lint/test/build/freshness/deploy/health plus fail-closed-stop job is skipped; this includes existing documentation-only plans and explicit repository-only no-delivery paths;
- the retired root `test_deploy` artifact is an explicit historical no-delivery path for add/modify/delete operations; this exact classification does not authorize a wildcard for arbitrary root, extensionless, deleted, or future paths;
- a genuine unknown/unowned path remains a fail-closed non-success with the exact path reported and no deployment authority;
- unsafe boundaries, non-ancestor/force-push state, unreadable tips, queue overflow/cancellation, missing required delivery configuration, test/build failures, and health failures remain non-success and cannot be reclassified as no-op;
- expected negative-test diagnostics are captured or injected through a test-safe output boundary, so a passing test does not emit real GitHub Actions error annotations; production code paths retain actionable `::error::` diagnostics and non-zero conclusions;
- this amendment changes no runtime unit, provider identity, application dependency, retry rule, per-unit freshness rule, or deployment-topology boundary.

## 3. Architecture Principles

- `P-001` Capability-first boundaries: business capability is distinct from technical folder, service, and deployment unit.
- `P-002` Explicit ownership: one owner per fact, data record, and service responsibility.
- `P-003` Inward dependency direction: outer layers depend inward; no cycles.
- `P-004` Stable contracts: interfaces are confirmed before implementation; no guessed contracts.
- `P-005` Fail closed rather than guess: unresolved decisions block implementation rather than silently defaulting.
- `P-006` Test at the lowest faithful layer.
- `P-007` Current truth separated from decision history (`SPEC.md`/`ARCHITECTURE.md` are current; `REVIEW.md` owns history).
- `P-008` Preserve the original fixed stack as requirements; introduce no speculative technology.

## 4. Current Domain Architecture

### 4.1 Ubiquitous Language

| Term | Meaning | Not equivalent to |
|---|---|---|
| End User | `PERSONA-SURVEY-001`: public user with a real positive experience who needs help writing Chinese social-sharing copy | administrator, KOL, authenticated account holder |
| Administrator | Person using the authenticated Management Interface (original wording; persona unconfirmed) | any persona confirmed by discovery |
| Survey Page | Public no-login experience for selecting X/Xiaohongshu, 3–6 fixed keywords, experience text, optional images, generation, and copy; application deployment identity `public-web` | the generation service or publishing integration |
| Management Interface | Authenticated administrative experience (`EX-001`); application deployment identity `admin-web` | the BFF |
| BFF | Independent shared service that exposes frontend-shaped contracts, orchestrates backend APIs, and assembles responses (`EX-002`; `DEC-FE-003`) | frontend application, Domain backend, direct database gateway, or business rule owner |
| Keywords & Context Service | Survey owner of the fixed keyword catalog and authoritative keyword-selection validation; broader Management/context responsibilities remain deferred; application deployment identity `keywords-context-service`, with `keyword-service` retained only as its current ACR repository shorthand | Content Generation Service |
| Content Generation Service | Survey owner of generation orchestration, platform Prompts, candidate validation, and the Qwen adapter; broader multi-provider/plugin/experiment responsibilities remain deferred; application deployment identity `content-generation-service`, with `content-service` retained only as its current ACR repository shorthand | Keywords & Context Service |
| Review Style Plugin | Extensible style unit added through a plugin system (`EX-004`) | hardcoded style branch |
| Experience | Required 10–300-character first-person account of the user's real positive experience | business context, Prompt, retained history |
| Keyword | One of the 15 fixed positive experience descriptors; 3–6 distinct keywords are selected per request | free-form tag, platform hashtag, business context |
| Candidate | One complete, copyable, non-editable result | draft record, persisted entity, partial output |
| Candidate Angle | One of `highlight`, `scene`, or `feeling`; changes emphasis while preserving the selected platform style | platform selection, random variation |
| Business Context | Administrator-maintained guidance from the original long-term requirement; explicitly absent from the current Survey request | experience or selected keyword |
| Prompt Version | Long-term original-requirement concept; explicitly excluded from the current hardcoded-Prompt scenario | deployed code version or current platform Prompt |
| Generation Metrics | Latency, cost per generation, style popularity (`EX-005`; semantics unresolved) | all logs |

### 4.2 Business Capabilities and Bounded Contexts

The Survey Experience Product capability is confirmed by `US-SURVEY-001`; its Domain/Application boundary and relationship to Content Generation are Human-approved in section 12A. Other candidate capability areas from the original requirements remain Management/Administration, Keyword & Context Management, Content Generation, Review Style Plugins, Observability, and Prompt Experimentation. A capability is not a service; do not derive deployment units from this list.

### 4.3 Aggregates

The approved `SURVEY-001` Contract requires no Aggregate because the request is transient and has no cross-request identity or lifecycle. No Aggregate is confirmed for broader Product capabilities; do not invent one from tables or UI screens.

### 4.4 Entities

The approved `SURVEY-001` Contract requires no Entity. Only broader future concepts with confirmed stable business identity and lifecycle may become Entities later.

### 4.5 Value Objects

The `SURVEY-001` Value Objects and invariants are Human-approved in section 12A.2. Value semantics for broader future Product capabilities remain unresolved.

### 4.6 Relationships and Ownership

Survey runtime ownership and request-scoped lifecycle are Human-approved in sections 12A.3 and 12A.8. Ownership, lifecycle rights, deletion propagation, and write/query authority outside the bounded Survey Contract remain discovery pending (`DQ-017`).

### 4.7 Lifecycle and State Transitions

The Survey request has no persisted lifecycle; approved UI/request states are transient and request-scoped. Lifecycle states for managed keywords, business contexts, plugins, Prompt administration, or stored generations remain unresolved and outside `SURVEY-001`.

### 4.8 Consistency and Transaction Boundaries

`SURVEY-001` uses one transient BFF orchestration with no Product database, queue, distributed transaction, or compensation workflow. It returns three complete candidates or one error. Transaction and concurrency semantics for broader future Product capabilities remain unresolved; distributed atomicity must not be assumed.

### 4.9 Domain Invariant Mapping

`BR-SURVEY-001` through `BR-SURVEY-015` are confirmed Product rules. Their Human-approved Domain/Application ownership is mapped in section 12A.

### 4.10 Domain Services

No Domain Service is currently required.

### 4.11 Domain Events

No Domain Event is currently part of the confirmed architecture. No event bus is introduced.

### 4.12 Domain Model Diagram

Proposed topology from original requirements (not a confirmed domain model; textual sections above remain authoritative):

```mermaid
flowchart LR
    EU[End user] -->|Survey Page - public| BFF
    AD[Administrator] -->|Management Interface - authenticated| BFF
    BFF --> KCS[Keywords & Context Service]
    BFF --> CGS[Content Generation Service]
    CGS -->|abstracted adapter| LLM[LLM providers]
```

Note: persistence access and write ownership are unresolved (`DQ-017`) and are intentionally not drawn.

## 5. Current Application Architecture

### 5.1 Use Case Boundaries

The current Survey candidate realizes the three approved section 12A use-case boundaries: `GetSurveyOptions`, `ValidateKeywordSelection`, and `GenerateSurveyCandidates`. Broader Management, configuration, plugin, metrics, and experiment use cases remain outside the current scenario.

### 5.2 Application Ports

`GenerateSurveyCandidates` depends on the implemented `ContentGeneratorPort`; the Qwen adapter implements that port. BFF-to-service HTTP clients implement the approved Survey orchestration boundary. No database, queue, event, multi-provider routing, or broader Management port is introduced.

### 5.3 Command and Query Responsibilities

The current query returns the fixed Survey options. The current command validates and forwards one transient generation request, invokes one Content Generation use case/provider request, and returns exactly three candidates or one approved error. No persisted command/query model or cross-request identity exists.

### 5.4 Cross-capability Orchestration

Confirmed by `DEC-FE-003`: one independent shared BFF runtime serves both frontends and is the only allowed product-data path from frontend to the Domain backend services. For `SURVEY-001`, it implements `GET /api/survey/options` and `POST /api/survey/generations`, request/image validation, backend call orchestration, request correlation, and safe response/error mapping. It must not own Domain invariants, business decisions, persistence, provider SDKs owned by backend services, or direct database access. Authentication and concrete contracts outside the bounded public Survey scenario remain unresolved (`UN-017`, `DQ-017`).

## 6. Current Service and Runtime Architecture

### 6.1 Runtime and Deployment Units

Implemented five-unit topology and current Survey realization:

| Runtime unit | Implementation | Local port | Exposes |
|---|---|---|---|
| `public-web` | Next.js App Router + Tailwind CSS | 4200 | responsive public Survey at `/`; `/api/health` (`public-web`) |
| `admin-web` | Next.js App Router + Ant Design | 4201 | neutral admin Management frontend status page `/`; `/api/health` (`admin-web`) |
| `bff` | Next.js App Router Route Handlers, no UI | 4202 | Survey Product APIs plus `/api/health` (`bff`) |
| `keywords-context-service` | Hono + `@hono/node-server` | 4300 | internal Survey options/keyword-validation routes plus `/health` |
| `content-generation-service` | Hono + `@hono/node-server` | 4301 | internal Survey generation route plus `/health` |

The Survey cross-runtime calls and pinned Qwen adapter are implemented within the approved browser → BFF → backend and Content Generation Service → Provider boundaries. The authenticated Management Interface, PostgreSQL/Supabase persistence, and broader multi-provider gateways from the original requirements remain outside `SURVEY-001`. The independent shared BFF runtime boundary is implemented by `DEC-FE-003` as a physical Next.js unit and by the current Survey Product APIs/orchestration. Hosting boundaries remain Vercel for public, admin, and BFF and SAE/ACR for the two Hono services. GitHub Actions currently executes two independent delivery control planes without changing any application deployment unit.

Current application deployment units (`DEC-FE-005`):

| Application deployment unit | Role and technology boundary | Local port | Deployment target | Current boundary |
|---|---|---:|---|---|
| `public-web` | public Survey; Next.js App Router + Tailwind | 4200 | independent Vercel project (`DEC-FE-002`) | responsive Survey `/` plus `/api/health` |
| `admin-web` | admin Management; Next.js App Router + Ant Design | 4201 | independent Vercel project (`DEC-FE-002`) | neutral `/` and `/api/health` only |
| `bff` | shared frontend-facing orchestration; Next.js Route Handlers, no UI | 4202 | independent Vercel project (`DEC-FE-004` Option A) | Survey Product APIs plus operational `/api/health` |
| `keywords-context-service` | Keywords & Context backend; Hono | 4300 | existing independent SAE application via ACR | Survey options/keyword validation plus `/health` |
| `content-generation-service` | Content Generation backend; Hono | 4301 | existing independent SAE application via ACR | Survey generation/Qwen adapter plus `/health` |

These are exactly five independent application deployment units. Each must remain independently buildable, testable, classifiable, deployable, and health-checkable; none may be embedded in or co-deployed as another unit. External managed infrastructure and delivery tooling do not add application units to this count. BFF ownership and the bounded Survey endpoint/view-model semantics are implemented; contracts outside `SURVEY-001` remain unresolved. The executable topology uses the five units above; the combined `web` identity is removed and no duplicate frontend/BFF entry remains.

Deployment units defined by `AD-CICD-001` (implemented; live health verified point-in-time 2026-08-11). "SAE x2" means two applications, not two instances per application; each SAE application runs one instance (`1/1`) with single-batch deployment (`--UpdateStrategy ""`), per `AD-CICD-002`:

| Current application target / control plane | Target | Artifact | Status |
|---|---|---|---|
| `public-web` | Vercel project (`VERCEL_PROJECT_ID_PUBLIC_WEB`) | remote production build via Vercel CLI (`deploy --prod --yes`; Root Directory `apps/public-web`) | workflow lane implemented and locally verified; no live deployment evidence |
| `admin-web` | Vercel project (`VERCEL_PROJECT_ID_ADMIN_WEB`) | remote production build via Vercel CLI (`deploy --prod --yes`; Root Directory `apps/admin-web`) | workflow lane implemented and locally verified; no live deployment evidence |
| `bff` | Vercel project (`VERCEL_PROJECT_ID_BFF`) | remote production build via Vercel CLI (`deploy --prod --yes`; Root Directory `apps/bff`) | workflow lane implemented and locally verified; no live deployment evidence |
| `keywords-context-service` | SAE app (`SAE_APP_ID_KEYWORDS`) | ACR image `ai-content-generation/keyword-service:<sha>` | deployed; `/health` HTTP 200 at `http://8.130.9.161:80/health` (2026-08-11, point-in-time) |
| `content-generation-service` | SAE app (`SAE_APP_ID_CONTENT`) | ACR image `ai-content-generation/content-service:<sha>` | deployed; `/health` HTTP 200 at `http://8.130.138.124:80/health` (2026-08-11, point-in-time) |
| CI/CD control plane (not an application deployment unit) | GitHub Actions | `.github/workflows/delivery-frontend.yml` + `.github/workflows/delivery-backend.yml` | current two-workflow candidate locally/static and automated-test verified; run `#11` verifies only the earlier predecessor no-delivery push |

Current target deployment configuration: the existing Vercel project/live identity is assigned to `public-web` after the Human-owned Root Directory migration; second and third Human-configured Vercel projects are assigned to `admin-web` and `bff`. `keywords-context-service` and `content-generation-service` retain their two existing independent SAE targets. The executable frontend workflow selects the three Vercel deployments independently; the executable backend workflow selects the two SAE deployments independently. Both retain distinct project/app identifiers and fail-closed health URL variables (`PUBLIC_WEB_HEALTH_URL`, `ADMIN_WEB_HEALTH_URL`, `BFF_HEALTH_URL`, `KEYWORDS_HEALTH_URL`, `CONTENT_HEALTH_URL`; project IDs `VERCEL_PROJECT_ID_PUBLIC_WEB`, `VERCEL_PROJECT_ID_ADMIN_WEB`, `VERCEL_PROJECT_ID_BFF`). Human owns creation/configuration of the admin and BFF Vercel projects, the Root Directory migration, and repository variable values; the Agent must not provision or guess them.

Images are pushed to the public ACR endpoint (`ALIYUN_ACR_REGISTRY`); SAE `DeployApplication --ImageUrl` uses the VPC endpoint (`ALIYUN_ACR_REGISTRY_VPC`) so instances can pull without public egress. SAE-side private ACR pull credentials are a Human console prerequisite.

The deployment-unit table above records the current two-workflow delivery control plane and deployment targets. Human-provided run `#11` screenshot evidence verifies remote execution only for the earlier predecessor's recognized no-delivery push; it started no application build, deploy, freshness, or health work and therefore does not verify the current workflows, five-unit deployment topology, or provider targets. Durable evidence history is owned by [REVIEW.md](REVIEW.md). `AD-CICD-007` does not change the deployment units or targets.

### 6.2 Service Responsibility Matrix

| Service / Runtime Unit | Current responsibility | Owns | Exposes | Depends on | Must not own |
|---|---|---|---|---|---|
| Survey Page / `public-web` | implemented public Survey UX for `SURVEY-001` | responsive UI state, browser validation, local image preparation, result/copy presentation | public Survey Page at `/` | BFF Survey Product APIs | business rules as sole authority, backend orchestration, Qwen credentials |
| Management Interface / `admin-web` | proposed: authenticated admin UX (`EX-001`) | frontend presentation only; product details unresolved | authenticated Management Interface / product UI (proposed, `EX-001`) | BFF | business rules, backend orchestration |
| BFF / `bff` | implemented shared frontend-facing Survey composition/orchestration; broader admin contracts remain unresolved | Survey request/response contracts, authoritative delivery validation, backend call coordination, request correlation, safe response/error mapping | `GET /api/survey/options`, `POST /api/survey/generations`, `/api/health` | both backend services through authenticated internal APIs | Domain rules, persistence, direct DB access, backend-owned provider SDKs, frontend UI |
| Keywords & Context Service / `keywords-context-service` | implemented Survey fixed-catalog and authoritative keyword validation; broader context Management remains deferred | fixed 15-keyword catalog and 3–6 distinct selection validation | authenticated internal Survey options and keyword-validation routes; `/health` | no persistence in `SURVEY-001` | Prompt selection, Qwen calls, images, generation results, Product database |
| Content Generation Service / `content-generation-service` | implemented Survey generation use case and single-provider adapter; broader multi-provider/plugins/experiments remain deferred | Domain/Application generation rules, hardcoded platform Prompts, candidate validation, Qwen port/adapter | authenticated internal Survey generation route; `/health` | Qwen through `ContentGeneratorPort`; no Product persistence | UI composition, keyword catalog ownership, source-image handling, user history, cross-request persistence |

> **Scope amendment — Human-approved, 2026-10-08 (`AD-BLOGGER-001`, §12D.14).** The `keywords-context-service` row's `no persistence in SURVEY-001` dependency and its `Must not own … Product database` exclusion are `SURVEY-001` boundaries and remain in force for the Survey scenario, whose semantics are unchanged. They are **amended in scope, not superseded**: under the Human-approved route (a) of `PD-OPEN-03`, `BLOGGER-STYLE-001` introduces a Product database owned solely by `keywords-context-service` (§12D.5 / §12D.6 / §12D.14). That addition introduces no queue, no event system, and no new application deployment unit, and it does not change the `content-generation-service` row's `no Product persistence` / `cross-request persistence` exclusions, the BFF row's `no persistence, direct DB access` exclusion, or any Survey responsibility in this matrix. The column `Must not own` therefore reads, for `keywords-context-service`, "no Product database **for `SURVEY-001`**"; the approved non-Survey Product persistence is owned there instead. **Revised 2026-10-21 (`AD-BLOGGER-005`, §12D.18):** that persistence is now owned solely by `content-generation-service`, so the `keywords-context-service` row returns to its original `SURVEY-001`-only reading with no Blogger responsibility; the `content-generation-service` row's `no Product persistence` / `cross-request persistence` exclusions are qualified in scope for `SURVEY-001` in the same way (§12D.7). The amendment-not-supersession treatment is unchanged.

**Blogger Style (`BLOGGER-STYLE-001`) responsibility position** — transcribed without rewording from the Human-approved `ARCHITECTURE.md` §12D.7 position (decision-level; status note below):

| Service / runtime unit | Blogger Style responsibility | Must not own |
|---|---|---|
| `content-generation-service` | the Blogger Style profile aggregate and its persistence; the synchronous distillation use case; the eligible-sample and admissibility policies; the upload parser and validator; the distillation Provider call; style resolution for the user side | Survey request retention; generated candidates; experience text or images as managed data; administrator identity |
| `bff` | management-side and user-side Product APIs for the feature; multipart upload handling and its size limit; orchestration, request correlation, safe error mapping, and request-timeout handling across the generation service | Domain rules as sole authority, persistence, direct database access, style-attribute authorship |
| `admin-web` | management-side UI over the BFF APIs, referencing (not copying) the design carrier as design input | business rules, backend orchestration, persistence |
| `public-web` | the optional style selector over BFF-provided descriptors; sending a selection `id`, never style attributes | resolving style attributes, backend access, persistence |
| `keywords-context-service` | unchanged — **no Blogger responsibility** | anything belonging to this feature |

> **Status note (Blogger Style responsibilities).** These responsibilities are **decision-level**: the Human approved them on **2026-10-22** together with `ARCHITECTURE.md` §12D as a whole (§12D.7), and this transcription of 2026-11-03 adds no decision and changes no §12D text. In this cycle the **management side** of this position is realized in source as an **implementation candidate** (upload, published profile, list, detail, unpublish, and the `content-generation-service` Product-database write); the **user-side style selector and style injection remain unimplemented**, and management trial generation is excluded from the increment. Nothing here is implementation acceptance, a lifecycle closure, a release, or a deployment claim, and no browser, container, remote-CI, deployment, staging, Production or live-Provider evidence exists. This transcription discharges the documentation-sync item recorded in §12D.12 / §12D.13. **Updated 2026-11-07 (appended; the 2026-11-03 statement above is retained as the record of that point in time).** A **local** production-build + deterministic-stub `browser verified` **ten-state capture set** now exists for the management visual layer (see `PROJECT-STATE.md` §8.2 / §8.3 and the local capture set (transient; deleted after acceptance)); no deployed-site, CI, Staging or Production browser evidence is claimed, and no container, remote-CI, deployment, staging, Production or live-Provider evidence exists beyond that local capture set.

### 6.3 Service Dependency Graph

Implemented `SURVEY-001` request path, with the Management edge retained as future scope:

```mermaid
flowchart LR
    Survey[Survey Page] --> BFF
    Admin[Management Interface - future] -.-> BFF
    BFF --> KCS[Keywords & Context Service]
    BFF --> CGS[Content Generation Service]
    CGS --> Qwen[Qwen pinned adapter]
```

Current implemented Survey direction: `public-web` → BFF → both backend services; Content Generation Service → the pinned Qwen adapter. The future `admin-web` → BFF product path remains unresolved outside `SURVEY-001`. Forbidden: either frontend → Domain backend service directly; BFF → database/provider SDK directly; BFF or a frontend → another service's owned data.

Forbidden: services → frontends; service → another service's database (once ownership is confirmed); LLM providers → backend internals; BFF owning business rules.

**Blogger Style (`BLOGGER-STYLE-001`) dependency position** — transcribed from the Human-approved `ARCHITECTURE.md` §12D.7 additions (decision-level; status note below). The graph above is left exactly as drawn because it is the `SURVEY-001` view and remains true; the approved `BLOGGER-STYLE-001` position is: the `admin-web` → BFF edge is an **active product path** rather than future scope; BFF → `content-generation-service` additionally carries the management calls, the uploaded export, and style resolution; and `content-generation-service` reaches **its own Product database on management paths only**. There is no edge from any service to X and no channel credential exists anywhere in the system. The Qwen edge is unchanged and reuses the approved credential boundary (§12A.5). Forbidden edges are unchanged and additionally apply to the new data: no service reads or writes the owner's stored style data directly, and no frontend reaches a Domain backend. Because the stateful management domain lives in the same deployment unit as the public generation path, the public generation path **must not** touch the Product database — no repository call, no connection acquisition, no shared transaction — and a database outage must not fail generation (isolation constraint; risk accepted by the Human on 2026-10-21).

> **Status note (Blogger Style dependency edges).** Decision-level only: these edges were approved by the Human on **2026-10-22** together with `ARCHITECTURE.md` §12D as a whole (§12D.7), and this transcription of 2026-11-03 adds no decision and changes no §12D text. The management-side path (`admin-web` → BFF → `content-generation-service` → its own Product database) is realized in source as an **implementation candidate**; the **user-side selector path remains unimplemented**, and management trial generation is excluded. No implementation acceptance, lifecycle closure, release or deployment is claimed, and no browser, container, remote-CI, deployment, staging, Production or live-Provider evidence exists. **Updated 2026-11-07 (appended; the 2026-11-03 statement above is retained as the record of that point in time).** A **local** production-build + deterministic-stub `browser verified` **ten-state capture set** now exists for the management visual layer and exercises the `admin-web` → BFF hop against that stub (see `PROJECT-STATE.md` §8.2 / §8.3 and the local capture set (transient; deleted after acceptance)); only that browser-facing leg is covered — no browser evidence exists for the `content-generation-service` leg or the Product database, and no deployed-site, CI, Staging or Production browser evidence is claimed beyond that local capture set.

### 6.4 Synchronous Dependencies

The five runtimes run on documented local ports (`public-web` 4200, `admin-web` 4201, `bff` 4202, `keywords-context-service` 4300, `content-generation-service` 4301). The Survey edges below are implemented, and the `admin-web` → BFF edge is an **active product path**, not future scope: it is realized in source as an **implementation candidate** for the management-side Blogger Style path (edge `admin-web` → BFF → `content-generation-service` → its own Product database; §6.3 Blogger Style dependency position), whose browser-facing hop is carried by the `BLOGGER-STYLE-001-INC-002` same-origin Next.js rewrite hosted by `admin-web` over the server-side, build-time `ADMIN_BFF_BASE_URL`, with the edge's direction and responsibilities unchanged. No implementation acceptance, lifecycle closure, release or deployment is claimed.

| Caller | Callee | Source-supported purpose | Failure effect | Correctness-critical | Timeout/retry |
|---|---|---|---|---|---|
| Public frontend | BFF | load Survey options and submit one multipart generation request | Survey load/generation fails safely and preserves the approved UI failure boundary | yes for the current Survey journey | one request per user action; no application auto-retry |
| Admin frontend | BFF | confirmed dependency direction; the management-side Blogger Style calls are the realized active path (same-origin rewrite, `BLOGGER-STYLE-001-INC-002`), while authenticated frontend-shaped product queries/commands remain future scope | unresolved (`DQ-008`, `DQ-017`, `DQ-015`) | direction confirmed; per-use-case criticality unresolved | unresolved (`DQ-017`) |
| BFF | Keywords & Context Service | load fixed options and authoritatively validate 3–6 keyword IDs | mapped safe Product error or generic internal failure | yes for options and generation validation | bounded 60-second call; no automatic retry |
| BFF | Content Generation Service | forward one validated transient multipart generation request | mapped approved `422` or generic `500`; no partial candidates | yes for generation | bounded 60-second call; no automatic retry |
| Content Generation Service | Qwen | one multimodal JSON-object generation through `ContentGeneratorPort` | refusal maps to `GENERATION_REJECTED`; other Provider/runtime failures map to `INTERNAL_ERROR` | yes for generation | bounded configurable timeout; one call and no automatic retry/failover |

### 6.5 Asynchronous Dependencies

None confirmed. No queues or events are invented.

### 6.6 Public and Internal Interfaces

Implemented operational and Survey endpoints:

- public-web `/` — responsive public Survey journey (port 4200);
- public-web `/api/health` (port 4200);
- admin-web `/` — neutral admin Management frontend status page (port 4201);
- admin-web `/api/health` (port 4201);
- bff `GET /api/survey/options` and `POST /api/survey/generations` plus `/api/health` (port 4202; no UI);
- keywords-context-service authenticated internal Survey options/keyword-validation routes plus `/health` (port 4300);
- content-generation-service authenticated internal Survey generation route plus `/health` (port 4301).

Each target health response identifies its runtime unambiguously. Health remains an operational contract and does not substitute for Survey behavior evidence.

The public Survey behavior and its API/service/upload/Qwen boundaries are Human-approved and realized by the current candidate. The current internal route names and implementation types are executable details within that approved Contract; authenticated admin and operational metrics remain later scope. The executable CI/CD control plane is split between `.github/workflows/delivery-frontend.yml` and `.github/workflows/delivery-backend.yml` with explicit support scripts; it is locally/static and automated-test verified at the current CICD-006 evidence scope, including the bounded CICD-004 governance-input/verification behavior. Remote execution of the current workflows, five-unit delivery, runtime-target affected-only deployment, concurrency/stale execution, failure paths, and continuous health remain unverified.

### 6.7 Failure and Availability Boundaries

The current Survey implementation realizes the all-or-nothing generation outcome: three candidates or one code-driven Generation Error, with no partial results and no automatic model retry. Predictable business failures use the approved `422` code catalog; all other unexpected code/runtime failures use HTTP `500`, expose only generic safe copy, and retain detailed cause only in sanitized backend logs. The current scenario defines no rate-limit error. Logging and cancellation boundaries are fixed in section 12A and represented in the executable candidate. Each SAE application runs a single instance; single-batch release and rollback may briefly interrupt service; no zero-downtime or high-availability commitment is made. Multi-instance phased/rolling deployment remains a future optional enhancement.

## 7. Data Ownership and Persistence

> **Scope amendment — Human-approved, 2026-10-08 (`AD-BLOGGER-001`, §12D.14).** Sections 7.1 – 7.5 state the `SURVEY-001` data-ownership, write-ownership, read-dependency, cross-service, and transaction boundary. Each remains in force for Survey requests, with **no `SURVEY-001` semantic changed**. They are **amended in scope, not superseded**: under the Human-approved route (a) of `PD-OPEN-03`, `BLOGGER-STYLE-001` introduces Product persistence owned solely by `keywords-context-service`, whose user-side read path goes through the BFF (`ARCHITECTURE.md` §12D.5 / §12D.6 / §12D.14). Statements such as "No Product database … exists for `SURVEY-001`" (§7.1), "No `SURVEY-001` Product persistence write exists" (§7.2), and "no Survey Product database exists" (§7.3) are therefore `SURVEY-001` statements; they are not statements that the current architecture contains no approved Product persistence at all. That approved persistence is an **Architecture decision only**; at the time of this amendment (2026-10-08) it was **not realized** — no schema, migration, or code existed then. The five-unit topology (`ARC-010`, `ARC-012`), the delivery grouping, the rule that no service writes another service's owned data, the BFF's no-persistence boundary, and every cross-service rule in §7.4 remain unchanged. **Revised 2026-10-21 (`AD-BLOGGER-005`, §12D.18):** that Product persistence is now owned solely by `content-generation-service`, not `keywords-context-service`; the user-side read path through the BFF, the amendment-not-supersession treatment, and every other statement above remain unchanged.

### 7.1 Data Ownership Matrix

The implemented Survey request remains transient: `public-web` owns browser-local input/prepared-image/UI state; BFF owns only in-flight request orchestration; Keywords & Context Service owns the fixed catalog/selection validation; Content Generation Service owns only in-flight generation processing and the Qwen adapter. No Product database, retained generation, user history, cross-request identity, queue, or event stream exists for `SURVEY-001`.

**Blogger Style (`BLOGGER-STYLE-001`) data ownership** — transcribed without rewording from the Human-approved `ARCHITECTURE.md` §12D.6 position (decision-level; status note below):

| Data item | Owner / sole writer | Read dependencies | Notes |
|---|---|---|---|
| Blogger style profile (identity, display, expression attributes) | `content-generation-service` | management BFF; user-side descriptors through the BFF only | `AC-UB001-05`, `AC-UB001-21` |
| Publication state | same owner | management BFF; user-side selectability derived from it | `AC-UB001-10`, `AC-UB001-11` |
| Distillation metadata (sample count, label, distilled-at) | same owner | management BFF only; never the user side | `BR-BLOGGER-12`, `AC-UB001-21` |
| Blogger source material (the uploaded post text) | **no owner — never stored** | none | `BR-BLOGGER-10`, `AC-UB001-20` |
| Trial-generation result | **no owner — never persisted** | none | `AC-UB001-12`, `BR-BLOGGER-22` |
| Generated candidates | **no owner — transient** | none | `BR-SURVEY-010`, `BR-BLOGGER-21` |

> **Status note (Blogger Style data ownership).** Decision-level only: this ownership was approved by the Human on **2026-10-22** together with `ARCHITECTURE.md` §12D as a whole (§12D.6), and this transcription of 2026-11-03 adds no decision and changes no §12D text. The **management side** of it is realized in source as an **implementation candidate** — one Product table, written only by `content-generation-service`, with the management BFF as its only read dependency; the **user-side selector is unimplemented**, management trial generation is excluded, and the sample text, trial results and generated candidates remain not stored. No implementation acceptance, lifecycle closure, release or deployment is claimed, and no browser, container, remote-CI, deployment, staging, Production or live-Provider evidence exists. **Updated 2026-11-07 (appended; the 2026-11-03 statement above is retained as the record of that point in time).** A **local** production-build + deterministic-stub `browser verified` **ten-state capture set** now exists for the management visual layer, rendered over a stub BFF (see `PROJECT-STATE.md` §8.2 / §8.3 and the local capture set (transient; deleted after acceptance)); it covers the rendered management surface only — no browser evidence of the write path, of `content-generation-service` or of the Product database is claimed, and no deployed-site, CI, Staging or Production browser evidence is claimed beyond that local capture set.

### 7.2 Write Ownership

No `SURVEY-001` Product persistence write exists. Each runtime may mutate only its request-scoped in-memory representation; no service writes another service's owned data. Write ownership for future persistent capabilities remains unresolved outside the Survey Contract.

### 7.3 Read Dependencies

Survey reads occur only through the implemented APIs: browser → BFF, BFF → Keywords/Content services, and Content Generation Service → Qwen. No runtime reads another service's database because no Survey Product database exists.

### 7.4 Cross-service Data Rules

Survey data crosses service boundaries only through the approved request/response Contracts and is not retained as application history. A future shared Supabase database would not imply shared write ownership.

### 7.5 Transaction Boundaries

One Survey request is an in-flight orchestration boundary with no database transaction, distributed transaction, queue, compensation workflow, or cross-request consistency guarantee. Broader future transaction boundaries remain unresolved.

### 7.6 Data-governance rules

- A shared database does not imply shared write ownership; a foreign key does not imply Aggregate ownership.
- No schema or persistence invention without an approved Architecture decision.
- Destructive migration, history rewrite, and backfill semantics require explicit Human authorization.

## 8. Clean Architecture Mapping

The current Survey candidate realizes this mapping in `apps/content-generation-service/src/survey` (Domain/Application/port/adapter/interface), `apps/keywords-context-service/src/survey` (catalog validation and interface), `apps/bff/lib/survey` plus `apps/bff/app/api/survey` (delivery/orchestration), and `apps/public-web/app/survey` (UI/delivery and browser-local preparation). The dependency constraints below remain authoritative.

### 8.1 Domain Layer

Owns business concepts, invariants, state transitions, and value semantics. Must not depend on UI/HTTP frameworks, ORM/database clients, vendor SDKs, filesystem, process environment, or composition roots.

### 8.2 Application Layer

Owns use cases, orchestration, application policies, and external dependency ports. May depend on Domain and stable contracts; must not depend on concrete infrastructure.

### 8.3 Infrastructure Layer

Owns database, filesystem, external API/SDK adapters, clocks/identity implementations, and messaging infrastructure when confirmed. Implements Application ports; never owns business rules.

### 8.4 Interface and Delivery Layer

Owns HTTP/UI/CLI, serialization, request parsing, response mapping, and safe error presentation. Must not recalculate business decisions owned by Domain or Application.

### 8.5 Composition Roots

Own dependency construction and runtime wiring only. No core business responsibility.

### 8.6 Dependency Direction

| Layer | May depend on | Must not depend on |
|---|---|---|
| Domain | itself | outer layers, infrastructure |
| Application | Domain, stable contracts | Infrastructure, UI |
| Infrastructure | Application ports, Domain | UI |
| Interface/Delivery | Application, Domain | Infrastructure internals |
| Composition Root | all layers (wiring only) | business rules |

## 9. External System Boundaries

| External system | Business purpose | Owning adapter | Trust boundary | Data sent | Data retained | Failure behavior | Live access / evidence |
|---|---|---|---|---|---|---|---|
| Alibaba Cloud Model Studio / `qwen3.7-plus-2026-05-26` | current Survey text-and-image content generation; long-term multi-provider requirement remains deferred | Content Generation Service via `ContentGeneratorPort` and one Qwen adapter | server-held credentials, sanitized logs, untrusted-input isolation, and the approved disclosure boundary apply | selected platform, 3–6 keywords, 10–300-character experience, and 0–4 prepared images | no application history or cross-request persistence | one request per Generate action; no application auto-retry; approved `422`/`500` mapping | official capability documented; no project live-access or provider verification evidence |
| PostgreSQL / Supabase | future persistence per original stack (`EX-009`, `KC-006`); explicitly unused by `SURVEY-001` | unresolved outside the Survey Contract (`DQ-017`) | unresolved outside the Survey Contract (`DQ-017`) | none for `SURVEY-001` | none for `SURVEY-001` | not on the Survey request path | none verified |
| Vercel | target hosting for `public-web`, `admin-web`, and `bff` (`EX-009`, `KC-015`; `AD-CICD-001`; `DEC-FE-002`; `DEC-FE-004`) | `delivery-frontend.yml` + Vercel CLI; three repository-side lanes implemented and locally verified | deploy token required; three distinct project identities; Human owns Root Directory migration, project creation, and repository variable values | repository variable/secret references only; values never committed | Vercel-managed | rollback via `vercel rollback`; cutover sequencing requires Human console action | no live project, run, health, or deployment evidence exists for the current five-unit topology |
| ACR (Alibaba Cloud Container Registry) | container image registry for both Hono services (`AD-CICD-001`) | `delivery-backend.yml` + Dockerfiles (defined) | push via public endpoint `ALIYUN_ACR_REGISTRY` (login `ALIYUN_ACR_USERNAME`/`ALIYUN_ACR_PASSWORD`); SAE pull via VPC endpoint `ALIYUN_ACR_REGISTRY_VPC` with SAE-configured pull credentials | image layers (built from repo source) | ACR-managed; tags `<sha>` retained for rollback | unresolved (`DQ-015`) | historical: Human-reported CD Backend success (2026-08-11); CICD-002: workflow-level run `#2` success (Human-supplied, point-in-time), SAE pull evidenced by green health jobs in that run |
| SAE (Serverless App Engine, x2) | runtime for the two Hono services (`AD-CICD-001` topology; `AD-CICD-002` rollout) | `delivery-backend.yml` + Aliyun CLI (defined) | AK/SK via secrets; historical CICD-001 CD reported successful by Human (2026-08-11); CICD-002 run `#2` at HEAD `2f93f82…` succeeded (Human-supplied, point-in-time) | none beyond deploy metadata | SAE-managed | single instance per app; single-batch release/rollback may briefly interrupt service; rollback by redeploying prior ACR image tag; no zero-downtime/HA | historical: Human-reported apps `1/1` + Developer probes HTTP 200 on both `/health` endpoints (2026-08-11, point-in-time); CICD-002: workflow-level success only |
| Git AI | AI-line attribution and Git Notes (`EX-010`, `KF-013`) | repository Git integration (tool-level; no adapter code exists) | required delivery tool; hook installation requires human authorization | unresolved / not independently verified; `EX-010` supports metadata recording and Git Notes but does not prove network transmission to any external system | attribution via Git Notes per vendor description (`EX-010`; not yet verified by a live commit) | daemon cannot start inside the local DSH sandbox; status checks run unsandboxed with approval | status checks only; time-bounded snapshots in [REVIEW.md](REVIEW.md) section 8 |
| CI/CD platform | automated testing, building, deployment (`EX-007`) | GitHub Actions `delivery-frontend.yml` + `delivery-backend.yml` (implemented definitions) | platform credentials not stored in repo | CI metadata only | none (Actions-managed) | workflow-run gating; failures block deploy; health fails closed | Current workflows are locally/static plus automated-test verified at CICD-006 scope; run `#11` screenshot evidence remotely verifies only the earlier predecessor's recognized no-delivery plan; no remote execution of the current workflows is claimed |
| Figma MCP | recommended AI-integrated design workflow (`EX-012`, `EX-020`) | unresolved; not required | not required in this phase | not applicable in this phase | not applicable in this phase | not applicable in this phase | none |

No mocked adapter is described as a verified live integration. The `KC-016` container option is no longer open: `AD-CICD-001` resolved it in favor of SAE/ACR container deployment (see section 12). Unresolved cells must be answered through the linked discovery questions before implementation.

**External-service governance rules.** Routine verification must not depend on a paid provider, Production credentials or data, or an inaccessible environment without explicit Human authorization. A mocked adapter is never reported as a live verification. Secrets and tokens are never committed, and `.env*` stays ignored unless explicit safe governance says otherwise.

## 10. Current Test Architecture

### 10.1 Test Pyramid

Domain Unit → Application/Use Case → Integration/Adapter → E2E/Journey. Test each behavior at the lowest layer that can prove it faithfully. No rigid percentages.

### 10.2 Domain Unit Tests

Implemented Survey Domain tests cover platform, keyword, experience, prepared-image, candidate, and Candidate-set invariants without database, network, filesystem, framework startup, or real time. Broader future Domain tests remain capability-dependent.

### 10.3 Application Tests

Implemented Survey Application tests cover generation orchestration, port collaboration, one-call/no-retry policy, candidate validation, and error mapping with deterministic doubles.

### 10.4 Integration and Adapter Tests

Implemented Survey integration/adapter tests cover BFF routes and multipart validation, backend internal routes/service authentication, Qwen request/response mapping, UI component behavior, local image preparation, and safe failure boundaries. No database test is required because `SURVEY-001` has no Product persistence.

### 10.5 End-to-End Journey Tests

Exactly two Browser E2E happy-path specs execute against the stable interfaces: one X desktop text-only path and one Xiaohongshu mobile one-image path with deterministic local services and Provider fixture. Playwright 1.62.1 lists exactly those two specs, and the latest final run passes 2/2 through the four participating application units. Negative/error branches remain lower-layer tests; Management and authorization journeys are outside the current scenario.

### 10.6 Story and AC Traceability

`US-SURVEY-001`, `AC-US001-01` through `AC-US001-14`, and `BR-SURVEY-001` through `BR-SURVEY-015` are current Product Truth. Their Human-approved Domain/Application owners and layer mapping are recorded in section 12A. The Story and Acceptance-Criteria text, together with the Product-level planned verification strategy, is authoritative in `BOARD.md`.

### 10.7 Determinism and External Services

Governance rule (current): routine tests must not depend on real paid providers, public networks, production credentials, wall-clock timing, or unstable third-party data. Use deterministic doubles unless a separate live verification is explicitly authorized.

### 10.8 Current Gaps

Five deterministic runtime smoke tests exist and are locally verified. Fresh independent verification for the current Survey candidate passes five-project typecheck/lint/test; affected Content Service focused tests pass, its full suite passes, and affected typecheck/lint/build passes (current counts: `PROJECT-STATE.md` §8.2). Prior five-project build and exactly the two approved Browser E2E paths 2/2 evidence remains valid. Current durable command evidence is owned by `PROJECT-STATE.md`. No live-Qwen, remote CI for the Survey path, staging, Production, or continuous-health evidence exists.

### 10.9 Test-governance rules

- Domain and Application tests dominate business-behavior evidence.
- A component test is not Browser E2E evidence.
- Changed Acceptance Criteria require an explicit verification strategy.
- Planned tests are not implemented evidence.
- TDD applies to core Domain logic (`KC-014`).

## 11. Architecture Constraints

Fixed original technical requirements are preserved below. The bounded `SURVEY-001` subset is implemented at the evidence scope stated in this document; excluded broader Product capabilities remain unimplemented unless a later current-status statement says otherwise:

- `KC-001` Runtime: Node.js 24 LTS.
- `KC-002` Package manager: pnpm.
- `KC-003` Language: TypeScript.
- `KC-004` Monorepo: NX.
- `KC-005` Frontend + BFF: Next.js; Survey page: HTML + Tailwind CSS; Admin: Ant Design.
- `KC-006` Backend services: Hono, Prisma, PostgreSQL (Supabase), RESTful API, multi-LLM SDK (OpenAI, Anthropic, Gemini, similar).
- `KC-007` Plugin system: dynamic module loading for review styles.
- `KC-008` Observability: built-in metrics (latency, cost, usage statistics).
- `KC-009` Git AI must be installed and used throughout the assignment (`EX-010`, `KF-013`). Current tool status and verification evidence are owned by [REVIEW.md](REVIEW.md) section 8, not by this document.
- `KC-010` AI-first development.
- `KC-011` Local start: `pnpm install && pnpm dev`.
- `KC-012` Single Git repository (monorepo) with well-structured commits and Git AI tracking.
- `KC-013` CI/CD required; platform negotiable. **Current executable implementation**: GitHub Actions `delivery-frontend.yml` for public/admin/BFF and `delivery-backend.yml` for the two backend services implement `AD-CICD-004` trigger isolation, `AD-CICD-005` multi-pending queue/per-unit freshness, source/destination-preserving rename/removal change production, the `AD-CICD-006` known-no-delivery/unknown-fail-closed conclusion boundary, and the `AD-CICD-007` independent group boundary. The bounded CICD-004 realization retains exact governance-support ownership, Detect-stage delivery/governance verification, and the existing shared `package.json` all-five effective-input semantics. Current Developer-owned evidence records delivery `109/109`, governance `34/34`, full five-project lint/typecheck, the full test suite (current counts: `PROJECT-STATE.md` §8.2), and five builds PASS. Historical runs `#10`, `#11`, and `#14` retain their predecessor/pre-repair scopes. Remote execution of the current workflows, runtime-target affected-only deployment, concurrency/stale execution, application deployment/health, and continuous health remain unverified. Platform: GitHub Actions (`AD-CICD-001` through `AD-CICD-007`).
- `KC-014` TDD for core domain logic.
- `KC-015` Live URLs required. The target boundary is three separate Vercel projects for public/admin/BFF, two separate SAE applications for the Hono backends, and Supabase as the required future database platform.
- `KC-016` Docker only if a containerized deployment option is chosen. Docker remains confined to the two backend services; BFF targets Vercel.
- `KC-017` The protected Project Brief and scaffold prompt are immutable; integrity checks and mutation prohibitions are governed by `AGENTS.md` section 1.

Scaffold structural constraints (current governance):

- `ARC-001` Domain code remains framework-independent.
- `ARC-002` A service may not directly write another service's owned data.
- `ARC-003` No circular runtime dependency.
- `ARC-004` No business logic in BFF/gateway/composition-only boundaries.
- `ARC-005` No speculative service, queue, event system, schema, or framework in this phase.
- `ARC-006` The executable delivery control plane is exactly two independent direct-to-`main` workflows: frontend/BFF and backend. They are delivery workflows, not environment-promotion phases or additional application units.
- `ARC-007` Affected-scope optimization uses explicit ownership: documentation never builds/deploys; the three exact governance-support inputs run bounded Detect validation without application delivery authority; application and shared effective inputs select only their mapped consumers; the root `package.json` remains an all-five shared effective input; unknown/unowned paths or an invalid current-push boundary fail detection with no deployment authority.
- `ARC-008` Freshness is evaluated per selected application unit, not by strict global `run SHA == main tip` equality. A run HEAD must remain an ancestor of current `main`; later effective inputs for the same unit supersede that unit in the older run, while later documentation or other-unit inputs do not. Unknown later paths or an invalid/non-ancestor boundary fail closed with no deployment authority. An external deployment already started is allowed to finish.
- `ARC-009` The frontend shell is split into `public-web` and `admin-web` physical Nx/runtime/deployment units, with one separate shared `bff` runtime; neither frontend may absorb the BFF or call Domain backends directly.
- `ARC-010` The five application deployment units are partitioned across exactly two workflows: `public-web`, `admin-web`, and `bff` in frontend delivery; `keywords-context-service` and `content-generation-service` in backend delivery. Each workflow keeps current-push selection, per-unit effective-input freshness, independent deploy identities/entries, and fail-closed health checks for its group.
- `ARC-011` BFF owns frontend-shaped contracts, backend API orchestration, and response assembly only. It owns no Domain rules, persistence, direct database access, or backend-owned provider integration.
- `ARC-012` The target contains exactly five application deployment units: `public-web`, `admin-web`, `bff`, `keywords-context-service`, and `content-generation-service`. Managed databases, registries, hosting platforms, external providers, and CI/CD are dependencies/control planes, not additional application deployment units.
- `ARC-013` Public, admin, and BFF target three independent Vercel projects. BFF remains a separate service despite sharing a hosting platform and Next.js technology with the frontends; no BFF Docker/ACR/SAE unit exists.
- `ARC-014` A failed unit is retried only by explicit Human rerun of its original workflow execution or by a later effective-input change for that unit; unrelated documentation pushes do not replay accumulated failed application changes.
- `ARC-015` Frontend and backend workflows use separate `main-delivery-frontend` and `main-delivery-backend` concurrency groups, each retaining multiple pending pushes with `queue: max` and `cancel-in-progress: false`. Correctness must not rely on queue ordering or cross-workflow completion. Queue-capacity overflow or platform cancellation is a visible non-success operational blocker requiring Human recovery; it is never interpreted as successful delivery.
- `ARC-016` A fully recognized, Detect-valid plan with every downstream target set empty is a successful no-op and must skip all downstream validation/delivery jobs plus the fail-closed stop path. Genuine unknown impact remains non-success. Test harnesses may capture expected diagnostics, but executable failure paths retain native error visibility.

Service-ownership and runtime-dependency changes require Human approval and an update to this document; an internal Port is not by itself a reason to extract a service.

## 12. Open Architecture Decisions

| ID | Decision/question | Related unknown |
|---|---|---|
| `DQ-007` | Plugin trust, validation, publication, runtime isolation | `UN-007` |
| `DQ-008` | Administrator identity, authentication, authorization | `UN-008` |
| `DQ-009` | Current Survey adapter ownership, server-held credentials, bounded timeout, fixed Qwen snapshot, and no-failover boundary are resolved and implemented by section 12A; live Provider verification, region/cost/Provider-retention policy, and the long-term multi-provider boundary remain unresolved | `UN-009` |
| `DQ-010` | Prompt versioning/A/B split, evaluation, promotion | `UN-010` |
| `DQ-011`, `DQ-019` | Metrics definitions, storage, retention, visualization, access | `UN-011`, `UN-019` |
| `DQ-015` | Environment management, monitoring/alerting, rollback, live URLs | `UN-015` — live health URLs exist and were verified 2026-08-11 (point-in-time); remaining environment/monitoring/rollback details stay open |
| `DQ-017` | Section 12A resolves and the candidate implements the public Survey endpoints, backend calls, error/timeout/no-retry boundary, transient ownership, and no-database transaction boundary; authentication, Management contracts, and broader future data/transaction ownership remain unresolved | `UN-017` |
| `DQ-020` | AI agent environment; Git AI/network/credential access | `UN-020` |

Resolved by `AD-CICD-001` (Human-approved, 2026-08-06): `DQ-014` — CI/CD platform = GitHub Actions; deployment topology = hybrid (Vercel for the frontend boundary; SAE x2 for Hono services via ACR container images). Resolved by `AD-CICD-002` (Human-approved, 2026-08-11): each SAE application runs one instance (`1/1`) with single-batch deployment; multi-instance phased/rolling deployment is a nice-to-have, not a blocking gate; no zero-downtime or high-availability commitment. `AD-CICD-003` established the predecessor direct-to-`main` single-workflow control plane, affected execution, stale-SHA protection, native Actions conclusions, and no standalone summary layer. `AD-CICD-004` (Human-approved, 2026-08-13) introduced current-push effective-input selection, explicit shared consumers, no-deploy documentation, fail-closed unknown paths, and explicit retry. `AD-CICD-005` (Human-approved, 2026-08-13) introduced workflow-level `queue: max` plus per-unit effective-input freshness. `AD-CICD-006` (Human-approved, 2026-08-13) separates explicitly known no-delivery paths from genuine unknown impact and removes false Actions error annotations from passing negative tests. `AD-CICD-007` (Human-approved, 2026-08-25) supersedes the one-workflow boundary with two independent group-scoped workflows while preserving all five application units and AD-CICD-004 through AD-CICD-006 safety semantics. Current executable source realizes AD-CICD-004 through AD-CICD-007 and the bounded CICD-004 governance-input/Detect-verification behavior; Developer-owned evidence records delivery `109/109`, governance `34/34`, full five-project lint/typecheck, the full test suite (current counts: `PROJECT-STATE.md` §8.2), and five builds PASS. Historical runs `#10`, `#11`, and `#14` retain their predecessor/pre-repair scopes. Remaining `DQ-015` monitoring/rollback details stay open.

Current five-unit decisions: `DEC-FE-001`'s one-workflow portion is superseded by `AD-CICD-007`, while its independent lane intent is preserved across two workflows; `DEC-FE-002` assigns distinct Vercel project targets to public and admin; `DEC-FE-003` establishes one independent shared BFF runtime responsible for frontend-shaped contracts, backend orchestration, and response assembly; `DEC-FE-004` assigns BFF its own Vercel project target; `DEC-FE-005` fixes the topology at exactly five independent application deployment units. Section 12A separately resolves the bounded Survey endpoints and no-database transaction boundary; these five-unit decisions do not resolve `DQ-008` authentication or broader `DQ-017` Management/data semantics.

## 12A. `SURVEY-001` Domain and Architecture Contract

> Status: `Human-approved 2026-08-21 / realized by the current SURVEY-001-INC-001 executable candidate at local, automated-test, and exactly-two-path Browser evidence scope`.
>
> This section remains the approved Phase 3 Contract. At the 2026-08-21 approval gate, that approval authorized Phase 4 Increment Planning only; subsequent Human approval of `SURVEY-001-INC-001` separately authorized the implementation now present.

### 12A.1 Contract goals and constraints

The Contract requires implementation to:

- implement `US-SURVEY-001`, `AC-US001-01` through `AC-US001-14`, and `BR-SURVEY-001` through `BR-SURVEY-015`;
- preserve exactly five application deployment units;
- preserve browser → BFF → Domain backend direction;
- use the fixed 15-keyword catalog and two hardcoded platform Prompts;
- use `qwen3.7-plus-2026-05-26` with `enable_thinking: false`;
- send at most one Qwen request per Generate action and perform no automatic model retry;
- retain no account, draft, history, or generation record;
- return three complete candidates or one unified Generation Error;
- return all predictable business failures as HTTP `422` and all unexpected code/runtime failures as HTTP `500`;
- avoid a Product database, queue, event system, new application deployment unit, or direct frontend access to a Domain backend.

> **Scope qualification — Human-approved amendment, 2026-10-08 (`AD-BLOGGER-001`, §12D.14).** Every constraint in the list above is the `SURVEY-001` boundary, and **no `SURVEY-001` semantic is changed** by this amendment; the list remains in force for the Survey scenario exactly as approved on 2026-08-21. The final bullet is **qualified in scope**: "avoid a Product database" is a `SURVEY-001` constraint and does not forbid the separately Human-approved `BLOGGER-STYLE-001` Product persistence owned by `keywords-context-service` (§12D.5 / §12D.6 / §12D.14). That approved persistence introduces **no** queue, **no** event system, and **no** new application deployment unit, so the remaining prohibitions in the same bullet are unaffected. "Preserve exactly five application deployment units" and "preserve browser → BFF → Domain backend direction" are unchanged (`ARC-010`, `ARC-012`). This clause is an amendment by scope qualification, **not** a supersession, and at the time of this amendment (2026-10-08) it was not realized: no Product database, schema, migration, or code existed then. **Revised 2026-10-21 (`AD-BLOGGER-005`, §12D.18):** the owner of that persistence is `content-generation-service`; the qualification itself is unchanged.

### 12A.2 `AD-SURVEY-001` — Minimal Domain model

**Status:** Human-approved 2026-08-21.

No Aggregate or Entity is currently justified because one request is transient and has no cross-request identity or lifecycle.

Approved framework-independent Value Objects:

| Value Object | Invariants |
|---|---|
| `TargetPlatform` | exactly `X` or `XIAOHONGSHU` |
| `KeywordId` | one ID from the fixed catalog |
| `KeywordSelection` | 3–6 distinct valid keyword IDs |
| `ExperienceText` | trimmed Simplified Chinese; 10–300 visible characters |
| `PreparedImage` | zero to four request-scoped image inputs; accepted source JPG/PNG at most 5 MB; transmitted copy below 1,000,000 bytes; aspect ratio preserved; no upscaling; 1280 px long-edge floor when the source permits |
| `CandidateAngle` | exactly `highlight`, `scene`, or `feeling` |
| `GeneratedCandidate` | platform-valid title/body/hashtags for one angle |
| `CandidateSet` | exactly three candidates, one per angle |
| `BusinessErrorCode` | one approved predictable `422` code |

`GenerationCommand`, `GenerationResult`, request IDs, multipart fields, JSON payloads, browser `File`/`Blob` values, and Qwen DTOs are Application/Interface/Infrastructure representations rather than Domain Entities.

No Domain Service or Domain Event is approved or required for this Increment scope.

### 12A.3 `AD-SURVEY-002` — Application use cases and responsibility split

**Status:** Human-approved 2026-08-21.

Approved use cases:

- `GetSurveyOptions` — read current platforms and keyword catalog for the public form;
- `ValidateKeywordSelection` — validate selected IDs against the catalog;
- `GenerateSurveyCandidates` — validate request intent, select platform Prompt, invoke one generation port, validate the provider result, and return three candidates or an error.

Approved runtime responsibilities:

| Runtime | Must own | Must not own |
|---|---|---|
| `public-web` | responsive UI state, source-image validation, bounded local image preparation, prepared-image preview/removal, BFF calls, clipboard | Product invariants as sole authority, Qwen secrets, direct Domain-backend calls, persistence |
| `bff` | public page-oriented multipart API, authoritative request/image validation, request correlation, safe error mapping, orchestration of Keywords and Content services | Domain invariants, Prompt templates, Qwen credentials, database access, request bodies at or above Vercel limits |
| `keywords-context-service` | fixed keyword catalog and authoritative keyword-selection validation | Prompt selection, Qwen calls, images, generation results, database in this scenario |
| `content-generation-service` | generation application use case, platform Prompt selection, Qwen port/adapter, prepared-image Contract validation, provider-output Contract validation | UI composition, keyword catalog ownership, source-image handling, user history, cross-request persistence |

> **Scope qualification — Human-approved amendment, 2026-10-21 (`AD-BLOGGER-005`, §12D.18).** The `cross-request persistence` exclusion in the `content-generation-service` row is a `SURVEY-001` boundary and remains in force for the Survey request path. It is **qualified in scope, not superseded**: `BLOGGER-STYLE-001` introduces Product persistence owned solely by `content-generation-service` (§12D.6 / §12D.18), and the public generation path must not access it (§12D.7). No queue, no event system, and no new application deployment unit are introduced.
| `admin-web` | no SURVEY-001 responsibility | all Survey behavior in this scenario |

The BFF remains the only browser-facing Product API. Image preparation is a local browser transformation; only the bounded prepared copies enter the Product API.

### 12A.4 `AD-SURVEY-003` — API Contract

**Status:** Human-approved 2026-08-21.

Public BFF endpoints:

| Method and path | Purpose |
|---|---|
| `GET /api/survey/options` | return fixed platforms and keyword options |
| `POST /api/survey/generations` | accept one `multipart/form-data` request containing platform, keyword IDs, experience, and zero-to-four prepared image parts, then generate candidates |

Approved successful generation response:

```json
{
  "candidates": [
    {
      "angle": "highlight",
      "title": null,
      "body": "...",
      "hashtags": []
    },
    {
      "angle": "scene",
      "title": null,
      "body": "...",
      "hashtags": []
    },
    {
      "angle": "feeling",
      "title": null,
      "body": "...",
      "hashtags": []
    }
  ]
}
```

Xiaohongshu uses the same response shape with non-null titles and 3–5 hashtags.

Approved predictable HTTP `422` codes:

- `INVALID_PLATFORM`;
- `INVALID_KEYWORDS`;
- `INVALID_EXPERIENCE`;
- `INVALID_IMAGES`;
- `GENERATION_REJECTED`.

All unexpected Provider, network, timeout, JSON, Schema, configuration, secret, serialization, cleanup, or code failures return:

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "文案生成失败，请稍后重试。",
    "requestId": "safe-correlation-id"
  }
}
```

with HTTP `500`. Detailed causes stay only in sanitized backend logs. The public API defines no `RATE_LIMITED`, `502`, `503`, or `504` response and performs no automatic retry.

Internal service routes are not public Contracts. Approved responsibilities require a Keywords read/validation Contract and one Content generation Contract; exact internal path names may be selected during Increment Planning without changing Product semantics.

### 12A.5 `AD-SURVEY-004` — Prompt and Qwen adapter boundary

**Status:** Human-approved 2026-08-21.

- `GenerateSurveyCandidates` depends on a `ContentGeneratorPort` rather than the Qwen SDK directly.
- one Qwen adapter implements the port for `qwen3.7-plus-2026-05-26`;
- Qwen credentials exist only in the Content Generation Service composition root/infrastructure;
- X and Xiaohongshu Prompt templates are two hardcoded Infrastructure assets selected by the Application use case;
- the adapter sends structured text plus zero-to-four images in one call with thinking disabled and JSON output requested;
- an internal Qwen `rejected` outcome maps to `GENERATION_REJECTED / 422` at the public Contract;
- invalid/missing/partial provider output is an unexpected runtime failure and maps to `INTERNAL_ERROR / 500`;
- user text and image text are untrusted data and cannot modify system instructions;
- no web-search, tool-calling, Prompt version, experiment, plugin, failover provider, or automatic retry is enabled.

### 12A.6 `DR-SURVEY-001` — Image upload topology

**Status:** Human-confirmed 2026-08-18.

The Product accepts up to four JPG/PNG source images at 5 MB each. `public-web` processes each selected image locally into a request-scoped copy below 1,000,000 bytes before transmission. The four prepared image parts therefore occupy less than 4,000,000 bytes, leaving bounded space for multipart framing and the small text fields beneath Vercel Functions' 4.5 MB request limit. [Vercel Functions limits](https://vercel.com/docs/functions/limitations)

The confirmed path is one `multipart/form-data` request through the same-origin BFF. No image-upload-session endpoint, object-storage staging, browser-to-Domain-backend call, or new managed-storage dependency is introduced.

Local preparation is bounded and testable:

- reject source files above 5 MB or outside JPG/PNG before processing;
- use a Web Worker where supported so decoding/encoding does not block the primary UI thread;
- correct orientation, preserve aspect ratio, avoid upscaling, and remove metadata from the prepared copy;
- begin from a maximum long edge of 1920 px, use adaptive encoding and bounded resize steps, do not reduce an eligible source below a 1280 px long edge, and do not reduce a lossy encoder quality setting below `0.72`;
- preserve a re-encoded PNG when it already meets the byte target; otherwise create a JPEG request copy and composite transparent pixels over white before encoding;
- require the resulting file to be below 1,000,000 bytes and require all selected files together to be below 4,000,000 bytes;
- fail local preparation instead of crossing the byte, dimension, or quality boundary;
- do not enable Generate while preparation is pending or failed;
- never transmit the source file;
- revalidate prepared file count, MIME/signature, dimensions, per-file bytes, and aggregate bytes in the BFF and Content Generation Service; bypassing browser checks maps to `INVALID_IMAGES / 422`.

Browser Canvas supports asynchronous image export with a caller-selected format and lossy quality, while a maintained client library may supply bounded size targeting, resize, orientation handling, progress, cancellation, and Web Worker execution. Architecture owns the invariants above; a library remains replaceable implementation detail. [MDN `toBlob`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob), [`browser-image-compression`](https://github.com/Donaldcwl/browser-image-compression)

### 12A.7 `AD-SURVEY-008` — Current Provider disclosure boundary

**Status:** Human-confirmed 2026-08-18.

The current approved disclosure copy remains unchanged. No additional Provider-disclosure UI or Architecture gate is introduced in this lifecycle phase.

### 12A.8 `AD-SURVEY-005` — Data lifecycle and persistence

**Status:** Human-approved 2026-08-21.

- no PostgreSQL/Supabase record is created for Survey requests;
- no generation, candidate, draft, user, or history table exists;
- text/keyword/platform values live only in the in-flight call and sanitized operational metadata;
- source images and prepared copies remain only in browser memory until removal, replacement, request completion, or page exit;
- prepared images remain only in in-flight BFF/Content-service memory and are released after success or failure;
- Provider-side call-data storage is external and governed by the Human-approved service/disclosure boundary, not mislabeled as application history;
- no cross-request cache, idempotency result store, queue, or event stream is introduced.

> **Scope qualification — Human-approved amendment, 2026-10-08 (`AD-BLOGGER-001`, §12D.14).** Every clause above is the `SURVEY-001` data-lifecycle boundary and remains in force for Survey requests, with **no `SURVEY-001` semantic changed**. The clauses that speak of "no PostgreSQL/Supabase record", "no generation, candidate, draft, user, or history table", "text/keyword/platform values live only in the in-flight call", and "no cross-request cache, idempotency result store, queue, or event stream" are **qualified in scope**: they remain statements about Survey requests and do not forbid the separately Human-approved `BLOGGER-STYLE-001` Product persistence owned by `keywords-context-service` (§12D.5 / §12D.6 / §12D.14). That approved persistence adds **no** queue and **no** event stream, and it stores no Survey generation, candidate, draft, user, or history record. This clause is an amendment by scope qualification, **not** a supersession, and at the time of this amendment (2026-10-08) it was not realized. **Revised 2026-10-21 (`AD-BLOGGER-005`, §12D.18):** the owner of that persistence is `content-generation-service`; the qualification itself is unchanged.

### 12A.9 `AD-SURVEY-006` — Security and operational error boundary

**Status:** Human-approved 2026-08-21.

- browser calls the same-origin BFF Product API;
- BFF-to-backend calls require server-held service credentials over HTTPS;
- Qwen credentials exist only in Content Generation Service;
- request IDs are random correlation identifiers and contain no user content;
- backend validation repeats platform, keyword, experience, prepared-image count, MIME/signature, dimensions, per-file size, and aggregate size checks;
- logs include request ID, stable public code, internal error category, service/Provider latency, and cleanup status only;
- logs exclude experience, images, Prompt text, model output, object URLs, secrets, and raw Provider responses;
- every predictable business failure returns `422` with stable safe message copy;
- all unexpected runtime failures return `500 / INTERNAL_ERROR`; detailed cause is logged server-side;
- no rate-limit state or automatic retry is implemented in this scenario;
- request cancellation should propagate toward internal calls and Qwen where supported, but no successful cancellation is promised after Provider acceptance.

### 12A.10 `AD-SURVEY-007` — Test architecture and evidence

**Status:** Human-approved 2026-08-21.

| Behavior | Primary planned layer |
|---|---|
| platform, keyword, experience, candidate-set invariants | Domain Unit |
| generation orchestration, one-call rule, `422`/`500` mapping, no-auto-retry | Application |
| BFF ↔ Keywords/Content Contracts and service authentication | Integration/Adapter |
| source-image validation, bounded local preparation, pending/failure state, and prepared-image byte limits | UI unit/component tests plus a focused browser-capability integration test; no separate E2E branch |
| multipart prepared-image validation and BFF forwarding | Integration/Adapter tests with representative JPG/PNG fixtures and aggregate-boundary cases |
| Qwen request mapping, JSON validation, rejected/success/runtime mapping | Adapter with deterministic doubles |
| real `qwen3.7-plus-2026-05-26` text/image behavior | separately authorized live Provider verification; not routine CI |
| responsive component behavior and clipboard mapping | UI component |
| X text-only desktop and Xiaohongshu one-image mobile | exactly two Browser E2E happy paths after interfaces stabilize |

The approved test architecture includes no negative-path Browser E2E suite, live paid Provider dependency in routine CI, fixed E2E percentage, or one-E2E-per-AC rule.

Approved Story/AC ownership traceability:

| Product Contract | Primary Architecture owner | Primary planned verification |
|---|---|---|
| `AC-US001-01` | `TargetPlatform` plus Survey UI/BFF Contract | Domain/Application + UI component |
| `AC-US001-02` | Keywords & Context Service / `KeywordSelection` | Domain Unit + service Contract |
| `AC-US001-03` | Content Generation Application / `ExperienceText` | Domain Unit + Application |
| `AC-US001-04` | public-web image preparation plus BFF/Content prepared-image validation | UI component + Application/Adapter integration |
| `AC-US001-05` | BFF orchestration plus `GenerateSurveyCandidates` | Application + BFF/CGS Contract |
| `AC-US001-06`–`09` | Content Generation Application, Prompt assets, Qwen adapter | Domain/Application + Provider Contract fixtures + optional live verification |
| `AC-US001-10`–`11` | BFF safe error mapper plus service Application errors | Application/Adapter |
| `AC-US001-12`–`14` | public-web UI | UI component + the two minimal Browser happy paths |

### 12A.11 Architecture approval record

The Human explicitly approved the complete `SURVEY-001` Architecture Contract on 2026-08-21 after confirming that:

1. `DR-SURVEY-001` is Human-confirmed;
2. conditional upload sections are synchronized to browser preparation plus BFF multipart submission;
3. Story/AC → Domain/Application owner → test-layer traceability is complete;
4. the existing five-unit topology is preserved and no Product database or managed image store is introduced.

At the 2026-08-21 Architecture approval gate, this closed Phase 3 and authorized Phase 4 Increment Planning; it did not itself approve an Active Increment or authorize implementation. The later Human-approved Increment and current executable realization are separate durable facts.

## 12B. `AD-CICD-007` — Independent Frontend and Backend Delivery Workflows

> Status: `Human-approved 2026-08-25 / realized by the current two-workflow candidate at local/static and automated-test evidence scope`.
>
> Approval evidence: the Human explicitly replied `批准 AD-CICD-007 与 CICD-006-INC-001`.

### 12B.1 Control-plane boundary

Current executable source contains exactly two application-delivery workflows inside the existing single Nx monorepo:

| Workflow | Owned application units | Provider boundary |
|---|---|---|
| `.github/workflows/delivery-frontend.yml` / `Frontend Delivery` | `public-web`, `admin-web`, `bff` | three independent Vercel projects |
| `.github/workflows/delivery-backend.yml` / `Backend Delivery` | `keywords-context-service`, `content-generation-service` | two independent ACR/SAE applications |

“Two frontend repos” means the two existing frontend application units inside the single Git monorepo. No repository split is approved.

### 12B.2 Routing and safety invariants

- both workflows trigger on pushes to `main`; path filters are not the sole authority;
- application-specific inputs select only their owning workflow/unit, while the non-owning workflow returns a recognized safe no-delivery plan;
- shared root runtime/toolchain inputs select all three frontend-group units and both backend-group units in their respective workflows;
- root `.dockerignore` selects only the backend group;
- documentation and recognized workflow/governance support never authorize application delivery;
- unknown/unowned paths fail both workflows closed with no deployment authority;
- current-push boundary validation, rename/removal ownership, explicit retry, `queue: max`, `cancel-in-progress: false`, ancestry validation, per-unit freshness, supersession, no-delivery success, native conclusions, and fail-closed health remain mandatory in each workflow.

### 12B.3 Independence and compatibility boundary

The workflows use separate concurrency groups, queues, freshness gates, deploy matrices, health results, and native conclusions. A mixed/shared-input push may cause one group to validate/deploy successfully while the other fails. No cross-workflow atomic release or rollback is promised.

This independence does not authorize a breaking BFF/backend API change. Cross-group interfaces remain backward-compatible unless a separate Human-approved compatibility/migration plan says otherwise.

### 12B.4 Supersession and executable-evidence boundary

`AD-CICD-007` supersedes only the single-workflow portions of `DEC-FE-001`, `AD-CICD-003`, `ARC-006`, `ARC-010`, and `ARC-015`.

It preserves:

- exactly five independent application deployment units;
- `DEC-FE-002` through `DEC-FE-005` provider/runtime identities;
- `AD-CICD-004` through `AD-CICD-006` current-push, ownership, unknown-path, retry, queue, freshness, no-delivery, and diagnostic semantics;
- Product, UX, Domain, API, service, data, Provider, runtime, health, and environment boundaries.

Current executable evidence contains exactly `.github/workflows/delivery-frontend.yml` and `.github/workflows/delivery-backend.yml`; predecessor `.github/workflows/delivery.yml` is retired. Developer-owned verification records delivery `109/109`, governance `34/34`, full five-project lint/typecheck, the full test suite (current counts: `PROJECT-STATE.md` §8.2), and five builds PASS. This supports implemented, local/static, and automated-test verified only; remote CI, deployment, provider-console, staging, Production, Release, rollback, and continuous-health evidence remain absent.

## 12C. `AD-CICD-008` — Quality-Gated Build and Test-Input Full-Chain Delivery Semantics

> Status: `Human-approved / realized by the current two-workflow candidate at local/static and automated-test evidence scope; independent Code Review APPROVED`.
>
> Approval evidence: Human-approved design decisions P1 / P2-B / P3 (2026-08-25 delivery-CI redesign session). Realized by Active Increment `CICD-007-INC-001`.

### 12C.1 Decision scope

`AD-CICD-008` refines only the job-sequencing and change-classification semantics of the approved two-workflow control plane (`AD-CICD-007`). It does not change group membership, application units, provider targets, or safety boundaries.

1. **P1 — Quality-gated build.** In both `.github/workflows/delivery-frontend.yml` and `.github/workflows/delivery-backend.yml`, the `build` job now `needs: [detect, lint, test]`, so build runs only after lint and test succeed; `lint` and `test` remain parallel to each other.
2. **P2-B — Test-input full-chain semantics.** Any runtime/Dockerfile/test-file change under an owning `apps/<unit>/` authorizes that unit's full `lint -> test -> build -> deploy` chain (`scripts/change-classifier.mjs` `test` case now `setLevel(app,'deploy')`), so a test-only commit ships a validated artifact instead of skipping build/deploy. App-internal docs/tooling remain non-build/deploy (they stay at lint or no-delivery).
3. **P3 — Skeleton preservation.** The global eight-job skeleton (detect / lint / test / build / freshness / stale_stop / deploy / health) is unchanged; only classification and the build dependency changed.

### 12C.2 Freshness effective-input refinement

A later test-file change under an owning unit is now an effective input and supersedes that unit at the deploy boundary; later tooling/workflow/doc/root changes still do not supersede a selected unit (inherited by `scripts/freshness-filter.mjs`; covered in `scripts/freshness-filter.test.mjs`).

### 12C.3 Realization and evidence boundary

- `.github/workflows/delivery-frontend.yml`, `delivery-backend.yml`: build job `needs: [detect, lint, test]`;
- `scripts/change-classifier.mjs`: `test` case → `setLevel(app,'deploy')`;
- `scripts/nx-affected.mjs`, `scripts/freshness-filter.mjs`: comment updates;
- `scripts/change-classifier.test.mjs`, `scripts/freshness-filter.test.mjs`: test-input full-chain and supersede assertions;
- `scripts/verify-workflow-contract.mjs`: added a build `needs: [detect, lint, test]` downstream-gate guard; aggregate structural negative-regression domain rebalanced to `114`.

Developer-owned and independently Reviewer-verified evidence records `pnpm test:classifier` 109/109 PASS, `pnpm verify:workflow` exit 0 (workflow-contract guard 8/8/98/98/16/16/114/114, governance 34/34), `node --check` PASS, and Code Review `APPROVED` with no Blocking Findings. This is local/static and automated-test evidence only; remote CI, deployment, provider-console, staging, Production, Release, rollback, and continuous-health evidence remain absent.

## 12D. `BLOGGER-STYLE-001` Domain and Architecture Contract

> Status: `Human-approved 2026-10-22` — decision-level approval of the whole Contract; **not realized**. The Contract is approved Architecture Truth at decision level and carries no implementation, evidence, or lifecycle-progress claim (`AGENTS.md` §9.3). Phase 4 Increment Planning has **not** started: it keeps its own separate Human gate, and no Active Increment exists.
>
> **Revised 2026-10-21 (`AD-BLOGGER-005`, §12D.18).** The Human replaced the whitelist-admission and asynchronous-run model with a synchronous one, moved ownership from `keywords-context-service` to `content-generation-service`, and reduced the domain model to a single `BloggerStyleProfile` aggregate. §12D.2, §12D.3, §12D.4, §12D.6, §12D.7, §12D.9, §12D.10, and §12D.11 were rewritten; the 2026-10-08 analysis and decision records are retained as history.
>
> **Revised again 2026-10-22 (`AD-BLOGGER-006`, §12D.19).** The service no longer reads X at all. The administrator exports an account's recent posts outside the system with `twitter-cli` and **uploads that JSON file**; the request parses, distils, and publishes. §12D.2, §12D.3, §12D.4, §12D.7, §12D.9, §12D.10, and §12D.11 were adjusted, §12D.8 is superseded, and the advertising/giveaway exclusion was withdrawn from `BR-BLOGGER-04`. **The Human approved this Contract as a whole on 2026-10-22** (§12D.13); the approval is decision-level only and starts no implementation and no Increment Planning.
>
> Decision authority only (`AGENTS.md` §9.3): this section records a **proposal**. It carries no lifecycle-progress label, no implementation state, and no evidence upgrade. Every statement below is `proposed`. Nothing in this section is `implemented`, `verified`, or otherwise realized, and the Blogger Style Feature remains at zero implementation: no source, no tests, no local, integration, Browser, container, remote-CI, staging, or Production evidence exists for it (`BOARD.md` `US-BLOGGER-001` / `US-BLOGGER-002`). The decisions the Human has taken on individual rows of §12D.12 (`AD-BLOGGER-001` – `AD-BLOGGER-005`, §12D.14 – §12D.18) are **decisions about the proposal**, not realizations of it: they are approved Architecture Truth at decision level only, and the itemized record of what is approved and what is still open is §12D.13.
>
> Entry gate: the merged `Discovery & Product Definition` work segment of `CYCLE-018 / BLOGGER-STYLE-001` was confirmed closed by the Human on 2026-09-15, and the Human explicitly started this Domain/Architecture design stage by direct instruction on 2026-10-08. That start authorizes this design work only. It does not authorize implementation, coding, test writing, commit, push, deployment, release, Production or remote-CI action, or provider-console operation; it does not create an Active Increment (there is none); it does not start Phase 4 Increment Planning, which keeps its own separate Human gate; and it changes no Product Truth in `SPEC.md`.
>
> Product sources for this Contract: `PERSONA-BLOG-001` / `PERSONA-BLOG-002`, `US-BLOGGER-001`, colocated `AC-UB001-01` – `AC-UB001-21`, `BR-BLOGGER-01` – `BR-BLOGGER-22`, `SPEC.md` §6.1 (Product Data Semantics), §8.1 (explicit Non-goals), and §9.1 (assigned Open Product Decisions).

> **Implementation status note — 2026-11-03 (appended; the preamble above is unchanged).** The "not realized", "no Active Increment", "nothing is implemented" and "remains at zero implementation" statements in the Status, revision, decision-authority and Entry-gate paragraphs above describe the Contract's state when it was approved and are retained as history. Current state: a **management-side implementation candidate** exists (Developer-owned state: `PROJECT-STATE.md` §8.2); an **Active Increment exists**; the current review status and its routing are authoritative only in `PROJECT-STATE.md` §6 / §8.3 and are not duplicated here; the candidate is **not accepted, not closed, not released and not deployed**; the user-side selector and management trial generation remain unimplemented.

### 12D.1 Contract scope, traceability, and relationship to `SURVEY-001` (§12A)

This Contract covers the Domain model, Application use cases and Ports, data ownership, service/runtime topology impact, interface surface, failure boundary, and test architecture for the Blogger Style Feature. It is bounded by the Product artifacts above and introduces no new Product semantics.

**Revised 2026-10-21.** The Human replaced the admission and asynchronous-run model with a synchronous one and moved ownership to `content-generation-service` (`AD-BLOGGER-005`, §12D.18). `AC-UB001-02`, `-03`, and `-07` are withdrawn; `AC-UB001-01`, `-05`, `-08`, `-09`, and `-10` were reworded; `BR-BLOGGER-02` and `-08` are withdrawn; `-03`, `-06`, `-09`, and `-21` were restated. The traceability below reflects that revision.

**Revised 2026-10-22.** Material no longer arrives over the network: the administrator uploads a `twitter-cli` JSON export, the account identity is derived from that file, and advertising/giveaway detection is dropped for this cycle (`BR-BLOGGER-04`). The service holds no X credentials and has no network path to X.

Scope boundary inherited from `SPEC.md` §8.1 (not restated, only bounded here):

- **included** — the management side (uploading a `twitter-cli` export and distilling it synchronously, publishing/unpublishing, viewing the profile, one trial generation), the public Survey side (optional platform-filtered style selection and style injection into generation), and the persistence that this requires;
- **excluded** — review/approval/rejection state machine, asynchronous execution or any execution-state display, any in-system access to X (network reads, credentials, logins), advertising/giveaway detection, style analytics, online blogger authorization, user-defined styles, editing candidates, automatic publishing, user accounts, cross-platform universal styles, post content visible to public users, any second trial-generation capability, Management Interface authentication, and any asserted mapping to the Project Brief `EX-004` plugin concept;
- **deferred** — Prompt versioning / A-B testing, multi-model routing, periodic automatic refresh, automatic profile invalidation, Xiaohongshu style support, and any queue/worker-based asynchronous execution. The deferred set is not part of this Contract; this Contract must not be read to enable it.

Traceability — Acceptance Criteria to proposed Architecture owner:

| AC | Proposed Domain / Application owner |
|---|---|
| `AC-UB001-01` | `DistillBloggerStyle` (synchronous upload submission) + `MaterialIngestionPort` |
| `AC-UB001-02` | **withdrawn 2026-10-21** — no admission boundary; residual account-identifier format validation only |
| `AC-UB001-03` | **withdrawn 2026-10-21** — no whitelist entry; unpublish is the only removal path |
| `AC-UB001-04` | `MaterialIngestionPort` + eligible-sample policy (50-post cap, original-text-only, repost/media exclusion; no advertising detection) |
| `AC-UB001-05` | `BloggerStyleProfile` identity/display/expression fields + `DistillationMetadata` |
| `AC-UB001-06` | low-sample labelling policy (threshold N = 30, ≤ 30 including exactly 30) |
| `AC-UB001-07` | **withdrawn 2026-10-21** — synchronous request; no execution state |
| `AC-UB001-08` | failure path, including invalid upload: stable admin-facing code, no write, existing profile untouched |
| `AC-UB001-09` | re-upload replaces on success: upsert by `(platform, accountId)`, `id` preserved, no history |
| `AC-UB001-10` | publication inside the same upload request and transaction; binary publication state |
| `AC-UB001-11` | `UnpublishBloggerStyleProfile`; selectability projection only |
| `AC-UB001-12` | `TrialGenerateStyleSample` — real Provider, transient, never persisted |
| `AC-UB001-13` | optional, default-off selection; no-style path is the existing Survey path unchanged |
| `AC-UB001-14` | platform-filtered selectable set; non-matching prior selection is dropped |
| `AC-UB001-15` | one resolved style applied to all three candidate angles |
| `AC-UB001-16` | platform formatting Contract unchanged by style |
| `AC-UB001-17`–`AC-UB001-19` | expression-only style injection; identity, experience, and facts stay the Survey user's |
| `AC-UB001-20` | source material is never a stored value; no delete entry exists |
| `AC-UB001-21` | public projection exposes the opaque `id` reference and the display fields only |

Business Rules constrained here: `BR-BLOGGER-01`, `-04`, `-05`, `-07`, `-10`–`-20`, `-22`. `BR-BLOGGER-01` limits the cycle to X; `BR-BLOGGER-04` fixes the 50-post cap, the original-text-only rule, and the repost/media exclusions on the uploaded material (advertising detection is not performed); `BR-BLOGGER-05` makes N = 30 a soft label; `BR-BLOGGER-07` fixes replacement without history; `BR-BLOGGER-10` forbids storing original post text; `BR-BLOGGER-21` limits unpublish effects to the future selectable set. `BR-BLOGGER-02` and `-08` are withdrawn, and `-03`, `-06`, `-09`, `-21` were restated for the synchronous model.

Relationship to the approved `SURVEY-001` Contract (§12A):

- **preserved unchanged** — browser → BFF → Domain backend direction; BFF owns frontend-shaped contracts, orchestration, and response assembly but no Domain rules, persistence, or provider SDKs; `422` for predictable business failures and `500 / INTERNAL_ERROR` otherwise; the single-Provider `qwen3.7-plus-2026-05-26` boundary with thinking disabled; no automatic model retry; no rate-limit error; the three-candidate output Contract (one `highlight`, one `scene`, one `feeling` candidate) and candidate diversity; the two minimal Browser happy paths.
- **the genuine conflict is narrow and must be named precisely** — §12A.1 requires implementation to "avoid a Product database, queue, event system, new application deployment unit, or direct frontend access to a Domain backend", and §12A.8 states that no PostgreSQL/Supabase record is created for Survey requests, that no cross-request cache, idempotency result store, queue, or event stream is introduced, and that text/keyword/platform values live only in the in-flight call. `SPEC.md` §6.1 now defines Product-owned values that **outlive a single generation request** (the single current style profile with sample-count and distillation-time metadata), and `SPEC.md` §8.1 includes "the persistence this requires" in the cycle's Included set.
- **why those clauses are being revisited now** — §12A.1 / §12A.8 were written on 2026-08-21 as the fenced boundary of the *Survey* scenario, whose request is transient and has no cross-request identity or lifecycle (§§4.3, 4.7, 7.1). The Blogger Style Feature was Product-defined later (2026-09-09 – 2026-09-15) and the Human assigned persistence, bounded context, and the relationship to that frozen boundary to this stage (`SPEC.md` §9.1, `PD-OPEN-03`). Revisiting the clauses is therefore **authorized as an assessment**, not as an amendment: this section may state which option is compatible with them, which option requires amending them, and what the cost of each is.
- **who may change them** — only the Human. Any resolution that touches §12A.1 / §12A.8 wording, the five-unit topology, or a service's owned data is a Human-owned Architecture decision (`AGENTS.md` §19; `dsh-substrate` §11.7). No part of §12A is rewritten by this section, and this section is not binding until the Human approves it. Whether an approved 12D must be recorded as a formal amendment or supersession of the specific §12A.1 / §12A.8 clauses is itself an open decision below (`OD-12D-01`).

### 12D.2 Proposed Domain model

Framework-independent (`AGENTS.md` §10 / §11, `ARC-001`). The 2026-10-21 synchronous revision collapses the previously proposed three-aggregate model into **one aggregate**: with no whitelist entry and no distillation run, only the profile has identity, invariants, and a lifecycle of its own. Aggregate boundaries are derived from business invariants, not from tables or screens.

**Ubiquitous Language additions** (extending §4.1):

| Term | Meaning | Not equivalent to |
|---|---|---|
| Blogger Style Profile | The single current distilled profile for one blogger × one platform: identity (`id`, `platform`, `accountId`), display fields, internal expression attributes, management-only metadata, and a publication state | a versioned record, a draft, a candidate awaiting review, a plugin |
| Distillation request | One synchronous submission that parses an uploaded export and derives the profile from it; it has no identity and no persisted state | a run, a job, a queue item, a history record |
| Blogger Source Material | The posts contained in the uploaded export, used as distillation input only; never a stored product value and never written to disk or logs | a cached dataset, a retained archive, user-visible content |
| Distillation Metadata | Actual eligible-sample count, the insufficient-sample label, and the distillation time; management-side display only | the profile's public content, style popularity metrics |
| Expression Attributes | `tone`, `catchphrases`, `values` — how copy is written | facts, identity, biography, experience, opinion |
| Style Selection | The user's optional choice of one published style, or none | a required input, a persisted user preference |
| Trial Generation | One management-side sample produced with a profile through the real Provider; transient and never persisted | a public generation, a preview survey, an analytics event |

**Aggregate — `BloggerStyleProfile` (Aggregate Root).**

- **Why it exists** (`AGENTS.md` §10): `BR-BLOGGER-07` / `AC-UB001-09` require exactly one current profile per blogger and platform, replaced in place with no retained version; `AC-UB001-10` makes publication part of the same successful request; `AC-UB001-11` changes only the future selectable set. Those are replacement and consistency invariants over one identity.
- **Identity**: `id` is the aggregate's primary key and is immutable for the life of the profile, including across every replacement. Business uniqueness is `(platform, accountId)`: one current profile per account per platform. Both `accountId` and `displayName` come from the uploaded export's author data, never from a typed-in handle. `id` is the only identifier exposed to the user side, and only as an opaque selection reference.
- **Fields**: `id`; `platform`; `accountId`; `displayName`; `oneLinePositioning`; `tone`; `catchphrases[]` (3–5); `values[]` (3–5); `eligibleSampleCount`; `distilledAt`; `publicationState`; `createdAt` / `updatedAt` (operations only). `lowSampleLabel` is **derived, never stored**.
- **Value Objects**: `BloggerStyleProfileId`; `BloggerPlatform` (exactly X in this cycle); `AccountId`; `DisplayName`; `OneLinePositioning`; `Tone`; `CatchphraseSet`; `StyleValueSet`; `EligibleSampleCount` (0–50); `InsufficientSampleLabel` (derived at the N = 30 boundary); `DistilledAt`; `PublicationState` (exactly `PUBLISHED` and `UNPUBLISHED`); `PublicStyleDescriptor` (opaque `id` reference + `displayName` + one-line positioning); `StyleSelection`; `DistillationSamplePolicy`; `DistillationDeadline`.
- **Invariants** (each mapped):
  1. exactly one current profile per `(platform, accountId)` — `BR-BLOGGER-07`;
  2. `id` is immutable across replacement, so an opaque selection reference stays valid;
  3. identity fields come from the uploaded export's author data, never from a typed-in handle;
  4. expression attributes are the only style-bearing fields, and **no `tone` / `catchphrase` / `value` may assert identity, biography, experience, opinion, or claim, and none may carry a specific fact from the read material** — `BR-BLOGGER-13`–`BR-BLOGGER-16`, `AC-UB001-17`–`AC-UB001-19`;
  5. the public projection carries only the opaque `id` reference, `displayName`, and the one-line positioning — `AC-UB001-21`, `BR-BLOGGER-12`;
  6. the insufficient-sample label is derived, never stored independently, and its presence is exactly `EligibleSampleCount ≤ 30` — `BR-BLOGGER-05`, `AC-UB001-06`;
  7. publication state is binary with no draft, approval, or rejection member — `AC-UB001-10`;
  8. a successful request writes the whole profile in one transaction, so no partially written profile is ever observable;
  9. a failed request writes nothing and leaves the current profile, including a published one, structurally untouched — `AC-UB001-08`.
- **Transitions / lifecycle**: absent → `PUBLISHED` (on a successful request, inside the same transaction); `PUBLISHED` → replaced by a later successful request; `PUBLISHED` → `UNPUBLISHED`; `UNPUBLISHED` → replaced by a later successful request. There is no `UNPUBLISHED → PUBLISHED` action (`OD-12D-08`): the only way back into the selectable set is a new successful request.

**Transient, deliberately not modelled**: the distillation request, the source material, the deadline, and the outcome. None is an Aggregate, none gets a table, none is observable after the response. `AC-UB001-20` / `BR-BLOGGER-10` make retaining material impossible, so reading and distillation cannot be split across a durable hand-off boundary — which is itself an argument for the synchronous request.

**Trial generation** is an Application-level transient command and its result is a transient response (`AC-UB001-12`, `BR-BLOGGER-22`). It is not an Aggregate and defines no persistence obligation.

**Domain Services, only where justified** (`AGENTS.md` §10):

| Proposed Domain Service | Justification |
|---|---|
| Eligible-sample policy | The 50-post cap, the original-text-only rule, and the repost/media exclusions (`BR-BLOGGER-04`) are pure business criteria applied to the uploaded material; advertising/giveaway detection is **not** performed this cycle |
| Style-attribute admissibility policy | The prohibition on identity, experience, opinion, claim, and read-material facts (`BR-BLOGGER-13`–`BR-BLOGGER-16`) is a business rule applied across fields, not a per-field invariant |
| Publication-state and selectability policy | `AC-UB001-10`, `AC-UB001-11`, `AC-UB001-13`, `AC-UB001-14`, `BR-BLOGGER-19`, `BR-BLOGGER-21` are joint rules over publication status and the requested platform |

No Domain Event is proposed. `BR-BLOGGER-08` is withdrawn, nothing requires an event, and introducing an event stream would be speculative (`ARC-005`).

> **Superseded model, retained for traceability.** The 2026-10-08 proposal modelled three aggregates — `WhitelistEntry`, `BloggerStyleProfile`, and `DistillationRun` with a four-state execution lifecycle — plus a `DistillationRunRepositoryPort`. The Human's 2026-10-21 decision removed the whitelist entry and the run entirely. The prior text is superseded rather than silently deleted; the decision record is `AD-BLOGGER-005` (§12D.18) and `REVIEW.md` 2026-10-21.

### 12D.3 Proposed synchronous execution model

- **Trigger** — one administrator submission for one account: `AC-UB001-01`, `BR-BLOGGER-06`, `BR-BLOGGER-09`.
- **Shape** — the request itself performs parse → distil → persist on an uploaded file. There is no queue, broker, worker, scheduler, or event stream, no run record, and **no network call to X**: `BR-BLOGGER-08` is withdrawn, no execution state is modelled, and the channel credentials and the pinned CLI runtime that server-side reading would have required do not exist (2026-10-22).
- **Persistence shape** — the profile is the only persistent object. It is written with a single upsert keyed on `(platform, accountId)` that preserves `id`, inside one transaction. The upload parse and the Provider call happen **outside** that transaction, so no database transaction is held open across the Provider I/O.
- **Bounded execution** — the request carries a deadline that every port must honour; exceeding it fails the request. **No numeric target is fixed in this Contract**: the only hard bound is the deployment platform's request timeout, which Increment Planning must configure and verify. The value is an operational parameter, tunable from observed behaviour, not a Product semantic.
- **Failure semantics** — any failure (malformed JSON, missing required fields, mixed-account export, zero original posts, file over the size limit, Provider rejection, invalid Provider output, timeout) maps to a stable admin-facing code and writes nothing. There is no partial profile, and no existing profile is altered.
- **Concurrency** — no in-flight registry, lease, lock row, or single-run gate is introduced. Two simultaneous submissions for the same account are resolved by the upsert: the later successful write wins and `id` is preserved. Duplicate submission is a UI concern (the submit control is disabled while the request is in flight), not a Domain invariant. The earlier 2026-10-21 drafts that proposed a per-entry rule and then a global single-run gate were superseded before any document was written.
- **Reversibility** — if a later authorised cycle proves the need for durable hand-off or asynchronous execution, a queue/worker can be introduced behind the same use case without changing the aggregate, any invariant, or the public Contract.

> **Superseded model, retained for traceability.** The 2026-10-08 proposal used a single run record per entry, updated in place, plus process-internal asynchronous execution, and `AD-BLOGGER-004` (`OD-12D-09`) defined restart reconciliation. The 2026-10-21 decision removed both. `AD-BLOGGER-004`'s reconciliation clause is **void** because no run state exists; its interface-shape and no-re-list clauses remain in force.

### 12D.4 Proposed Application use cases and Ports

Management side (all in `content-generation-service`; none of these may be implemented in the BFF):

| Use case | Input → output | Transaction boundary |
|---|---|---|
| `DistillBloggerStyle` | an uploaded `twitter-cli` JSON export → the published profile summary, or a stable failure | no transaction during parsing and distillation; one upsert transaction at the end |
| `ListBloggerStyleProfiles` | none → current profiles with publication state and sample metadata | read only |
| `GetBloggerStyleProfileDetail` | profile `id` → full management view, including expression attributes and distillation metadata | read only |
| `UnpublishBloggerStyleProfile` | profile `id` → publication-state change | one aggregate write |
| `TrialGenerateStyleSample` | profile `id` → one transient sample | no persistence; exactly one Provider call; no automatic retry |

User side:

| Use case | Input → output | Transaction boundary |
|---|---|---|
| `ListSelectableStyleDescriptors` | target platform → published descriptors for that platform (opaque `id`, `displayName`, one-line positioning) | read only |
| `ResolveStyleForGeneration` | selection `id` plus current target platform → the style attribute set to inject, or "no style" | read-only resolution; a selection that is no longer published, no longer exists, or no longer matches the current platform degrades to **no style** and never to an error (`AC-UB001-13`, `AC-UB001-14`, `BR-BLOGGER-19`, `BR-BLOGGER-21`) |
| `GenerateSurveyCandidates` (extended) | existing inputs plus an optional style selection `id` → unchanged candidates Contract | validation and resolution are request-scoped; the request must not hold a stored transaction open across the Provider call |

Selection semantics to freeze at Increment Planning: the user-side selector is `no style` ∪ published profiles bound to the currently selected platform (`BR-BLOGGER-20`, `AC-UB001-14`); no style is the default and is always available; when no style is available the user side gains no extra empty state or branch (`AC-UB001-13`, `BR-BLOGGER-19`), which is exactly the existing Survey behavior.

Proposed Ports (Application-owned, Infrastructure-implemented, dependencies pointing inward — `AGENTS.md` §11):

| Port | Responsibility | Notes |
|---|---|---|
| `MaterialIngestionPort` | parse and validate the uploaded export into typed samples, applying the size and count limits, within the deadline | no network access; the file format is the boundary, and `twitter-cli` is never invoked by the service |
| `StyleDistillationPort` | derive expression attributes from eligible samples, within the deadline | the LLM-capability boundary; relation to §12A.5 below |
| `BloggerStyleProfileRepositoryPort` | load, list, upsert by `(platform, accountId)` preserving `id`, and change publication state | persistence boundary |
| `ClockPort` | distillation time | keeps time out of the Domain |

Two boundary rules are proposed explicitly, because both are easy to violate once persistence exists:

1. **Client-supplied style material must never be trusted as the style source.** The style attributes used for generation are resolved server-side from the stored published profile; a client cannot submit tone, catchphrases, `values`, or positioning text. Otherwise `BR-BLOGGER-11` / `AC-UB001-21` could be bypassed by a crafted request and the "expression only" guarantee of `BR-BLOGGER-13`–`BR-BLOGGER-16` would rest on client goodwill.
2. **Generated candidates must never be persisted.** `BR-SURVEY-010`, `BR-BLOGGER-21`, and `AC-UB001-11` keep generated results transient; the existence of a Product database for style data must not be read as permission to start retaining generations.

Relation to the approved Qwen adapter boundary (§12A.5): `StyleDistillationPort` is a **distinct** capability from `ContentGeneratorPort`. Distillation is a text-only derivation returning structured style attributes; user-side generation is the existing multi-modal candidate generation with one style attribute set injected into the Prompt. Both adapters live in `content-generation-service`, share the approved provider client and credentials, and keep separate ports so that the Survey generation Contract, the one-call/no-retry rule, and the disclosure boundary are not silently reshaped by the new capability.

### 12D.5 `PD-OPEN-03` decision analysis — persistence and bounded context

> **Decision status: `Human-approved 2026-10-08`** (`OD-12D-01` / `OD-12D-02`; decision record `AD-BLOGGER-001`, §12D.14).
>
> The Human approved **route (a)** — a Product database introduced inside an existing service, with **no** new application deployment unit, **no** queue, and **no** event system — with the owner narrowed to **`keywords-context-service`** as the **sole writer**, and with the user-side style-query data path assigned to go **through the BFF**. The formal treatment of the §12A.1 / §12A.8 Survey clauses was approved as an **amendment (scope qualification), not a supersession**, and is applied at its sites in §12A.1, §12A.8, §6.2, and §7.
>
> The analysis below is retained **in full and unchanged in substance** as the recorded reasoning for that decision: it is the decision rationale, not a live proposal. Routes (b) and (c) were **reviewed and rejected by the Human on 2026-10-08** and are kept here as decision history.
>
> **Amended 2026-10-21 (`AD-BLOGGER-005`, §12D.18).** The owner and sole-writer assignment moved from `keywords-context-service` to **`content-generation-service`**. That is the placement the analysis below refused as route (b); the Human re-adopted it for this POC cycle, and the refusal rationale below is retained as the recorded trade-off the Human accepted against, not as a live option. Route (c) remains refused, the no-new-unit / no-queue / no-event-system shape is unchanged, and the §12A.1 / §12A.8 scope qualifications are unchanged.

This is a **Human-owned Architecture decision**; it was taken by the Human on 2026-10-08 and is recorded above and in §12D.14. The analysis that follows is the proposal the Human reviewed and approved.

Constraints that bound every option: exactly five application deployment units with Human-approved delivery grouping — frontend = `public-web` + `admin-web` + `bff`, backend = `keywords-context-service` + `content-generation-service` (`ARC-010`, `ARC-012`, §12B.1); no direct write to another service's owned data (`ARC-002`, `AGENTS.md` §12); no business logic in BFF/gateway (`ARC-004`, `ARC-011`); no speculative service, queue, event system, or schema (`ARC-005`); no direct frontend → Domain backend access (§12A.1); and the §12A.1 / §12A.8 Survey boundary.

| Dimension | (a) Product database inside an existing service | (b) Extend `content-generation-service` | (c) New independent bounded context |
|---|---|---|---|
| `AGENTS.md` §11 Clean Architecture fit | Compatible: Domain/Application/Ports/Adapter layers are unchanged; only a new Infrastructure adapter appears | Compatible, but the service must simultaneously own a stateless product request path and a stateful management domain | Compatible; purest separation, at the price of a new unit |
| `AGENTS.md` §12 service-boundary fit | Fits if the owning service is the only writer of the new data | Fits, but concentrates two unrelated capabilities in one deployment unit | Fits best on ownership; costs a unit |
| Relation to the §12A.1 / §12A.8 frozen boundary | Data ownership moves under an already-approved unit, but a Product database for non-Survey data would still require an explicit Human amendment of those clauses | Same, plus a direct collision with "Content Generation Service must not own cross-request persistence" (§§6.2, 12A.3) | Same amendment requirement, plus a direct collision with "no new application deployment unit" |
| Impact on the five-unit topology and the approved delivery grouping | None — no new unit, no workflow/grouping change | None — no new unit, no grouping change, but real internal data-ownership risk | A sixth unit: new ACR/Vercel identity, new health lane, new classifier/freshness/ownership mapping, changed grouping — **Human approval required** |
| Data and write ownership | Clear and singular if the owning service is the only writer; reads stay behind that service's API | Awkward: this service currently owns no Product persistence, and `SPEC.md` §8.1 excludes any Survey retention, so the new data would share a unit with a deliberately stateless path | Cleanest: one capability, one owner, one writer |
| Transaction / consistency consequences | All writes single-service, single-transaction; no distributed transaction, no compensation workflow, no queue | Single-service writes, but profile writes and generation share a runtime and a failure domain; a database outage on this unit would take public generation down with it | Single-service writes; adds one more runtime in the request path for the user-side style lookup and one more deployable failure domain |
| Implementation / operational cost | Moderate: one schema, one migration path, one encryption/backup posture; reuses existing runtime, health, and delivery lanes | Moderate to high: needs a schema, plus internal refactoring to separate the new domain from the stateless Survey path while both live in one unit | Highest: schema, new runtime, new CI/CD identity, new health URL, new environment/secret surface, new deployment lane |
| Reversibility | Fairly good: the data can move to another owner later. **Destructive migrations and history rewrites remain Human-authorized only** (`AGENTS.md` §14) | Fairly good on topology, poorer on internal boundaries, which tend to ossify | Poor: removing a sixth unit later is a public, delivery-visible change |

**Recommendation — route (a), with the owner narrowed to `keywords-context-service`.** (Approved by the Human on 2026-10-08 as `OD-12D-01` / `OD-12D-02`; see §12D.14.)

Reasons:

1. **It satisfies every AC without the two most expensive commitments.** No public value in `SPEC.md` §6.1 requires a new deployment unit or a queue; both would be speculative complexity (`AGENTS.md` §8, `ARC-005`).
2. **It keeps the Human-approved five-unit topology and the approved frontend/backend delivery grouping byte-identical** (`ARC-010`, `ARC-012`), so no deployment, classifier, freshness, health, or provider-identity work is triggered by this feature.
3. **Its data ownership is genuinely singular.** The management BFF must not own persistence (`ARC-004`, `ARC-011`) and the user-side selector must not read another service's data (`ARC-002`); committing the style data to one backend service makes both constraints mechanical rather than aspirational.
4. **`keywords-context-service` is already the Survey's "options and reference data" owner** — it owns the fixed catalog and authoritative selection validation (§§6.1, 12A.3). "Available styles for platform X" is the same shape of concern: bounded reference data exposed for selection, read by the BFF, validated authoritatively server-side. This is the smallest conceptual step from the approved architecture.
5. **Route (b) collides with two written boundaries**, not merely with taste: `content-generation-service` "must not own … cross-request persistence" (§6.2) and "must not own … user history, cross-request persistence" (§12A.3). Choosing (b) would require amending both, for no benefit that (a) does not already provide.
6. **Route (c) collides with "preserve exactly five application deployment units"** (§12A.1, `ARC-012`) and would require the Human to authorize a sixth unit plus its delivery identity — a large, delivery-visible, hard-to-reverse commitment for one optional style selector.

Why the alternatives are refused (key reasons — retained as the recorded rationale for the Human's 2026-10-08 rejection of both; they are decision history, not live options): **(b)** is refused because it concentrates a stateful, management-only domain inside the unit that must stay a stateless public generation path, contradicts two written ownership clauses, and adds a failure-domain coupling between style management and public generation, without enabling anything (a) cannot. **(c)** is refused because its only real advantage — perfect bounded-context isolation — is not needed at one-platform, single-administrator scope, while its costs (sixth deployment unit, delivery-control-plane change, grouping change, migration and operational surface) are exactly the speculative expansion `ARC-005` forbids; it remains the right answer only if a later cycle makes the style capability a first-class product with its own scale, team, or release cadence, at which point extraction from (a) is a normal, non-destructive move. **The Human reviewed both alternatives on 2026-10-08 and rejected them**; neither is authorized, and neither may be revived without a new Human Architecture decision.

**Two consequences that had to be decided together with the route** — both were decided by the Human on 2026-10-08 and are recorded here for traceability, and (a) still does not resolve either by itself as a matter of course:

- **Resolved 2026-10-08 — the §12A.1 / §12A.8 Survey clauses are amended, not superseded.** The originally stated need was: "(a) still requires a Human-approved amendment of the §12A.1 / §12A.8 Survey clauses, since a Product database and outliving values will exist where those clauses currently say none is introduced. Route (a) minimizes the *size* of the amendment (no unit, no queue), not the need for it." The Human approved the amendment route, and it is applied as minimal, per-site scope qualifications at §12A.1, §12A.8, §6.2, and §7 — the Survey clauses themselves remain in force and unchanged for `SURVEY-001`.
- **Resolved 2026-10-08 — the user-side selector's data path is assigned.** The originally stated requirement was: "The style list is now backend-owned reference data, so it must reach `public-web` through the BFF (`ARC-002`, `ARC-011`), which is a cross-group BFF → backend interface addition and must respect §12B.3 backward compatibility." The Human approved exactly that path: `public-web` obtains style descriptors through the BFF, which reads them from `keywords-context-service`; no frontend calls a Domain backend directly and no cross-service direct database read is introduced.

### 12D.6 Data ownership and persistence (architecture level only)

Owner: **`content-generation-service`**, as sole writer (2026-10-21; this supersedes the 2026-10-08 `keywords-context-service` assignment — `AD-BLOGGER-001` as amended by `AD-BLOGGER-005`, §12D.18).

This section is a **design-level ownership proposal**. It deliberately contains no schema, no table, no column, no migration script, and no code, and it authorizes none.

| Proposed data item | Proposed owner / sole writer | Read dependencies | Notes |
|---|---|---|---|
| Blogger style profile (identity, display, expression attributes) | `content-generation-service` | management BFF; user-side descriptors through the BFF only | `AC-UB001-05`, `AC-UB001-21` |
| Publication state | same owner | management BFF; user-side selectability derived from it | `AC-UB001-10`, `AC-UB001-11` |
| Distillation metadata (sample count, label, distilled-at) | same owner | management BFF only; never the user side | `BR-BLOGGER-12`, `AC-UB001-21` |
| Blogger source material | **no owner — never stored** | none | `BR-BLOGGER-10`, `AC-UB001-20` |
| Trial-generation result | **no owner — never persisted** | none | `AC-UB001-12`, `BR-BLOGGER-22` |
| Generated candidates | **no owner — transient** | none | `BR-SURVEY-010`, `BR-BLOGGER-21` |

Cross-service rules: no service writes another service's owned data (`ARC-002`); the BFF owns orchestration and response assembly but no persistence, no Domain rules, and no direct database access (`ARC-004`, `ARC-011`); no frontend calls a Domain backend directly (§12A.1). Shared infrastructure — for example one managed PostgreSQL/Supabase platform — would not imply shared write ownership (`AGENTS.md` §14, §7.4), and a foreign key would not imply Aggregate ownership (`AGENTS.md` §14).

Boundaries that stay Human-authorized and are **not** decided here: the concrete schema; any destructive migration, backfill, or history rewrite (`AGENTS.md` §14); and the eventual operational details of the store. A profile has no version history to migrate by design (`BR-BLOGGER-07`), which keeps the future migration surface small.

> **Amendment — 2026-10-21 (`AD-BLOGGER-005`, §12D.18).** Two rows were removed with the synchronous revision: the whitelist-entry row and the distillation-run-record row, because neither object exists any more. The material now arrives as an uploaded file and is still never stored. The 2026-10-08 storage-form and POC-posture decision (`AD-BLOGGER-002`, §12D.15) is unchanged by the owner move: for this POC cycle the store remains the original stack's managed PostgreSQL/Supabase, recorded as an inference the Human may correct, with neither encryption nor backup required. Nothing is realized.

### 12D.7 Proposed service and runtime topology impact

§6.1 runtime/deployment-unit table: **no change** — the same five units, the same ports, the same provider identities, the same two delivery workflows and grouping. `keywords-context-service` gains **no** responsibility and is untouched by this feature (2026-10-21).

§6.2 responsibility-matrix additions (proposed, on the approved route):

| Service / runtime unit | Proposed added responsibility | Must not own |
|---|---|---|
| `content-generation-service` | the Blogger Style profile aggregate and its persistence; the synchronous distillation use case; the eligible-sample and admissibility policies; the upload parser and validator; the distillation Provider call; style resolution for the user side | Survey request retention; generated candidates; experience text or images as managed data; administrator identity |
| `bff` | management-side and user-side Product APIs for the feature; multipart upload handling and its size limit; orchestration, request correlation, safe error mapping, and request-timeout handling across the generation service | Domain rules as sole authority, persistence, direct database access, style-attribute authorship |
| `admin-web` | management-side UI over the BFF APIs, referencing (not copying) the design carrier as design input | business rules, backend orchestration, persistence |
| `public-web` | the optional style selector over BFF-provided descriptors; sending a selection `id`, never style attributes | resolving style attributes, backend access, persistence |
| `keywords-context-service` | unchanged — no Blogger responsibility | anything belonging to this feature |

§6.3 dependency-graph additions (proposed): `admin-web` → BFF becomes an active product path (previously "future"); BFF → `content-generation-service` carries the management calls, the uploaded export, and style resolution in addition to generation; `content-generation-service` → its own Product database, on management paths only. There is no edge from any service to X, and no channel credential exists anywhere in the system. The Qwen edge is unchanged and reuses the approved credential boundary (§12A.5), which this route leaves intact. Forbidden edges are unchanged and additionally apply to the new data: no service reads or writes the owner's stored style data directly, and no frontend reaches a Domain backend.

> **Isolation constraint (proposed; risk accepted 2026-10-21).** Because the stateful management domain now lives in the same deployment unit as the public generation path, the public generation path **must not** touch the Product database: no repository call, no connection acquisition, no shared transaction. A database outage must not fail generation. The Human accepted the residual risk that both paths share one deployment unit and therefore one failure domain (`REVIEW.md` 2026-10-21); the 2026-10-08 rejection of this route for exactly that coupling is superseded, not erased.

If the Human instead authorises a sixth unit later, this section's impact analysis must be re-done, because a sixth unit changes the delivery control plane (§12B/§12C), the approved grouping, provider identities, health lanes, and the classifier/freshness ownership map.

### 12D.8 X material channel (`twitter-cli`) feasibility assessment

> **Superseded 2026-10-22 (`AD-BLOGGER-006`, §12D.19).** The service no longer reads X. Material is exported outside the system with `twitter-cli` and uploaded; there is no channel adapter, no CLI runtime in the deployment image, no credential, and no egress requirement. The assessment below is retained as history: it is the analysis that led to the upload decision, and its prerequisites (pinned version, credentials, invocable runtime, rate limits, response shape) no longer apply.

The channel choice is a Human decision already recorded in `SPEC.md` §3 and §9.1: `twitter-cli` is the chosen way to read an account's recent posts. `SPEC.md` deliberately defines no channel API, rate contract, or failure taxonomy. This section assesses feasibility; it does not re-open the choice and it **claims no connectivity verification of any kind**.

Verified observation (this stage, current repository runtime environment): `command -v twitter-cli` → **not found** (`exit 1`); `which twitter-cli` → **not found** (`exit 1`). `twitter-cli` is therefore **not on `PATH` in the current repository runtime environment**. No network call, no authentication attempt, and no live channel check was made or is claimed; environment capability, credential validity, rate limits, and response shape are all **unverified**.

Classification (`dsh-substrate` §4.2): the *missing runtime prerequisite* is `AUTOMATION_CONFIGURATION_REQUIRED` — installation, credentials, and the invocation environment are configuration/external-action gaps, not Product decisions, and must not be reported as such. The *channel-standardization and evidence* question that follows from it is `HUMAN_DECISION_REQUIRED` (`OD-12D-04`). Neither classification grants implementation authority.

Proposed Port / Adapter boundary: `BloggerMaterialPort` stays the Domain/Application-facing boundary and exposes eligible samples under the business policy; a `TwitterCliMaterialAdapter` is one Infrastructure implementation of it. The Domain must not learn `twitter-cli`'s command syntax, output format, exit codes, or any account-authorization concept; the adapter translates channel outcomes into a small stable failure taxonomy. Matching `SPEC.md` §3, `twitter-cli` is a system dependency and not an actor.

Runtime prerequisites (a checklist, all currently unmet or unverified):

1. `twitter-cli` availability and a pinned, reproducible version for the owning service's runtime image;
2. credentials / authenticated session for reading public account timelines, held outside the repository and never committed (`AGENTS.md` §15);
3. egress from the owning service's runtime to the channel, including from SAE (`SPEC.md` §9.1 defines no rate contract, so no rate assumption may be baked into the Domain);
4. rate-limit and quota behavior, plus the failure classification when the limit is hit;
5. process-level timeout and bounded output handling, since the read cap is 200 posts and the material must never be spilled to durable storage;
6. **an explicit, testable mapping to `AC-UB001-04`**: how "original text posts only", "pure reposts excluded", "pure image/video posts excluded", and "recognizable advertising or giveaway posts excluded" are determined from what the channel actually returns, and the read ordering that makes "the 200 most recent posts" well defined. This is the largest genuine evidence gap: the exclusion rule is a Product requirement (`BR-BLOGGER-04`) whose feasibility depends on the channel's response shape, which is unverified.
7. the post text must be held only in run scope and never written anywhere durable (`BR-BLOGGER-10`, `AC-UB001-20`).

> **Decision status — `Human-approved 2026-10-08` (`OD-12D-04`, `AD-BLOGGER-003` §12D.16).** The Human has chosen the **evidence-first path**: the closing sequence described immediately above is the approved precondition. The bounded, sanitized sample is to be obtained **before** the Increment Contract is approved, and the `AC-UB001-04` exclusion mapping and ordering rule derived from it (item 6 of the prerequisite list), with the channel-standardization risk accepted on that evidence. **Nothing in this section has been executed**: the prerequisites remain unmet, `twitter-cli` is still not on `PATH`, **no sample has been obtained**, and no connectivity, credential validity, rate limit, or response shape is verified. The paragraph above is retained verbatim as the assessment on which the decision was taken.

### 12D.9 Proposed interface surface (Contract level)

Following §12A.4 style: contract-level responsibilities only; no field-level schema is fixed here, and exact internal route names remain Increment Planning details.

| Surface | Proposed addition |
|---|---|
| BFF — management | upload a `twitter-cli` JSON export and distil it (synchronous, multipart); list profiles; profile detail; unpublish; trial generation |
| BFF — user | the selectable style descriptors for a target platform; a generation request carrying an **optional style selection `id`** |
| BFF ↔ `content-generation-service` | management and style-resolution internal Contracts behind server-held service credentials |
| `content-generation-service` ↔ X | **none** — no network path, no credential, and no CLI runtime in the deployment unit |

> **Decision status — `Human-approved 2026-10-08` (`AD-BLOGGER-004`, §12D.17), restated 2026-10-21.** The optional selectable-style list is **folded into the existing Survey options response** as an **additive, optional** extension (`OD-12D-06`), and the "republish / re-list" pairing in the management row is **excluded for this cycle** (`OD-12D-08`): only the unpublish direction is in approved scope. Under the synchronous revision the whitelist endpoints are gone and one distill endpoint replaces them.

Compatibility and safety rules proposed for this surface:

- the generation Contract change is **additive and optional**; with no style selected, request and response semantics are exactly the existing Survey Contract, so the two minimal Browser paths and the existing automated suites remain valid;
- the existing success response shape and the `422` / `500` boundary are unchanged by style; a style never introduces a new public error code for a user-side generation, because an unusable selection degrades to no style (`AC-UB001-13`, `AC-UB001-14`);
- management APIs add their own predictable admin-facing failure codes — invalid account identifier, channel failure, Provider failure, and timeout — and these must not leak into the user-side Contract;
- the resolved style is determined server-side at request time and never from client-supplied attributes (see §12D.4), and the request must not hold a stored transaction open across the Provider call;
- BFF → backend internal calls keep bounded timeouts and no application auto-retry. The management request is a single synchronous call whose timeout must be raised above the distillation budget and verified against the real deployment platform; that value is operational, not a Product semantic;
- the management BFF is **unauthenticated by explicit Human decision** (`PD-OPEN-04`), and that gap must stay visible rather than being quietly closed by this Contract. The whitelist that previously bounded who could trigger a read no longer exists; the Human accepted that residual risk on 2026-10-21;
- consistent with §12B.3, cross-group interface changes must remain backward compatible unless a separately Human-approved compatibility/migration plan exists.

### 12D.10 Failure and error boundary

Unchanged in kind from §12A.1 / §12A.9: every predictable business failure maps to a stable code with safe copy; every unexpected runtime, timeout, serialization, or Provider failure maps to the existing generic internal failure; detailed causes stay in sanitized backend logs; the public API defines no rate-limit response and performs no automatic retry.

Feature-specific boundaries proposed: a failed distillation returns a stable admin-facing code and **writes nothing** — no profile is created and no existing profile is altered (`AC-UB001-08`); a malformed or unparseable upload, missing required fields, a mixed-account export, zero original posts, a file over the size limit, Provider rejection, invalid Provider output, and request timeout all map to that same management-visible failure without exposing channel or Provider internals; a user-side generation that cannot resolve a selected style produces **no error at all**, it degrades to no style; logs continue to exclude experience text, images, Prompt text, model output, channel output, post content, account identifiers where avoidable, secrets, and raw Provider or channel responses (`AC-UB001-20`, §12A.9).

### 12D.11 Proposed test architecture and evidence expectations

Per `AGENTS.md` §13, applied to this Contract. These are **plans**, not tests; no test exists for this feature.

| Planned layer | Planned coverage |
|---|---|
| Domain Unit | single-current-profile invariants; `id` stability across replacement; publication state; sample-count label boundary including exactly 30; style-attribute admissibility (identity/experience/opinion/claim/fact prohibited); public projection contents; selection-matching rules — all with no database, network, clock, or framework |
| Application / Use Case | success path writes once and publishes; failure writes nothing and leaves an existing profile untouched; replacement without history; unpublish selectability effects; degradation to no style; trial generation as transient with exactly one Provider call; deadline propagation and deadline-exceeded failure; all with deterministic doubles |
| Integration / Adapter, **real** | persistence: real database evidence for the upsert path, for "only one current profile per blogger and platform" under replacement, and for `id` preservation across replacement; **plus real persistence-level evidence that no original post text and no trial-generation result is stored anywhere** (`AC-UB001-20`, `AC-UB001-12`) — the one evidence claim that cannot be satisfied by doubles; **plus** concurrent-submission behaviour for the same account (later successful write wins, `id` preserved); **plus** migration behaviour if and when persistence is authorised; parser and validation tests for the uploaded export (array/envelope shape, required fields, mixed-account rejection, size and count limits) and Provider Contract tests using fixtures |
| Provider Contract fixtures | style injection shape, platform-format preservation under style, candidate diversity under style, and adversarial style material attempting to smuggle identity or facts into the copy (`AC-UB001-15`–`AC-UB001-19`); a live Provider check stays separately authorised, never routine |
| UI component | selector default-off and platform filtering; unpublish effects on the selectable set; the management pending state during the synchronous request; the management failure message; no-new-empty-state when no style exists |
| Browser E2E | deliberately minimal: the approved two Survey happy paths remain the baseline; at most one bounded management-side happy path (enter an account → observe the published profile) may be proposed, and only if it can run against deterministic local services. No negative-path Browser suite (`BOARD.md` `US-BLOGGER-001` / `US-BLOGGER-002`) |

> **Superseded coverage, retained for traceability.** The 2026-10-08 plan covered four execution states, run-state transitions, restart reconciliation, and "at most one in-flight run per entry". None of those objects exists after the 2026-10-21 revision; the rows above replace that coverage with synchronous success/failure, deadline, and upsert-concurrency evidence.

### 12D.12 Open decisions requiring Human approval

> `OD-12D-01` – `OD-12D-04`, `OD-12D-06`, `-08`, and `-09` were resolved by the Human on 2026-10-08, and `OD-12D-07` the same day. The 2026-10-21 synchronous revision then changed what several of them mean: `OD-12D-02` (owner) was superseded, `OD-12D-04` (channel) was deferred, and `OD-12D-09` (restart reconciliation) became void. The rows below record the current status of each; the 2026-10-21 decisions themselves are `AD-BLOGGER-005` (§12D.18). After the whole-Contract approval of 2026-10-22 (§12D.13), only `OD-12D-05` carries no Human decision.

| ID | Decision | Current status |
|---|---|---|
| `OD-12D-01` | `PD-OPEN-03` route: (a) Product database inside an existing service, (b) extend `content-generation-service`, (c) a new bounded context — plus the formal treatment of the §12A.1 / §12A.8 clauses | **Resolved 2026-10-08, revised 2026-10-21.** The route (a) shape is retained: a Product database inside an existing service, no new deployment unit, no queue, no event system. The owner is now `content-generation-service`, which is the placement the 2026-10-08 analysis refused as route (b). The §12A.1 / §12A.8 clauses remain amended by scope qualification, not superseded. `AD-BLOGGER-001` (§12D.14) as amended by `AD-BLOGGER-005` (§12D.18). |
| `OD-12D-02` | Owning service and sole writer; user-side style-lookup data path | **Superseded 2026-10-21.** Owner and sole writer moved from `keywords-context-service` to `content-generation-service`; the user-side path through the BFF is unchanged. `AD-BLOGGER-005` (§12D.18). |
| `OD-12D-03` | Storage form and the encryption/backup posture for stored account identifiers | **Resolved 2026-10-08, unchanged 2026-10-21.** POC-scope acceptance: neither encryption nor backup is required this cycle; the storage form is recorded as the original stack's managed PostgreSQL/Supabase and flagged as an inference. `AD-BLOGGER-002` (§12D.15). |
| `OD-12D-04` | `twitter-cli` prerequisites and channel-standardisation risk | **Void 2026-10-22.** The service no longer reads X, so version pinning, credentials, invocation environment, and channel-standardisation risk no longer apply. `AD-BLOGGER-003` (§12D.16) is superseded by `AD-BLOGGER-006` (§12D.19). |
| `OD-12D-05` | Whether any new application deployment unit is authorised | **Still open — no Human decision.** Not applicable on the approved route; authorising a sixth unit would change the five-unit topology and the approved delivery grouping. |
| `OD-12D-06` | Management-side interface shape for the style list | **Resolved 2026-10-08, unchanged.** Folded into the existing Survey options response as an additive, optional extension. `AD-BLOGGER-004` (§12D.17). |
| `OD-12D-07` | User-side style-availability UX state; Mobile `sample-note` disposition | **Resolved 2026-10-08.** Both sub-questions were ruled by the Human and the two bounded carrier passes were delivered. The delivered carrier now predates the 2026-10-21 synchronous revision and is stale for the management side; a bounded Designer rework is **not** yet authorised. |
| `OD-12D-08` | Whether unpublishing is reversible | **Resolved 2026-10-08, unchanged.** Republish / re-list is excluded this cycle; a new successful distillation request is the only path back into the selectable set. `AD-BLOGGER-004` (§12D.17). |
| `OD-12D-09` | Run-reconciliation rule for a restart-interrupted run | **Void 2026-10-21.** There is no run and no non-terminal state to reconcile. The 2026-10-08 record (`AD-BLOGGER-004`) is retained as history only. |
| `OD-12D-10` | Whether approval should be recorded as an amendment/supersession of §12A.1 / §12A.8, and of any §6.1 / §6.2 responsibility text | **Resolved.** The amendment-by-scope-qualification treatment for §12A.1 / §12A.8 was approved on 2026-10-08, and the remaining §6.1 / §6.2 responsibility position was approved with the whole Contract on 2026-10-22 (§12D.13). Transcribing the §12D.7 additions into the §6.2 matrix remains a documentation-sync item, not an open decision. |

### 12D.13 Approval record

Status: `Human-approved 2026-10-22` — the Human approved this Contract **as a whole**, at the state revised on 2026-10-21 (synchronous distillation, the single `BloggerStyleProfile` aggregate, ownership moved to `content-generation-service`) and on 2026-10-22 (off-system export and upload, a 50-post participation cap, N = 30 sample threshold, no advertising detection). Approval is **decision-level only**: nothing here is realized, and the Blogger Style Feature remains at zero implementation (`BOARD.md` `US-BLOGGER-001` / `US-BLOGGER-002`). The five-unit topology, the delivery grouping, the provider identities, and every `SURVEY-001` semantic remain exactly as previously approved.

Approved content — the whole of this section:

1. §12D.2 — the single-aggregate domain model; identity (`id` as primary key and opaque public reference; `(platform, accountId)` as business uniqueness); the field set; the invariants, including expression-only style and the derived low-sample label; and the `PUBLISHED` / `UNPUBLISHED` publication state.
2. §12D.3 — the synchronous execution model, its single-transaction write, the bounded deadline, and the position that no server-side concurrency gate is introduced.
3. §12D.4 — the Application use cases and the four Ports: `MaterialIngestionPort`, `StyleDistillationPort`, `BloggerStyleProfileRepositoryPort`, `ClockPort`.
4. §12D.5 / §12D.6 / §12D.7 — ownership, data ownership, and the topology impact: `content-generation-service` as owner and sole writer, `keywords-context-service` untouched, and the isolation constraint that the public generation path must not access the Product database.
5. §12D.8 — the superseded channel feasibility assessment, retained as history only.
6. §12D.9 / §12D.10 / §12D.11 — the interface surface, the failure boundary, and the test architecture.
7. §12D.12 — the open-decision dispositions; §12D.14 – §12D.17 (`AD-BLOGGER-001` as amended, `-002`, `-003` superseded, `-004` partly void); §12D.18 `AD-BLOGGER-005`; and §12D.19 `AD-BLOGGER-006`.

Resolved by this approval: the remainder of `OD-12D-10`. The §12D.7 responsibility position is approved; transcribing its additions into the §6.2 matrix is a documentation-sync item, not a new decision.

Still open, and **not** decided by this approval: `OD-12D-05` — authorising a sixth application deployment unit. This Contract introduces none, and a sixth unit would require a new Human decision plus a re-run of the topology impact analysis.

Not approved or authorised by this record: any implementation, source, test, schema, DDL, migration, configuration, CI change, commit, push, deployment, release, Production operation, or evidence upgrade. Approval of the Contract does **not** start Phase 4 Increment Planning, which keeps its own separate Human gate, and it does not create an Active Increment (there is none). The Blogger Style Feature remains at **zero implementation** — no source, tests, schema, DDL, migration, configuration, or local, integration, Browser, container, remote-CI, staging, or Production evidence for it.

Approval evidence: the Human's explicit decision of 2026-10-22 approving section 12D as a whole at its revised state, consolidating the earlier rulings — `批准路线 (a)` and the ownership move (2026-10-08 / 2026-10-21), the POC encryption and backup posture (2026-10-08), the off-system export and upload model with its 50-post cap and N = 30 threshold (2026-10-22), the single-step upload, and the two risk acceptances recorded in §12D.18. This record documents those rulings; it does not extend them.

> **Implementation status note — 2026-11-03 (appended; the approval above is unchanged).** Approval remains **decision-level** exactly as recorded; the "nothing here is realized", "it does not create an Active Increment (there is none)" and "remains at zero implementation" statements describe the state when this approval was given and are retained as history. Current state: a **management-side implementation candidate** exists (Developer-owned state: `PROJECT-STATE.md` §8.2); an **Active Increment exists**; the current review status and its routing are authoritative only in `PROJECT-STATE.md` §6 / §8.3 and are not duplicated here; the candidate is **not accepted, not closed, not released and not deployed**; the user-side selector and management trial generation remain unimplemented.

### 12D.14 `AD-BLOGGER-001` — Persistence, bounded context, and data ownership

**Status:** `Human-approved 2026-10-08`; **amended 2026-10-21** (`AD-BLOGGER-005`, §12D.18).

> **Amendment — 2026-10-21.** The owner and sole-writer clause of this record moved from `keywords-context-service` to **`content-generation-service`**. Item 2 below ("Owner and single writer") and the §6.2 scope-qualification wording recorded against `keywords-context-service` therefore read as amended. Every other clause — the route (a) shape, the no-new-unit / no-queue / no-event-system commitment, the user-side BFF path, the amendment-not-supersession treatment of §12A.1 / §12A.8, and the unchanged five-unit topology — remains in force exactly as recorded. The record below is retained verbatim as approved on 2026-10-08.

Decision source: the Human's explicit ruling in Phase 3 of `CYCLE-018 / BLOGGER-STYLE-001` on 2026-10-08 — `批准路线 (a)：既有服务内引入 Product 数据库，owner = keywords-context-service` — given after reviewing the `PD-OPEN-03` analysis in §12D.5, and given on the stated basis that the five-unit topology and the approved delivery grouping are unchanged and that it simultaneously approves the bounded amendment of the §12A.1 / §12A.8 Survey clauses. Decision Owner = Human Owner.

Approved decisions — this record is limited to exactly these, and nothing here may be read to extend them:

1. **Route.** `OD-12D-01` / `PD-OPEN-03` is decided as route **(a)**: a Product database is introduced **inside an existing application deployment unit**. No new application deployment unit, no queue, and no event system are introduced (`ARC-005`, `ARC-010`, `ARC-012`). Routes (b) and (c) were reviewed and rejected on the same day (§12D.5).
2. **Owner and single writer.** `OD-12D-02` is decided: **`keywords-context-service`** is the owner of the new Product persistence and is its **sole writer**. No other service, and not the BFF, may write it (`ARC-002`, `AGENTS.md` §12).
3. **User-side data path.** The user-side style-query data path is assigned: `public-web` obtains style descriptors **through the BFF**, and the BFF reads them from `keywords-context-service` through an internal Contract. No frontend calls a Domain backend directly, and no cross-service direct database read is introduced (`ARC-002`, `ARC-004`, `ARC-011`, §12A.1, §12B.3).
4. **Formal treatment of the frozen Survey clauses.** The §12A.1 / §12A.8 Survey clauses are treated as **amended by scope qualification**, not as superseded: those clauses remain in force and unchanged for `SURVEY-001`, and are qualified only so that `BLOGGER-STYLE-001` may introduce Product persistence owned by `keywords-context-service` under this Contract. This is the approved part of `OD-12D-10`; the remainder of `OD-12D-10` stays open.
5. **Applied amendments.** The amendment is applied as minimal, per-site, traceable qualifications at §12A.1 (scope qualification on the "avoid a Product database, queue, event system, new application deployment unit" constraint), §12A.8 (scope qualification on the "no PostgreSQL/Supabase record / no cross-request cache, idempotency result store, queue, or event stream" clauses), §6.2 (scope amendment on the `keywords-context-service` "Product database" exclusion), and §7 (section-level scope amendment on the `SURVEY-001` data-ownership statements). Original text is retained verbatim in every case.

Not approved by this record, and therefore still open: `OD-12D-03` (whether and in what storage form the Product database is actually introduced, and the encryption/backup posture for stored account identifiers — Security/Privacy judgment, not decided here), `OD-12D-04` (`twitter-cli` version pinning, credentials, invocation environment, and channel-standardization risk acceptance — requires Human external action and explicit risk acceptance), `OD-12D-05` (no new deployment unit is authorized; not applicable on route (a), retained as an open record), `OD-12D-06` (management-side interface shape), `OD-12D-07` (user-side style-availability UX state gap; belongs to the Human and the Designer), `OD-12D-08` (whether unpublishing is reversible), `OD-12D-09` (run-reconciliation rule for a run interrupted by a process restart), and the remainder of `OD-12D-10`.

Unchanged by this approval: the five-unit topology (`ARC-010`, `ARC-012`); the frontend/backend delivery grouping and both delivery workflows (§12B.1); every `SURVEY-001` contract semantic, including `content-generation-service`'s "no cross-request persistence" exclusion (§6.2, §12A.3) and the Survey transient data-lifecycle clauses (§12A.8); the BFF's no-persistence, no-Domain-rules boundary (`ARC-004`, `ARC-011`); the prohibition on frontend → Domain backend access (§12A.1); and the prohibitions on storing original post text, trial-generation results, and generated candidates (`BR-BLOGGER-10`, `AC-UB001-12`, `AC-UB001-20`, `BR-SURVEY-010`).

Evidence boundary (**decision only, nothing realized**): this is a Human-approved **Architecture decision**. It authorizes no implementation. No schema, table, column, DDL, migration, source file, test, or configuration exists for it, and no local, integration, Browser, container, remote-CI, staging, or Production evidence exists. The Blogger Style Feature remains at **zero implementation** (`BOARD.md` `US-BLOGGER-001` / `US-BLOGGER-002`). A Product database is hereby *approved in principle* for this feature. Whether it is actually introduced, and in what concrete schema, remains unrealized and belongs to Increment Planning and implementation under the normal approval path; the storage-form and POC-posture decision is recorded separately as `AD-BLOGGER-002` (§12D.15), decided by the Human on the same day (2026-10-08) with the storage form flagged there as an inference.

> **Implementation status note — 2026-11-03 (appended; the decision above is unchanged).** The "nothing realized / zero implementation" boundary above describes the state at this decision's date and is retained as history. A **management-side implementation candidate** now exists (Developer-owned state: `PROJECT-STATE.md` §8.2); the current review status and its routing are authoritative only in `PROJECT-STATE.md` §6 / §8.3 and are not duplicated here; it is **not accepted, not closed, not released and not deployed**; the user-side selector and management trial generation remain unimplemented.

### 12D.15 `AD-BLOGGER-002` — Storage form and POC security posture

**Status:** `Human-approved 2026-10-08`.

Decision source: the Human's explicit ruling in Phase 3 of `CYCLE-018 / BLOGGER-STYLE-001` on 2026-10-08, given in reply to `OD-12D-03` — `现阶段是 POC 阶段，不需要考虑加密和备份这两件事`. Decision Owner = Human Owner.

Approved decision — this record is limited to exactly this, and nothing here may be read to extend it:

1. **POC-scope Security/Privacy risk acceptance.** For **this POC cycle**, **encryption of stored account identifiers is not required and backup of this Product persistence is not required**. This is an explicit Human risk acceptance (`dsh-substrate` §11.7; `AGENTS.md` §19): the Human Owner accepted the Security/Privacy posture for the current POC cycle. It is recorded as exactly that, and **not** as "encryption is provided by the platform", "backup is provided elsewhere", or any other posture the Human did not state.

2. **Storage form — inference, not a Human ruling.** The Human did not specify the storage form verbatim. The form recorded here is the **original technology stack's managed PostgreSQL/Supabase** (`PROJECT-BRIEF.md` `EX-009`, `KC-006`), which was also the common premise of both candidate options analysed for this row. **This point is an inference** (`AGENTS.md` §2 item 11) derived from the already-approved route and the original technology stack, **not** a Human decision; it is labelled as such and **the Human may correct it at any time**.

Boundary of the risk acceptance (a faithful description of the decision's scope, not an additional requirement): the acceptance is **limited to this POC cycle**. Before any real-user or production use, the encryption and backup posture must be **re-evaluated** by the Human. This boundary describes what the Human's ruling covers; it introduces nothing.

Not waived, and not affected by this record: every other rule of `AGENTS.md` §15 remains in force — secrets and tokens must still never be committed, `.env*` remains ignored, original post text and trial-generation results are still never stored (`BR-BLOGGER-10`, `AC-UB001-12`, `AC-UB001-20`), and the prohibitions in §12D.6 on cross-service writes and on persisting generated candidates are unchanged. This acceptance concerns encryption and backup posture only.

Evidence boundary (**decision only, nothing realized**): this is a Human-approved **posture decision**. No store is provisioned, no database instance exists, no encryption (at rest, in transit, or application-layer) is configured or claimed, no backup policy is configured or claimed, and no schema, DDL, migration, source file, test, or configuration exists. The Blogger Style Feature remains at **zero implementation** (`BOARD.md` `US-BLOGGER-001` / `US-BLOGGER-002`).

> **Amendment — 2026-11-03 (Human correction of the storage-form inference; this amends item 2 above and nothing else in this subsection).** On 2026-11-03 the Human **corrected item 2's inference**. The Product persistence is **Supabase-managed PostgreSQL**, and it is reached by exactly one path: **`content-generation-service` connects through `pg` using the `PRODUCT_DATABASE_URL` connection string**. `content-generation-service` remains the **only** writer and the only process that connects to the store. The Next.js SSR integration path was **not adopted**: no `@supabase/ssr`, no `NEXT_PUBLIC_SUPABASE_*` variables, no cookie/middleware session handling, and no publishable-key client — because that path conflicts with the approved architecture, since the BFF and `admin-web` own no persistence and do not connect to a database, `content-generation-service` is the sole writer (`AD-BLOGGER-001` as amended by `AD-BLOGGER-005`; §12D.6 / §12D.7), and a publishable key is a client/RLS credential that cannot authorise server-side writes. **No Supabase key, connection string or project URL is recorded anywhere in this repository**: the connection string is run-time environment configuration only, never committed, never logged, never returned in a response, and `.env*` stays ignored (`AGENTS.md` §15).
>
> Scope boundary, stated so nothing above is over-read: the `AD-BLOGGER-002` POC-scope acceptance in item 1 is **unchanged** — encryption of stored account identifiers and backup of this Product persistence are still **not required for this POC cycle, and are not implemented, configured or claimed**, and this correction must **not** be read as the hosting platform providing either. The five-unit service/runtime topology, the deployment units and ports, data ownership, the single-writer position, and the §12D.7 isolation constraint are all **unchanged** by this correction; the store is an external managed service reached over the network by one existing unit and adds no deployment unit of this repository.
>
> Evidence boundary (**decision only, nothing realized**): this records a Human correction of a previously flagged inference. Nothing is implemented, no database is provisioned or connected, no schema, DDL or migration exists or was executed, no credential was created, stored or recorded, and the Blogger Style Feature remains at **zero implementation**.

> **Implementation status update — 2026-11-03.** The "nothing is implemented" and "zero implementation" boundaries recorded in this subsection (the 2026-10-08 decision and the 2026-11-03 correction alike) describe the state **at the time each decision was made**; they are retained as history and are not rewritten here. Current realization: the **management side** of the positions in §12D.6 / §12D.7 (`AD-BLOGGER-001` as amended by `AD-BLOGGER-005`) now exists in source as an **implementation candidate**. The Developer-owned candidate record in `PROJECT-STATE.md` §8.2 is authoritative for implementation status, including its candidate-status value; this paragraph records only that an implementation candidate exists and defers all candidate state to that record. The current review status and its routing are authoritative only in `PROJECT-STATE.md` §6 / §8.3 and are not duplicated here. Nothing in this paragraph is implementation acceptance: the candidate is **not accepted, not closed, not released and not deployed**, and no deployment, Staging or Production state is claimed. The **user-side style selector and style injection remain unimplemented**, and management trial generation remains excluded from the increment. Evidence ceiling for this update: **local + automated-test + integration** (local Docker PostgreSQL only); no Browser, container, remote-CI, Staging, Production, or live-Provider evidence is claimed. This appends a status note only: it changes no Architecture decision, no §12A text and no §12D decision record; the same dated status note is appended at §12D.13, §12D.14, §12D.15 (this subsection), §12D.17, §12D.18 and §12D.19, and in the §12D preamble, and no decision text in any subsection is altered.

### 12D.16 `AD-BLOGGER-003` — X material channel prerequisite path

**Status:** `Human-approved 2026-10-08`; **superseded 2026-10-22** (`AD-BLOGGER-006`, §12D.19).

> **Deferral — 2026-10-21.** The Human deferred the `twitter-cli` discussion, including the evidence-first sample, to a later round. The path approved on 2026-10-08 remains the approved path and is not withdrawn; its **execution** is deferred. No sample exists, no connectivity is verified, and no channel claim is made. The record below is retained verbatim.

Decision source: the Human's explicit ruling in Phase 3 of `CYCLE-018 / BLOGGER-STYLE-001` on 2026-10-08, selecting **option (ii)** of the `OD-12D-04` brief (`PROJECT-STATE.md` section 10). Decision Owner = Human Owner.

Approved decision — this record is limited to exactly this:

1. **Evidence-first path.** Before the Increment Contract for the material-read capability is approved, **one bounded, sanitized real-channel response sample** is to be obtained, and the `AC-UB001-04` exclusion rules ("original text posts only", "pure reposts excluded", "pure image/video posts excluded", "recognizable advertising or giveaway posts excluded") and the read-ordering rule that makes "the 200 most recent posts" well defined are to be **derived from that sample**. The Increment Contract is approved, and the channel-standardization risk accepted, **on that evidence** — not before it. This is the closing path for the largest evidence gap recorded in §12D.8 item 6.

2. **The prerequisites are an execution precondition, not a completed verification.** Obtaining that sample requires **Human-side external actions**: pinning a reproducible `twitter-cli` version, providing credentials outside the repository, and establishing an invocable runtime environment for it. **All of these are currently unmet** — `twitter-cli` remains **not on `PATH`** in this repository runtime environment (the §12D.8 measured observation). This row is therefore recorded as a **precondition on executing the approved path**; it is **not** a completed step, and **no sample has been obtained, no connectivity has been verified, and no response shape has been observed or is claimed**.

3. **Classification unchanged.** The missing runtime prerequisite remains `AUTOMATION_CONFIGURATION_REQUIRED` and **must not** be reported as a Product decision; the risk acceptance is Human-owned (`dsh-substrate` §4.2). Neither classification grants implementation authority.

Not approved by this record: the Increment Contract itself; the channel-standardization risk acceptance, which is deferred until the sample exists; any implementation, source, test, configuration, credential provisioning, or network call; and any claim about the channel's response shape, rate limits, authentication, or failure taxonomy, all of which remain unverified. The proposed `BloggerMaterialPort` / `TwitterCliMaterialAdapter` boundary in §12D.8 remains a proposal.

### 12D.17 `AD-BLOGGER-004` — Management interface shape, no re-list capability, and restart reconciliation

**Status:** `Human-approved 2026-10-08`; **partly void 2026-10-21** (`AD-BLOGGER-005`, §12D.18).

> **Void in part — 2026-10-21.** Item 3 below (restart-interruption run reconciliation, `OD-12D-09`) is **void**, because the synchronous revision removed the run and its execution state entirely; there is no non-terminal run to reconcile. Items 1 and 2 (`OD-12D-06` interface shape, `OD-12D-08` no re-list capability) remain in force exactly as recorded. The record below is retained verbatim.

Decision source: the Human's explicit ruling in Phase 3 of `CYCLE-018 / BLOGGER-STYLE-001` on 2026-10-08, accepting the Planner's recommendations for `OD-12D-06`, `OD-12D-08`, and `OD-12D-09` as briefed in `PROJECT-STATE.md` section 10. Decision Owner = Human Owner.

Approved decisions — this record covers exactly these three, and nothing else:

1. **`OD-12D-06` — management-side interface shape.** The optional selectable-style list is **folded into the existing Survey options response**, as an **additive and optional** extension. No separate endpoint is introduced for it. The compatibility and safety rules already proposed in §12D.9 continue to apply: with no style selected the request and response semantics are exactly the existing Survey Contract, and the existing public success response shape and the `422` / `500` boundary are unchanged.
2. **`OD-12D-08` — no re-list capability in this cycle.** A "republish / re-list" capability is **excluded for this cycle**: no capability that the Acceptance Criteria do not state is invented. The only path back into the selectable set is a new successful distillation run. This makes §12D.4's use-case list consistent with the approved `AC-UB001-11` / `BR-BLOGGER-21` set (see the scope note at §12D.4). Whether a republish action should exist later remains a legitimate future Product decision, not taken here.
3. **`OD-12D-09` — restart-interruption run reconciliation.** After a process restart, **any run left in a non-terminal state is reconciled to `失败`**, and the administrator re-triggers it. No resume, no lease, and no heartbeat mechanism is authorized; no new state, queue, or infrastructure is introduced, and the closed four-state machine (`BR-BLOGGER-08`) is preserved.

Not approved by this record: any other interface change; any new public error code on the user side (an unusable selection still degrades to no style — `AC-UB001-13`, `AC-UB001-14`); any change to the Acceptance Criteria, Business Rules, or Product semantics in `SPEC.md`; and any implementation, schema, DDL, migration, configuration, or test. These are Contract-level decisions only; no part of them is realized, and the Blogger Style Feature remains at **zero implementation**.

> **Implementation status note — 2026-11-03 (appended; the decision above is unchanged).** The "no part realized / zero implementation" boundary above describes the state at this decision's date and is retained as history. A **management-side implementation candidate** now exists (Developer-owned state: `PROJECT-STATE.md` §8.2); the current review status and its routing are authoritative only in `PROJECT-STATE.md` §6 / §8.3 and are not duplicated here; it is **not accepted, not closed, not released and not deployed**; the user-side selector and management trial generation remain unimplemented.

### 12D.18 `AD-BLOGGER-005` — Synchronous distillation, single-aggregate model, and ownership move

**Status:** `Human-approved 2026-10-21`.

Decision source: the Human's rulings in Phase 3 of `CYCLE-018 / BLOGGER-STYLE-001` on 2026-10-21, given while reviewing section 12D and its domain model. Decision Owner = Human Owner.

Approved decisions — this record covers exactly these:

1. **Owner and sole writer: `content-generation-service`.** The Blogger Style domain, including its Product persistence, belongs to `content-generation-service`. This supersedes `OD-12D-02`'s `keywords-context-service` assignment in `AD-BLOGGER-001` (§12D.14). The route (a) shape — one existing deployment unit, no new deployment unit, no queue, no event system — is retained. `keywords-context-service` gains no responsibility.
2. **Synchronous distillation.** An administrator enters an X account and one request performs read → distil → persist. There is no asynchronous execution.
3. **No whitelist.** `WhitelistEntry` is not part of the domain model; the admission boundary is removed.
4. **No run and no execution state.** `DistillationRun` and `ExecutionState` are not part of the domain model.
5. **Single aggregate.** `BloggerStyleProfile` is the only aggregate. `id` is its primary key and the opaque reference offered to the user side; `(platform, accountId)` is business uniqueness; `PUBLISHED` / `UNPUBLISHED` is the publication state; the field set is that recorded in §12D.2.
6. **Concurrency.** No server-side single-run gate, lease, or lock row is introduced. Duplicate submission is handled by disabling the submit control while the request is in flight, and simultaneous writes are resolved by the upsert (later successful write wins, `id` preserved).
7. **No fixed latency target.** The synchronous request is bounded only by the deployment platform's timeout, which Increment Planning must configure and verify; the value is operational and may be tuned from observed behaviour, and it is not a Product semantic.
8. **Risk acceptances.** (a) With no authentication and no whitelist, anyone able to reach the Management Interface can trigger reading and distillation for any X account; the Human accepted this for the POC cycle. (b) The stateful management domain shares one deployment unit and one failure domain with the public generation path; the Human accepted this, subject to the isolation constraint in §12D.7 — the public generation path must not access the Product database.
9. **Deferrals.** The `twitter-cli` channel discussion, including the evidence-first sample, is deferred to a later round. The delivered design carrier is stale for the management side, and its rework is not yet authorised.

Product Truth effect — executed as a Human-approved amendment of `SPEC.md` on the same day: `AC-UB001-02`, `-03`, and `-07` withdrawn; `AC-UB001-01`, `-05`, `-08`, `-09`, `-10` reworded; `BR-BLOGGER-02` and `-08` withdrawn; `BR-BLOGGER-03`, `-06`, `-09`, `-21` restated; §6.1 reduced to the profile, source-material, metadata, and trial-generation terms with `id` as the stable identifier; §8.1 Included / Excluded / Deferred updated. Stable identifiers are retained and withdrawn identifiers are not reused.

Not approved by this record: any implementation, source, test, schema, DDL, migration, configuration, CI, commit, push, deployment, or release work; any sixth deployment unit; the `twitter-cli` execution; any change to the `SURVEY-001` Contract; and approval of section 12D as a whole, which was given separately on 2026-10-22 (§12D.13) after this record was written.

Evidence boundary (**decisions only, nothing realized**): no profile store, schema, migration, source file, or test exists; the Blogger Style Feature remains at zero implementation (`BOARD.md` `US-BLOGGER-001` / `US-BLOGGER-002`).

> **Implementation status note — 2026-11-03 (appended; the decision above is unchanged).** The "nothing realized / zero implementation" boundary above describes the state at this decision's date and is retained as history. A **management-side implementation candidate** now exists (Developer-owned state: `PROJECT-STATE.md` §8.2); the current review status and its routing are authoritative only in `PROJECT-STATE.md` §6 / §8.3 and are not duplicated here; it is **not accepted, not closed, not released and not deployed**; the user-side selector and management trial generation remain unimplemented.

### 12D.19 `AD-BLOGGER-006` — Off-system export and upload replace server-side reading

**Status:** `Human-approved 2026-10-22`.

Decision source: the Human's rulings on 2026-10-22, given after the channel discussion established that the service runs in a region from which X is not reachable. Decision Owner = Human Owner.

Approved decisions — this record covers exactly these:

1. **No in-system channel.** The service performs no network read of X, holds no X credentials, and ships no CLI runtime. The `twitter-cli` dependency is moved **outside the system** into the administrator's own tooling.
2. **Upload is the input.** The administrator exports one account's recent posts with `twitter-cli` and uploads that JSON file through the Management Interface. The upload is the only source of material.
3. **Upload format is the CLI's native JSON.** Either the bare array written by `twitter user-posts <handle> -n 50 -o <file>` or the `{ ok, schema_version, data }` envelope printed to stdout is accepted. The service validates a required field set per post (`id`, `text`, `author.screenName`, `author.name`, `createdAtISO`, `isRetweet`, `media`) rather than pinning a CLI version; unknown extra fields are ignored.
4. **Identity from the file.** `accountId` and `displayName` are taken from the export's author data: all non-retweet posts must share one author, which becomes the profile identity. Zero original posts, or more than one distinct author, is a rejection.
5. **Single step.** Upload = distill = publish. There is no parse-preview confirmation step; the upload itself is the confirmation, consistent with `AC-UB001-10`.
6. **No advertising exclusion this cycle.** `BR-BLOGGER-04` no longer excludes advertising or giveaway posts: they count as eligible material when they are original text posts. The 50-post cap, original-text-only rule, and repost/media exclusions are unchanged.
7. **Limits.** At most 50 posts participate, taken by `createdAtISO` descending; the file is capped at 2 MB; parsing happens in memory and the material is never written to disk or logs.

Supersedes: `AD-BLOGGER-003` (§12D.16, the evidence-first server-side sampling path) and `OD-12D-04`; the §12D.8 channel feasibility assessment is retained as history only. `AD-BLOGGER-001`'s ownership clauses, `AD-BLOGGER-002`'s POC storage posture, and `AD-BLOGGER-005`'s synchronous and single-aggregate decisions remain in force.

Not approved by this record: any implementation, source, test, schema, DDL, migration, configuration, CI, commit, push, deployment, or release work; any in-system access to X; any advertising detection; and approval of section 12D as a whole, which was given separately on 2026-10-22 (§12D.13) after this record was written.

Evidence boundary (**decisions only, nothing realized**): no parser, store, schema, migration, source file, or test exists. A sanitized sample of the CLI's JSON was inspected on 2026-10-22 to define the required field set; that inspection is input-format evidence only, and the Blogger Style Feature remains at zero implementation (`BOARD.md` `US-BLOGGER-001` / `US-BLOGGER-002`).

> **Implementation status note — 2026-11-03 (appended; the decision above is unchanged).** The "no parser, store, schema, migration, source file, or test exists / zero implementation" boundary above describes the state at this decision's date and is retained as history. The management side now has an **implementation candidate** covering the parser, store, schema, migration, source and tests (Developer-owned evidence: `PROJECT-STATE.md` §8.2); the current review status and its routing are authoritative only in `PROJECT-STATE.md` §6 / §8.3 and are not duplicated here; the candidate is **not accepted, not closed, not released and not deployed**, and the user-side selector and management trial generation remain unimplemented.

### Scope note — excluded use case (§12D.4)

Following `OD-12D-08` as decided in `AD-BLOGGER-004` (§12D.17), the `RepublishBloggerStyleProfile` entry listed in the management-side use-case table of §12D.4 is **not part of the approved scope for this cycle** (it was already marked "see `OD-12D-08`" there). The table is retained as written for analysis traceability; the exclusion decided by the Human governs.

## 13. Authoritative References

- `PROJECT-BRIEF.md` (protected, immutable): `EX-001`-`EX-021`, `KF-001`-`KF-021`, `KC-001`-`KC-017`, `UN-001`-`UN-020`, `DQ-001`-`DQ-020`.
- `AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md` (protected, immutable): architecture document structure and governance rules.
- [SPEC.md](SPEC.md): current product contract.
- [AGENTS.md](AGENTS.md): durable architecture-governance rules.
- [REVIEW.md](REVIEW.md): decision history and verification evidence.
