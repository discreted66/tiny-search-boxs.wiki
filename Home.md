 // 非流式工具调用的底部 loading 兜底与上一轮残留 loading 清理，见 syncNonStreamingToolCallLoading
              syncNonStreamingToolCallLoading({ choice, currentMessage, messages, updateCurrentMessage })

type ToolCallProgressState = {
  thinking?: boolean
  toolCall?: Record<string, { status?: string }>
}

/**
 * 部分模型不支持流式输出，工具调用会一次性整段返回（choice.message.tool_calls），此时工具卡片
 * 不会显示"调用中"，且 kit 会在每个分片处理时清掉 message.loading，用户容易误以为卡住。
 * 这里仅在收到非流式工具调用时用底部 loading 兜底提示正在调用；流式模型下工具卡片会自行显示
 * 调用中、纯文本流式也有文字反馈，均不维持 loading。同时清理上一轮残留的 loading——kit 只在
 * 整轮对话结束时清理最后一条消息的 loading，非流式多轮工具调用时上一轮（含 tool_calls）的消息
 * 会残留 loading，这里在进入新一轮分片时一并清理。
 */
function syncNonStreamingToolCallLoading(context: {
  choice?: CompletionChoice
  currentMessage: ChatMessage
  messages: ChatMessage[]
  updateCurrentMessage: (recipe: (message: ChatMessage) => void) => void
}) {
  const { choice, currentMessage, messages, updateCurrentMessage } = context
  const nonStreamingToolCalls = (choice as { message?: { tool_calls?: unknown[] } } | undefined)?.message?.tool_calls
  const feedbackState = currentMessage.state as ToolCallProgressState | undefined
  const hasVisibleToolProgress = Object.values(feedbackState?.toolCall ?? {}).some(
    (item) => item?.status === 'running' || item?.status === 'awaiting-approval'
  )
  const shouldShowLoadingFallback =
    Array.isArray(nonStreamingToolCalls) &&
    nonStreamingToolCalls.length > 0 &&
    !feedbackState?.thinking &&
    !hasVisibleToolProgress

  const staleLoadingMessages = messages.filter(
    (message) =>
      toRaw(message) !== toRaw(currentMessage) && message.role === 'assistant' && message.loading === true
  )
  if (shouldShowLoadingFallback || staleLoadingMessages.length > 0) {
    updateCurrentMessage((message) => {
      for (const staleMessage of staleLoadingMessages) {
        staleMessage.loading = false
      }
      if (shouldShowLoadingFallback) {
        message.loading = true
      }
    })
  }
}