# md-export 导出 Markdown 中文乱码修复方案

## 1. 背景与问题

### 1.1 问题现象

在华为内网站点 `https://w3.huawei.com/next/indexa.html` 使用扩展的 md-export 功能导出 Markdown 文件，下载后的 `.md` 文件用 Windows 记事本等编辑器打开时，**中文显示为乱码**（问号 / 方块 / 菱形字符）。

页面本身内容正常（页面中文用 UTF-8 读取可正确显示），乱码只出现在**下载后的文件**中。

### 1.2 影响范围

- 该问题不限于 w3 站点，所有通过 md-export 导出 Markdown 的站点（wiki.huawei.com、clouddevops.huawei.com、rnd-think.huawei.com 及未配置站点的通用页面）都可能触发。
- 触发条件取决于打开工具的解码方式：Windows 记事本（按系统 ANSI / GBK 解码）必现；VS Code / Typora 等默认 UTF-8 解码的工具通常正常。

## 2. 根因分析

下载逻辑位于公共代码：

- 文件：`public-base/packages/robot-wxt/src/plugins/built-in/md-export/page-export.ts`
- 函数：`downloadMarkdown`

当前实现：

```ts
export function downloadMarkdown(title: string, markdown: string): void {
  const blob = new Blob([markdown], { type: 'text/markdown' })
  const url = URL.createObjectURL(blob)
  ...
}
```

问题点：

1. **未声明 charset**：`Blob` 的 MIME 类型仅为 `text/markdown`，不含 `charset=utf-8`。虽然 Blob 内容按 UTF-8 编码，但下载文件缺少编码声明，依赖打开工具自行猜测。
2. **无 BOM**：文件开头没有 UTF-8 BOM（`\uFEFF`）。Windows 记事本等工具在无 BOM 且无 charset 声明时，按系统区域设置的 ANSI 代码页（中文系统为 GBK/GB2312）解码 UTF-8 字节流，中文因此乱码。

w3 站点页面内容本身是浏览器解码后的 Unicode，提取与转换环节无编码问题，**编码缺陷只在文件下载写出环节**。

## 3. 修复方案

对 `downloadMarkdown` 做最小改动：

1. Blob 的 MIME 类型追加 `charset=utf-8`，声明文件编码。
2. 内容前缀 UTF-8 BOM（`\uFEFF`），让 Windows 记事本等工具无需声明即可正确识别 UTF-8。

BOM 对 Markdown 渲染无副作用：VS Code、Typora、GitHub、Obsidian 等渲染器均会忽略文件头 BOM，不影响内容展示与语法解析。

## 4. 代码修改

文件：`public-base/packages/robot-wxt/src/plugins/built-in/md-export/page-export.ts`

修改 `downloadMarkdown`：

```ts
export function downloadMarkdown(title: string, markdown: string): void {
  // 前缀 UTF-8 BOM + 声明 charset，确保 Windows 记事本等按系统 ANSI 解码的工具正确识别
  const blob = new Blob(['\uFEFF' + markdown], { type: 'text/markdown;charset=utf-8' })
  const url = URL.createObjectURL(blob)

  const a = document.createElement('a')
  a.href = url
  a.download = `${title.replace(/[\\/:*?"<>|]/g, '')}.md`
  a.rel = 'noopener'
  a.style.display = 'none'
  document.body.appendChild(a)
  a.click()
  a.remove()

  window.setTimeout(() => URL.revokeObjectURL(url), 60_000)
}
```

其余逻辑（标题提取、正文转换、下载触发）保持不变。

## 5. 影响范围

| 维度 | 说明 |
| --- | --- |
| 功能影响 | 仅影响下载文件的编码声明与 BOM，不影响内容提取、Markdown 转换与文件名 |
| 站点影响 | 所有经 md-export 导出的站点（含 w3 与私有三默认站点）均受益 |
| 兼容性 | BOM 对所有主流 Markdown 渲染器无害；`charset=utf-8` 为标准 MIME 参数 |
| 代码归属 | 公共代码（public-base），需按仓库规则在公共仓库合入后更新本仓库记录的 submodule 指针 |

## 6. 验证方案

1. 在 `https://w3.huawei.com/next/indexa.html` 导出 Markdown：
   - 用 Windows 记事本打开，确认中文正常、无乱码。
   - 用 VS Code / Typora 打开，确认内容与页面一致、无多余 BOM 符号影响渲染。
2. 在已配置的默认站点（wiki / clouddevops / think）各导出一次，确认无回归。
3. 公共仓库执行验证：
   - `pnpm -F tiny-robot-wxt build`
   - `pnpm -F tiny-robot-wxt test`

## 7. 风险与注意事项

- 该文件属于 public-base 公共代码，**不建议在私有仓库直接修改**。正确流程：先在公共仓库提交并合入本修复，再更新本仓库的 submodule 指针（`git -C public-base fetch && git -C public-base checkout <新提交>`）。
- 若需在公共修复合入前于私有构建中立即生效，需取得明确许可后作为临时补丁直接修改 public-base，并在公共修复合入后回退该临时改动。

## 8. 参考

- 导出入口：`public-base/packages/robot-wxt/src/plugins/built-in/md-export/page-export.ts`
- 私有站点配置：`src/plugins/md-export/config.ts`
- 私有导出触发：`src/plugins/md-export/content.ts`
- 仓库规则：根目录 `AGENTS.md`（public-base 为公共 submodule，公共改动先在公共仓库合入）
