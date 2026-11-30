# 设计：会话 Markdown 导出的单文件化与导出前预览

## 模块交互

```mermaid
flowchart TB
  subgraph ui["UI"]
    taskList["TaskList.vue<br/>会话条菜单 / 预览弹层"]
    dataMgmt["DataManagement.vue<br/>全量导出"]
  end

  subgraph composable["Composable"]
    transfer["useConversationTransfer<br/>按 format+scope 选择产物"]
  end

  subgraph codec["utils/conversation-transfer"]
    md["markdown-codec.ts<br/>renderConversationSection"]
    zip["zip-codec.ts<br/>单会话直出 / 多会话分篇"]
    dl["download.ts<br/>文件名与扩展名"]
  end

  subgraph service["Service"]
    repo["ConversationRepository<br/>loadConversationExportSource"]
  end

  taskList -->|"预览 / 导出单会话"| transfer
  dataMgmt -->|"导出全部"| transfer
  transfer -->|"读取导出源"| repo
  transfer -->|"构建产物"| zip
  zip --> md
  transfer -->|"生成文件名"| dl
  transfer -->|"返回 previewText"| taskList
```

## 产物生成流程

```mermaid
flowchart TD
  start["exportConversation / exportAll"] --> read["readExportFormat"]
  read --> fmt{"format"}

  fmt -->|"json"| jsonZip["buildConversationArchive<br/>conversations.json"]
  fmt -->|"markdown"| scope{"scope"}

  scope -->|"all"| multi["externalizeImages<br/>每会话写 <序号>-<标题>.md<br/>(+ 可选 index.md)"]
  scope -->|"single"| single["externalizeImages<br/>renderConversationSection"]

  single --> hasImg{"消息含 attachments/ 引用?"}
  hasImg -->|"否"| direct["Blob(text/markdown)<br/>*.md"]
  hasImg -->|"是"| singleZip["zip: manifest + conversations.md + attachments<br/>*.md.zip"]

  multi --> zipAll["zip 归档"]
  jsonZip --> download["triggerBrowserDownload"]
  direct --> download
  singleZip --> download
  zipAll --> download
  download --> outcome["ExportOutcome<br/>含 format/scope/previewText"]
```

## 关键设计决策

| 决策点 | 选定方案 | 备选方案 | 决策依据 |
| --- | --- | --- | --- |
| 单会话 Markdown 形态 | 无图片直出 `.md`；有图片退化为 `.md.zip` | 一律 `.md`；一律内联 Base64；一律 zip | `.md` 最适合直接沉淀；内联 Base64 会让文本膨胀且与现有「忽略内联 Data URL」策略冲突；含图时必须有附件目录，故用 zip 兜底 |
| 多会话 Markdown 结构 | 每会话一个 `<序号>-<标题>.md`，附件共享 `attachments/` | 继续合并为单个 `conversations.md`；每会话一个子目录 | 便于分篇复制与归档；共享附件目录沿用既有去重与相对路径，避免重复存储 |
| 文件命名去重 | 两位序号 + sanitize 后的标题（空标题回退 id） | 只用标题；只用 id | 标题可能重复或含非法字符；序号保证同一归档内唯一，且按导出顺序稳定 |
| 预览内容来源 | 复用 `renderConversationSection`，与最终文件同源 | 预览单独渲染消息列表 | 同源可避免「预览即所见」与实际文件不一致 |
| 预览触发时机 | 仅 `single + markdown` 在下载前弹层 | 所有导出都预览 | 多会话/全量预览成本高且信息密度低；单会话才是高频「看一眼再存」场景 |
| 预览渲染组件 | 复用 `components/mcp/MarkdownRenderer.vue`（markstream 锁 1.0.5） | 引入新的 md 渲染依赖 | 已有组件覆盖标题、列表、表格与代码块，避免新增依赖 |
| `ExportOutcome` 扩展 | 增加 `format`、`scope`、`previewText?` | 由 UI 侧另行推断 | 让 UI 与测试直接依据返回值分支，避免重复读取存储格式 |
| 单会话入口开关 | 生产开启单会话导出 | 继续默认关闭 | 单会话导出是本需求的主入口，隐藏会导致功能不可达；如需灰度，可用环境变量显式关闭 |

## 具体改动点

### 1. `markdown-codec.ts`

- 将 `renderConversationSection` 改为导出函数（`export function`），实现不变。
- `conversationsToMarkdown` 保留，内部继续调用它，保证既有多会话调用方兼容。

### 2. `zip-codec.ts`

- 新增单会话 Markdown 构建入口，例如：

  ```ts
  interface SingleMarkdownExport {
    text: string
    hasAttachments: boolean
    /** hasAttachments 为 true 时提供 zip；否则为 undefined。 */
    archive?: ConversationArchive
  }
  ```

  流程：`externalizeImages([conversation], images)` → `renderConversationSection(externalized)` → 判断 externalized 消息中是否存在 `attachments/` 引用 → 需要时复用 zip 打包逻辑写入 `manifest.json` + `conversations.md` + 附件。
