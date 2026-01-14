<!-- NavigationOne.vue -->
<template>
  <nav class="navbar">
    <div class="container">
      <router-link to="/" class="logo">
        <span class="icon">🎮</span>
        <span class="text">GameGuide</span>
      </router-link>

      <div class="nav-links">
        <router-link to="/" class="nav-link">Главная</router-link>
        <router-link to="/research" class="nav-link">Анализ</router-link>
        <router-link to="/resources" class="nav-link">Ресурсы</router-link>
        <router-link to="/test" class="test-link">Тест</router-link>
      </div>

      <!-- Мобильное меню -->
      <button class="menu-btn" @click="toggleMenu">
        <span v-if="!menuOpen">☰</span>
        <span v-else>✕</span>
      </button>
    </div>

    <!-- Мобильное меню -->
    <div v-if="menuOpen" class="mobile-menu">
      <router-link to="/" @click="toggleMenu" class="mobile-link">Главная</router-link>
      <router-link to="/research" @click="toggleMenu" class="mobile-link">Анализ</router-link>
      <router-link to="/resources" @click="toggleMenu" class="mobile-link">Ресурсы</router-link>
      <router-link to="/test" @click="toggleMenu" class="mobile-test">Тест</router-link>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}
</script>

<style scoped>
.navbar {
  background: #0a0a1a;
  border-bottom: 1px solid #222244;
  padding: 1rem 1.5rem;
  position: sticky;
  top: 0;
  z-index: 100;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  font-weight: 700;
  font-size: 1.2rem;
}

.icon {
  font-size: 1.5rem;
}

.text {
  color: white;
}

.nav-links {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav-link {
  color: #aaaacc;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.2s;
}

.nav-link:hover {
  color: white;
}

.nav-link.router-link-active {
  color: #4a6fff;
}

.test-link {
  background: #4a6fff;
  color: white;
  padding: 0.5rem 1.2rem;
  border-radius: 20px;
  text-decoration: none;
  font-weight: 600;
}

.test-link:hover {
  background: #3a5fef;
}

.menu-btn {
  display: none;
  background: none;
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
  padding: 0.5rem;
}

.mobile-menu {
  display: none;
  background: #0a0a1a;
  padding: 1rem;
  border-top: 1px solid #222244;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  z-index: 99;
}

.mobile-link, .mobile-test {
  display: block;
  padding: 1rem;
  color: white;
  text-decoration: none;
  border-bottom: 1px solid #222244;
}

.mobile-test {
  background: #4a6fff;
  border-radius: 10px;
  margin-top: 1rem;
  text-align: center;
  border: none;
}

@media (max-width: 768px) {
  .nav-links {
    display: none;
  }
  
  .menu-btn {
    display: block;
  }
  
  .mobile-menu {
    display: block;
  }
}
</style>