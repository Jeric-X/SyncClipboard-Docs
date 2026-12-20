<script setup>
import MobileScreenshot from '../.vitepress/theme/MobileScreenshot.vue'
</script>

# 历史记录

<div class="mobile-pair">
  <MobileScreenshot name="history" alt="历史列表中有带标题、标签和收藏星标的文字与链接，底部为筛选和搜索工具栏。" />
  <MobileScreenshot name="record" alt="周末看展的记录详情中有收藏、复制、分享、标题和标签。" />
</div>

## 自定义分类

历史记录支持基于类型或标签的自定义分类。

<div class="mobile-pair">
  <MobileScreenshot name="categories" alt="自定义分类列表，内置分类下方是「资料」。" />
  <MobileScreenshot name="category-editor" alt="「资料」分类只显示带有「资料」标签的链接和文件。" />
</div>

## 同步历史记录 {#sync}

使用 SyncClipboard 官方服务器时，可在「设置 → 同步和历史记录」中开启「历史记录同步」。

短文本会自动同步，长文本、图片和文件需手动触发上传或下载。

## 自动删除

> [!IMPORTANT]
> 自动删除只作用于本机未同步的记录。已同步的记录遵循[同步服务器的历史记录清理设置](../server/#服务器配置)。

在「设置 → 同步和历史记录」中可以设置最大保留条数。收藏的记录会保留，也可以选择保留带标签或标题的记录。
