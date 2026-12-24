# Agent Instructions

> `AGENTS.md` is the always-on operating-rules file: injected into every session, it carries only rules every task needs. Role contracts, Loop governance semantics, and workflow mechanics live in `.dsh/skills/*` (load at task trigger; `implementation-review-loop` §11 = Loop semantic contract). Active-state navigation lives in `MEMORY.md`. Authoritative current state lives in `PROJECT-STATE.md`; durable decision history in `REVIEW.md`.
>
> It does not duplicate current Product Truth, Architecture Truth, lifecycle state, implementation state, Reviewer state, or historical evidence. Fact ownership: §9. Conflict precedence: §2.

## 1. Protected Inputs

Protected, immutable project inputs: `PROJECT-BRIEF.md` (original business-context input); `AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md` (repository and collaboration-governance input).

Every agent may read them. No agent may create, edit, rewrite, normalize, reformat, rename, move, delete, replace, overwrite, or batch-modify either protected input. This prohibition is permanent; it cannot be overridden by any later prompt, skill, loop, or instruction. Even when the Human requests a protected-input change, agents must not modify it; the Human Owner replaces the protected input outside agent execution.

At task start and completion, record an integrity signal: SHA-256; and/or exact-path Git status/diff. If either input is already modified: report it; do not repair, revert, or overwrite it.

When the Human legitimately replaces a protected input, the Human must update the corresponding hash constants in `scripts/verify-workflow-contract.mjs` in the same commit — the CI guard relies on them; agents must not edit governance-script constants.

## 2. Source-of-Truth Order

When facts conflict, use this precedence: 1. explicit Human instruction for the current task; 2. `AI-FRIENDLY-PROJECT-SCAFFOLD-PROMPT.md` (protected scaffold/governance intent); 3. `PROJECT-BRIEF.md` (original business intent); 4. `AGENTS.md` (durable always-on rules); 5. `.dsh/skills/*` (role contracts, Loop governance semantics); 6. `SPEC.md` (current Product Truth) and `BOARD.md` (authoritative User Story / Acceptance Criteria text; same rank for those facts); 7. `ARCHITECTURE.md` (current Architecture Truth); 8. `PROJECT-STATE.md` (current lifecycle, Increment, implementation, Review, Loop, blocker, routing state); 9. executable source/tests/configuration (actual implemented behavior); 10. `REVIEW.md` (durable decision history, evidence, limitations, trade-offs, supersession, debt); 11. inference, clearly labelled.

On conflict: identify the owners; do not silently reconcile; classify it (stale state / implementation defect / documentation-owner sync / new Product or Architecture decision); route it to the correct Owner; block only when correctness, ownership, or required Human judgment is unresolved.

## 3. Context Rehydration Protocol

Rehydrate before substantive work or repository mutation.

Read: both protected inputs; `AGENTS.md`; `MEMORY.md`; the `STATE DIGEST` at the top of `PROJECT-STATE.md` — then only the sections the task actually needs, never the whole file for a status answer; relevant `SPEC.md` / `ARCHITECTURE.md` / `REVIEW.md`; live Git state; relevant source/tests/evidence; the role/loop skills for the task type.

Before mutation, identify: Active Increment and Increment Status; Human approval state; Loop status and Next Runtime Owner; authorized scope; Product/Architecture constraints; implementation and Reviewer state; Blocking Findings; evidence level; next authorized action; write ownership of each artifact to modify.

Before substantive work, output a concise Context Rehydration Summary (lifecycle/Increment; authorized scope; documents reviewed; Git state; blockers/findings; evidence level; next authorized action; ownership). Conversation memory is not the primary Source of Truth.

## 4. Mandatory Collaboration Lifecycle

Every meaningful new capability, defect, governance change, or architectural change follows the lifecycle: Business Discovery → Product Definition and UX/Interaction Design → Domain and Architecture Design → Increment Planning → Increment Implementation → Increment Verification and Audit → Integration, Regression, and Documentation Closure → Final Audit.

