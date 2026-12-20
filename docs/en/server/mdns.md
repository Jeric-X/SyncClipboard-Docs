# Use an mDNS address

Devices on the same local network can usually reach each other using an mDNS address based on the hostname (in the form `http://<device-name>.local:5033`). If the server computer’s LAN IP address changes, clients can keep using the same server URL.

## How to find the mDNS address

::: details macOS {open}
Open “System Settings → General → Sharing” and scroll to **Local hostname**. Use the full name shown there, including `.local`.

<img src="/images/desktop-builtin-server/en-macos-local-hostname.webp" width="479" alt="Local hostname field at the bottom of macOS Sharing settings, showing the .local suffix">
:::

::: details Windows {open}
Open “Settings → System → About” and look for **Device name**. Append `.local` to that name. The device shown below is named `Win`, so its mDNS address is `Win.local`.

<img src="/images/desktop-builtin-server/en-windows-device-name.webp" width="462" alt="Windows About settings showing Win as the device name">
:::

::: details Ubuntu Linux {open}
Run the following command in a terminal.

```sh
systemctl status avahi-daemon --no-pager
```

Find `avahi-daemon: running [...]` and use the text inside the brackets as the hostname.

<img src="/images/desktop-builtin-server/linux-avahi-status.webp" width="640" alt="Example Avahi status output showing ubuntu-pc-2.local in brackets after running">
:::

If another device cannot reach the server using its mDNS address, use the server’s LAN IP address instead.
