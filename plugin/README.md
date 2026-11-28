# Vencord 插件源码

`discordClientTranslator/` 保存完整的自定义插件源文件。恢复时将整个目录复制到 Vencord 源码中的 `<VencordRepo>/src/userplugins/discordClientTranslator`。

按仓库根目录的[恢复说明](../README.md#以后如何恢复)安装依赖、构建并注入自己的 Vencord 构建，再配置 API Key、API Base URL 和模型。

当前实现通过 Electron 原生进程请求翻译 API。配置、默认值、过滤规则及恢复后检查见[主说明](../README.md)。

本插件需要 Vencord 的模块别名及构建系统，不能在本目录独立构建。当前留存状态为源码归档；恢复时需核对当时的 Discord / Vencord 接口并完成实机检查。
