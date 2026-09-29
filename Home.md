# md-export 导出修复——公共仓库提交清单

> 用途：供在**公共仓库（public-base）** 提交本修复时使用。改动均为公共侧代码，不依赖私有仓库，纯公共环境自洽可用。

## 1. 问题与根因

在 `https://w3.huawei.com` 等站点导出 Markdown 时出现三个问题：

1. **中文乱码**：下载的 `.md` 文件在 Windows 记事本打开为乱码——Blob 无 UTF-8 BOM、MIME 无 charset 声明，被按系统 ANSI（GBK）解码。
2. **只开页不下载**：点击导出后打开 `blob:` 页面而非下载——站点页面脚本会拦截 `<a download>` 的 click 默认行为；且 MIME 带 `;charset=utf-8` 参数时 Chrome 可能将其视为可渲染文本，忽略 `download` 属性。
3. **background 报错** `URL.createObjectURL is not a function`——MV3 background 是 Service Worker，没有 `createObjectURL`。

## 2. 方案

下载链路从「MAIN world 用 `<a download>` DOM 点击」改为「Content 创建 blob URL + Background 经 downloads API 下载」，绕开页面 DOM 拦截与 SW 能力限制：

```
MAIN world 提取正文
   │  window.postMessage(PAGE_EXPORT_RESULT_MESSAGE, { title, markdown })
   ▼
Content（window 环境）
   创建带 BOM 的 Blob → URL.createObjectURL 生成 blob URL
   │  ctx.sendToBackground(EXPORT_MD_DOWNLOAD_MESSAGE, { title, blobUrl })
   ▼
Background（Service Worker）
   browser.downloads.download({ url: blobUrl, filename })
```

## 3. 公共侧改动清单

### 3.1 `packages/robot-wxt/src/plugins/built-in/md-export/page-export.ts`

- 新增常量 `PAGE_EXPORT_RESULT_MESSAGE`：
  ```ts
  /** MAIN world → Content：导出结果（提取的标题与 Markdown），由 Content 转 Background 用 downloads API 下载 */
  export const PAGE_EXPORT_RESULT_MESSAGE = 'robot-md-export-result'
  ```
- `exportPageToMarkdown` 由「DOM 点击下载」改为「postMessage 提取结果」：
  ```ts
  export function exportPageToMarkdown(selector?: string): void {
    const { title, markdown } = extractMarkdownDocument(selector)
    window.postMessage({ type: PAGE_EXPORT_RESULT_MESSAGE, title, markdown }, window.location.origin)
  }
  ```
- **删除** `downloadMarkdown` 函数（不再使用；其 DOM 下载逻辑被 background 的 downloads API 取代）。

### 3.2 `packages/robot-wxt/src/plugins/built-in/md-export/content.ts`

新增对 MAIN world 结果消息的监听，创建 blob URL 并转发 background：

```ts
const onExportResult = (event: MessageEvent) => {
  if (event.source !== window) return
  if (event.origin !== window.location.origin) return
  const payload = event.data as { type?: string; title?: string; markdown?: string } | undefined
  if (payload?.type !== PAGE_EXPORT_RESULT_MESSAGE) return
  if (typeof payload.title !== 'string' || typeof payload.markdown !== 'string') return
  const blob = new Blob(['\uFEFF' + payload.markdown], { type: 'text/markdown' })
  const blobUrl = URL.createObjectURL(blob)
  setTimeout(() => URL.revokeObjectURL(blobUrl), 60_000)
  void ctx.sendToBackground(EXPORT_MD_DOWNLOAD_MESSAGE, { title: payload.title, blobUrl })
}
ctx.effect(() => {
  window.addEventListener('message', onExportResult)
  return () => window.removeEventListener('message', onExportResult)
})
```

### 3.3 `packages/robot-wxt/src/plugins/built-in/md-export/background.ts`

新增 `EXPORT_MD_DOWNLOAD_MESSAGE` 处理，直接下载：

```ts
async function downloadMarkdownPayload(title: string, blobUrl: string): Promise<void> {
  const filename = `${title.replace(/[\\/:*?"<>|]/g, '')}.md`
  await browser.downloads.download({ url: blobUrl, filename })
}
// ctx.onMessage 内：
// if (msg.type !== EXPORT_MD_DOWNLOAD_MESSAGE) return
// const payload = msg.payload as { title?: string; blobUrl?: string } | undefined
// if (!payload?.title || !payload.blobUrl) return
// void downloadMarkdownPayload(payload.title, payload.blobUrl)
```

### 3.4 `packages/robot-wxt/src/plugins/built-in/md-export/manifest.ts`

新增消息常量：

```ts
/** Content → Background：请求用 downloads API 下载导出的 Markdown（页面 DOM 点击在部分站点会被拦截） */
export const EXPORT_MD_DOWNLOAD_MESSAGE = 'export-md:download'
```

### 3.5 测试

| 文件 | 改动 |
| --- | --- |
| `tests/unit/plugins/md-export-page-export.test.ts` | 断言改为 postMessage 提取结果（标题/Markdown），不再断言 DOM 点击下载 |
| `tests/unit/plugins/md-export-content.test.ts` | setup mock 补 `ctx.effect`；新增「收到结果 → 创建 blob URL → 转发 background」与「跨 origin / 非结果消息不转发」用例 |

## 4. 验证方式

```bash
pnpm install
pnpm -F tiny-robot-wxt exec vitest run tests/unit/plugins/md-export-content.test.ts tests/unit/plugins/md-export-page-export.test.ts
pnpm -F tiny-robot-wxt test
pnpm -F tiny-robot-wxt build
```

预期：md-export 测试 12/12 通过；完整测试无新增失败；build 通过。

## 5. 兼容性说明

- **纯公共环境自洽**：新链路三端（MAIN world / content / background）均为公共代码，无私有依赖。
- **权限已声明**：`downloads` 已在公共 `wxt.config.ts` 的 `manifest.permissions` 中（无需新增）。
- **无行为回归**：公共 `md-export` 的 `DEFAULT_SITES` 本为空（导出走自动检测），修复前后一致；编码与下载行为修复对所有站点生效。
- **私有仓库同步**：私有仓库若对 content/background 做了 `replace` 覆盖，需同步修改私有副本，或将对应环境改为 `inherit` 公共（见私有仓库内 `docs/md-export-export-fix.md`）。
