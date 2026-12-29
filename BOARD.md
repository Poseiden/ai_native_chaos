# BOARD

> 本文件只记录交付工作流状态与 US 引用，不保存 User Story 或 Acceptance Criteria 正文。
> `spec/` 文档集（入口为 `spec/product-overview.md`）是业务需求内容的唯一真源。
> 泳道即工作状态：每条 US 在任意时刻只出现在一个泳道中。

## Board Contract

### 单一真源与引用

- Persona、Feature、User Story、Acceptance Criteria、Business Rules、Product Data Semantics、Non-goals 和开放决策由 `spec/` 文档集维护。
- BOARD 只维护交付工作流状态、引用、负责人、阻塞、证据和流转历史。
- 每条 US 必须通过 `Spec` 链接指向定义它的 Feature 文件；`Spec`、`US-*`、`AC-*` 必须能够解析到实际存在的 SPEC 内容。
- BOARD 不复制 `As a / I want / So that`、given / when / then、Feature 描述或其他需求正文；需要查看内容时沿 `Spec` 链接回到 SPEC。
- 尚未在 SPEC 中形成 `US-*` 的想法留在 SPEC 的 `Open Product Decisions` 或 `Discovery Questions`，不先创建 BOARD 条目。
- **BOARD 准入规则**：只允许引用 `Status: Confirmed` 的 User Story。`Status` 定义在对应 `spec/features/FEAT-*.md` 的 US 条目中；`Draft for review` 或缺少 `Status` 的 US 不得进入 BOARD 的任何泳道。
- User Story 的 `Status` 是需求确认状态，由 SPEC 维护；Feature 不设 `Status`。BOARD 的泳道位置表示交付状态，不维护文档级确认状态，也不在卡片中重复写 US 的 `Status`。
- 一旦引用 US 的 `Status` 不再是 `Confirmed`，该引用立即失效，不得继续流转。

### 泳道与流转

- 主流程：`Backlog → Ready for dev → In Dev → Ready for test → In Test → Ready for UAT → Released`。
- `Blocked` 是可从任意活动泳道进入的例外泳道；它不是需要依次经过的阶段。
- 业务分析在 `spec/` 中完成，`In Analysis` 不是 BOARD 泳道。
- 每条 US 在当前泳道中只有一个条目，标题使用稳定的 `US-*` ID；泳道位置就是它的当前交付状态，不添加表示交付状态的 `Status` 字段。
- 不得跳过主流程泳道；在授权范围内的返工可以退回对应的上游泳道，并在 `History` 中记录 `从 → 到`、日期和依据。
- 角色权限：Developer 可按其 skill 的执行边界推进 `Ready for dev → In Dev` 与 `In Dev → Ready for test`；Reviewer 可自行执行 `Ready for test → In Test`，并在审查通过后执行 `In Test → Ready for UAT`；**`Ready for UAT → Released` 只能由 Human 手工操作，Agent 不得代操作**。其他流转必须有 Human 明确授权。
- 泳道流转必须留有明确依据。除 `Blocked` 外，不能通过复制条目同时保留在两个泳道中。

### US 引用格式

每条 US 使用以下结构；`Blocked` 泳道额外填写 `Blocked from`：

```markdown
### US-001

- **Spec**: [FEAT-001 — <Feature name>](./spec/features/FEAT-001-xxx.md)
- **AC refs**: `AC-US001-01`, `AC-US001-02`
- **Owner**: <person or role>
- **Blockers**: None
- **Evidence**: None
- **History**:
  - <YYYY-MM-DD>: created → Backlog — <依据>
```

- `Spec`：指向定义该 US 的 Feature 文件，必须是可用的相对链接。
- `AC refs`：该 US 的全部 Acceptance Criteria 稳定 ID；只列 ID，不复制 AC 正文。
- `Status`：不写在 BOARD 卡片中；它是 SPEC 中该 US 条目的字段，引用到 BOARD 前必须为 `Confirmed`。
- `Owner`：当前负责推进该 US 的人或角色。
- `Blockers`：`None` 或阻塞项、关联 `OD-*` / 外部问题的链接。
- `Evidence`：与该泳道流转相关的验证证据链接；没有则写 `None`。
- `History`：只记录状态流转、返工和依据，不记录需求正文。
- `Blocked from`：仅在 `Blocked` 泳道记录被阻塞前所在的泳道。

## Backlog

> - **进入**：US 已在 `spec/` 中定义、`Status` 为 `Confirmed`，并具有可解析的 `US-*` 与 `AC-*` 引用；尚未满足 Ready for dev 的全部条件。
> - **离开**：满足 Ready for dev 的进入条件时，移入 Ready for dev。

（暂无 US）

## Ready for dev

> - **进入**：对应需求已在 SPEC 中确认；实施所需的决策、依赖、设计和前置检查已满足；进入开发的授权记录已存在。
> - **离开**：开始实施时，移入 In Dev。

（暂无 US）

## In Dev

> - **进入**：已按 Ready for dev 的条件开始实施。
> - **离开**：实现及自检完成，所需的本地／自动化验证已通过，移入 Ready for test。

（暂无 US）

## Ready for test

> - **进入**：实现完成，所需的实现自检和验证证据已记录。
> - **离开**：开始测试或验证时，移入 In Test。

（暂无 US）

## In Test

> - **进入**：测试或验证正在进行。
> - **离开**：所需测试通过且无阻塞性发现，由 Reviewer 移入 Ready for UAT。

（暂无 US）

## Blocked

> - **进入**：位于任意活动泳道的 US 因依赖、决策或缺陷无法继续；必须填写 `Blocked from`、阻塞原因和责任人。
> - **离开**：阻塞解除后回到 `Blocked from` 记录的泳道，或按明确授权进入下一个允许泳道。

（暂无 US）

## Ready for UAT

> - **进入**：In Test 的测试与审查通过，且由 Reviewer 移入。
> - **离开**：Human 完成 UAT 验收并授权发布后，手工移入 Released。

（暂无 US）

## Released

> - **进入**：Human 已验收通过，发布或交付结果及证据已记录。
> - **离开**：终态，不再流转。

（暂无 US）
