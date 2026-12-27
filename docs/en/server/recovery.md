---
outline: [2, 3]
---

<script setup>
import ServerScreenshot from '../../.vitepress/theme/ServerScreenshot.vue'
</script>

# Password reset

> [!NOTE]
> After a password reset, you must sign in to the WebUI with the temporary password and set a new password before you can sync.

## Regular users

The server owner can reset other users’ passwords on the **Users** page and send each user their temporary password privately.

## Server owner {#reset}

Resetting the owner’s password also generates a new username. Your data and settings are preserved.

### Built-in desktop server

With the server running, open **Server → Server management**, select **Reset credentials** and confirm. Note the new username and temporary password before leaving the page.

<ServerScreenshot name="recovery" alt="Reset credentials in the built-in server settings" :width="700" :height="143" />

### Standalone server

1. Stop the server.
2. In the server data directory (the directory containing `appsettings.json`), create an empty file named `reset-password` with no extension.
3. Start the server. Look for `Reset username` and `Temporary password` in the terminal.
