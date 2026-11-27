# MD 导出合并表格修复实现文档

> 目标：在公共基础库（`public-base/packages/robot-wxt`）复现私有仓库的合并表格修复，使 Markdown 预览弹窗正确显示 rowspan/colspan 合并单元格，同时修复 XSS 链与无障碍问题。

---

## 1. 问题背景

### 1.1 原始实现

公共基础库 `html-to-markdown.ts` 的 `serializeTable` 将 HTML `<table>` 转换为 **Markdown 管道表格**（`| col1 | col2 |`）。但 **Markdown 表格不支持合并单元格**（rowspan/colspan），转换后合并语义丢失：

- rowspan 合并行：合并格内容在后续行重复出现
- colspan 合并列：合并格内容在同一行重复出现
- 表头 colspan + rowspan 交叉：列名重复、串位

### 1.2 站点场景

Wiki 变更单等页面大量使用 `colspan`/`rowspan` 合并表格，如：

```html
<table><tbody>
  <tr><td colspan="2">【变更等级】</td><td>D</td>
      <td colspan="2">【数据面/管理面风险等级】</td><td>P4</td></tr>
  <tr><td colspan="2">【变更原因和目的】</td>
      <td colspan="4">【CTS】天翼云对接eps</td></tr>
</tbody></table>
```

原实现输出：
```
| 【变更等级】 | 【变更等级】 | D | 【数据面/管理面风险等级】 | 【数据面/管理面风险等级】 | P4 |
```

列名重复，预览体验差。

### 1.3 预览弹窗的 XSS 风险

保留 HTML 表格后，表格 HTML 经 `v-html` 渲染，若上游清洗不彻底（根元素属性遗漏、渲染端无消毒），页面中带恶意属性的表格可在预览中执行脚本。

---

## 2. 解决方案：保留原始 HTML 表格

### 2.1 核心思路

**不再把 `<table>` 转成 Markdown 管道表格**，而是在 Markdown 中保留原始 HTML `<table>` 标签（含 rowspan/colspan），由预览渲染器直接渲染 HTML 表格。

但公共 `markdownToHtml` 配置 `html: false`（Markdown-it 不渲染原始 HTML，会转义 `<table>`），因此需要**分段渲染**：
- 表格段：保留原始 HTML，不做 Markdown 转换
- 非表格段：经 `markdownToHtml` 正常渲染（含 DOMPurify 消毒）

### 2.2 涉及文件

| 文件 | 路径 | 改动内容 |
| --- | --- | --- |
| html-to-markdown.ts | `src/plugins/built-in/md-export/html-to-markdown.ts` | `serializeTable` 改为保留 HTML；新增 XSS 清洗函数；导出共享常量 |
| markdown-to-html.ts | `src/shared/markdown-to-html.ts` | `ALLOWED_TAGS` 补充 `colgroup`/`col`；`ALLOWED_ATTR` 补充 `colspan`/`rowspan`/`width`/`span` |
| MdPreviewPopup.vue | `src/plugins/built-in/md-export/components/MdPreviewPopup.vue` | 关闭按钮改 `<button>`；补 Esc + 焦点管理；删除未使用的 `markdown` prop |
| page-export.ts（公共 page-export 不需改） | — | 公共 DOM 提取路径自动复用新的 `serializeTable` |
| 配套测试 | `tests/unit/` | 新增 XSS/根元素属性/普通表格/不规则表格/嵌套表格回归用例 |

---

## 3. 详细实现

### 3.1 html-to-markdown.ts — serializeTable 改为保留 HTML

#### 3.1.1 新增共享常量与 XSS 清洗函数

在 `serializeTable` 上方新增：

```typescript
/**
 * 危险元素选择器：script/iframe 等可执行或可嵌入内容，移除以防 XSS
 */
const DANGEROUS_TAGS = 'script, iframe, object, embed, link, meta, style, base, form, input, button, svg'

/** 允许保留的属性白名单：结构与语义属性，不含 style/class/data-* 等装饰或危险属性 */
const TABLE_KEEP_ATTRS = new Set(['rowspan', 'colspan', 'href', 'src', 'alt', 'title', 'target', 'rel'])

/** 代码围栏标记（```），供 serializeTable 与 content.ts 边界分割共享同一契约 */
export const CODE_FENCE_MARKER = '```'

