<template>
  <div class="about-page">
    <AboutSection />
    <QuoteSection />
  </div>
</template>

<script setup>
useSiteSeo({
  title: 'Обо мне — Ульяна, FullStack-разработчица | sikinski.dev',
  description: 'FullStack-разработчица: путь в программировании, опыт и подход к работе.',
  path: '/about',
  type: 'profile'
})
</script>

<style lang="sass" scoped>
.about-page
  padding-top: var(--header-height)
</style>
