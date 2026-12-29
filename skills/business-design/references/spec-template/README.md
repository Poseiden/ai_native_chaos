# Business Design SPEC Template

> 本目录是 `business-design` skill 的多文件 SPEC 模板，不是某个项目的业务需求文档。默认把下面的结构实例化到目标仓库根目录的 `spec/`；用户指定其他位置时使用指定位置。本 `README.md` 只说明模板用法，不复制到 `spec/`。

## 目录结构

```text
spec/
├── product-overview.md
├── user-personas.md
├── features/
│   └── FEAT-001-xxx.md
├── product-wide-requirements.md
└── decisions-and-references.md
```

`features/FEAT-001-xxx.md` 是唯一的 Feature 参考模板；实际项目每增加一个 Feature，就复制该文件并按下一节的命名规则重命名。

## 工作顺序

需求分析与设计按 **User Journey → Prototype → User Story** 推进：

1. 在项目指定的设计工具（旧项目使用 Penpot）中产出 `UJ-*` User Journey，并取得 Human 对 Journey 的确认；
2. 在同一设计工具中产出对应的 `PROTO-*` 原型，并取得 Human 对原型的确认；
3. 在 `product-overview.md` 的 `User Journey & Prototype` 子节登记 `UJ-*` / `PROTO-*` 与工具中的 URL；这些内容不放进 Feature 文件；
4. 基于已确认的 Journey 和原型，在 Feature 文件中拆分、细化 `US-*` 与 AC，再按 US 的 `Status` 逐条确认。

User Journey 或 Prototype 未获确认时，不进入下一阶段。阶段确认记录在 `decisions-and-references.md` 的 Change Record 中，不为 Journey 或 Prototype 增加状态字段。

## 文件职责

| 文件 | 内容 |
|---|---|
| `product-overview.md` | 文档集入口和汇总页：文档地图、User Journey / Prototype 的 URL 索引、产品愿景、问题与机会、现状、目标、成功度量、能力范围、约束与风险。它不持有确认状态。 |
| `user-personas.md` | 用户画像汇总文件：每个 `ACT-*` 的画像信息及其 Feature 链接，不复制 Feature、Story、AC 的正文。 |
| `features/FEAT-<编号>-<feature-name>.md` | 每个文件只描述一个 Feature：目标、价值、边界及它的 User Story；每条 US 带自己的 `Status`、AC，并引用其 `UJ-*`。不包含 Journey 或 Prototype 正文。 |
| `product-wide-requirements.md` | 跨 Persona、跨 Feature 的 Business Rules、Product Data Semantics、External Behavior and Contracts、Explicit Non-goals。 |
| `decisions-and-references.md` | Open Product Decisions、Assumptions、Discovery Questions、来源冲突与证据缺口、Authoritative References、Change Record。 |

## 命名与引用

- 每个 Feature 一个文件，文件名与一级标题使用同一个稳定 ID：`FEAT-<编号>-<feature-name>.md`。模板文件为 `FEAT-001-xxx.md`，复制后把 `xxx` 替换为实际 Feature 名称。
- 编号一经分配不复用于另一项 Feature；Feature 改名时同步更新文件名、标题和所有索引链接，但保留原 `FEAT-*` ID。
- 全局 ID（`ACT-*`、`FEAT-*`、`UJ-*`、`PROTO-*`、`US-*`、`AC-*`、`BR-*`、`DS-*`、`EX-*`、`NG-*`、`MET-*`、`CON-*`、`AS-*`、`OD-*`、`DQ-*`、`SRC-*`）跨文件解析；只在一个主位置定义，其他文件用 ID 或链接引用，不复制正文。
- 一个 Feature 只归属于一个主要 Persona。其他 Persona 涉及同一能力时链接该 Feature，不另建重复的 Feature 文件。

## 需求确认状态与边界

- 只有每个 User Story 条目拥有确认状态，写在 US 的 `Status` 字段：只有 `Draft for review` 和 `Confirmed`。新起草的 US 默认为 `Draft for review`；只有 Human 或授权决策者明确确认后，才能改为 `Confirmed`。
- 一个 `Status: Confirmed` 覆盖该 US 条目下的完整内容，包括 Actor、User Story、Acceptance Criteria、前置条件和来源；AC 不单独设状态。Feature 不设 `Status`，文档集和汇总文件也不设全局状态。
- User Journey 和 Prototype 不设 `Status`。它们的阶段确认记录在 `decisions-and-references.md` 的 Change Record 中；未确认前不进入原型或 User Story 阶段。
- User Journey 不属于某个 Feature 文件：它由 `product-overview.md` 的 `User Journey & Prototype` 子节单独索引；Feature 中的 US 只通过 `Related User Journey` 引用 `UJ-*`。
- 对已 `Confirmed` 的 US 或其 AC 做修订时，将该 US 的 `Status` 改回 `Draft for review`，重新确认后才能恢复 `Confirmed`。
- BOARD 只允许引用 `Status: Confirmed` 的 US；`Draft for review` 或缺少 `Status` 的 US 不得进入 BOARD。
- `Source` 表示来源，不是状态；`Discovery pending` 只是字段占位，不是状态。未解决的问题写入 `Open Product Decisions` 或 `Discovery Questions`。
- User Journey 与 Prototype 的详细内容都保存在项目设计工具中；`product-overview.md` 的 `User Journey & Prototype` 子节只保存 `UJ-*`、`PROTO-*` 和 URL 引用。没有原型时按模板写 `None — no user-facing UI` 并取得 Human 确认。
- 模板中的 `FEAT-001-xxx.md`、`<Feature name>`、`<Persona name>`、`<Story name>` 等只作结构占位，生成时替换为实际项目的名称与事实。不要把 `xxx` 或占位符直接留在正式 SPEC 中。
