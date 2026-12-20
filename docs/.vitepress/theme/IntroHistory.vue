<script setup>
import { computed } from 'vue'
import { useData } from 'vitepress'

defineProps({
  alt: { type: String, required: true }
})

const images = import.meta.glob('../../../assets/screenshots/intro/*.png', {
  eager: true,
  import: 'default'
})

const { lang, isDark } = useData()
const image = computed(() => {
  const locale = lang.value.startsWith('zh') ? 'zh' : 'en'
  const theme = isDark.value ? 'dark' : 'light'
  return images[`../../../assets/screenshots/intro/${locale}-${theme}.png`]
})
</script>

<template>
  <a class="intro-history" :href="image" data-no-router>
    <img :src="image" :alt="alt" width="1920" height="1440">
  </a>
</template>

<style scoped>
.intro-history {
  display: block;
  /* Compensate for the transparent margins around the exported screenshot. */
  margin: 0 -4% -2%;
  cursor: zoom-in;
}

.intro-history img {
  width: 100%;
  height: auto;
}
</style>
