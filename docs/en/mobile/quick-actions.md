<script setup>
import MobileScreenshot from '../../.vitepress/theme/MobileScreenshot.vue'
</script>

# Manual sync

## Share from another app

Choose **SyncClipboard** in another app’s share menu to upload the selection.

<MobileScreenshot name="share" alt="A waterfall photo selected in Photos, with SyncClipboard in the share sheet." />

## Home Screen widgets

Search for **SyncClipboard** in the widget picker and add **Upload**, **Download** or **Upload and Download**.

Change the style under “Settings → Widget style”.

<MobileScreenshot name="widgets" alt="Widget style picker with separate upload and download buttons above previews of two-button designs." />

## App icon shortcuts

Press and hold the app icon, then choose **Upload** or **Download**.

<MobileScreenshot name="app-menu" :width="860" :height="1092" alt="Upload and Download at the top of the SyncClipboard app icon menu." />

## URL schemes {#url}

| Action | URL |
| --- | --- |
| Upload the local clipboard | `syncclipboard://quick-upload` |
| Download the remote clipboard | `syncclipboard://quick-download` |

## Upload selected text on Android

Select text and tap **Upload** in the selection menu.

<img class="mobile-crop" src="/images/mobile/en-android-selection.webp" width="340" alt="The text selection menu shows Upload below Read aloud.">

## Android Quick Settings tiles

Open Quick Settings, tap **Edit** and add the **Upload** or **Download** tile.

<img class="mobile-crop" src="/images/mobile/en-android-tiles.webp" width="340" alt="The Download tile on the left and the Upload tile on the right.">

## Android Home Screen shortcuts

In “Settings → Shortcuts”, tap **Add** to place an upload or download shortcut on the Home Screen.

<img class="mobile-crop" src="/images/mobile/en-android-shortcuts.webp" width="340" alt="Download and Upload each have an Add button under Shortcuts.">
