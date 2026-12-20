# iOS Shortcuts

Using the built-in manual sync controls or sharing a file from another app to SyncClipboard on iOS opens the app’s main screen. You won’t automatically return to the original app. In some cases, [Shortcuts](https://apps.apple.com/us/app/shortcuts/id1462947752) is more convenient.

> [!NOTE]
> Clipboard content synced through Shortcuts isn’t saved in the SyncClipboard app’s history.

## Standalone shortcuts {#standalone}

To sync without installing SyncClipboard, import a shortcut and enter your server details.

- [Clipboard EX](https://www.icloud.com/shortcuts/321944d62831416f9d2ba7917917686a):
  - Run a one-time manual sync.
  - Receive a single file shared from another app.
- [Clipboard Auto](https://www.icloud.com/shortcuts/05e7ac5aca5f4f588b776117cf740587):
  - Syncs the clipboard in real time in the background.
  - Due to iOS restrictions, locking the screen or a network error interrupts background sync. Automatic sync is therefore limited to short sessions.

If you [can’t edit the server details during import](https://github.com/Jeric-X/SyncClipboard/issues/306), import the shortcut with the default values, then edit the imported shortcut.

## Upload SMS verification codes {#sms}

See [GitHub Discussion #60](https://github.com/Jeric-X/SyncClipboard/discussions/60) for setup instructions in Chinese.
