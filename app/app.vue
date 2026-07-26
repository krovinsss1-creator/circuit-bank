<template>
  <div class="page">
    <AppHeader />
    <HeroSection />
    <CashbackSection />
    <InternationalSection />
    <SecuritySection />
    <AppFooter />
  </div>
</template>

<script setup lang="ts">
import AppHeader from '~/components/AppHeader.vue'
import HeroSection from '~/components/HeroSection.vue'
import CashbackSection from '~/components/CashbackSection.vue'
import InternationalSection from '~/components/InternationalSection.vue'
import SecuritySection from '~/components/SecuritySection.vue'
import AppFooter from '~/components/AppFooter.vue'
</script>

<style lang="scss">
.page {
  max-width: $page-width;
  margin: 0 auto;
  position: relative;
}
</style>