/** 表格标签（小写），供 content.ts 边界扫描与 html-to-markdown 序列化共享同一契约 */
export const TABLE_OPEN_TAG = '<table'
export const TABLE_CLOSE_TAG = '</table>'

/**
 * 检测 URL 属性值是否为危险协议（javascript: / vbscript: 等）。
 * 浏览器 URL 解析会剥离属性值中的 tab/newline 等控制字符后按协议执行，
 * 因此先剥离控制字符再做协议匹配，避免 java\tscript: 之类绕过。
 */
function isDangerousUrl(value: string): boolean {
  const stripped = value.replace(/[\t\r\n\0]/g, '').trim().toLowerCase()
  return (
    stripped.startsWith('javascript:') ||
    stripped.startsWith('vbscript:') ||
    stripped.startsWith('data:text/html')
  )
}

/**
 * 对单个元素（含根元素）剥离非白名单属性、移除事件处理器、过滤危险协议 URL。
 */
function sanitizeElementAttrs(el: Element): void {
  for (const attr of Array.from(el.attributes)) {
    if (attr.name.startsWith('on')) {
      el.removeAttribute(attr.name)
      continue
    }
    if ((attr.name === 'href' || attr.name === 'src') && isDangerousUrl(attr.value)) {
      el.removeAttribute(attr.name)
      continue
    }
    if (!TABLE_KEEP_ATTRS.has(attr.name)) el.removeAttribute(attr.name)
  }
}
```

**关键设计点：**
- `isDangerousUrl` 先 `replace(/[\t\r\n\0]/g, '')` 剥离控制字符再做协议匹配——浏览器 URL 解析会剥离属性值中的 tab/newline 后按协议执行，`java\tscript:` 可绕过简单的 `/^\s*javascript:/i` 正则
- `sanitizeElementAttrs` 抽成公共函数，因为需要同时清洗根元素和后代元素（`querySelectorAll('*')` 不含根元素本身）

#### 3.1.2 serializeTable 改为保留 HTML

```typescript
/**
 * 保留原始 HTML 表格（含 rowspan/colspan），不做 markdown 表格转换。
 * Markdown 表格不支持合并单元格，任何展开/留空方案都会丢失合并语义，
 * 直接保留 HTML 标签让预览渲染器完整渲染合并效果。
 * 安全：移除危险元素（script/iframe 等）、剥离非白名单属性（含根元素）、
 * 过滤 javascript:/vbscript: 等危险协议，仅保留结构与语义属性。
 */
function serializeTable(table: HTMLElement): string {
  const clone = table.cloneNode(true) as HTMLElement
  clone.querySelectorAll(DANGEROUS_TAGS).forEach((el) => el.remove())
  // 属性剥离覆盖根元素自身（querySelectorAll('*') 不含根）
  sanitizeElementAttrs(clone)
  for (const el of Array.from(clone.querySelectorAll('*'))) sanitizeElementAttrs(el)
  clone.querySelectorAll('colgroup, col').forEach((el) => el.remove())
  return `\n\n${clone.outerHTML}\n\n`
}
```

**关键设计点：**
- `clone.cloneNode(true)` 深拷贝，不修改原始 DOM
- 先移除危险元素（script/iframe 等），再剥离属性
- `sanitizeElementAttrs(clone)` 显式清洗根元素——**这是 XSS 防护的关键**，`querySelectorAll('*')` 不包含调用元素自身，只遍历后代
- 移除 `colgroup`/`col`：装饰性宽度定义，对 Markdown 预览无意义
- 输出前后加 `\n\n`：保证 Markdown 段落分隔

#### 3.1.3 导出 sanitizeTableHtml 供渲染端纵深防御

```typescript
/** 导出供 content.ts 渲染端做防御性二次清洗（纵深防御，不依赖上游序列化清洗的唯一性） */
export function sanitizeTableHtml(html: string): string {
  const container = document.createElement('div')
  container.innerHTML = html
  container.querySelectorAll(DANGEROUS_TAGS).forEach((el) => el.remove())
  for (const el of Array.from(container.querySelectorAll('*'))) sanitizeElementAttrs(el)
  return container.innerHTML
}
```

**设计意图：** 序列化层（`serializeTable`）和渲染层（`renderMarkdownWithHtmlTables`）各做一次清洗，任一层被绕过都不会导致 XSS。

#### 3.1.4 删除旧的 serializeTable 实现

原 `serializeTable` 中的管道表格转换逻辑（`expandTableGrid`、`countHeaderRows`、`combineHeaderRows` 等函数）全部删除。

---

### 3.2 markdown-to-html.ts — 允许 HTML 表格标签通过

公共 `markdownToHtml` 用 `html: false` + DOMPurify，非表格部分的 HTML 标签会被转义/移除。表格标签需要在白名单中保留。

**改动：**

```typescript
// ALLOWED_TAGS 补充表格相关标签
const ALLOWED_TAGS = [
  'p', 'br', 'strong', 'em', 'u', 's', 'code', 'pre', 'a', 'ul', 'ol', 'li',
  'blockquote', 'h1', 'h2', 'h3', 'h4', 'h5', 'h6',
  'table', 'thead', 'tbody', 'tr', 'th', 'td', 'img', 'hr', 'div', 'span',
  // 新增：表格列宽定义（虽 serializeTable 移除 colgroup，但 DOMPurify 白名单需覆盖以防御）
  'colgroup', 'col'
]

