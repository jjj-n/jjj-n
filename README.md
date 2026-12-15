![jjj-n](assets/profile-banner.gif)

## Open Source Contributions

<h3>
  <a href="https://github.com/Tencent/WeKnora"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/weknora-dark.png">
      <img src="assets/weknora-light.png" alt="Tencent WeKnora" width="100" align="middle">
    </picture></a>
  &nbsp;<a href="https://github.com/Tencent/WeKnora/stargazers"><img src="https://img.shields.io/github/stars/Tencent/WeKnora?style=flat&amp;label=%E2%98%85&amp;labelColor=25324b&amp;color=285f88" alt="Tencent WeKnora Stars" align="middle"></a>
</h3>

- **租户级记忆管理** · 新增管理员接口和审计记录，防止记忆清空后旧任务写回数据。[#4954](https://github.com/Tencent/WeKnora/pull/4954)
- **IM 回复语言** · 支持为每个聊天渠道单独设置回复语言，未配置时使用系统默认语言。[#3455](https://github.com/Tencent/WeKnora/pull/3455)
- **Agent 流式回复** · 修复 Agent 执行结束后聊天端仍在等待回复的问题。[#3124](https://github.com/Tencent/WeKnora/pull/3124)

<h3>
  <a href="https://github.com/gofiber/fiber"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/fiber-dark.svg">
      <img src="assets/fiber-light.svg" alt="Fiber" width="80" align="middle">
    </picture></a>
  &nbsp;<a href="https://github.com/gofiber/fiber/stargazers"><img src="https://img.shields.io/github/stars/gofiber/fiber?style=flat&amp;label=%E2%98%85&amp;labelColor=25324b&amp;color=285f88" alt="Fiber Stars" align="middle"></a>
</h3>

新增 `ConverterE`，让自定义转换器能说明请求参数绑定失败的原因。[#4890](https://github.com/gofiber/fiber/pull/4890)

<h3>
  <a href="https://github.com/redis/go-redis"><img src="assets/redis.png" alt="" width="22" align="top"> go-redis</a>
  &nbsp;<a href="https://github.com/redis/go-redis/stargazers"><img src="https://img.shields.io/github/stars/redis/go-redis?style=flat&amp;label=%E2%98%85&amp;labelColor=25324b&amp;color=285f88" alt="go-redis Stars" align="top"></a>
</h3>

区分限流拒绝与普通初始化失败，避免全双工连接被限流后回退到主连接池重复拨号。[#4272](https://github.com/redis/go-redis/pull/4272)

[![查看所有已合并的 PR](assets/merged-pr-link.svg)](https://github.com/search?q=is%3Apr+author%3Ajjj-n+is%3Amerged+is%3Apublic+-user%3Ajjj-n&type=pullrequests)

## 代表项目

### DoVideoAI · 长视频内容理解 Agent

把长视频里的语音和画面文字整理成带时间戳的证据。Agent 可以检索这些证据、回答追问，并回溯到原视频片段。分析任务支持异步执行和断点恢复。

[项目仓库](https://github.com/jjj-n/DoVideoAI) · [评测方法与结果](https://github.com/jjj-n/DoVideoAI/tree/master/benchmark)

![DoVideoAI 分析结果中可点击的 ASR 和 OCR 时间戳证据](assets/dovideoai.png)
