// 内网网关一次性返回完整 tool_calls 时，kit 会在首个分片后清掉 message.loading，
// 导致等待期间消息区底部没有等待动画。这里在对话未终止期间维持 loading；
// 正在思考或工具卡片已显示调用中时已有明显反馈，不重复展示。
const feedbackState = (currentMessage.state ??= {}) as {
  thinking?: boolean
  toolCall?: Record<string, { status?: string }>
}
const hasVisibleToolProgress = Object.values(feedbackState.toolCall ?? {}).some(
  (item) => item?.status === 'running' || item?.status === 'awaiting-approval'
)
if (!feedbackState.thinking && !hasVisibleToolProgress && currentMessage.loading !== true) {
  updateCurrentMessage((message) => {
    message.loading = true
  })
}