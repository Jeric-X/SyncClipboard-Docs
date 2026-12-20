<script setup>
import MobileScreenshot from '../.vitepress/theme/MobileScreenshot.vue'
</script>

# 手动同步

## 从其他应用分享

在其他应用的分享菜单中选择 SyncClipboard，即可上传选中的内容。

<MobileScreenshot name="share" alt="在系统相册中选中一张瀑布照片，分享菜单第二个应用是 SyncClipboard。" />

## 桌面小组件

在系统小组件列表中搜索 SyncClipboard，添加「上传」「下载」或「上传与下载」。

在「设置 → 桌面小组件」中可以更改样式。

<MobileScreenshot name="widgets" alt="桌面小组件样式页，上方预览单个上传和下载按钮，下方可选不同的双按钮样式。" />

## 应用图标快捷菜单

长按应用图标，选择「快捷上传」或「快捷下载」。

<MobileScreenshot name="app-menu" :width="860" :height="1092" alt="长按 SyncClipboard 图标后的快捷菜单，前两项是「快捷上传」和「快捷下载」。" />

## URL 调用 {#url}

| 操作 | URL |
| --- | --- |
| 上传本地剪贴板 | `syncclipboard://quick-upload` |
| 下载远程剪贴板 | `syncclipboard://quick-download` |

## Android 选中文字上传

选中文字，在弹出的菜单中点「上传」。

<img class="mobile-crop" src="/images/mobile/android-selection.webp" width="340" alt="选中 SyncClipboard 后，展开更多菜单可以看到「上传」。">

## Android 快捷磁贴

下拉打开系统快捷设置，点「编辑」，添加「上传剪贴板」或「下载剪贴板」磁贴。

<img class="mobile-crop" src="/images/mobile/android-tiles.webp" width="340" alt="快捷设置中的「下载剪贴板」和「上传剪贴板」磁贴。">

## Android 桌面快捷方式

在「设置 → 快捷操作」中点「添加」，将上传或下载快捷方式放到桌面。

<img class="mobile-crop" src="/images/mobile/android-shortcuts.webp" width="340" alt="下载和上传快捷方式右侧各有一个「添加」按钮。">
