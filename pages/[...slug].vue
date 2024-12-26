<template>
  <ContentDoc v-slot="{ doc }" :head="false">
    <h1 class="text-gradient">{{ doc.title }}</h1>
    <ContentRenderer :value="doc" />
  </ContentDoc>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue';
import { useI18n } from 'vue-i18n'
import { useRoute } from 'vue-router';
import { definePageMeta, useAsyncData, queryContent, useHead } from '#imports'

definePageMeta({ layout: 'default' })

const { t } =  useI18n()
const route = useRoute()

onMounted(async() => {
  const { data: page } = await useAsyncData('my-page', queryContent(route.fullPath).findOne)
  const title = computed(() => `${page.value?.title} | ${t('company.name')}`)

  useHead({
    title: title.value,
    meta: [
      { name: 'description', content: page.value?.description },
      { property: 'og:title', content: title.value },
      { property: 'og:description', content: page.value?.description },

      // { property: 'og:image', content: `${config.public.APP_BASE_URL}/opengraph-banner.jpg` },
      // { property: 'og:image:type', content: 'image/jpeg' },
      // { property: 'og:image:width', content: '1200' },
      // { property: 'og:image:height', content: '630' }
    ]
  })
})
</script>
