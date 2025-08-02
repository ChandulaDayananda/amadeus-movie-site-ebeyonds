<template>
  <section class="movie-grid">
    <div class="grid-header">
      <h2>Collect your favourites</h2>
      <div class="search-wrap">
        <span class="search-icon">
          <!-- Inline SVG lens (no external icon dependency needed) -->
          <svg width="18" height="18" fill="none" viewBox="0 0 18 18" aria-hidden="true">
            <circle cx="8" cy="8" r="7" stroke="#bdbdbd" stroke-width="2" />
            <line x1="13" y1="13" x2="17" y2="17" stroke="#bdbdbd" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </span>
        <input
            v-model="searchQuery"
            type="text"
            placeholder="Search title and add to grid"
            @input="handleSearch"
        />
      </div>
    </div>
    <div class="movies">
      <MovieCard
          v-for="movie in movies"
          :key="movie.id"
          :movie="movie"
          @remove-movie="removeMovie"
      />
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import MovieCard from './MovieCard.vue';

const movies = ref([]);
const searchQuery = ref('');

onMounted(async () => {
  const res = await fetch('https://api.tvmaze.com/shows');
  const data = await res.json();
  movies.value = data.slice(0, 3);
});
async function handleSearch() {
  if (searchQuery.value.trim().length < 2) return;
  const res = await fetch(`https://api.tvmaze.com/search/shows?q=${encodeURIComponent(searchQuery.value)}`);
  const data = await res.json();
  for (let result of data) {
    if (!movies.value.find(m => m.id === result.show.id)) {
      movies.value.push(result.show);
    }
  }
}
function removeMovie(id) {
  movies.value = movies.value.filter(m => m.id !== id);
}
</script>

<style scoped lang="scss">
@import '@/styles/variables';

.movie-grid {
  background: #181d23;
  padding: 46px 0 56px 0;
  width: 100vw;
  margin-left: calc(-50vw + 50%);
}

.grid-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 1280px;
  margin: 0 auto 32px auto;
  padding: 0 4vw;
  h2 {
    color: #fff;
    font-size: 2rem;
    font-weight: 700;
    margin: 0;
    letter-spacing: 0.5px;
  }
  .search-wrap {
    display: flex;
    align-items: center;
    background: #232935;
    padding: 0 0 0 16px;
    box-shadow: 0 1px 12px rgba(30,30,40,0.09);
    .search-icon {
      display: flex;
      align-items: center;
      margin-right: 9px;
    }
    input {
      background: transparent;
      border: none;
      outline: none;
      color: #fff;
      width: 220px;
      padding: 13px 18px 13px 0;
      font-size: 1.09rem;
      border-radius: 0 24px 24px 0;
      &::placeholder { color: #a1a1a8; font-size: 1rem; opacity: 1; }
    }
  }
}

.movies {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 4vw;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 48px;
}

@media (max-width: 1200px) {
  .movies { gap: 32px; }
  .grid-header { h2 { font-size: 1.7rem; } }
}
@media (max-width: 900px) {
  .movies { gap: 25px; }
  .grid-header { flex-direction: column; align-items: flex-start; gap: 18px;}
}
@media (max-width: 767px) {
  .movie-grid { padding: 22px 0; }
  .grid-header { h2 {font-size: 1.13rem;} }
  .movies { flex-direction: column; align-items: center; gap: 16px;}
}
</style>
