# 使用 mDNS 地址

同一局域网内，设备间通常可以使用基于主机名称的 mDNS 地址互相访问（形如 `http://<设备名>.local:5033`）。这样即使服务器所在电脑的局域网 IP 发生变化，客户端也无需修改服务器地址。

## 如何获取 mDNS 地址

::: details macOS {open}
打开「系统设置 → 通用 → 共享」，在页面底部找到「本地主机名」，使用那里显示的完整名称（含 `.local`）。

<img src="/images/desktop-builtin-server/macos-local-hostname.webp" width="479" alt="macOS 共享设置中的本地主机名一栏，名称以 .local 结尾">
:::

::: details Windows {open}
打开「设置 → 系统 → 系统信息」，查看「设备名称」。在名称后加上 `.local`，例如图中的设备名称是 `Win`，可使用 `Win.local`。

<img src="/images/desktop-builtin-server/windows-device-name.webp" width="462" alt="Windows 系统信息页面，设备名称为 Win">
:::

::: details Ubuntu Linux {open}
在终端运行：

```sh
systemctl status avahi-daemon --no-pager
```

找到 `avahi-daemon: running [...]`，使用方括号内的文字作为主机名。

<img src="/images/desktop-builtin-server/linux-avahi-status.webp" width="640" alt="Avahi 命令输出示例，running 后的方括号中显示 ubuntu-pc-2.local">
:::

如果其他设备无法通过 mDNS 地址访问服务器，请改用服务器的局域网 IP 地址。
