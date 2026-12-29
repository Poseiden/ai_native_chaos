# Product Overview

> Scope: <本次分析或变更的范围>
> Decision owner: <有权确认业务需求的人或角色；未知则写 Discovery pending>
> Last updated: <YYYY-MM-DD>
> Source baseline: <所依据材料的版本、日期或提交；未知则写 Discovery pending>
>
> 本文件是 `spec/` 文档集的入口和文档地图，不持有确认状态。
>
> 只有 User Story 拥有需求确认状态：每个 US 条目的 `Status` 只能是 `Draft for review` 或 `Confirmed`；Feature、User Journey 和 Prototype 不设 `Status`。Journey 与原型的真实产出保存在设计工具中，并在本文件的 `User Journey & Prototype` 子节只保留 URL 引用；它们的阶段确认记录在 [decisions-and-references.md](./decisions-and-references.md) 的 Change Record。US 应在已确认的 Journey 和原型之后拆分。`Status` 只由 Human 或授权决策者确认，且只表示业务需求已被确认，不表示已经实现或验证。对已 `Confirmed` 的 US 或其 AC 做修订时，该 US 回到 `Draft for review`，待 Human 再次确认。
>
> `Source` 只记录来源，不是状态，也不表示 Human 已确认。`Discovery pending` 只表示该字段尚待发现，不是状态；尚无答案的决策或问题统一记录在 [decisions-and-references.md](./decisions-and-references.md)。

## Document Map（文档地图）

| 文档 | 作用 |
|---|---|
| [user-personas.md](./user-personas.md) | 用户画像及对应 Feature 链接 |
| [FEAT-001 — <Feature name>](./features/FEAT-001-xxx.md) | Feature 内容：User Story、AC |
| [product-wide-requirements.md](./product-wide-requirements.md) | 跨特性规则、数据语义、外部行为、Non-goals |
| [decisions-and-references.md](./decisions-and-references.md) | 开放决策、假设、来源与变更记录 |

> 实际项目中每个 Feature 都在此表增加一行，并链接到对应的 `features/FEAT-*.md` 文件；此处保留的只是结构示例。

## User Journey & Prototype（用户旅程与原型）

> User Journey 与 Prototype 的详细内容保存在项目设计工具中（旧项目使用 Penpot）。本表只登记页面 URL 和追踪关系，不复制旅程步骤或原型画面；它们不设 `Status`，阶段确认记录在 [decisions-and-references.md](./decisions-and-references.md) 的 Change Record。

| Journey | User Journey URL | Prototype URL | Persona | Related Features |
|---|---|---|---|---|
| `UJ-001` | [User Journey](https://design-tool.example/uj-001) | [`PROTO-001`](https://design-tool.example/proto-001) | [ACT-001 — <Persona name>](./user-personas.md) | [FEAT-001 — <Feature name>](./features/FEAT-001-xxx.md) |

> 表中的 `.example` URL 仅为模板占位，使用时替换为设计工具中的实际页面地址。多个 User Journey 时增加行。没有用户界面、无需原型时，在 Prototype URL 栏写 `None — no user-facing UI` 并取得 Human 确认。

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
