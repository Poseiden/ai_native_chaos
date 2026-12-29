# Decisions and References（决策与依据）

> 本文件集中维护开放决策、假设、发现的问题、来源与变更记录，不维护确认状态。业务需求确认状态按各 `features/*.md` 中的 User Story `Status` 字段维护。
>
> 问题一旦决定，将结论写入对应 Feature / 规则文件，并在 Change Record 中记录，再从下面的开放问题表删除。

## Open Product Decisions（开放产品决策）

| ID | Decision | Why it matters | Options and analyst recommendation | Owner | Blocking? |
|---|---|---|---|---|---|
| `OD-001` | <需要 Human 决定的问题> | <影响哪些需求或边界> | <选项；建议及理由> | <角色> | <Yes / No> |

> 无开放决定时写 `None`。不保留逐条决定状态。

## Assumptions（假设）

| ID | Assumption | Basis | How it could be validated | Source or related question |
|---|---|---|---|---|
| `AS-001` | <当前假设> | <为何暂时这样认为> | <如何验证> | `DQ-001` |

## Discovery Questions（待发现的问题）

| ID | Question | Why it matters | Suggested owner or source | Blocking? |
|---|---|---|---|---|
| `DQ-001` | <待回答问题> | <会改变什么结论> | <人、团队或材料> | <Yes / No> |

## Source Conflicts and Evidence Gaps（来源冲突与证据缺口）

- <冲突或缺口；列出相互冲突的 `SRC-*`、影响范围、暂定处理与关联的 `OD-*` / `DQ-*`；无则写 None。>

## Authoritative References（权威来源）

| ID | Reference | Locator / version | Used for | Limitations |
|---|---|---|---|---|
| `SRC-001` | <文件名、材料或链接> | <路径、章节、链接、日期或版本> | <ACT-… / FEAT-… / US-… / AC-… / BR-… / MET-…> | <访问限制、时点或未验证之处；无则 None> |

## Change Record（变更记录）

> User Journey 和 Prototype 不设 `Status`。它们的阶段确认记录在本文件的 Change Record 中：写明日期、`UJ-*` / `PROTO-*`、确认依据与确认人；确认前不得进入下一阶段。

| Date | Change | Files / IDs affected | Authority and reason |
|---|---|---|---|
| <YYYY-MM-DD> | <新增、修订、确认、撤回或替代；初次起草写 Initial draft> | <相对 `spec/` 的文件路径；相关 `UJ-*` / `PROTO-*` / `US-*` 等 ID> | <Human 决定、来源或分析说明> |
