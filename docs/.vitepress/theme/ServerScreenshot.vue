<script setup>
import { computed } from 'vue'
import { useData, withBase } from 'vitepress'

const props = defineProps({
  name: { type: String, required: true },
  alt: { type: String, required: true },
  width: { type: Number, default: 906 },
  height: { type: Number, required: true }
})

const { lang, isDark } = useData()
const image = computed(() => {
  const locale = lang.value.startsWith('zh') ? 'zh' : 'en'
  const theme = isDark.value ? 'dark' : 'light'
  return withBase(`/images/server/${locale}-${theme}-${props.name}.webp`)
})
</script>

<template>
  <a class="server-shot" :href="image" data-no-router target="_blank" rel="noopener">
    <img :src="image" :alt="alt" :width="width" :height="height" loading="lazy">
  </a>
</template>

<style scoped>
.server-shot {
  display: block;
  margin: 20px auto;
  width: fit-content;
  max-width: 100%;
  cursor: zoom-in;
}

.server-shot img {
  height: auto;
  border-radius: 10px;
  outline: 1px solid var(--vp-c-divider);
}
</style>
