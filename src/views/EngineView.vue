<!-- EngineView.vue -->
<template>
  <div class="engine">
    <NavigationOne />
    
    <div class="engine-container">
      <router-link to="/" class="back">← Назад</router-link>
      
      <div v-if="engine" class="engine-content">
        <div class="engine-header">
          <div class="engine-icon">{{ engine.icon }}</div>
          <h1>{{ engine.name }}</h1>
          <p class="engine-sub">{{ engine.sub }}</p>
        </div>
        
        <div class="engine-info">
          <div class="info-block">
            <h3>Плюсы</h3>
            <ul>
              <li v-for="(pro, idx) in engine.pros" :key="idx">{{ pro }}</li>
            </ul>
          </div>
          
          <div class="info-block">
            <h3>Минусы</h3>
            <ul>
              <li v-for="(con, idx) in engine.cons" :key="idx">{{ con }}</li>
            </ul>
          </div>
          
          <div class="info-block">
            <h3>С чего начать</h3>
            <p>{{ engine.start }}</p>
            <a :href="engine.link" target="_blank" class="link-btn">
              Официальный сайт →
            </a>
          </div>
        </div>
      </div>
      
      <div v-else class="not-found">
        <h2>Движок не найден</h2>
        <router-link to="/" class="back">На главную</router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import NavigationOne from '@/components/NavigationOne.vue'

const route = useRoute()
const engine = ref(null)

const enginesData = {
  unity: {
    name: 'Unity',
    icon: '🎮',
    sub: 'Универсальный движок для 2D и 3D',
    pros: [
      'Большое сообщество и много уроков',
      'Хорош для мобильных игр',
      'C# — популярный язык',
      'Asset Store с готовыми ассетами'
    ],
    cons: [
      'Требует оплаты при успехе',
      'Может быть медленным для сложных 3D',
      'Не лучший выбор для AAA-графики'
    ],
    start: 'Начните с официальных туториалов Unity Learn. Сделайте простую 2D игру.',
    link: 'https://unity.com'
  },
  unreal: {
    name: 'Unreal Engine',
    icon: '🚀',
    sub: 'Для фотореалистичной графики',
    pros: [
      'Blueprint — программирование без кода',
      'Бесплатный до $1 млн дохода',
      'Лучшая графика из коробки',
      'Подходит для больших проектов'
    ],
    cons: [
      'Требует мощный компьютер',
      'Сложнее для новичков',
      'Большие размеры проектов',
      'C++ сложнее C#'
    ],
    start: 'Изучите Blueprint. Посмотрите туториалы от Epic Games.',
    link: 'https://unrealengine.com'
  },
  godot: {
    name: 'Godot',
    icon: '🌱',
    sub: 'Бесплатный открытый движок',
    pros: [
      'Полностью бесплатный навсегда',
      'Открытый исходный код',
      'Маленький и быстрый',
      'Отлично подходит для 2D'
    ],
    cons: [
      'Меньше материалов на русском',
      'Не для AAA-проектов',
      'Меньше готовых ассетов',
      'Сообщество меньше, чем у Unity'
    ],
    start: 'Прочтите документацию Godot. Создайте простую 2D игру за день.',
    link: 'https://godotengine.org'
  }
}

onMounted(() => {
  const id = route.params.id
  engine.value = enginesData[id] || null
})
</script>

<style scoped>
.engine {
  background: #0a0a1a;
  min-height: 100vh;
}

.engine-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.back {
  color: #666688;
  text-decoration: none;
  display: inline-block;
  margin-bottom: 2rem;
}

.engine-content {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 20px;
  padding: 2.5rem;
  border: 1px solid #222244;
}

.engine-header {
  text-align: center;
  margin-bottom: 3rem;
}

.engine-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.engine-header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.engine-sub {
  color: #aaaacc;
  font-size: 1.2rem;
}

.engine-info {
  display: grid;
  gap: 2rem;
}

.info-block {
  background: rgba(30, 30, 50, 0.6);
  border-radius: 16px;
  padding: 1.5rem;
  border: 1px solid #333355;
}

.info-block h3 {
  color: #4a6fff;
  margin-bottom: 1rem;
  font-size: 1.3rem;
}

.info-block ul {
  color: #ccccee;
  padding-left: 1.5rem;
}

.info-block li {
  margin-bottom: 0.5rem;
}

.info-block p {
  color: #ccccee;
  margin-bottom: 1.5rem;
  line-height: 1.5;
}

.link-btn {
  display: inline-block;
  background: #4a6fff;
  color: white;
  padding: 0.8rem 1.5rem;
  border-radius: 30px;
  text-decoration: none;
  font-weight: 600;
}

.link-btn:hover {
  background: #3a5fef;
}

.not-found {
  text-align: center;
  padding: 4rem 2rem;
}

.not-found h2 {
  margin-bottom: 2rem;
}

@media (max-width: 768px) {
  .engine-container {
    padding: 1rem;
  }
  
  .engine-content {
    padding: 1.5rem;
  }
  
  .engine-header h1 {
    font-size: 2rem;
  }
}
</style>