# Spec：会话 Markdown 导出的单文件化与导出前预览

## 元信息

- 状态：草稿
- 主责包：`tiny-robot-client`
- 关联 Spec：[REQ-20260920-conversation-export-zip-archive](../REQ-20260920-conversation-export-zip-archive/requirements.md)
- 关联 Issue/PR：待补

## 背景

当前会话导出支持 `json`（完整备份）与 `markdown`（纯文本阅读）两种格式，但两种格式、两种范围都统一产出 zip：

- 单会话 `markdown` → `tiny-robot-conversation-<标题>-<ts>.md.zip`，包内只有一个 `conversations.md`；
- 全部会话 `markdown` → `tiny-robot-conversations-<ts>.md.zip`，包内把所有会话拼进**同一个** `conversations.md`；
- 单会话「导出」入口藏在会话条右键菜单，且受 `VITE_ENABLE_SINGLE_CONVERSATION_EXPORT` 控制，生产默认关闭；
- 导出前没有预览，用户无法确认将要沉淀的内容。

对「把结论沉淀到笔记 / 文档库」的场景，zip 套单个 md、多个会话挤在一个 md 里都不利于直接复制与分篇归档。本 Spec 将 Markdown 导出调整为：

1. 单会话优先直出单个 `.md` 文件，并在导出前提供预览；
2. 多会话导出为 zip，但**每个会话一个独立 `.md`**，另附可选目录 `index.md`。

`json` 完整备份的产物与导入语义保持不变。

## 范围

### 范围内

- `ExportFormat = 'markdown'` 时，按 `scope`（`single` / `all`）区分产物形态。
- 单会话 Markdown 导出前的预览弹层。
- 单会话导出入口在生产环境可见。
- 文件名、`ExportOutcome` 与 UI 提示文案随之调整。

### 范围外

- `json` 完整备份的产物结构、体积限制与导入恢复流程。
- 全文搜索、会话标签、批量选择导出（另立 Spec）。
- 改变 `md-export` 插件（网页正文导出）的任何行为。
- Markdown 阅读版重新导入（继续明确不支持）。

## 输入 / 输出契约

### 格式与范围矩阵

| `format` | `scope` | 产物 | 文件名 | 可导入 |
| --- | --- | --- | --- | --- |
| `json` | `single` / `all` | zip（保持不变） | `*.json.zip` | 是 |
| `markdown` | `single`，会话**不含图片** | 单个 Markdown 文件 | `tiny-robot-conversation-<标题>-<ts>.md` | 否 |
| `markdown` | `single`，会话**含图片** | zip（`manifest.json` + `conversations.md` + `attachments/`） | `tiny-robot-conversation-<标题>-<ts>.md.zip` | 否 |
| `markdown` | `all` | zip（`manifest.json` + 每会话一个 `<序号>-<标题>.md` + 可选 `index.md` + `attachments/`） | `tiny-robot-conversations-<ts>.md.zip` | 否 |

说明：

- 「含图片」指导出源在图片外置化后，消息中出现 `attachments/…` 引用。此时必须用 zip 携带附件，避免单文件内出现坏图；不采用内联 Base64 方案。
- 单会话 Markdown 的正文由 `renderConversationSection(conversation)` 生成，与现有归档中的单节渲染保持一致。
- 多会话 zip 内文件名格式为 `<两位序号>-<sanitize(标题或 id)>.md`；序号用于避免同名覆盖，标题为空时回退到会话 id。
- `index.md` 为可选增强：包含标题、创建/更新时间与对应 md 文件的相对链接；实现可先不做，但若做，不得影响其他验收项。
- 单会话、多会话的 Markdown 产物均**不可导入**，沿用现有「该备份只含 Markdown 阅读版」判定。

### 接口变更

