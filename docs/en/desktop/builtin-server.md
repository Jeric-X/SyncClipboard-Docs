<script setup>
import { VPImage } from 'vitepress/theme'
</script>

# Built-in desktop server

If your devices are on the same local network, you can run the built-in server on one of your computers. It has the same features as the [standalone server](../server/).

## Enable the server

Open **Server** in the desktop client and turn on **Built-in server**.

<VPImage
  :image="{
    light: '/images/desktop-builtin-server/en-light-server.webp',
    dark: '/images/desktop-builtin-server/en-dark-server.webp',
    alt: 'The desktop client after enabling the built-in server, showing the port, temporary username and password, and Open WebUI button.'
  }"
  width="850"
/>

Select **Open WebUI** to configure the server in your browser.

## Connect to the server

When connecting from another device on the same local network, we recommend using the computer’s [mDNS address](../server/mdns). You can also use its LAN IP address, for example `http://192.168.1.20:5033`.

> [!NOTE]
> To sync the host computer’s clipboard, [add an account](./accounts) on it too. Use `http://127.0.0.1:5033` with the port you configured.
