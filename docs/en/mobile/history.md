<script setup>
import MobileScreenshot from '../../.vitepress/theme/MobileScreenshot.vue'
</script>

# History

<div class="mobile-pair">
  <MobileScreenshot name="history" alt="History with titled, tagged and starred entries and the filter and search toolbar below." />
  <MobileScreenshot name="record" alt="Museum visit details with actions to star, copy, share and edit the title and tags." />
</div>

## Custom categories

History supports custom categories based on content type or tags.

<div class="mobile-pair">
  <MobileScreenshot name="categories" alt="Custom categories with Reference below the built-in categories." />
  <MobileScreenshot name="category-editor" alt="The Reference category shows only links and files tagged Reference." />
</div>

## Sync history {#sync}

If you use the official SyncClipboard server, you can enable **History Sync** under “Settings → Sync and History”.

Short text entries sync automatically. You need to upload or download long text, images, and files manually.

## Automatic deletion

> [!IMPORTANT]
> Automatic deletion applies only to unsynced records on this device. Synced records follow the [server’s history retention settings](../server/#server-configuration).

Set **Max history items** under “Settings → Sync and History”. Starred records are always kept. You can also keep records with tags or titles.
