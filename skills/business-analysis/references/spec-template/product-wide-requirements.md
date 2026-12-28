# Product-wide Requirements（跨特性要求）

> 本文件汇总跨 Persona、跨 Feature 的规则与边界。`Document state` 由 [product-overview.md](./product-overview.md) 统一持有，本文件不单独维护状态。
>
> 这里只定义跨 Feature 的事实；单个 Feature 的内容放各自的 `features/FEAT-*.md`，不要复制到多个文件。

## Business Rules（业务规则）

### BR-001 — <Rule name>

- **Rule**: <跨故事的政策、约束或不变式>
- **Applies to**: `<FEAT-… / US-… / AC-…>` / None
- **Source**: `SRC-001` — <具体位置或记录>

> 无已定义的业务规则时写 `None`；若仍待发现，写 `Discovery pending` 并关联 `DQ-*`。

## Product Data Semantics（产品数据语义）

> 只写业务含义及对业务可见的语义，不写表结构、字段类型或持久化技术。

| ID | Term | Business meaning | Visibility, lifecycle, ordering or retention semantics | Source |
|---|---|---|---|---|
| `DS-001` | <业务术语> | <是什么> | <业务可见的语义；不适用则写 None> | `SRC-001` |

## External Behavior and Contracts（外部行为与契约）

> 记录无法自然归入某个 User Story 的业务可见输入、成功／失败语义、不变量或外部义务；不写内部 API、类或部署设计。

### EX-001 — <Behavior or boundary name>

- **Observable behavior or invariant**: <业务边界上可观察的行为或约束>
- **Applies to**: `<FEAT-… / US-… / AC-…>` / None
- **Source**: `SRC-001` — <具体位置或记录>

> 没有额外外部行为时写 `None`；信息不足时写 `Discovery pending` 并关联 `DQ-*`。

## Explicit Non-goals（明确不做）

> 只记录已经明确确认的排除项。未讨论、未决定或本轮暂缓的内容放 `Open Product Decisions`，不写在这里。

| ID | Explicit exclusion | Reason or decision | Source |
|---|---|---|---|
| `NG-001` | <明确不做的事> | <为什么排除> | `SRC-001` |

> 无已确认的排除项时写 `None`。