// ALLOWED_ATTR 补充表格合并属性
const ALLOWED_ATTR = [
  'href', 'src', 'alt', 'title', 'target', 'rel', 'class', 'style',
  // 新增：表格合并单元格属性
  'colspan', 'rowspan', 'span', 'width'
]
```

> **注意：** 若公共库 `markdownToHtml` 保持 `html: false`，则 Markdown-it 会把 markdown 中的字面 `<table>` 转义为 `&lt;table&gt;`。因此分段渲染方案中，表格 HTML **不经过** `markdownToHtml`，直接由 `renderMarkdownWithHtmlTables` 提取并拼接。DOMPurify 白名单只是防御性兜底。

---

### 3.3 content.ts — 分段渲染 renderMarkdownWithHtmlTables

公共 md-export 的 Content Fragment 中，`mountMdPreviewPopup` 需要分段渲染。

#### 3.3.1 新增导入

```typescript
import { sanitizeTableHtml } from './html-to-markdown'
import { CODE_FENCE_MARKER, TABLE_OPEN_TAG, TABLE_CLOSE_TAG } from './html-to-markdown'
```

#### 3.3.2 renderMarkdownWithHtmlTables 函数

```typescript
/**
 * 将含 HTML 表格的 Markdown 分段渲染：表格段保留原始 HTML（经 sanitizeTableHtml 防御性二次清洗），
 * 非表格段经 markdownToHtml 渲染（内部含 DOMPurify）。
 * 用基于栈的分割替代正则提取，正确处理嵌套表格且无需占位符（避免与正文内容碰撞）。
 * 跳过代码围栏（```）内的字面 <table，避免代码块内容被误当边界。
 */
function renderMarkdownWithHtmlTables(md: string, render: (s: string) => string): string {
  const parts: string[] = []
  let i = 0
  let inFence = false
  while (i < md.length) {
    // 检测代码围栏开关，围栏内的 <table 不作为边界
    const remaining = md.slice(i)
    if (remaining.startsWith(CODE_FENCE_MARKER)) {
      inFence = !inFence
      const fenceEnd = remaining.indexOf('\n')
      const chunk = fenceEnd === -1 ? remaining : remaining.slice(0, fenceEnd + 1)
      parts.push(inFence ? chunk : render(chunk))
      i += chunk.length
      continue
    }
    if (inFence) {
      const lineEnd = remaining.indexOf('\n')
      if (lineEnd === -1) {
        parts.push(remaining)
        break
      }
      parts.push(remaining.slice(0, lineEnd + 1))
      i += lineEnd + 1
      continue
    }
    const start = md.toLowerCase().indexOf(TABLE_OPEN_TAG, i)
    if (start === -1) {
      parts.push(render(md.slice(i)))
      break
    }
    if (start > i) parts.push(render(md.slice(i, start)))
    // 基于深度计数找到匹配的 </table>（支持嵌套表格）
    let depth = 0
    let j = start
    let tableEnd = -1
    while (j < md.length) {
      const lower = md.slice(j, j + 8).toLowerCase()
      if (lower.startsWith(`${TABLE_OPEN_TAG} `) || lower.startsWith(`${TABLE_OPEN_TAG}>`)) {
        depth++
        j += 7
      } else if (lower === TABLE_CLOSE_TAG) {
        depth--
        j += 8
        if (depth === 0) {
          tableEnd = j
          break
        }
      } else {
        j++
      }
    }
    if (tableEnd === -1) {
      parts.push(render(md.slice(start)))
      break
    }
    // 纵深防御：渲染端对表格 HTML 二次清洗，不依赖上游序列化清洗的唯一性
    parts.push(sanitizeTableHtml(md.slice(start, tableEnd)))
    i = tableEnd
  }
  return parts.join('')
}
```

**关键设计点：**

1. **代码围栏上下文**（`inFence` 状态机）：代码块中的字面 `<table` 不应被当作表格边界。遇到 ``` 时 toggle `inFence`，围栏内的行原样透出不分割。

