---
name: penpot-mcp
description: 通过 Penpot Remote MCP 读取或修改 Penpot 设计文件的操作知识：连接检查、execute_code 安全约束、API 陷阱、设计/原型工作流参考。
whenToUse: 需要经由 Penpot MCP 在 Penpot 中做设计时——包括建立/修改画板与组件、设计 token 与设计系统、交互原型（flows / overlays / animations）、导出形状或设计资产、设计到代码、以及 Penpot MCP 的连接排障。触发词：Penpot、设计稿、原型、交互、组件、设计系统、design token。本 skill 只提供 Penpot 的操作知识，不改变任何治理职责（治理契约见 `designer` / `dsh-substrate`）。
---

# Penpot MCP Skill

> 本地适配注记（本项目）：本 skill 取自 `ar27111994/penpot-mcp@v1.5.3`（commit `19380929465feb664665a10519742f6920424546`，MIT），为当前 DSH Remote MCP 接入裁剪。移除其他客户端配置、本地 MCP 安装、通用提示词模板和模型选择；保留连接检查、安全操作约束、API 陷阱与按需参考。

## 1. 适用范围与检查

- 本项目使用 **Remote MCP**，不切换到本地 `npx @penpot/mcp`，也不重写客户端配置。
- 开始任何操作前，先调用 `penpot_api_info` 或 `high_level_overview`；成功说明连接可用，失败则先排障。
- MCP 只作用于 Penpot 当前聚焦页；同一时间只能有一个活动标签页。
- 任何 `execute_code` 调用前，必须先读 `references/penpot-api-patterns.md`。
- 任务开始时按需读其他参考：
  - 设计系统创建/审计 → `references/design-system-workflows.md`
  - 设计到代码 → `references/design-to-code-workflows.md`
  - 原型 flows / interactions / animations → `references/prototyping-workflows.md`

## 2. 可用工具

| Tool | 范围 | 用途 |
|---|---|---|
| `high_level_overview` | Remote | 读取文件结构、页面、图层、组件 |
| `penpot_api_info` | Remote | 查询 Penpot 插件 API 文档 |
| `execute_code` | Remote | 在插件上下文运行 JavaScript；主要读写工具 |
| `export_shape` | Remote | 导出 PNG/SVG；可能因 HTTP 错误失败，只作辅助验证 |
| `import_image` | Local only | 从本地路径导入图片；本项目 Remote MCP 不可用 |

- `execute_code` 的完整 API、token、页面、存储、视觉效果写法，见 `references/penpot-api-patterns.md`。
- 不要假设 MCP 能枚举、安装或调用其他社区插件；依赖社区插件前先取得 Human 确认，不自动浏览或安装插件。

## 3. 操作顺序与安全约束

1. **READ**：先检查当前页、形状与已有 tokens/components。
2. **PLAN**：写入前说明要改什么；MCP 写入立即生效，无法通过 MCP 撤销。
3. **WRITE**：小批量、按逻辑单元操作；每次 `execute_code` 保持在约 5–10 个 shape 操作，不一次完成整个设计。
4. **VERIFY**：每批之后重新读结构验证，不只依赖导出成功。

约束：

- **切换页面**：先调用 `penpot.openPage(page)`，再单独做一次只读调用确认 `penpot.currentPage.name`，之后才写入。Penpot ≤ 2.16 的 `currentPage` 要到下一次调用才更新；≥ 2.17 已修复，但保持该防御步骤。
- **删除**：`shape.remove()` 的结果可能在下一次结构查询中重新出现；把清理视为 best-effort，随后用新的结构读取确认。
- **跨调用状态**：需要跨 `execute_code` 调用保存的数据放 `storage`，并始终提供 fallback；服务重启会清空它。
- **写后读取**：以结构 API 的结果为准；`export_shape` 可能失败，不用导出结果单独证明写入成功。
- **写入边界**：只修改任务授权范围内的设计文件；不借 Penpot 操作改变 `SPEC.md` / `BOARD.md` 中的产品真值。

## 4. 高频 API 陷阱

完整说明见 `references/penpot-api-patterns.md`。

| Gotcha | Mitigation |
|---|---|
| `shape.width` / `shape.height` 只读 | 用 `shape.resize(w, h)` |
| 已设置父级的 `shape.x` / `shape.y` 只读 | 用 `penpotUtils.setParentXY(shape, x, y)`；根级画板可直接赋值 |
| `appendChild` 忽略 z-order | 用 `insertChild(index, shape)` |
| 竖向 Flex 子元素顺序反向 | 最后插入的节点在视觉上位于最上方 |
| `penpot.createText(...)` 可能返回 `null` | 先 guard，再调用 resize/style |
| `text.resize()` 后文字被裁剪 | 每次 resize 后重置 `growType` |
| 字体权重被拒 | 只用确认已安装的字重 |
| 库中的 `fontSize` 必须是字符串 | 用 `"16"`；library typography 用 `fontFamilies` 而非 `fontFamily` |
| `LibraryColor` 用 `.color` | `.color = '#hex'`，不是 `.fillColor` |
| `shape.blurs` 是数组 | `shape.blurs = [{ type: 'layer-blur', value: 20 }]` |
| 阴影颜色格式 | `{ color: '#hex', opacity: 0.15 }` |
| Typography 的 `fontId` 可能陈旧 | 已知 API 限制；以渲染层使用的 ID 为准 |
| `storage` 重启清空 | 读取时使用 fallback |
| `Page.findShapes()` 接收条件对象 | 如 `page.findShapes({ type: 'board' })`，不是 predicate |
| `createComponent` 接收数组 | `createComponent([shape])` |

## 5. 设计文件约定

以下是上游通用建议；项目已批准的 Design Artifact 与产品/架构真值优先。

- 页面组织在 domain-based 与 atomic-level 中选一种；图层与组件使用功能语义命名，层级用 `/`。
- 先查已有组件、颜色、typography 和 token，再创建；避免重复。
- 组件用 `createComponent([shapes])` 注册；间距用 Flex/Grid，不画透明占位矩形。
- Glass 效果可用 `blurs: [{ type: 'layer-blur', value: 20 }]`、圆角和阴影组合；阴影用 `{ color, opacity }`。
- 原型的 flow 入口可用 `/flows/[journey]-start`，overlay 画板用 `overlay/` 前缀。
- 可访问性：文字对比度至少 WCAG AA；触控目标至少 44px / 48dp；不用颜色单独表达状态。
