








import RiskNotice from './RiskNotice.vue'   49
      <RiskNotice />  663


.risk-notice {
  gap: 8px;
  display: flex;
  flex-direction: column;
  margin-top: -10px;

  p {
    margin: 0;
    color: var(--rc-text-secondary);
    font-size: var(--rc-font-size-md);
    line-height: var(--rc-line-height-md);
  }

  ul {
    margin: 0;
    padding-left: var(--rc-space-16);
    color: var(--rc-text-secondary);
    font-size: var(--rc-font-size-md);
    line-height: var(--rc-line-height-md);
  }
}



<script setup lang="ts">
/**
 * 「安全提示」弹窗正文（新增第三方服务商、真正写入存储之前展示）。
 *
 * 抽成独立组件的目的是提供公共扩展点：私有构建可按构建期重定向整体替换本文件
 * （例如内网环境展示带协议链接的文案），无需分叉 CustomProviderSettings.vue。
 * 父组件只负责弹窗壳与确认/取消，正文的增减都在本组件内完成。
 */
</script>

<template>
  <div class="risk-notice">
    <p>
      你正在接入一个第三方模型服务。接入后，你的对话内容、提示词及相关的上下文信息将被发送至该服务商配置的接口，由第三方处理，可能涉及数据留存、跨境传输或出于模型训练目的被使用。
    </p>
    <p>请在使用前确认：</p>
    <ul>
      <li>你已阅读并信任该服务商的服务条款、隐私政策与数据使用政策；</li>
      <li>接入的服务地址与鉴权信息是你主动填写的可信来源；</li>
      <li>避免在对话中发送账号密码、证件号、密钥等敏感信息。</li>
    </ul>
    <p>继续接入即表示你已了解上述风险并同意承担相应责任。</p>
  </div>
</template>

<style scoped>
.risk-notice {
  gap: 8px;
  display: flex;
  flex-direction: column;
  margin-top: -10px;

  p {
    margin: 0;
    color: var(--rc-text-secondary);
    font-size: var(--rc-font-size-md);
    line-height: var(--rc-line-height-md);
  }

  ul {
    margin: 0;
    padding-left: var(--rc-space-16);
    color: var(--rc-text-secondary);
    font-size: var(--rc-font-size-md);
    line-height: var(--rc-line-height-md);
  }
}
</style>
