# 公共库能力：单轮对话按名排除工具（Per-turn Tool Exclusion）

## 概述

为 robot-client 的对话桥增加「单轮按名排除工具」能力：扩展端在特定场景（如 AI 总结/帮写）可指定本轮对模型不可见的工具名集合，避免模型多余调用不需要的工具。

## 为什么需要

- 扩展端在特定场景只需要部分工具，但现有 `disableTools` 只能**全禁用**，无法按名排除。
- 例如内容助手总结/帮写场景：触发页已被锁定（handleTrigger 已 `pinToTab` + 激活），模型无需读取/切换其他标签页，应排除 `browser_list_tabs` / `browser_switch_tab` / `browser_open_tab` / `browser_close_tab`。
- 此前这类约束只能写进用户可见的提示词：不友好、展示在界面上、用户可修改，且模型是否遵守不确定。

## 改动方案（3 个文件，约 20 行）

| 文件 | 改动 |
|------|------|
| `packages/robot-client/src/composables/chat-turn-policy.ts` | 新增 `setExcludedToolNamesForTurn(names)` / `isToolExcludedForTurn(name)`，作用域与 `toolsDisabled` 一致（send 开始前设置，send 结束后自动清除） |
| `packages/robot-client/src/composables/useChat.ts` | `getTools()` 先判断 `areToolsDisabledForTurn()`（全禁用优先），否则按排除名单过滤工具 |
| `packages/robot-client/src/extension/wxt-bridge/chat.ts` | `ChatInputOptions` 新增 `excludeTools?: string[]`；`deliverToReceiver` 在发送前设置、`finally` 中清除 |

### 关键实现（chat-turn-policy.ts）

```ts
let toolsDisabled = false
let excludedToolNames: Set<string> | null = null

export function setToolsDisabledForTurn(disabled: boolean): void {
  toolsDisabled = disabled
}

export function areToolsDisabledForTurn(): boolean {
  return toolsDisabled
}

export function setExcludedToolNamesForTurn(names: string[] | null): void {
  excludedToolNames = names && names.length > 0 ? new Set(names) : null
}

export function isToolExcludedForTurn(toolName: string): boolean {
  return excludedToolNames?.has(toolName) ?? false
}
```

### useChat.ts `getTools`

```ts
const getTools = () => {
  if (areToolsDisabledForTurn()) return []
  const all = toRaw(useMcp().tools.value || [])
  return all.filter((t: any) => !isToolExcludedForTurn(t?.function?.name ?? t?.name ?? ''))
}
```

### chat.ts

```ts
export interface ChatInputOptions {
  autoSend?: boolean
  disableTools?: boolean
  excludeTools?: string[] // 新增
}

async function deliverToReceiver(receiver, content, options) {
  if (options.disableTools) setToolsDisabledForTurn(true)
  if (options.excludeTools) setExcludedToolNamesForTurn(options.excludeTools)
  try {
    await receiver(content, options)
  } finally {
    if (options.disableTools) setToolsDisabledForTurn(false)
    if (options.excludeTools) setExcludedToolNamesForTurn(null)
  }
}
```

## 兼容性

- 不传 `excludeTools` 时行为完全不变，向后兼容。
- 与 `disableTools` 正交：`disableTools` 全禁优先，`excludeTools` 只做按名过滤。
- 通用能力，供所有扩展插件复用（非私有库专属）。

## 使用示例（私有库内容助手）

```ts
await sendChatMessage(message, {
  autoSend: true,
  excludeTools: ['browser_list_tabs', 'browser_switch_tab', 'browser_open_tab', 'browser_close_tab']
})
```

合入后私有库 `buildUserMessage` 保持纯业务内容，**无需任何工具使用提示词引导**；工具对模型直接不可见，不展示在界面、用户不可修改。

## PR 描述模板

```
feat(robot-client): 单轮对话支持按名排除工具

背景：扩展端在特定场景（如 AI 总结/帮写）需禁用部分工具（如 browser_list_tabs
浏览器标签页工具），现有 disableTools 只能全禁用，无法按名排除；这类约束此前
只能写进用户可见提示词，不友好且用户可改。

改动：
- chat-turn-policy 新增按名排除状态（send 结束后自动清除）
- useChat.getTools 按排除名单过滤
- ChatInputOptions 新增 excludeTools 选项

测试：补充 chat-turn-policy / useChat 单测；未传 excludeTools 时行为不变。
```

## 测试建议

- `chat-turn-policy`：设置/清除排除名单、`isToolExcludedForTurn` 命中与否。
- `useChat.getTools`：传 `excludeTools` 时被排除工具不出现在列表中，其他工具保留；不传时全量。
- 与 `disableTools` 组合：`disableTools=true` 时返回空列表。