2. **基于深度计数的嵌套表格匹配**：不是用非贪婪正则 `/<table[\s\S]*?<\/table>/`（对嵌套表格会提前匹配内层闭合标签），而是手动计数 `<table` / `</table>` 深度，深度归零时才认为表格结束。

3. **占位符碰撞消除**：不使用 `CA_MD_TABLE_N` 占位符替换方案（正文内容若含该字面量会碰撞），而是分段后直接 `join('')` 拼接。

4. **契约常量收敛**：`CODE_FENCE_MARKER`、`TABLE_OPEN_TAG`、`TABLE_CLOSE_TAG` 定义在 `html-to-markdown.ts` 导出，`content.ts` 导入复用，避免字面量分散在两文件、格式调整时静默失配。

5. **纵深防御**：表格 HTML 经 `sanitizeTableHtml` 二次清洗后才拼入最终 HTML，不依赖上游 `serializeTable` 清洗的唯一性。

#### 3.3.3 mountMdPreviewPopup 调用

```typescript
const mountMdPreviewPopup = (ctx: PluginContentContext, title: string, markdown: string): void => {
  unmountMdPreviewPopup()

  const finalHtml = renderMarkdownWithHtmlTables(markdown, markdownToHtml)

  // ... 创建 host/shadow/mountEl/styleEl ...

  const app = createApp(MdPreviewPopup, {
    html: finalHtml,
    onClose: () => unmountMdPreviewPopup(),
    onCopy: () => { ... },
    onDownload: () => { ... }
  })
  // 注意：不再传 markdown prop（组件内未使用）
}
```

---

### 3.4 MdPreviewPopup.vue — 无障碍 + 焦点管理

#### 3.4.1 关闭按钮改为原生 button

```html
<!-- 改前 -->
<span :style="closeBtnStyle" title="关闭" @click="emitClose" ...>

<!-- 改后 -->
<button type="button" :style="closeBtnStyle" title="关闭" aria-label="关闭"
        @click="emitClose" @mouseenter="..." @mouseleave="...">
```

样式补充 `padding: 0; border: none; background: none;` 消除 button 默认外观。

#### 3.4.2 Esc 关闭 + 焦点管理

```typescript
const overlayRef = ref<HTMLElement | null>(null)
let previouslyFocused: HTMLElement | null = null

function onKeydown(e: KeyboardEvent): void {
  if (e.key === 'Escape') {
    e.preventDefault()
    emitClose()
  }
}

// 焦点移入弹窗，关闭时归还
nextTick(() => {
  previouslyFocused = document.activeElement as HTMLElement | null
  document.addEventListener('keydown', onKeydown)
  overlayRef.value?.focus()
})

onUnmounted(() => {
  if (copyFeedbackTimer) clearTimeout(copyFeedbackTimer)
  document.removeEventListener('keydown', onKeydown)
  previouslyFocused?.focus?.()
})
```

模板根元素绑定 `ref="overlayRef"` 和 `tabindex="-1"`（使 div 可获焦）：
```html
<div ref="overlayRef" :style="overlayStyle" class="md-preview-overlay"
     tabindex="-1" @click.self="emitClose">
```

