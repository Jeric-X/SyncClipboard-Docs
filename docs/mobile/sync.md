<script setup>
import MobileScreenshot from '../.vitepress/theme/MobileScreenshot.vue'
</script>

# 自动同步

## 前台同步

应用回到前台时，会自动读取本地和远程剪贴板的内容。

启用自动同步后，如果只有一端的内容发生变化，应用会将新内容同步到另一端。

如果两端的内容都有变化，则按设置中的「冲突处理方式」执行（本地优先、远端优先或不处理）。

<div class="mobile-pair">
  <MobileScreenshot name="home" alt="首页上方是远程的看展安排，右下角是「复制」按钮。下方是本地的购物清单，右下角是「上传」按钮。" />
  <MobileScreenshot name="sync" alt="同步和历史记录设置中，自动同步已开启，等待时间为 1 秒，冲突处理方式为不处理。" />
</div>

## Android 后台同步 {#android-background}

在「设置 → 后台任务」中打开「启用后台任务」，按需开启「后台下载远程剪贴板」和「后台上传本地剪贴板」。

<img class="mobile-crop" src="/images/mobile/android-background.webp" width="340" alt="后台任务、后台下载、后台上传和通过 Shizuku 读取剪贴板均已开启，悬浮窗读取已关闭。">

### 后台读取剪贴板

Android 10 及以上版本需要通过以下任一方式读取剪贴板才能在后台上传。只开启后台下载时无需设置。

- **Shizuku（无需 Root）**
  1. 打开 **Shizuku App**，按[官方指南](https://shizuku.rikka.app/zh-hans/guide/setup/)启动服务。非 Root 设备重启后需要重新启动服务。
  2. 打开 **SyncClipboard**，进入「设置 → 后台任务」，开启「通过 Shizuku 读取剪贴板」。
  3. 如果出现 **Shizuku** 授权弹窗，允许 SyncClipboard 使用 Shizuku，然后回到 **SyncClipboard** 再次开启该开关。

- **悬浮窗**：启用后，输入法将无法弹出，仅适用于无需输入文字的场景。

### 后台任务保障

在「设置 → 权限管理」中开启「忽略电池优化」，可减少系统省电策略对后台同步的影响。

在「后台任务」中可以开启「悬浮窗保活」，也可以通过常驻通知、Shizuku 或快捷操作磁贴恢复后台任务。

<div class="mobile-crop-pair">
  <a href="/images/mobile/android-permissions.webp" data-no-router><img src="/images/mobile/android-permissions.webp" width="1272" height="1978" alt="权限管理列表最下方的「忽略电池优化」已开启。"></a>
  <a href="/images/mobile/android-recovery.webp" data-no-router><img src="/images/mobile/android-recovery.webp" width="1272" height="1622" alt="运行保障和自动恢复设置，显示常驻通知、悬浮窗保活和三种恢复方式。"></a>
</div>
