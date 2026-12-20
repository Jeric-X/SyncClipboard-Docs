<script setup>
import MobileScreenshot from '../../.vitepress/theme/MobileScreenshot.vue'
</script>

# Server configuration

## Add a server

1. Open “Settings” and tap **+** beside **Server Configuration**.
2. Choose the **Server Type**. For the official server or the desktop client’s built-in server, select **SyncClipboard Server**.
3. Fill in **Connection Info** and tap **Test Connection**. Once the test succeeds, tap **Save** in the upper right.

<div class="mobile-pair">
  <MobileScreenshot name="settings" alt="Settings showing the plus button next to Server Configuration and the selected Home PC card outlined in blue." />
  <MobileScreenshot name="server" alt="SyncClipboard Server selected in the form with Test Connection at the bottom and Save at the top right." />
</div>

## Switch servers

The app selects the first server you add. To switch servers, tap **Server Configuration** to expand the list, then tap the server card you want to use.

## Automatic server switching

Under “Settings → Automatic Server Switching”, enable automatic switching and tap **+** to add a rule.

::: warning
The current iOS app cannot read Wi-Fi names, so it cannot switch servers by Wi-Fi name.
:::

For example, you can use your computer at home and a cloud server elsewhere.

1. Name the rule. Select your home computer as the target server and **Wi-Fi** as the network type.
2. Under **IP addresses or ranges**, enter your phone’s home Wi-Fi subnet, such as `192.168.1.0/24`. Select **Match every enabled condition** and tap **Save rule**.
3. Under **When no rule matches**, choose **Switch to default server**, then select your cloud server under **Default server**.

<MobileScreenshot name="network" alt="The match preview shows that Wi-Fi and an IP in 192.168.1.0/24 are both required to switch to Home PC." />

The first matching rule wins. If you switch servers manually, automatic switching resumes when the network changes.
