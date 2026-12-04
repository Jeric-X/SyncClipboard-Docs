<script setup>
import { VPImage } from 'vitepress/theme'
</script>

# Built-in desktop server

The desktop client’s built-in server has the same features as a [standalone SyncClipboard server](../server/#standalone-server). If all the devices you want to sync are on the same local network, you can run the server on one of those computers.

## Enable the server

Open **Server** in the desktop client. Click the gear next to the port and account details to set the port, username, and password. Then turn on the **Server** switch at the top of the page.

<VPImage
  :image="{
    light: '/images/desktop-builtin-server/en-light-server.webp',
    dark: '/images/desktop-builtin-server/en-dark-server.webp',
    alt: 'Server settings with the server switch at the top and the configuration gear beside the port and account details.'
  }"
  width="850"
/>

Once the server is running, add a SyncClipboard account on each of your other devices. For the server URL, use an [mDNS address](#use-an-mdns-address-on-your-local-network) based on the computer’s name or its LAN IP address (for example, `http://192.168.1.20:5033`).

> [!NOTE]
> Turning on the server does not automatically enable sync on the host computer. To sync that computer, [add an account](./accounts) on it as well. For the server URL, you can use the loopback address `127.0.0.1` and the port you configured, for example `http://127.0.0.1:5033`.

## Use an mDNS address on your local network (recommended) {#use-an-mdns-address-on-your-local-network}

Devices on the same local network can usually reach each other using an mDNS address based on the hostname (in the form `http://<device-name>.local:5033`). If the server computer’s LAN IP address changes, clients can keep using the same server URL.

Look up the hostname on the computer running the built-in server.

::: details macOS
Open **System Settings → General → Sharing** and scroll to **Local hostname**. Use the full name shown there, including `.local`.

<img src="/images/desktop-builtin-server/en-macos-local-hostname.webp" width="479" alt="Local hostname field at the bottom of macOS Sharing settings, showing the .local suffix">
:::

::: details Windows
Open **Settings → System → About** and look for **Device name**. Append `.local` to that name. The device shown below is named `Win`, so its mDNS address is `Win.local`.

<img src="/images/desktop-builtin-server/en-windows-device-name.webp" width="462" alt="Windows About settings showing Win as the device name">
:::

::: details Ubuntu Linux
Run the following command in a terminal.

```sh
systemctl status avahi-daemon --no-pager
```

Find `avahi-daemon: running [...]` and use the text inside the brackets as the hostname.

<img src="/images/desktop-builtin-server/linux-avahi-status.webp" width="640" alt="Example Avahi status output showing ubuntu-pc-2.local in brackets after running">
:::

If another device on the same local network cannot reach the server using its mDNS address, you must use its LAN IP address.
