# SyncClipboard Privacy Policy

Last updated December 17, 2026

This policy covers the SyncClipboard desktop clients for Windows, macOS, and Linux, the Android and iOS apps, the standalone SyncClipboard server, and the server built into the desktop client. Community clients and third-party services have their own privacy practices.

The client syncs clipboard contents to the SyncClipboard server, WebDAV service, or S3-compatible storage service you select. You can host the service yourself or use a third-party provider. Syncing does not require an account with the project. The client does not send a separate copy of your clipboard to the project maintainers.

## Data types and purposes

| Feature | Data and purpose |
| --- | --- |
| Clipboard and sharing | The client reads, displays, or writes text, images, and files. When you upload manually or enable automatic uploads, it sends the corresponding content to the selected server. It uses file names, sizes, and content hashes to identify and transfer items. |
| History | The client stores content, attachments, timestamps, and favorites on your device so you can search and reuse them. If you enable history sync, records and related attachments also sync to your chosen SyncClipboard server. |
| Server connections | The client stores server addresses and credentials such as usernames, passwords, or access keys on your device to connect and authenticate. The server can see your IP address and request details. |
| Network-based server switching | On supported devices, the client matches the device’s IP address or current Wi-Fi network name against your rules. The operating system may require location permission to read the Wi-Fi name. |
| Status and diagnostics | The client stores logs, cached files, and sync statistics locally to show sync status and help diagnose problems. Logs may include server addresses, file paths, error details, or content the client processed. |

Automatic uploads can sync passwords, verification codes, or private files copied in other apps to your other devices. You can review the selected server, automatic uploads, and history settings before handling sensitive information.

## Platform features and permissions

- **Desktop** clients can monitor clipboard changes in the background. Source filters identify the app you copied from on your device. Global shortcuts and simulated paste actions may require input device or accessibility permissions. If you enable downloading original images copied from web pages, the client requests the original image URL. The site hosting the image can see the request and your IP address.
- **Android** can use an overlay or Shizuku to read the clipboard in the background if configured. If you grant SMS permission and enable automatic verification code uploads, the app reads incoming messages on your device, extracts the code, copies it to the clipboard, and uploads the code to the selected server. Codes may also appear in notifications, history, or logs.
- **iOS** accesses the clipboard while the app is in the foreground or when you trigger a clipboard action. The system may ask for permission to paste. The app receives the images you select in the system photo picker and may request permission to add photos when saving images. Items you share with the app through the system share sheet are temporarily stored on your device for the main app to process.

## Data access and third-party services

Other devices using the same sync account can retrieve synced content. Server administrators or storage providers may also be able to read uploaded data. HTTPS encrypts data in transit. The server can still read the content it receives.

The project maintainers do not sell your personal information or use clipboard contents for advertising or cross-app tracking. Some features involve other services.

- When checking for or downloading updates, the client may contact GitHub or Gitee. These services can see your IP address and the resources requested.
- When you use [TestFlight](https://testflight.apple.com/), Apple shares usage data, crash information, and feedback you submit with the developer. Depending on how you joined the test and submitted feedback, this may include screenshots, your name, and your email address. The maintainers use this information only to improve the app.

## Stopping sync and deleting data

- **Features and permissions.** You can turn off automatic uploads, history sync, or SMS code uploads in the app and revoke permissions in system settings. The client may still save history locally after you turn off history sync.
- **Local data.** You can delete history entries and server configurations and clear caches and logs. History entries remain until you delete them or a cleanup rule removes them. The system clipboard, saved files, photos, and exported backups require separate cleanup.
- **Servers and other devices.** Clearing local history or uninstalling the app leaves the current remote clipboard, history, attachments, and copies on other devices in place. If you run your own server, you can adjust its [history retention settings](./server/). Third-party providers handle requests to access, correct, or delete the data they store and determine how long to keep logs and backups.

## Contact and feedback

You can contact the project maintainers through [GitHub Issues](https://github.com/Jeric-X/SyncClipboard/issues) with privacy questions or requests to access, correct, or delete information you provided to them. Public feedback remains on GitHub. The maintainers use it to address requests and troubleshoot problems.

GitHub Issues are public. You can include a sanitized clipboard example and relevant log excerpts in a report. Fictional values can replace real names, email addresses, private text, server addresses, and file paths. Passwords, verification codes, access keys, and links containing tokens should be removed before posting. Preserving the original formatting, line breaks, and error codes helps reproduce the problem.
