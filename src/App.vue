<template>
  <div>
    <TheHeader />
    <main>
      <HeroSection />
      <IntroductionSection />
      <MovieGrid />
      <ContactSection />
    </main>
    <TheFooter />
  </div>
</template>

<script setup>
import TheHeader from './components/TheHeader.vue';
import HeroSection from './components/HeroSection.vue';
import IntroductionSection from './components/IntroductionSection.vue';
import MovieGrid from './components/MovieGrid.vue';
import ContactSection from './components/ContactSection.vue';
import TheFooter from './components/TheFooter.vue';
</script>

<style scoped>
main {
  min-height: 80vh; }
</style>
