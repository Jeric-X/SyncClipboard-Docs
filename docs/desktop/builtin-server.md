<script setup>
import { VPImage } from 'vitepress/theme'
</script>

# 桌面客户端内置服务器

桌面客户端内置服务器与[独立部署的服务端](../server/#独立服务器)功能完全一致。如果同步网络中的几台设备都在同一局域网内，可以选择其中一台电脑开启服务器。

## 开启服务器

打开桌面客户端的「服务器」页面，点击端口和账号右侧的齿轮，设置端口、用户名和密码。设置好后，打开页面顶部的「服务器」开关。

<VPImage
  :image="{
    light: '/images/desktop-builtin-server/zh-light-server.webp',
    dark: '/images/desktop-builtin-server/zh-dark-server.webp',
    alt: '服务器页面，顶部是服务器开关，端口和账号右侧的齿轮用于修改设置。'
  }"
  width="850"
/>

开启服务器后，在其他客户端中添加 SyncClipboard 账号。服务器地址可以使用基于电脑名称的 [mDNS 地址](#在局域网内使用-mdns-地址)，或局域网 IP（例如 `http://192.168.1.20:5033`）。

> [!NOTE]
> 只开启服务器不会使本设备自动启用同步，还需在本机[添加账号](./accounts)。服务器地址的 IP 部分可以填本机地址 `127.0.0.1`，端口使用服务器实际设置的端口，例如 `http://127.0.0.1:5033`。

## 推荐在局域网内使用 mDNS 地址 {#在局域网内使用-mdns-地址}

同一局域网内，设备间通常可以使用基于主机名称的 mDNS 地址互相访问（形如 `http://<设备名>.local:5033`）。这样即使服务器所在电脑的局域网 IP 发生变化，客户端也无需修改服务器地址。

在运行内置服务器的电脑上，按系统查看主机名。

::: details macOS
打开「系统设置 → 通用 → 共享」，在页面底部找到「本地主机名」，使用那里显示的完整名称（含 `.local`）。

<img src="/images/desktop-builtin-server/macos-local-hostname.webp" width="479" alt="macOS 共享设置中的本地主机名一栏，名称以 .local 结尾">
:::

::: details Windows
打开「设置 → 系统 → 系统信息」，查看「设备名称」。在名称后加上 `.local`，例如图中的设备名称是 `Win`，可使用 `Win.local`。

<img src="/images/desktop-builtin-server/windows-device-name.webp" width="462" alt="Windows 系统信息页面，设备名称为 Win">
:::

::: details Ubuntu Linux
在终端运行：

```sh
systemctl status avahi-daemon --no-pager
```

找到 `avahi-daemon: running [...]`，使用方括号内的文字作为主机名。

<img src="/images/desktop-builtin-server/linux-avahi-status.webp" width="640" alt="Avahi 命令输出示例，running 后的方括号中显示 ubuntu-pc-2.local">
:::

如果在局域网内的另一台设备上无法使用 mDNS 地址访问，则只能使用局域网 IP 地址。
