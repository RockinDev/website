<style scoped>
.cta-card {
  border-radius: var(--border-radius);
  padding: var(--flex-gap);
  background-color: var(--callout-color);
  border: var(--decoration-line-thickness) solid var();
}

.cta-text {
  font-weight: 500;
  font-size: 1.2rem;
  text-align: center;
}
.illustration {
  height: 10rem;
  width: auto;
}
</style>

<template>
  <Divider />
  <div class="cta-card flex-col flex-gap flex-center">
    <img class="pos-relative illustration" src="/images/doggy.avif" />
    <span class="cta-text">{{ t('landing.contact.ctaText') }}</span>
    <Button
      small
      :text="t('landing.contact.title')"
      @click="router.push({ path: '/', hash: '#contact' })"
      expand
    />
  </div>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { useRouter } from 'vue-router'

const { t, locale } =  useI18n()
const router = useRouter()
</script>
