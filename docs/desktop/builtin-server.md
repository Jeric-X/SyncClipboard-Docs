<script setup>
import { VPImage } from 'vitepress/theme'
</script>

# 桌面客户端内置服务器

如果需要同步的设备都在同一局域网内，可以选择其中一台电脑开启内置服务器。内置服务器与[独立服务器](../server/)功能相同。

## 开启服务器

打开桌面客户端的「服务器」页面，开启「内置服务器」。

<VPImage
  :image="{
    light: '/images/desktop-builtin-server/zh-light-server.webp',
    dark: '/images/desktop-builtin-server/zh-dark-server.webp',
    alt: '首次开启内置服务器后，服务器页面显示端口、临时用户名和密码，以及「打开 WebUI」按钮。'
  }"
  width="850"
/>

点击「打开 WebUI」，即可在网页中配置服务器。

## 连接服务器

局域网内的其他设备连接时，推荐使用这台电脑的 [mDNS 地址](../server/mdns)，也可以使用局域网 IP，例如 `http://192.168.1.20:5033`。

> [!NOTE]
> 要同步这台电脑的剪贴板，还需在本机[添加账号](./accounts)。服务器地址可以填 `http://127.0.0.1:5033`，端口按实际设置填写。
