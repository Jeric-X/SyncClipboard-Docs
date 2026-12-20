<script setup>
import { computed } from 'vue'
import { useData, withBase } from 'vitepress'

const props = defineProps({
  name: { type: String, required: true },
  alt: { type: String, required: true },
  width: { type: Number, default: 1206 },
  height: { type: Number, default: 2622 }
})

const { lang, isDark } = useData()
const image = computed(() => {
  const locale = lang.value.startsWith('zh') ? 'zh' : 'en'
  const theme = isDark.value ? 'dark' : 'light'
  return withBase(`/images/mobile/${locale}-${theme}-${props.name}.webp`)
})
</script>

<template>
  <a class="mobile-shot" :href="image" data-no-router>
    <img :src="image" :alt="alt" :width="width" :height="height" loading="lazy">
  </a>
</template>

<style scoped>
.mobile-shot {
  display: block;
  max-width: 292px;
  margin: 24px auto;
}

.mobile-shot img {
  width: 100%;
  height: auto;
  border-radius: 12px;
  outline: 1px solid var(--vp-c-divider);
}

:global(.mobile-pair) {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  justify-content: center;
  margin: 24px 0;
}

.mobile-pair .mobile-shot {
  flex: 1 1 240px;
  margin: 0;
}
</style>
