<template>
  <section class="hero">
    <img
        v-for="(img, idx) in images"
        :src="img"
        :key="idx"
        class="hero-slide"
        :class="{ active: idx === currentIndex }"
        alt="Hero Slide"
        draggable="false"
    />
  </section>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// Import your local images here (adjust names/locations as needed)
import batman from '@/assets/Batman.jpg'
import header from '@/assets/Header.jpg'
import spiderman from '@/assets/Spiderman.jpg'

const images = [batman, header, spiderman]
const currentIndex = ref(0)
let timer = null

const nextSlide = () => {
  currentIndex.value = (currentIndex.value + 1) % images.length
}

onMounted(() => {
  timer = setInterval(nextSlide, 4000) // Change slide every 4s
})
onBeforeUnmount(() => {
  clearInterval(timer)
})
</script>

<style scoped lang="scss">
:global(html), :global(body) {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.hero {
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw;
  width: 100vw;
  min-width: 100vw;
  max-width: 100vw;
  height: 90vh;
  overflow: hidden;
}

.hero-slide {
  position: absolute;
  inset: 0;
  width: 100vw;
  min-width: 100vw;
  max-width: 100vw;
  height: 100%;
  display: block;
  object-fit: cover;
  opacity: 0;
  pointer-events: none;
  z-index: 1;
  user-select: none;
  will-change: opacity;
  transition: opacity 1.2s cubic-bezier(0.55, 0, 0.1, 1);
}

.hero-slide.active {
  opacity: 1;
  z-index: 2;
  pointer-events: auto;
}

@media (max-width: 1024px) and (min-width: 768px) {
  .hero {
    height: 60vh;
  }
}
@media (max-width: 767px) {
  .hero {
    height: 70vh;
  }
}
</style>