#### 3.4.3 删除未使用的 markdown prop

```typescript
// 改前
const props = defineProps<{
  html: string
  markdown: string  // ← 删除，组件内未引用
  onClose: () => void
  onCopy: () => Promise<void>
  onDownload: () => void
}>()

// 改后
const props = defineProps<{
  html: string
  onClose: () => void
  onCopy: () => Promise<void>
  onDownload: () => void
}>()
```

`content.ts` 的 `createApp` 调用同步删除 `markdown` 参数。

---

### 3.5 表格图片缩小显示

在预览弹窗的样式注入中，新增表格内图片的尺寸约束：

```css
.md-md img { max-width: 100%; }
.md-md table img { max-width: 120px; max-height: 80px; object-fit: contain; }
```

表格内图片限制为 120×80px，`object-fit: contain` 保持比例；表外图片仍 `max-width: 100%`。

---

## 4. 测试用例

### 4.1 需要新增/改写的测试用例

| 用例名 | 覆盖场景 | 关键断言 |
| --- | --- | --- |
| rowspan 合并表格保留 HTML | rowspan 属性完整保留、内容不重复 | `md` 含 `<table>`、`rowspan="5"`；内容只出现一次 |
| colspan 合并表格保留 HTML | colspan 属性完整保留、列名不重复 | `md` 含 `colspan="2"`；列名只出现一次 |
| rowspan + colspan 交叉 | 同时合并行+列 | 两种属性都在；内容只出现一次 |
| 表头 colspan + rowspan 交叉 | 多行表头场景 | 属性保留；子表头内容不重复 |
| 表格 XSS 防护 | script/iframe/onclick 等危险元素和属性被移除 | 不含 `<script>`/`<iframe>`/`onclick`/`javascript:`；正常 `href` 保留 |
| 表格根元素危险属性被剥离 | `<table onclick=... style=...>` 根元素属性 | 不含 `onclick`/`style=`/`class=`/`cellspacing` |
| 无合并属性的普通表格 | 策略统一：普通表格也保留为 HTML | 含 `<table>`/`<th>`/`<td>`；不出现管道表格语法 `\|` |
| 不规则表格 | 行内单元格数不一致（缺格） | 各行单元格完整保留、顺序正确 |
| 嵌套表格 | 外层含内层 `<table>` | 两个 `<table>` + 两个 `</table>`；外层和内层属性都保留 |

### 4.2 XSS 测试用例要点

```typescript
it('表格 XSS 防护：危险元素和属性被移除，正常链接保留', () => {
  document.body.innerHTML = [
    '<main>',
    '<table><tbody>',
    '<tr><td colspan="2">正常内容</td><td><script>alert(1)</script>危险</td></tr>',
    '<tr><td><iframe src="evil.com"></iframe>嵌入</td><td onclick="alert(2)">点击</td></tr>',
    '<tr><td><a href="javascript:alert(3)">恶意链接</a></td>',
        '<td><a href="https://example.com">正常链接</a></td></tr>',
    '</tbody></table>',
    '</main>'
  ].join('')

  const md = htmlToMarkdown(document.querySelector('main')!)

  expect(md).toContain('<table>')
  expect(md).not.toContain('<script')
  expect(md).not.toContain('alert(1)')
  expect(md).not.toContain('<iframe')
  expect(md).not.toContain('onclick')
  expect(md).not.toContain('javascript:')
  // 正常 href 保留，证明清洗不过度
  expect(md).toContain('https://example.com')
  expect(md).toContain('正常链接')
})
```

**关键：** 必须包含正常链接对照（`href="https://example.com"`），断言其保留——否则若实现过度清洗（移除所有 href），测试仍通过。

---

## 5. 公共基础库迁移清单

### 5.1 直接替换的文件

| 文件 | 操作 |
| --- | --- |
| `html-to-markdown.ts` | 替换 `serializeTable` 为保留 HTML 版本；新增 XSS 清洗函数与共享常量；删除旧的 `expandTableGrid` 等 |
| `MdPreviewPopup.vue` | 关闭按钮改 `<button>`；补 Esc + 焦点管理；删除未使用 `markdown` prop |
| `page-export.ts` | 无需改动（自动复用新 `serializeTable`） |