- `buildConversationArchive` 的 `markdown` 分支按 `scope` 分派：`single` 维持 `conversations.md`；`all` 逐会话写入 `zip.file('<index>-<name>.md', section)`。
- 文件名 helper：`sanitizeArchiveFileName`（去除 `/\:*?"<>|`、空白折叠、截断长度）与序号格式化（`String(i + 1).padStart(2, '0')`）。
- `index.md`（可选）：标题列表链接到各 `.md`；若实现，链接使用归档内相对路径。

### 3. `download.ts`

- `buildConversationExportFilename` 增加参数或分支，使：
  - `single + markdown + 无附件` → `.md`
  - `single + markdown + 有附件` → `.md.zip`
  - `all + markdown` → `.md.zip`
  - `json` → `.json.zip`（不变）
- 单文件 `.md` 的标题段继续使用现有 `sanitizeFilenameSegment`。

### 4. `useConversationTransfer.ts`

- `download(source, scope)` 内按矩阵构建产物；`single + markdown` 时把 `previewText` 带回 `ExportOutcome`。
- `ExportOutcome` 增加 `format`、`scope`；`oversizeForImport` 对 markdown 恒为 `false`（沿用 `resolveExportOversize`）。
- 若走直出 `.md`，`byteLength` 取文本 UTF-8 字节数。

### 5. `TaskList.vue`

- 菜单项「导出」保持，但在 `exportFormat === 'markdown'` 且为单会话时：
  1. 调 `exportConversation` 取得 `previewText`（此阶段不下载）；
  2. 弹出预览弹层渲染 `previewText`；
  3. 确认后触发实际下载（可复用同一 `ExportOutcome` 中已生成的 blob，或在确认时调用下载）。
- 为避免重复生成，建议让 composable 提供「准备（返回 preview 与最终 blob）」与「下载」两段，或让 `exportConversation` 接受一个 `{ previewOnly }` 选项；具体形态由实现决定，但必须满足：取消预览不产生下载。
- 含图片时提示「图片见导出包内 `attachments/` 目录」。

### 6. `config/conversation-transfer.ts`

- `isSingleConversationExportTransferEnabled` 在生产构建默认为 `true`；保留 `VITE_ENABLE_SINGLE_CONVERSATION_EXPORT=false` 作为显式关闭手段。

## 约束与设计权衡

- **单文件与图片不可兼得**：单个 `.md` 无法携带二进制附件。选择「无图直出、有图成 zip」，避免坏图或 Base64 膨胀；若后续要单文件带图，需另立 Spec 定义内联策略。
- **内容同源**：预览与文件必须调用同一渲染函数。任何预览侧的自定义渲染都视为偏离 AC2。
- **附件去重沿用现有实现**：多会话分篇不改变 `attachments/` 的哈希去重与相对路径规则，导入侧判定与体积限制不受影响。
- **Markdown 仍不可导入**：本次只改变打包形态，不新增导入解析；导入遇到 Markdown 阅读版仍报错。
- **文件名安全**：归档内文件名必须 sanitize，防止标题中的 `/`、`..` 等在解压时造成路径问题。
- **性能**：单会话直出不创建 JSZip，降低内存与 CPU；多会话仍整体驻留内存（既有 JSZip 约束），不因分篇而改变量级。
- **兼容性**：`conversationsToMarkdown` 与 `json` 路径保持原样，避免影响已有调用方与测试。

## 边界情况

| 场景 | 期望行为 |
| --- | --- |
| 单会话无消息或仅系统消息 | 仍直出 `.md`，内容仅有标题与时间；不报错 |
| 会话标题为空 | 文件名与归档内文件名回退到会话 id |
| 标题含非法字符或超长 | sanitize 后截断；归档内序号保证唯一 |
| 图片引用存在但存储记录缺失 | 沿用现有策略：保留引用标识；若因此无 `attachments/` 实际条目，单会话仍按「含图片」走 zip，允许图片缺失 |
| 多会话中部分会话无消息 | 仍生成对应 `.md` 文件，内容为标题与时间 |
| 导出全部时无任何会话 | 维持现有「没有可导出的对话」错误 |
| 预览后取消 | 不触发下载、不写任何状态 |
| 预览期间会话被其他页面修改 | 以导出源快照为准，预览与下载内容一致；不重新读取 |

## 与既有 Spec 的关系

- 本文档是 `REQ-20260920-conversation-export-zip-archive` 的增量修订，仅覆盖该 Spec 中「Markdown 格式导出统一为 zip 归档」的表述与 AC10（`conversations.md` 使用相对路径引用图片）。
- 该 Spec 中 `json` 归档、图片外置化、导入合并与体积限制等条款继续有效。
- 实现落地后，应在旧 Spec 的 requirements / design 中标注被本 Spec 修订的段落，避免两处描述冲突。