# Discord Client Translator

Discord 桌面端的 Vencord 自定义插件源码，用于把消息中的英文内容翻译成中文，并将译文显示在消息下方。翻译通过可配置的 OpenAI 兼容接口请求，默认使用 DeepSeek。

## 保存状态与适用范围

2026-11-29 已核对本仓库保存的插件源码及恢复入口。项目目前作为源码留存，日常开发与本机部署已停用。

历史调试记录包含构建、类型检查及注入失败的经过，不能据此认定当前 Discord / Vencord 版本已通过实机验证。本次维护仅核对远端源码和说明，没有重新安装 Discord、注入插件或调用翻译 API。以后恢复时，应先完成下方的功能检查。

这是消息翻译插件；界面语言仍由 Discord 自身的语言设置管理。

## 仓库内容

```text
plugin/
  README.md
  discordClientTranslator/  # 插件源文件，含界面、过滤、请求、队列和样式
docs/
  源码拆解与参考.md          # 历史设计分析
  vencord-debug-log.md      # 历史实机调试记录
```

当前实现由 Electron 原生进程发送 API 请求，不需要单独运行本地翻译服务。历史文档中提到的本机目录、服务端口和早期设计仅作参考。

## 以后如何恢复

1. 安装 Discord 桌面端，并按 [Vencord 官方源码安装说明](https://docs.vencord.dev/installing/) 准备 Git、Node.js、pnpm 及 Vencord 源码。
2. 克隆本仓库：

   ```powershell
   git clone https://github.com/cheer932041235/discord-client-translator.git
   ```

3. 将本仓库的整个 `plugin/discordClientTranslator` 目录复制到 Vencord 源码内的 `src/userplugins/discordClientTranslator`。自定义插件位置参见 [Vencord 官方说明](https://docs.vencord.dev/installing/custom-plugins/)。
4. 在 Vencord 源码目录按官方说明安装依赖，运行 `pnpm build`，然后用 `pnpm inject` 安装自己的构建。使用自定义构建才能包含此插件。
5. 完全退出并重新打开 Discord，在 Vencord 插件列表中启用 `DiscordClientTranslator`。
6. 在插件设置中填写自己的 API Key、API Base URL 和可用模型名称。

`@api/Settings`、`@utils/types` 等别名由 Vencord 构建系统提供；本仓库不是可以单独运行或独立构建的应用。以后恢复时若 Vencord 接口变化，需要按当时的接口调整源码。

## 当前源码中的默认设置

| 设置 | 默认值 | 说明 |
|---|---|---|
| autoTranslate | true | 自动处理渲染出来的消息 |
| apiKey | 空 | 恢复后由本人填写 |
| apiBaseUrl | https://api.deepseek.com | 源码在其后拼接 `/v1/chat/completions`；不要重复填写 `/v1` |
| model | deepseek-v4-flash | 源码保存的默认值；恢复时核对所选服务是否支持 |
| minEnglishChars | 8 | 少于该数量的英文字母会跳过 |
| maxChars | 2000 | 超出该长度会跳过 |
| concurrency | 6 | 翻译请求并发数 |
| showLoading / showFailures | true | 显示排队、翻译中和失败状态 |

纯链接、代码块、部分明显为代码的内容，以及中文占比足够高的消息会跳过。译文下方提供复制、重试和隐藏操作；工具箱入口可以清除翻译缓存。

## 恢复后的检查

- 插件能出现在列表中并启用，Discord 可以正常启动。
- 一条符合过滤条件的英文测试消息下方能出现译文，复制和隐藏可用。
- API 设置错误时能够看到失败提示，修正后再手动测试。
- 关闭自动翻译后，新渲染的消息不再自动发起请求。

待翻译的消息内容会发送给设置中指定的 API 服务，调用可能产生该服务的费用。API Key 保存在本人 Vencord 设置中，恢复时重新配置，不上传账号凭据。

## 历史资料

[源码拆解与参考](docs/源码拆解与参考.md) 和 [实机调试日志](docs/vencord-debug-log.md) 保留当时的研究与问题记录。它们不作为当前版本通过验证的证明。

## License

沿用仓库原有的 MIT 声明。
