 console.log(`[webmcp-inject] 正在注入动态脚本: ${s.name}`)
                  // 诊断打印：确认脚本是否是裸调用 registerTool 的写法，以及页面上下文里到底有哪些注册入口
                  const modelCtx = (document as any).modelContext
                  // 诊断打印：确认脚本是否是裸调用 registerTool 的写法，以及页面上下文里到底有哪些注册入口
                  console.log(`[webmcp-inject] 注册前检查 ${s.name}:`, {
                    modelContext: typeof modelCtx,
                    registerToolOnContext: typeof modelCtx?.registerTool,
                    globalRegisterTool: typeof (globalThis as any).registerTool,
                    navigatorModelContext: typeof (navigator as any).modelContext
                  })
                  // 用户脚本源码对目标页面不保密。受页面 CSP 限制，new Function 可能在某些强 CSP 站点抛出 EvalError。
                  // 同时把 modelContext 能力作为参数注入作用域：AI 生成的脚本常直接调用 registerTool，
                  // 不写 `document.modelContext.registerTool`，在页面上会报 "registerTool is not defined"。
                  const rawRegister = modelCtx?.registerTool?.bind(modelCtx)
                  const registerTool = (tool: any, options?: any) => {
                    if (tool && typeof tool === 'object' && typeof tool.execute !== 'function') {
                      // 兼容 AI 生成时把执行函数写成 run/handler/call 等常见别名的脚本
                      for (const key of ['run', 'handler', 'call', 'fn', 'action', 'invoke']) {
                        if (typeof tool[key] === 'function') tool.execute = tool[key]
                      }
                      // SDK 的 registerTool 在 Promise 里异步校验，错误会变成 uncaught；这里同步抛出便于日志定位
                      if (typeof tool.execute !== 'function') {
                        throw new Error(`registerTool 参数缺少 execute 函数（实际字段：${Object.keys(tool).join(',')}）`)
                      }
                    }
                    console.log(`[webmcp-inject] registerTool 参数 ${s.name}:`, {
                      name: tool?.name,
                      keys: tool && typeof tool === 'object' ? Object.keys(tool).join(',') : typeof tool,
                      execute: typeof tool?.execute
                    })
                    return rawRegister(tool, options)
                  }
                  // 脚本若自己声明了 registerTool，注入同名形参会触发重复声明错误；此时退回原样执行
                  const declaresOwnRegisterTool = /(?:const|let|var|function|class)\s+registerTool\b/.test(s.source)
                  const run = declaresOwnRegisterTool
                    ? new Function(s.source)
                    : new Function('registerTool', 'unregisterTool', 'modelContext', s.source)
                  run(registerTool, modelCtx?.unregisterTool?.bind(modelCtx), modelCtx)