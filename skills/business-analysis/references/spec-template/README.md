# Business Analysis SPEC Template

> 本目录是 `business-analysis` skill 的多文件 SPEC 模板，不是某个项目的业务需求文档。默认把下面的结构实例化到目标仓库根目录的 `spec/`；用户指定其他位置时使用指定位置。本 `README.md` 只说明模板用法，不复制到 `spec/`。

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

## 文件职责

| 文件 | 内容 |
|---|---|
| `product-overview.md` | 文档集入口和汇总页：文档地图、产品愿景、问题与机会、现状、目标、成功度量、能力范围、约束与风险。它是 `Document state` 的唯一持有者。 |
| `user-personas.md` | 用户画像汇总文件：每个 `ACT-*` 的画像信息及其 Feature 链接，不复制 Feature、Story、AC 的正文。 |
| `features/FEAT-<编号>-<feature-name>.md` | 每个文件只描述一个 Feature：该 Feature 的目标、价值、边界，以及全部 User Story、AC 和 Mockup 引用。 |
| `product-wide-requirements.md` | 跨 Persona、跨 Feature 的 Business Rules、Product Data Semantics、External Behavior and Contracts、Explicit Non-goals。 |
| `decisions-and-references.md` | Open Product Decisions、Assumptions、Discovery Questions、来源冲突与证据缺口、Authoritative References、Change Record。 |

## 命名与引用

- 每个 Feature 一个文件，文件名与一级标题使用同一个稳定 ID：`FEAT-<编号>-<feature-name>.md`。模板文件为 `FEAT-001-xxx.md`，复制后把 `xxx` 替换为实际 Feature 名称。
- 编号一经分配不复用于另一项 Feature；Feature 改名时同步更新文件名、标题和所有索引链接，但保留原 `FEAT-*` ID。
- 全局 ID（`ACT-*`、`FEAT-*`、`US-*`、`AC-*`、`BR-*`、`DS-*`、`EX-*`、`NG-*`、`MET-*`、`CON-*`、`AS-*`、`OD-*`、`DQ-*`、`SRC-*`）跨文件解析；只在一个主位置定义，其他文件用 ID 或链接引用，不复制正文。
- 一个 Feature 只归属于一个主要 Persona。其他 Persona 涉及同一能力时链接该 Feature，不另建重复的 Feature 文件。

## 状态与边界

- 整套 `spec/` 只有一个文档级状态，写在 `product-overview.md` 的 `Document state`：只有 `Draft for review` 和 `Confirmed`。其他文件在顶部链接回它，不单独维护状态。
- `Source` 表示来源，不是状态；`Discovery pending` 只是字段占位，不是状态。未解决的问题写入 `Open Product Decisions` 或 `Discovery Questions`。
- `Mockup` 放在所属 User Story 条目内。它是后续设计角色的引用占位，不是 Business Analysis 的原型产出，也不表示设计已经批准；没有引用时写 `None yet`。
- 模板中的 `FEAT-001-xxx.md`、`<Feature name>`、`<Persona name>`、`<Story name>` 等只作结构占位，生成时替换为实际项目的名称与事实。不要把 `xxx` 或占位符直接留在正式 SPEC 中。
