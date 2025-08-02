<template>
  <header class="header">
    <img src="../assets/Logo.svg" alt="Amadeus Hotels" class="logo" />
    <nav :class="{ open: isMenuOpen }">
      <ul>
        <li v-for="item in menuItems" :key="item">
          <a href="#">{{ item }}</a>
        </li>
      </ul>
      <button class="hamburger" @click="toggleMenu" aria-label="Open menu">
        <span />
        <span />
        <span />
      </button>
    </nav>
  </header>
</template>

<script setup>
import { ref } from 'vue';
const isMenuOpen = ref(false);
const menuItems = [
  'HOME',
  'MOVIE LIBRARY',
  'SCHEDULE',
  'OUR SCREENS',
  'LOCATION & CONTACT'
];
function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value;
}
</script>

<style scoped lang="scss">
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 5vw;
  background: $secondary-color;
  .logo { height: 36px; }

  nav {
    ul {
      display: flex;
      gap: 2em;
      list-style: none; padding: 0; margin: 0;
      li a { font-weight: 600; position: relative; }
      li a:hover {
        color: $accent-color;
      }
    }
    .hamburger {
      display: none;
      flex-direction: column;
      gap: 5px;
      background: none;
      border: none;
      span { width: 28px; height: 3px; background: $primary-color; display: block; }
    }
  }
}

@media (max-width: $breakpoint-tablet) {
  nav ul { display: none; }
  nav.open ul {
    display: flex;
    flex-direction: column;
    position: absolute;
    right: 0; top: 70px; background: $secondary-color;
    padding: 1em 2em;
    box-shadow: 0 2px 8px rgba(50,50,50,0.06);
  }
  .hamburger { display: flex !important; }
}
</style>
