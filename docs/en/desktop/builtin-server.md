<script setup>
import { VPImage } from 'vitepress/theme'
</script>

# Built-in desktop server

The desktop client’s built-in server has the same features as the [official SyncClipboard server](../server/#official-server). If all the devices you want to sync are on the same local network, you can run the server on one of those computers.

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

Once the server is running, connect your other devices to it. For the server URL, we recommend using an [mDNS address](../server/mdns) based on the computer’s name. You can also use the computer’s LAN IP address (for example, `http://192.168.1.20:5033`).

> [!NOTE]
> Turning on the server does not automatically enable sync on the host computer. To sync that computer, [add an account](./accounts) on it as well. For the server URL, you can use the loopback address `127.0.0.1` and the port you configured, for example `http://127.0.0.1:5033`.
