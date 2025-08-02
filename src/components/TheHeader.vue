<template>
  <header class="header">
    <img src="../assets/Logo.svg" alt="Amadeus Hotels" class="logo" />

    <nav class="main-nav" v-if="!sidebarOpen && !isMobile && !isTablet">
      <ul>
        <li v-for="item in menuItems" :key="item" class="nav-item">
          <a v-if="item !== 'MOVIE LIBRARY'" href="#">{{ item }}</a>
          <span v-else class="menu-library">{{ item }}</span>
        </li>
      </ul>
    </nav>

    <nav class="main-nav tablet-nav" v-if="!sidebarOpen && isTablet">
      <ul>
        <li v-for="item in tabletMenuItems" :key="item" class="nav-item">
          <a v-if="item !== 'MOVIE LIBRARY'" href="#">{{ item }}</a>
          <span v-else class="menu-library">{{ item }}</span>
        </li>
      </ul>
    </nav>

    <button
        class="hamburger"
        v-if="!sidebarOpen && (isMobile || isTablet)"
        @click="toggleSidebar"
        aria-label="Toggle menu"
        type="button"
    >
      <span></span>
      <span></span>
      <span></span>
    </button>

    <!-- Sidebar overlay -->
    <div v-if="sidebarOpen" class="sidebar-overlay" @click="closeSidebar"></div>

    <aside v-if="sidebarOpen && isMobile" class="sidebar mobile-sidebar">
      <div class="sidebar-header">
        <button class="close-btn" @click="closeSidebar" aria-label="Close sidebar">&times;</button>
      </div>
      <ul class="sidebar-menu mobile-menu">
        <li v-for="item in menuItems" :key="item">
          <a href="#" @click="closeSidebar">{{ item }}</a>
        </li>
        <li><a href="#gallery" @click="closeSidebar">GALLERY</a></li>
      </ul>
    </aside>

    <aside v-if="sidebarOpen && isTablet" class="sidebar tablet-sidebar">
      <div class="sidebar-header">
        <button class="close-btn" @click="closeSidebar" aria-label="Close sidebar">&times;</button>
      </div>
      <ul class="sidebar-menu tablet-menu">
        <li><a href="#location-contact" @click="closeSidebar">LOCATION & CONTACT</a></li>
        <li><a href="#gallery" @click="closeSidebar">GALLERY</a></li>
      </ul>
    </aside>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const menuItems = [
  'HOME',
  'OUR SCREENS',
  'SCHEDULE',
  'MOVIE LIBRARY',
  'LOCATION & CONTACT'
];

const tabletMenuItems = [
  'HOME',
  'OUR SCREENS',
  'SCHEDULE',
  'MOVIE LIBRARY'
];

const sidebarOpen = ref(false);
const isMobile = ref(false);
const isTablet = ref(false);

function toggleSidebar() {
  sidebarOpen.value = !sidebarOpen.value;
}

function closeSidebar() {
  sidebarOpen.value = false;
}

function updateScreenSize() {
  const width = window.innerWidth;
  isMobile.value = width <= 768;
  isTablet.value = width > 768 && width <= 1024;
}

onMounted(() => {
  updateScreenSize();
  window.addEventListener('resize', updateScreenSize);
});

onUnmounted(() => {
  window.removeEventListener('resize', updateScreenSize);
});
</script>

<style scoped lang="scss">
@import "@/styles/variables";

.header {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 5vw;
  background: $secondary-color;
  z-index: 1000;

  .logo {
    height: 36px;
  }

  .main-nav {
    ul {
      display: flex;
      gap: 2em;
      list-style: none;
      padding: 0;
      margin: 0;

      .nav-item {
        position: relative;

        a,
        span.menu-library {
          font-weight: 600;
          cursor: pointer;
          display: flex;
          align-items: center;
          gap: 0.3em;
          color: $primary-color;
          text-decoration: none;
          transition: color 0.3s ease;

          &:hover {
            color: $accent-color;
          }
        }

        span.menu-library {
          cursor: default;
        }
      }
    }
  }

  .tablet-nav {
    ul {
      gap: 1.5em; // Slightly reduced gap for tablet
    }
  }

  .hamburger {
    display: none;
    flex-direction: column;
    gap: 5px;
    background: none;
    border: none;
    cursor: pointer;

    span {
      width: 28px;
      height: 3px;
      background: $primary-color;
      display: block;
      border-radius: 2px;
      transition: background-color 0.3s ease;
    }

    &:hover span {
      background: $accent-color;
    }
  }
}

.sidebar-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1100;
}

.sidebar {
  position: fixed;
  top: 0;
  height: 100vh;
  background-color: $secondary-color;
  padding: 20px;
  z-index: 1200;
  display: flex;
  flex-direction: column;

  .sidebar-header {
    display: flex;
    justify-content: flex-end;
    margin-bottom: 30px;

    .close-btn {
      background: #000;
      border: none;
      font-size: 2.6rem;
      color: #fff;
      cursor: pointer;
      outline-offset: 3px;
      font-weight: 900;
      padding: 0;
      width: 38px;
      height: 38px;
      border-radius: 6px;
      line-height: 0.85;
      user-select: none;
      transition: background-color 0.3s ease;

      &:hover {
        background-color: $accent-color;
      }
    }
  }

  .sidebar-menu {
    list-style: none;
    padding: 0;
    margin: 0;

    li {
      margin-bottom: 20px;

      a {
        text-decoration: none;
        font-weight: 700;
        font-size: 1.14rem;
        color: $primary-color;
        transition: color 0.3s ease;

        &:hover {
          color: $accent-color;
        }
      }
    }
  }
}

.mobile-sidebar {
  right: 0;
  width: 30vw;
  box-shadow: -4px 0 12px rgba(0, 0, 0, 0.12);
  animation: slideInFromRight 0.3s ease forwards;

  .sidebar-header {
    margin-bottom: 40px;
  }

  .mobile-menu {
    li {
      margin-bottom: 40px;

      a {
        font-size: 1.2rem;
        font-weight: 700;
      }
    }
  }
}

.tablet-sidebar {
  right: 0;
  width: 40vw;
  box-shadow: -4px 0 12px rgba(0, 0, 0, 0.12);
  animation: slideInFromRight 0.3s ease forwards;

  .tablet-menu {
    li {
      margin-bottom: 40px;

      a {
        font-size: 1.1rem;
        font-weight: 700;
      }
    }
  }
}

@media (max-width: 1024px) {
  .hamburger {
    display: flex !important;
  }
}

@media (min-width: 1040px) {
  .hamburger {
    display: none !important;
  }
}

@keyframes slideInFromRight {
  from {
    transform: translateX(100%);
  }
  to {
    transform: translateX(0);
  }
}
</style>
