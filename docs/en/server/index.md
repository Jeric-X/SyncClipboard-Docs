---
outline: [2, 4]
---

<script setup>
import ServerScreenshot from '../../.vitepress/theme/ServerScreenshot.vue'
</script>

# Deployment

## Docker

```sh
docker run -d --name syncclipboard-server \
  -p 5033:5033 \
  -v /data/syncclipboard-server:/app/data \
  --restart unless-stopped \
  jericx/syncclipboard-server:latest
```

::: details Use Docker Compose instead

Save the following as `compose.yaml`.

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

Run this command in the same directory.

```sh
docker compose up -d
```
:::

You can replace `/data/syncclipboard-server` with any data directory on the host. Keep the mount path inside the container at `/app/data`.

## Run directly {#standalone}

Install the [ASP.NET Core 10 runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and extract [SyncClipboard.Server.zip](https://github.com/Jeric-X/SyncClipboard/releases/).

Run the following in the directory containing `SyncClipboard.Server.dll`.

```sh
dotnet SyncClipboard.Server.dll --contentRoot ./
```

The server needs write access to the directory specified by `--contentRoot`. Relative paths are resolved from the directory containing `SyncClipboard.Server.dll`.

To use a different directory, copy `appsettings.json` there and pass its path to `--contentRoot`.

## Arch Linux {#other}

Install the [AUR package](https://aur.archlinux.org/packages/syncclipboard-server) maintained by [@devome](https://github.com/devome).

```sh
paru -S syncclipboard-server
```

Edit `/etc/syncclipboard/appsettings.json`, then start the service.

```sh
sudo systemctl enable --now syncclipboard.service
```

## Temporary credentials {#initial}

On first startup, the server prints a temporary username and password in the terminal. For Docker, check the container logs.

::: code-group

```sh [Docker CLI]
docker logs -f syncclipboard-server
```

```sh [Docker Compose]
docker compose logs -f syncclipboard-server
```

:::

Note the `Initial username` and `Initial password`, then press `Ctrl+C` to stop following the logs. The container keeps running.

::: details Initial account settings

On a new installation, pass either or both variables to the container or server process before first startup. Omit unused variables. The table shows what appears in the startup log.

| `SYNCCLIPBOARD_USERNAME` | `SYNCCLIPBOARD_PASSWORD` | First startup output |
| --- | --- | --- |
| Unset | Unset | Random username and random password |
| Set | Unset | Supplied username and random password |
| Unset | Set | Random username only |
| Set | Set | Neither value |

Even with both variables set, [change the password in the browser](#login) before syncing. Subsequent starts use the saved account.
:::

## First sign-in {#login}

Open the server address in a browser, for example `http://192.168.1.20:5033`, to see the sign-in page.

<ServerScreenshot name="login" alt="Sign in to the SyncClipboard server" :width="530" :height="560" />

## Server configuration

Set the port, HTTPS and trusted proxies in `appsettings.json`.

The default `appsettings.json` in the working directory looks like this.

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

### Change the port {#port}

Edit `Kestrel → Endpoints → http → Url` to change the IP address and port the server listens on.

### Enable HTTPS {#https}

You can configure HTTPS in `appsettings.json` or through a [reverse proxy](#proxy).

1. Create a `certs` folder in the server data directory (the directory containing `appsettings.json`). Place the certificate chain (`fullchain.pem`) and private key (`key.pem`) in this folder.
2. In `appsettings.json`, comment out the `http` block under `Kestrel → Endpoints` and uncomment the `https` and `Certificates` blocks.

### Reverse proxy {#proxy}

If Nginx runs on the same host, add the following to its `server` block.

```nginx
# Serve SyncClipboard at the root of the site.
location / {
    # Forward requests to SyncClipboard on this machine.
    proxy_pass http://127.0.0.1:5033;

    # Adjust the maximum request body size for uploads as needed.
    client_max_body_size 1g;

    # Pass along the hostname requested by the client.
    proxy_set_header Host $host;

    # Tell the server whether the client used HTTP or HTTPS.
    proxy_set_header X-Forwarded-Proto $scheme;

    # Pass the public path prefix. Leave it empty for the site root.
    proxy_set_header X-Forwarded-Prefix "";

    # Pass the IP address of the client connecting to Nginx.
    proxy_set_header X-Forwarded-For $remote_addr;

    # WebSocket support
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

#### Trusted proxies {#trusted-proxies}

When you use a reverse proxy, SyncClipboard only accepts details such as the client IP and the original protocol from a trusted proxy.

- SyncClipboard trusts proxy connections from `127.0.0.1` and `::1` by default.
- If the proxy connects from another address, add that address to the `KnownProxies` list, for example `["127.0.0.1", "::1", "192.168.1.10"]`.
