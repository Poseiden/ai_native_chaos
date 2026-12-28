# Product Overview

> Document state: Draft for review
> Scope: <本次分析或变更的范围>
> Decision owner: <有权确认业务需求的人或角色；未知则写 Discovery pending>
> Last updated: <YYYY-MM-DD>
> Source baseline: <所依据材料的版本、日期或提交；未知则写 Discovery pending>
>
> 本文件是 `spec/` 文档集的入口，也是 `Document state` 的唯一持有者。该状态适用于整套 `spec/`：
> - `Draft for review`：正在讨论、起草或供 Human 审查；Human 未确认就继续修改，整套保持此状态。
> - `Confirmed`：Human 或授权决策者对当前整套版本明确确认；它不表示已经实现或验证。
>
> 其他文件不维护独立状态。对已 `Confirmed` 的文档集做修订时，整个文档集回到 `Draft for review`，待 Human 再次确认后才恢复 `Confirmed`。
>
> `Source` 只记录来源，不是状态，也不表示 Human 已确认。`Discovery pending` 只表示该字段尚待发现，不是状态；尚无答案的决策或问题统一记录在 [decisions-and-references.md](./decisions-and-references.md)。

## Document Map（文档地图）

| 文档 | 作用 |
|---|---|
| [user-personas.md](./user-personas.md) | 用户画像及对应 Feature 链接 |
| [FEAT-001 — <Feature name>](./features/FEAT-001-xxx.md) | Feature 内容：User Story、AC、Mockup 引用 |
| [product-wide-requirements.md](./product-wide-requirements.md) | 跨特性规则、数据语义、外部行为、Non-goals |
| [decisions-and-references.md](./decisions-and-references.md) | 开放决策、假设、来源与变更记录 |

> 实际项目中每个 Feature 都在此表增加一行，并链接到对应的 `features/FEAT-*.md` 文件；此处保留的只是结构示例。

**Product vision**

<用几句话说明产品要帮助谁、提供什么价值、达到什么业务结果。>

**Business problem or opportunity**

<业务问题或机会；发生了什么、影响谁、证据是什么。>

**Current state and affected workflow**

<当前流程、受影响角色、痛点与触发因素。缺陷类任务写清期望行为与实际偏差。>

**Desired outcomes and value**

<期望达到的业务结果，以及为什么值得做。不要把具体方案写成既定目标。>

**Success measures**

| ID | Outcome | Measure and definition | Baseline | Target | Timeframe | Source |
|---|---|---|---|---|---|---|
| `MET-001` | <结果> | <如何计算/判断> | <基线；未知则 Discovery pending> | <目标；未知则 Discovery pending> | <时间范围；未知则 Discovery pending> | `SRC-001` |

**Capability scope**

| Capability | Current business boundary | Feature |
|---|---|---|
| <能力> | <当前已定义的范围> | [FEAT-001 — <Feature name>](./features/FEAT-001-xxx.md) |

**Constraints, dependencies and risks**

| ID | Type | Constraint / dependency / risk | Why it matters | Source |
|---|---|---|---|---|
| `CON-001` | constraint / dependency / risk | <内容> | <影响> | `SRC-001` |
