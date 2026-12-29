# FEAT-001 — <Feature name>

> Parent: [Product Overview](../product-overview.md) · [User Persona: <Persona name>](../user-personas.md)
> Feature 本身不设 `Status`。每个 User Story 的 `Status` 只能是 `Draft for review` 或 `Confirmed`；只有 Human 或授权决策者可以确认。

**Feature goal**: <这项能力要带来的业务结果>

**Business value**: <为什么值得做>

**Boundary**: <包含什么、不包含什么；未决定的内容引用 `OD-*`>

**Source**: `SRC-001` — <具体位置或记录>

**Related Open Decisions**: `OD-001` / None

## User Story（用户故事）

- **`US-001` — <Story 1 name>**

  **Status**: `<Draft for review | Confirmed>`

  **As a** <Persona name>,<br>
  **I want** <capability or outcome>,<br>
  **So that** <business value>.

  **Preconditions**: <前置条件；无则写 None>

  **Related Business Rules**: `BR-001` / None

  **Source**: `SRC-001` — <具体位置或记录>

  - **AC-US001-01 — <Criterion name>**
    - **given**: <初始上下文>
    - **when**: <动作或事件>
    - **then**: <可观察、可判断的结果>
    - **Source**: `SRC-001` — <具体位置或记录>
  - **AC-US001-02 — <Criterion name>**
    - **given**: <初始上下文>
    - **when**: <动作或事件>
    - **then**: <可观察、可判断的结果>
    - **Source**: `SRC-001` — <具体位置或记录>

  **Mockup（Prototype）**: `None yet` — <设计角色的原型引用链接或位置；原始材料已有截图或原型时按 `SRC-*` 引用>

- **`US-002` — <Story 2 name>**

  **Status**: `<Draft for review | Confirmed>`

  **As a** <Persona name>,<br>
  **I want** <capability or outcome>,<br>
  **So that** <business value>.

  **Preconditions**: <前置条件；无则写 None>

  **Related Business Rules**: `BR-001` / None

  **Source**: `SRC-001` — <具体位置或记录>

  - **AC-US002-01 — <Criterion name>**
    - **given**: <初始上下文>
    - **when**: <动作或事件>
    - **then**: <可观察、可判断的结果>
    - **Source**: `SRC-001` — <具体位置或记录>

  **Mockup（Prototype）**: `None yet` — <设计角色的原型引用链接或位置；原始材料已有截图或原型时按 `SRC-*` 引用>

> 本文件只包含一个 Feature。全部 User Story 条目都放在同一个 `## User Story（用户故事）` 下；每条故事内部就地放置 AC 与 Mockup。需要更多故事时复制条目。
