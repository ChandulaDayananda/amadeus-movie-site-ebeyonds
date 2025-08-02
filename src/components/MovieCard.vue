<template>
  <div class="movie-card">
    <button class="close" @click="$emit('remove-movie', movie.id)" aria-label="Remove movie">
      &times;
    </button>
    <img :src="movie.image ? movie.image.medium : ''" :alt="movie.name" />
    <h3>{{ movie.name }}</h3>
    <p v-html="summary" />
  </div>
</template>

<script setup>
import { computed, defineProps } from 'vue';
const props = defineProps({ movie: Object });
const summary = computed(() => {
  const div = document.createElement('div');
  div.innerHTML = props.movie.summary || '';
  return div.textContent.length > 90 ? div.textContent.slice(0, 87) + '…' : div.textContent;
});
</script>

<style scoped lang="scss">
@import '@/styles/variables';

.movie-card {
  position: relative;
  width: 355px;
  min-height: 550px;
  background: #232935;
  border-radius: 20px;
  box-shadow: 0 4px 30px rgba(17,24,39,0.27);
  padding: 33px 18px 24px 18px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  text-align: left;
  transition: transform 0.27s cubic-bezier(.51,.3,.42,1.15), box-shadow 0.22s;

  &:hover {
    transform: translateY(-5px) scale(1.032);
    box-shadow: 0 10px 42px 0 #0171eb32;
  }

  img {
    width: 100%;
    min-height: 380px;
    max-height: 450px;
    border-radius: 11px;
    object-fit: cover;
    margin-bottom: 16px;
    background: #181d1d;
    box-shadow: 0 2px 14px rgba(0,0,0,0.22);
  }

  h3 {
    font-size: 1.41rem;
    color: #fff;
    font-weight: 700;
    margin: 0 0 8px 0;
    line-height: 1.24;
    letter-spacing: 0.6px;
  }

  p {
    font-size: 1.08rem;
    color: #bdbdbd;
    margin: 0 0 0 0;
    line-height: 1.48;
    font-weight: 400;
    word-break: break-word;
  }

  .close {
    position: absolute;
    right: 15px;
    top: 15px;
    width: 38px;
    height: 38px;
    background: #10141b;
    border: none;
    border-radius: 6px;
    box-shadow: 0 2px 8px #0003;
    color: #fff;
    font-size: 2rem;
    line-height: 1;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.24s, color 0.18s, box-shadow 0.22s;
    z-index: 5;

    &:hover {
      background: #0171eb;
      color: #fff;
      box-shadow: 0 4px 20px #0171eb33;
    }
  }
}

@media (max-width: 1024px) {
  .movie-card {
    width: 96vw;
    max-width: 370px;
    min-height: 550px;
    padding: 20px 12px 19px 12px;

    img {
      min-height: 380px;
      max-height: 450px;
    }
  }
}
</style>