| 位置 | 变更 |
| --- | --- |
| `utils/conversation-transfer/markdown-codec.ts` | 导出 `renderConversationSection(conversation)`，供单会话直出复用；`conversationsToMarkdown` 保留。 |
| `utils/conversation-transfer/zip-codec.ts` | `buildConversationArchive` 的 `markdown + all` 分支改为每会话一个 md；新增单会话 Markdown 构建入口，返回文本、是否含附件与可选 blob。 |
| `utils/conversation-transfer/download.ts` | `buildConversationExportFilename` 支持 `.md`（单会话无附件）与既有 `.md.zip` / `.json.zip`。 |
| `composables/useConversationTransfer.ts` | `exportConversation` / `exportAll` 依据矩阵选择产物；`ExportOutcome` 增加 `format`、`scope`、`previewText?`（单会话 Markdown 的正文，供预览）。 |
| `config/conversation-transfer.ts` | 单会话导出开关在生产环境开启；如保留开关，需在 Spec 与测试中明确默认值。 |
| `components/TaskList.vue` | 「导出」菜单在 Markdown 格式下先打开预览弹层；确认后下载。 |

### `ExportOutcome` 契约

```ts
interface ExportOutcome {
  fileName: string
  byteLength: number
  format: ExportFormat
  scope: 'single' | 'all'
  /** 仅 single + markdown 提供，供导出前预览；与最终写入文件的内容一致。 */
  previewText?: string
  /** 仅 json 判定；markdown 恒为 false。 */
  oversizeForImport: false | 'archive' | 'conversations'
}
```

## 验收标准（AC）

1. `format=markdown`、`scope=single`、会话无图片时，导出产物为单个 `.md` 文件，扩展名不是 `.zip`，内容等于该会话的 `renderConversationSection` 输出。
2. 同 AC1 场景下，`ExportOutcome.fileName` 以 `.md` 结尾，`previewText` 与该文件内容逐字一致。
3. `format=markdown`、`scope=single`、会话含图片时，产物为 `.md.zip`，包内包含 `manifest.json`、`conversations.md` 与 `attachments/`，图片以 `![](attachments/…)` 相对路径引用。
4. `format=markdown`、`scope=all` 时，zip 内每个会话一个 `.md` 文件；文件名带序号且经 sanitize，不含路径分隔符；不再生成合并的单个 `conversations.md`。
5. 多会话 Markdown zip 中每个 `.md` 的内容等于对应会话的 `renderConversationSection` 输出；附件仍按内容去重存放于 `attachments/`。
6. `format=json` 的 `single` 与 `all` 产物、文件名、体积提示与导入恢复行为与改动前完全一致。
7. 单会话「导出」入口在开启单会话导出开关的构建中可见；点击后若当前格式为 Markdown，先展示预览弹层，取消不下载，确认才触发下载。
8. 预览弹层渲染 Markdown 正文；含图片而无法内联展示时，界面给出「图片见导出包内 attachments 目录」一类提示。
9. 所有 Markdown 产物（单文件 `.md`、`.md.zip`）均无法导入；导入侧仍返回「只含 Markdown 阅读版」错误。
10. `ExportOutcome.oversizeForImport` 对 Markdown 恒为 `false`，不影响既有 json 的体积提示逻辑。

## 验证方式

| 验证手段 | 文件路径 | 对应验收标准 |
| --- | --- | --- |
| 单元测试 | `tests/conversationTransferMarkdownExport.test.ts`（新增） | AC1、AC2、AC4、AC5 |
| 单元测试 | `tests/conversationTransferArchive.test.ts`（更新） | AC3、AC5、AC6 |
| 单元测试 | `tests/conversationTransferExport.test.ts`（更新） | AC2、AC6、AC10 |
| 组件测试 | `tests/taskListExportPreview.test.ts`（新增） | AC7、AC8 |
| 构建验证 | `tiny-robot-client build-only`、`tiny-robot-wxt build` | 共享源码构建矩阵 |
| 真实环境验证 | 在 Sidepanel 与 Web 两端分别导出无图/有图单会话、多会话，并在笔记应用中打开 | AC1、AC3、AC4、AC8、AC9 |

## 实现顺序建议

1. `markdown-codec.ts` 导出单节渲染；
2. `zip-codec.ts` 完成多会话分篇与单会话 Markdown 构建；
3. `download.ts` + `useConversationTransfer.ts` 接入矩阵与 `ExportOutcome`；
4. `TaskList.vue` 预览弹层与菜单文案；
5. 补测试并跑构建矩阵。