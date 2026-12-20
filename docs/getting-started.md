# 开始同步

## 准备服务器

在一台所有同步设备都能访问的服务器上安装 SyncClipboard 服务端，或选择你正在使用的 WebDAV、S3 服务作为同步服务器。

如果所有设备都在同一局域网，可以启用桌面客户端的内置服务器，无需独立部署。

官方服务器支持实时剪贴板同步、剪贴板历史记录同步；WebDAV、S3 服务器仅支持实时剪贴板同步。

- [使用 Docker 部署服务器](./server/#docker)
- [使用桌面客户端内置服务器](./desktop/builtin-server)

## 连接设备

服务器准备好后，将客户端连接到服务器。

- **Windows、macOS 或 Linux**：[添加同步账号](./desktop/accounts)
- **Android、iPhone 或 iPad**：[添加服务器配置](./mobile/servers)
