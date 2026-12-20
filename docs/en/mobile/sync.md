<script setup>
import MobileScreenshot from '../../.vitepress/theme/MobileScreenshot.vue'
</script>

# Auto sync

## Foreground sync

When the app returns to the foreground, it reads both the local and remote clipboards.

With **Auto Sync** enabled, changes on one side sync to the other.

If both sides have changed, the app follows your **Conflict handling** setting (**Upload local content**, **Download remote content**, or **Keep both**).

<div class="mobile-pair">
  <MobileScreenshot name="home" alt="Home shows Copy at the bottom right of the remote museum plans and Upload at the bottom right of the local shopping list." />
  <MobileScreenshot name="sync" alt="Sync and History with Auto Sync on, a one-second wait and Keep both selected." />
</div>

## Android background sync {#android-background}

Under “Settings → Background Tasks”, turn on **Enable background tasks**. Enable **Download remote clipboard in the background**, **Upload local clipboard in the background**, or both.

<img class="mobile-crop" src="/images/mobile/en-android-background.webp" width="340" alt="Both background directions are on. Overlay reading is off and Shizuku reading is on.">

### Background clipboard access

On Android 10 and later, choose one of these methods for background uploads. Downloads alone need no extra clipboard access.

- **Shizuku (no root required)**
  1. Open the **Shizuku app** and follow the [official guide](https://shizuku.rikka.app/guide/setup/) to start the service. On non-rooted devices, restart the service after each reboot.
  2. In **SyncClipboard**, go to “Settings → Background Tasks” and turn on **Read clipboard via Shizuku**.
  3. If **Shizuku** prompts you for permission, grant SyncClipboard access. Then return to **SyncClipboard** and turn on the switch again.

- **Overlay** — Enabling this option prevents the on-screen keyboard from appearing. Use it only when you don’t need to type.

### Background task reliability

Enable **Ignore battery optimization** under “Settings → Permissions” to reduce interruptions to background sync caused by Android’s power-saving features.

Under **Background Tasks**, you can use a keep-alive overlay or restore background tasks via a persistent notification, Shizuku or Quick Settings tiles.

<div class="mobile-crop-pair">
  <a href="/images/mobile/en-android-permissions.webp" data-no-router><img src="/images/mobile/en-android-permissions.webp" width="1272" height="2128" alt="Ignore battery optimization, the last switch in the Android permissions list, is on."></a>
  <a href="/images/mobile/en-android-recovery.webp" data-no-router><img src="/images/mobile/en-android-recovery.webp" width="1272" height="1938" alt="Background reliability and automatic recovery settings, including persistent notification, overlay and three recovery options."></a>
</div>
