要在免 F12 的独立浏览器插件中直接复用 Chrome 内置 Recorder 同款的高准确率元素定位与回放能力，核心方案是：在录制阶段引入 @medv/finder 生成高鲁棒性 CSS 选择器（并生成符合 Puppeteer Recording Schema 的标准 JSON），在回放阶段引入 Chrome 官方开源库 @puppeteer/replay 驱动浏览器执行。
这样无需打开开发者工具，你也能在自己的插件里获得和 Chrome DevTools Recorder 几乎一致的稳定度与标准数据格式。

一、 技术栈分工与原理


模块	选用的开源库	解决的核心痛点
1. 高准确率选择器生成	@medv/finder	跳过 React/Vue 生成的动态随机 class，自动按 id、data-* 属性、标签层级生成最短且唯一的高稳定性 CSS 选择器。
2. 标准录制数据结构	Puppeteer Recording Schema	将录制的点击、输入、导航存为与 Chrome 内置 Recorder 完全兼容的 JSON 格式，方便未来直接导入 Chrome 或导出为脚本。
3. 浏览器原生级回放	@puppeteer/replay + chrome.debugger	@puppeteer/replay 是 Chrome 团队用于驱动内置 Recorder 回放的官方底层库；通过自定义 RunnerExtension 结合 chrome.debugger（CDP 协议），可在插件内实现带智能等待的真实用户级操作回放。


二、 工程初始化与打包配置

由于浏览器插件的 content.js 和 background.js 无法直接运行未打包的 npm 模块，建议使用 Vite 或 esbuild 将依赖打包成单文件。

1. 安装核心依赖

bash
npm init -y
npm install @medv/finder @puppeteer/replay
npm install -D esbuild
请谨慎使用此类代码。

2. 权限配置（manifest.json）

要让 @puppeteer/replay 在免 F12 情况下发送底层真实鼠标/键盘事件，需要申请 debugger 权限：
json
{
  "manifest_version": 3,
  "name": "Chrome同款引擎录制插件",
  "version": "1.0",
  "permissions": ["activeTab", "scripting", "storage", "debugger"],
  "action": { "default_popup": "popup.html" },
  "background": { "service_worker": "dist/background.js" },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["dist/content.js"],
      "run_at": "document_idle"
    }
  ]
}