### 5.2 需改白名单的文件

| 文件 | 改动 |
| --- | --- |
| `src/shared/markdown-to-html.ts` | `ALLOWED_TAGS` 加 `colgroup`/`col`；`ALLOWED_ATTR` 加 `colspan`/`rowspan`/`span`/`width` |

### 5.3 需新增渲染分段的文件

公共库的 Content Fragment（`page-export.ts` 的 `exportPageToMarkdown` 直接 `postMessage`，不涉及预览渲染分段）。**如果公共库的 MdPreviewPopup 直接接收 Markdown 并内部渲染**，则需要在组件内或 Content 层实现 `renderMarkdownWithHtmlTables` 分段渲染。

公共库当前 `MdPreviewPopup.vue` 直接用 `markdownToHtml(markdown)` 渲染——需要改为：

```typescript
// 改前
const contentHtml = computed(() => markdownToHtml(props.markdown || ''))

// 改后
const contentHtml = computed(() =>
  renderMarkdownWithHtmlTables(props.markdown || '', markdownToHtml)
)
```

`renderMarkdownWithHtmlTables` 函数可放在 `MdPreviewPopup.vue` 内部，或抽到 `html-to-markdown.ts` 导出。

### 5.4 公共库特有注意

- 公共库 `html-to-markdown.ts` 没有私有库的 `mergeStrayTableRows`、`normalizeStrayRow` 等断表续行逻辑（那些是私有增强），迁移时只需替换 `serializeTable`
- 公共库 `page-export.ts` 的 `extractMarkdownBody` 会调 `htmlToMarkdown`，自动复用新 `serializeTable`
- 公共库测试路径：`packages/robot-wxt/tests/unit/`

---

## 6. 风险与注意事项

### 6.1 导出/复制格式变化

保留 HTML 表格后，下载的 `.md` 文件和复制的 Markdown 含原始 HTML `<table>` 标签而非 Markdown 管道表格语法。GFM 规范允许内联 HTML，GitHub/GitLab/VS Code 等均支持，但部分纯 Markdown 编辑器可能不渲染。

### 6.2 html:false 与 HTML 表格的冲突

`markdownToHtml` 配置 `html: false`，Markdown-it 会把 Markdown 中的字面 `<table>` 转义为 `&lt;table&gt;`。因此**表格 HTML 不能经过 `markdownToHtml`**，必须由 `renderMarkdownWithHtmlTables` 分段提取后直接拼接。

### 6.3 清洗必须覆盖根元素

`Element.querySelectorAll('*')` 返回后代元素但**不包含调用元素自身**。`serializeTable` 中必须显式对 `clone`（根元素）调用 `sanitizeElementAttrs(clone)`，否则 `<table onclick="...">` 的根元素事件属性会遗漏。

### 6.4 控制字符绕过

`javascript:` 协议检测不能只用 `/^\s*javascript:/i`——浏览器 URL 解析会剥离属性值中的 `\t`/`\r`/`\n`/`\0` 后按协议执行。`java\tscript:` 可绕过简单正则。`isDangerousUrl` 必须先 `replace(/[\t\r\n\0]/g, '')` 再匹配。

### 6.5 代码围栏上下文

`renderMarkdownWithHtmlTables` 必须跳过 `` ``` `` 围栏内的字面 `<table`，否则代码块中的表格字面量会被误当表格边界，截断代码块。

---

## 7. 验证方式

```bash
# 单元测试
npx vitest run tests/unit/  # 公共库路径

# 类型检查
npx tsc --noEmit

# Lint
npx eslint src/plugins/built-in/md-export/ tests/unit/
```

**关键验证项：**
1. rowspan/colspan 表格预览中合并单元格正确显示
2. XSS 攻击向量（script/iframe/onclick/javascript:）被清除
3. 根元素（`<table>` 自身）的恶意属性被剥离
4. 代码围栏中的字面 `<table` 不被误当边界
5. 嵌套表格完整保留
6. 正常链接 `href` 不被过度清洗
7. Esc 键可关闭弹窗、关闭后焦点归还
8. 表格内图片缩小显示
