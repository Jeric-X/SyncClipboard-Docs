# iOS 快捷指令

使用客户端自带的手动同步入口或从其他 App 分享文件到 iOS 客户端，都会打开应用主界面，且不会自动返回原应用。在部分场景下，使用[快捷指令](https://apps.apple.com/cn/app/快捷指令/id1462947752)反而更方便。

> [!NOTE]
> 通过快捷指令同步的剪贴板内容不会记录到 SyncClipboard App 的历史记录中。

## 单独使用快捷指令 {#standalone}

导入以下快捷指令，按提示填写服务器信息，无需安装 SyncClipboard。

- [Clipboard EX](https://www.icloud.com/shortcuts/321944d62831416f9d2ba7917917686a)：
  - 支持单次手动同步
  - 支持接收单个文件的分享
- [Clipboard Auto](https://www.icloud.com/shortcuts/05e7ac5aca5f4f588b776117cf740587)：
  - 启动后可在后台实时同步剪贴板
  - 受 iOS 限制，后台同步会因锁屏或网络错误中断，因此只能用于短时间内的自动同步

如果导入时[无法修改服务器信息](https://github.com/Jeric-X/SyncClipboard/issues/306)，先使用默认值导入，再修改已导入的快捷指令。

## 自动上传短信验证码 {#sms}

设置方法见 [GitHub Discussion #60](https://github.com/Jeric-X/SyncClipboard/discussions/60)。