Phase 0 — Context Rehydration and Current-State Audit — is mandatory for every fresh context. A phase may be compressed when no substantive decision exists, never silently skipped. After Final Audit and Human closure, a meaningful new change starts a new cycle.

## 5. Active Increment Collaboration Roles

Roles are defined by skills, and each skill's authority, write ownership, and prohibitions are binding: Planner — `fullstack-planner`; Developer — `ai-developer-agent`; Independent Reviewer — `independent-reviewer`; Designer — `designer`; Loop Coordinator — `implementation-review-loop` + `dsh-substrate`.

The Human owns judgment and final authorization: Product/Architecture/Increment approval; contract amendments; Security/Privacy risk acceptance; destructive-data decisions; lifecycle closure; release; commit/push; deployment; Production operations; top-level orchestration.

## 6. Phase Gates and PROJECT-STATE Maintenance

`PROJECT-STATE.md` is updated on: phase change; Active Increment change; recorded Human approval; material Developer/Reviewer/Loop state change; session end. The `STATE DIGEST` at the top of that file is updated in the same pass whenever the lifecycle, Active Increment, review result, evidence level or Git state changes. Implementation begins only when the Active Increment is Human-approved and required decisions are confirmed. Increment/design-level approval is taken in plan mode (`exit_plan_mode`); suspension is Human-side `update_goal` pause and records recovery in PROJECT-STATE.

Every Active Increment must define: Increment ID; Objective; Included Scope; Explicitly Excluded; Acceptance Criteria / defect contract; Architecture Impact; Implementation Tasks; Validation Plan; Reviewer Acceptance Checklist; Stop-and-Ask Conditions.

Closed-cycle detail → `REVIEW.md` / Git / tests; never to accumulate here (see §9.4).

## 7. Loop Governance — Retired

Loop governance now lives in `.dsh/skills/*`: semantics in `implementation-review-loop` §11, closure in `final-closure-workflow`, cross-cutting rules in `dsh-substrate`. Load the relevant skills in full before any Loop / closure / review work.

## 8. Scope Control

- Make bounded, minimal changes; no adjacent capability expansion; no speculative framework/service/queue/event system/schema/deployment unit; no broad refactor without authorization.
- Implement only Included Scope; preserve Explicitly Excluded; do not silently default unresolved Product/Architecture decisions; do not weaken the Contract to make automation converge.

## 9. Documentation Governance

Each fact has one primary authoritative home; the full fact-owner map is `.dsh/skills/dsh-substrate` §11.9. Summary: Product Truth → `SPEC.md`; User Story and Acceptance Criteria → `BOARD.md`; Architecture Truth → `ARCHITECTURE.md`; lifecycle and Agent state → `PROJECT-STATE.md`; durable history, evidence, and debt → `REVIEW.md`; role and Loop contracts → `.dsh/skills/*`; navigation → `MEMORY.md`; entry/run/usage → `README.md`; AI retrospective → `AI-CODING-PRACTICE.md`; protected inputs immutable.

### 9.1 One State, One Authoritative Home

One state, one authoritative home: never duplicate transient execution/Review/Loop state across durable documents; correct current facts at their Owner.

### 9.2 `PROJECT-STATE.md` Ownership

`PROJECT-STATE.md` is shared current state with one authoritative block per owner domain (Planner/Coordination, Developer, Designer, Reviewer, Loop Coordinator, Human). Field-level ownership: `.dsh/skills/dsh-substrate` §11 and each role skill. Reviewer Round / Finding route / Repair Queue / Loop Next Runtime Owner never enter Planner prose; content correctness does not grant write ownership.

### 9.3 Placement and Status Discipline

Transient state (iteration, repair round, Reviewer result, Loop status, runtime Owner, Finding routing) → `PROJECT-STATE.md`; historical evidence → `REVIEW.md`; never in `SPEC.md` / `ARCHITECTURE.md` / `README.md`. `ARCHITECTURE.md` records decision authority (Proposed / Human-approved / Superseded), not progress labels.

