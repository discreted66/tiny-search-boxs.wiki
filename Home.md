// 内网网关的非流式响应会一次性返回完整结果，tool_calls 落在 choice.message 而非
              // choice.delta，与流式分片走同一套 running 标记，让工具卡片显示「调用中」。
              const streamingToolCalls = choice?.delta?.tool_calls
              const completedToolCalls = choice?.message?.tool_calls
              const toolCallsToMark = [...(streamingToolCalls ?? []), ...(completedToolCalls ?? [])]
              if (toolCallsToMark.length > 0) {
                updateCurrentMessage((message) => {
                  const messageState = (message.state ??= {}) as {
                    toolCall?: Record<string, { status?: string }>
                  }
                  if (!messageState.toolCall) {
                    messageState.toolCall = {}
                  }
                  for (const toolCall of toolCallsToMark) {
                    const toolCallId = toolCall?.id
                    if (typeof toolCallId !== 'string') continue
                    // 仅首次收到该调用时补状态，避免覆盖执行阶段写入的终态
                    if (!messageState.toolCall[toolCallId]) {
                      messageState.toolCall[toolCallId] = { status: 'running' }
                    }
                  }
                })
              }