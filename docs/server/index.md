---
outline: [2, 4]
---

<script setup>
import ServerScreenshot from '../.vitepress/theme/ServerScreenshot.vue'
</script>

# 部署

## Docker

```sh
docker run -d --name syncclipboard-server \
  -p 5033:5033 \
  -v /data/syncclipboard-server:/app/data \
  --restart unless-stopped \
  jericx/syncclipboard-server:latest
```

::: details 使用 Docker Compose 部署

将以下内容保存为 `compose.yaml`。

```yaml
services:
  syncclipboard-server:
    image: jericx/syncclipboard-server:latest
    restart: unless-stopped
    ports:
      - "5033:5033"
    volumes:
      - /data/syncclipboard-server:/app/data
```

在同一目录下执行以下命令。

```sh
docker compose up -d
```
:::

示例中的主机数据目录 `/data/syncclipboard-server` 可以自行修改，容器内的挂载路径请保持为 `/app/data`。

## 直接运行 {#standalone}

安装 [ASP.NET Core 10 运行时](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0)，解压 [SyncClipboard.Server.zip](https://github.com/Jeric-X/SyncClipboard/releases/)。

在 `SyncClipboard.Server.dll` 所在目录运行以下命令。

```sh
dotnet SyncClipboard.Server.dll --contentRoot ./
```

服务器需要对 `--contentRoot` 指定的目录有写权限。相对路径以 `SyncClipboard.Server.dll` 所在目录为基准。

如需更换工作目录，将 `appsettings.json` 复制到新目录，并将 `--contentRoot` 后的路径改为新目录。

## Arch Linux {#other}

可以直接从 [AUR](https://aur.archlinux.org/packages/syncclipboard-server) 安装（由 [@devome](https://github.com/devome) 维护）。

```sh
paru -S syncclipboard-server
```

配置文件位于 `/etc/syncclipboard/appsettings.json`。修改配置后，运行以下命令启动服务。

```sh
sudo systemctl enable --now syncclipboard.service
```

## 获取临时登录凭据 {#initial}

首次启动时，服务器会在终端输出临时用户名和密码。使用 Docker 部署时，执行以下命令查看容器日志。

::: code-group

```sh [Docker CLI]
docker logs -f syncclipboard-server
```

```sh [Docker Compose]
docker compose logs -f syncclipboard-server
```

:::

记下日志中的 `Initial username` 和 `Initial password` 后，按 `Ctrl+C` 退出日志查看，容器会继续运行。

::: details 指定初始账号

新安装时，在首次启动前把需要的环境变量传给容器或服务进程。未使用的变量直接省略。下表列出启动日志中会显示的内容。

| `SYNCCLIPBOARD_USERNAME` | `SYNCCLIPBOARD_PASSWORD` | 首次启动输出 |
| --- | --- | --- |
| 未设 | 未设 | 随机用户名和随机密码 |
| 指定 | 未设 | 指定的用户名和随机密码 |
| 未设 | 指定 | 只输出随机用户名 |
| 指定 | 指定 | 两者均不输出 |

即使两项都指定，也需要先[在网页上修改密码](#login)才能同步。之后重启会沿用已保存的账号。
:::

## 首次登录 {#login}

在浏览器中打开服务器地址（例如 `http://192.168.1.20:5033`），即可看到登录页面。

<ServerScreenshot name="login" alt="在浏览器中登录 SyncClipboard 服务器" :width="530" :height="560" />

## 服务器配置

服务器使用 `appsettings.json` 管理端口、HTTPS 和可信代理等基础配置。

工作目录下的 `appsettings.json` 默认内容如下。

```jsonc
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "ForwardedHeaders": {
    "KnownProxies": ["127.0.0.1", "::1"]
  },
  "Kestrel": {
    "Endpoints": {
      "http": {
        "Url": "http://*:5033"
      },
      //"https": {
      //  "Url": "https://*:5033"
      //}
    },
    //"Certificates": {
    //  "Default": {
    //    "Path": "certs/fullchain.pem",
    //    "KeyPath": "certs/key.pem"
    //  }
    //}
  }
}
```

### 端口配置 {#port}

在 `Kestrel → Endpoints → http → Url` 中可以修改服务器监听的 IP 地址和端口。

### 启用 HTTPS {#https}

可以在 `appsettings.json` 中配置 HTTPS，也可以通过[反向代理](#proxy)配置 HTTPS。

1. 在服务器数据目录（`appsettings.json` 所在目录）下创建 `certs` 目录，放入证书链 `fullchain.pem` 和私钥 `key.pem`。
2. 在 `appsettings.json` 中注释掉 `Kestrel → Endpoints` 下的 `http` 段，取消 `https` 和 `Certificates` 两段的注释。

### 反向代理 {#proxy}

以同一台主机上的 Nginx 为例，在 `server` 块中加入以下内容。

```nginx
# 在网站根路径提供 SyncClipboard 服务
location / {
    # 将请求转发到本机的 SyncClipboard 服务器
    proxy_pass http://127.0.0.1:5033;

    # 设置单次上传的请求体大小上限，可按需调整
    client_max_body_size 1g;

    # 传递客户端访问的主机名
    proxy_set_header Host $host;

    # 告诉服务器客户端使用的是 HTTP 还是 HTTPS
    proxy_set_header X-Forwarded-Proto $scheme;

    # 传递访问路径的前缀，使用根路径时留空
    proxy_set_header X-Forwarded-Prefix "";

    # 传递连接到 Nginx 的客户端 IP 地址
    proxy_set_header X-Forwarded-For $remote_addr;

    # 支持 WebSocket
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

#### 可信代理 {#trusted-proxies}

使用反向代理时，SyncClipboard 只接受可信代理转发的客户端 IP、访问协议等信息。

- SyncClipboard 默认信任来自 `127.0.0.1` 和 `::1` 的代理请求。
- 如果代理从其他地址连接，请将该地址添加到 `KnownProxies` 列表中，例如 `["127.0.0.1", "::1", "192.168.1.10"]`。