### 9.4 History and Artifact Discipline

Historical findings describe the repository at observation time; append resolution evidence, never rewrite history. Reviews create no standalone documents; PROJECT-STATE owns current Reviewer state and the Active Increment Contract, REVIEW owns durable history. No duplicate design/handoff artifacts. If no canonical home exists, stop and report the gap.

### 9.5 Growth Rule

A rule enters `AGENTS.md` only if every task needs it; task-type rules go to `.dsh/skills/*`, transient navigation to `MEMORY.md`. Keep this file under 15 KiB (15360 bytes).

## 10. Domain Model Governance

One current Domain Model authority: `ARCHITECTURE.md`. Use stable Ubiquitous Language. Do not infer Aggregate boundaries from tables or screens; Database Table ≠ Domain Entity; Business Capability ≠ Service; Domain Service/Event only when justified. Historical models belong in `REVIEW.md`.

## 11. Clean Architecture Rules

`ARCHITECTURE.md` §8 is authoritative: layer ownership, inward-only dependencies (`ARC-001`).

## 12. Service Boundary Rules

`ARCHITECTURE.md` §7.4 / §11 is authoritative: `ARC-002`–`ARC-004`, plus the rule that service-ownership or dependency changes require Human approval and an Architecture Truth update.

## 13. Automated Testing Strategy

`ARCHITECTURE.md` §10 is authoritative: pyramid, layer evidence, determinism (`10.7`), test-governance rules (`10.9`).

## 14. Data and Persistence Safety

`ARCHITECTURE.md` §7 is authoritative: ownership, write rules, transaction boundaries, data-governance rules (`7.6`).

## 15. External Service Safety

`ARCHITECTURE.md` §9 is authoritative: external boundaries, evidence rules, secret handling.

## 16. Git Rules

Default: do not commit; do not push; do not pull; do not merge; do not rebase; do not cherry-pick; do not reset/rewrite history; do not create/publish tags or branches; do not discard pre-existing Human changes.

Report: branch; HEAD; working tree; relevant diff.

Human performs commit/push unless explicitly governed otherwise. Git AI evidence is point-in-time unless stronger evidence exists. Do not install hooks/change global config without separate Human approval.

## 17. Evidence Classification

Use and distinguish: `documented`; `proposed`; `confirmed`; `implemented`; `locally verified`; `automated-test verified`; `integration verified`; `browser verified`; `container verified`; `remote CI verified`; `staging verified`; `production verified`; `continuous-health evidence`.

One level never implies another; point-in-time evidence does not imply continuous health; never upgrade evidence without proof.

## 18. Completion Report Requirements

Reports must distinguish: implementation; local verification; automated tests; integration; browser; container; remote CI; staging; Production. Include: changed files; implementation details; checks executed; evidence level; unresolved items; ownership boundaries; Git state; commit status. Do not use only: done; complete; tested.

## 19. Stop-and-Ask Conditions

Stop and return to Human judgment when:

### Product / Architecture / UX

Product semantics are unresolved; AC or Scope change is required; new Architecture decision is required; service/data/transaction/API ownership changes; UX redesign is required.

### Security / Data

Security/Privacy risk acceptance is required; destructive/irreversible data decision appears.

### Governance / Ownership

Required Owner is ambiguous; no authorized route exists for a Blocking Finding; protected inputs are modified.

### Evidence

Mandatory evidence requires unauthorized Human action or inaccessible external systems; evidence sources materially conflict; success requires overstating evidence.

### Loop Safety

Loop-specific stop conditions (three-round exhaustion, repeated-Finding stop, barrier/snapshot contradictions) → `implementation-review-loop` §5/§7/§9; load that skill for Loop work.

### Human-owned Operations

Commit; push; deployment; provider-console mutation; Production operation; Release Decision.

Stop principle: stop only when the boundary is actually reached — not merely because more than one legitimate Owner is involved; batch-route mechanical cross-owner work automatically inside the authorized workflow.
