<template>
  <div class="engine-page">
    <NavigationOne />
    
    <div class="engine-wrapper">
      <router-link to="/" class="back-link">
        ← На главную
      </router-link>
      
      <div v-if="loading" class="engine-loading">
        <div class="loading-spinner"></div>
        <p>Загружаем информацию о движке...</p>
      </div>
      
      <div v-else-if="currentEngine" class="engine-details">
        <div class="engine-hero" :class="`hero-${engineId}`">
          <div class="engine-icon-big">{{ currentEngine.icon }}</div>
          <div class="engine-title-block">
            <h1>{{ currentEngine.name }}</h1>
            <p class="engine-subtitle">{{ currentEngine.description }}</p>
            <div class="engine-meta">
              <span class="engine-license">{{ currentEngine.license }}</span>
              <span class="engine-language">{{ currentEngine.language }}</span>
            </div>
          </div>
        </div>
        
        <div class="engine-content-grid">
          <div class="engine-left">
            <div class="engine-section strengths-section">
              <h3><span class="section-icon">✨</span> Сильные стороны</h3>
              <ul class="strengths-list">
                <li v-for="(strength, idx) in currentEngine.strengths" :key="idx">
                  <span class="strength-bullet"></span>
                  {{ strength }}
                </li>
              </ul>
            </div>
            
            <div class="engine-section start-section" v-if="currentEngine.gettingStarted">
              <h3><span class="section-icon">🚀</span> С чего начать</h3>
              <p>{{ currentEngine.gettingStarted.text }}</p>
              <div class="start-links">
                <a 
                  v-for="link in currentEngine.gettingStarted.links" 
                  :key="link.url"
                  :href="link.url" 
                  target="_blank"
                  class="start-link"
                >
                  {{ link.text }}
                </a>
              </div>
            </div>
          </div>
          
          <div class="engine-right">
            <div class="engine-section considerations-section">
              <h3><span class="section-icon">⚠️</span> Что учитывать</h3>
              <div class="considerations">
                <div 
                  v-for="(consideration, idx) in currentEngine.considerations" 
                  :key="idx"
                  class="consideration-item"
                >
                  <div class="consideration-title">{{ consideration.title }}</div>
                  <p>{{ consideration.description }}</p>
                </div>
              </div>
            </div>
            
            <div class="engine-section stats-section" v-if="currentEngine.stats">
              <h3><span class="section-icon">📊</span> Цифры</h3>
              <div class="stats-grid">
                <div class="stat-item" v-for="stat in currentEngine.stats" :key="stat.label">
                  <div class="stat-value">{{ stat.value }}</div>
                  <div class="stat-label">{{ stat.label }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <div class="engine-actions">
          <router-link :to="`/test`" class="action-btn test-btn">
            🎯 Пройти тест заново
          </router-link>
          <router-link to="/resources" class="action-btn resources-btn">
            📚 Ресурсы для изучения
          </router-link>
          <a 
            :href="currentEngine.officialSite" 
            target="_blank"
            class="action-btn official-btn"
          >
            {{ currentEngine.officialSiteText || 'Официальный сайт' }}
          </a>
        </div>
      </div>
      
      <div v-else class="engine-not-found">
        <h2>🤔 Движок не найден</h2>
        <p>Возможно, этой страницы больше нет или вы перешли по неправильной ссылке.</p>
        <router-link to="/" class="back-link">
          ← Вернуться на главную
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import NavigationOne from '@/components/NavigationOne.vue'

const route = useRoute()
const loading = ref(true)
const engineId = computed(() => route.params.id)

const enginesData = {
  unity: {
    name: 'Unity',
    icon: '🎮',
    description: 'Универсальный инструмент для 2D и 3D игр. Доминирует на мобильном рынке.',
    license: 'Бесплатный до $100k/год',
    language: 'C#',
    officialSite: 'https://unity.com',
    officialSiteText: 'Unity.com',
    
    strengths: [
      'Огромное сообщество и тысячи уроков',
      'Лучший выбор для мобильных игр (более 50% рынка)',
      'Asset Store с готовыми ассетами',
      'Отличная кроссплатформенность',
      'Подходит для AR/VR проектов'
    ],
    
    gettingStarted: {
      text: 'Начните с курса "Junior Programmer" на Unity Learn. Он бесплатен и даёт хорошую базу.',
      links: [
        { text: 'Unity Learn (бесплатно)', url: 'https://learn.unity.com' },
        { text: 'Документация', url: 'https://docs.unity3d.com' },
        { text: 'Скачать Unity Hub', url: 'https://unity.com/download' }
      ]
    },
    
    considerations: [
      {
        title: 'Цена после успеха',
        description: 'При доходе более $100k в год нужно покупать подписку.'
      },
      {
        title: 'Производительность',
        description: 'Для сложных 3D проектов может потребоваться оптимизация.'
      },
      {
        title: 'Выбор версии',
        description: 'Есть LTS (стабильная) и Tech Stream (новые фичи) версии.'
      }
    ],
    
    stats: [
      { value: '5M+', label: 'Разработчиков' },
      { value: '50%+', label: 'Мобильных игр' },
      { value: '2017', label: 'Первый релиз' }
    ]
  },
  
  unreal: {
    name: 'Unreal Engine',
    icon: '🚀',
    description: 'Мощный движок для AAA-проектов с фотореалистичной графикой.',
    license: 'Бесплатный до $1M дохода',
    language: 'C++ / Blueprint',
    officialSite: 'https://unrealengine.com',
    officialSiteText: 'UnrealEngine.com',
    
    features: {
      blueprint: 'Визуальное программирование без кода',
      graphics: 'Высококачественная графика из коробки',
      marketplace: 'Бесплатные ассеты каждый месяц',
      multiplayer: 'Встроенная поддержка мультиплеера'
    },
    
    gettingStarted: {
      text: 'Освойте Blueprint - это позволит делать игры без знания C++. Затем переходите к изучению C++ для оптимизации.',
      links: [
        { text: 'Unreal Learning', url: 'https://dev.epicgames.com/community/learning' },
        { text: 'Документация UE5', url: 'https://docs.unrealengine.com' }
      ]
    },
    
 
    challenges: [
      'Требует мощный компьютер (особенно для навникации)',
      'Долгая компиляция шейдеров',
      'Большой размер проектов (десятки ГБ)',
      'Сложная кривая обучения для полного понимания'
    ],
    
    numbers: {
      developers: '7M+ разработчиков',
      released: '1998 год первый релиз',
      royalty: '5% после $1M дохода'
    }
  },
  
  godot: {
    name: 'Godot',
    icon: '🌱',
    description: 'Полностью бесплатный и открытый движок. Идеален для 2D и обучения.',
    license: 'MIT (полностью бесплатно)',
    language: 'GDScript / C#',
    officialSite: 'https://godotengine.org',
    
    advantages: [
      'Весит всего 60 МБ, работает на слабых ПК',
      'Полностью открытый исходный код',
      'Отличная документация на русском',
      'Быстрая компиляция и запуск'
    ],
    
    learningPath: {
      firstSteps: 'Начните с официальной документации - там есть пошаговые руководства.',
      bestFor: 'Идеально подходит для 2D игр, пиксель-арта и прототипов.',
      community: 'Активное русскоязычное сообщество в Telegram'
    },
   
    thingsToKnow: [
      'Меньше готовых ассетов, чем у Unity',
      '3D возможности развиваются, но ещё не догнали конкурентов',
      'GDScript похож на Python, но специфичен для Godot'
    ],
    
    quickStats: [
      '2014 - первый релиз',
      'Полностью бесплатен',
      'Поддержка C# с Godot 4'
    ]
  }
}

const currentEngine = computed(() => {
  const data = enginesData[engineId.value]
  if (!data) return null
  
  return {
    ...data,
    strengths: data.strengths || data.advantages || Object.values(data.features || {}),
    considerations: data.considerations || 
                   (data.challenges ? data.challenges.map(c => ({ title: 'Сложность', description: c })) : []) ||
                   (data.thingsToKnow ? data.thingsToKnow.map(t => ({ title: 'Важно знать', description: t })) : []),
    stats: data.stats || 
           (data.numbers ? Object.values(data.numbers).map((value, idx) => ({ 
             value, 
             label: ['Разработчиков', 'Первый релиз', 'Роялти'][idx] || 'Статистика'
           })) : []) ||
           (data.quickStats ? data.quickStats.map((value, idx) => ({ 
             value, 
             label: ['Год релиза', 'Лицензия', 'Особенность'][idx] || 'Инфо'
           })) : [])
  }
})

onMounted(() => {
  setTimeout(() => {
    loading.value = false
    if (navigator.userAgent.includes('Firefox')) {
      document.querySelectorAll('.engine-section').forEach(el => {
        el.style.transform = 'translateZ(0)'
      })
    }
  }, 500)
})
</script>

<style scoped>
.engine-page {
  background: #0a0a1a;
  min-height: 100vh;
  color: white;
}

.engine-wrapper {
  max-width: 1100px;
  margin: 0 auto;
  padding: 1.5rem;
}

.back-link {
  color: #666688;
  text-decoration: none;
  display: inline-block;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
  transition: color 0.2s;
}

.back-link:hover {
  color: #4a6fff;
}

.engine-loading {
  text-align: center;
  padding: 4rem 2rem;
}

.loading-spinner {
  width: 50px;
  height: 50px;
  border: 3px solid rgba(74, 111, 255, 0.3);
  border-top-color: #4a6fff;
  border-radius: 50%;
  margin: 0 auto 1.5rem;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.engine-hero {
  background: linear-gradient(135deg, #1a1a3a, #2a2a5a);
  border-radius: 20px;
  padding: 2.5rem;
  margin-bottom: 2.5rem;
  display: flex;
  align-items: center;
  gap: 2.5rem;
  position: relative;
  overflow: hidden;
}

.hero-unreal {
  background: linear-gradient(135deg, #0a0a1a, #1a1a3a);
}

.hero-godot {
  background: linear-gradient(135deg, #1a3a1a, #2a5a2a);
}

.engine-icon-big {
  font-size: 5rem;
  flex-shrink: 0;
  width: 120px;
  height: 120px;
  background: rgba(0, 0, 0, 0.3);
  border-radius: 25px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.engine-title-block h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.engine-subtitle {
  color: #ccccee;
  font-size: 1.2rem;
  margin-bottom: 1.2rem;
  line-height: 1.4;
}

.engine-meta {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.engine-license, .engine-language {
  background: rgba(255, 255, 255, 0.1);
  padding: 0.4rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
}

.engine-content-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  margin-bottom: 3rem;
}

@media (max-width: 900px) {
  .engine-content-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}

.engine-section {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 16px;
  padding: 1.8rem;
  border: 1px solid #222244;
  margin-bottom: 1.5rem;
}

.engine-section:last-child {
  margin-bottom: 0;
}

.engine-section h3 {
  color: #4a6fff;
  margin-bottom: 1.2rem;
  font-size: 1.3rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.section-icon {
  font-size: 1.4rem;
}

.strengths-list {
  list-style: none;
  padding: 0;
}

.strengths-list li {
  margin-bottom: 0.8rem;
  padding-left: 1.5rem;
  position: relative;
  color: #ccccee;
  line-height: 1.4;
}

.strengths-list li:last-child {
  margin-bottom: 0;
}

.strength-bullet {
  position: absolute;
  left: 0;
  top: 0.5rem;
  width: 8px;
  height: 8px;
  background: #4a6fff;
  border-radius: 50%;
}

.start-section p {
  color: #ccccee;
  margin-bottom: 1.2rem;
  line-height: 1.5;
}

.start-links {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.start-link {
  color: #4a6fff;
  text-decoration: none;
  padding: 0.8rem 1.2rem;
  background: rgba(74, 111, 255, 0.1);
  border-radius: 12px;
  border: 1px solid rgba(74, 111, 255, 0.3);
  transition: all 0.25s;
}

.start-link:hover {
  background: rgba(74, 111, 255, 0.2);
  transform: translateX(5px);
}

.considerations {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

.consideration-item {
  padding-bottom: 1.2rem;
  border-bottom: 1px solid #222244;
}

.consideration-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.consideration-title {
  color: #ff6b6b;
  font-weight: 600;
  margin-bottom: 0.5rem;
  font-size: 1.05rem;
}

.consideration-item p {
  color: #aaaacc;
  font-size: 0.95rem;
  line-height: 1.4;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 1rem;
}

.stat-item {
  text-align: center;
  padding: 1rem;
  background: rgba(74, 111, 255, 0.1);
  border-radius: 12px;
}

.stat-value {
  font-size: 1.8rem;
  font-weight: 700;
  color: #4a6fff;
  margin-bottom: 0.3rem;
}

.stat-label {
  color: #aaaacc;
  font-size: 0.85rem;
}

.engine-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  justify-content: center;
  padding-top: 2rem;
  border-top: 1px solid #222244;
}

.action-btn {
  padding: 1rem 1.8rem;
  border-radius: 14px;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.95rem;
  transition: all 0.25s;
  text-align: center;
  min-width: 200px;
}

.test-btn {
  background: #4a6fff;
  color: white;
}

.test-btn:hover {
  background: #3a5fef;
  transform: translateY(-2px);
}

.resources-btn {
  background: rgba(58, 123, 58, 0.15);
  color: #3a7b3a;
  border: 1px solid rgba(58, 123, 58, 0.3);
}

.resources-btn:hover {
  background: rgba(58, 123, 58, 0.25);
}

.official-btn {
  background: rgba(255, 107, 107, 0.15);
  color: #ff6b6b;
  border: 1px solid rgba(255, 107, 107, 0.3);
}

.official-btn:hover {
  background: rgba(255, 107, 107, 0.25);
}

.engine-not-found {
  text-align: center;
  padding: 4rem 2rem;
}

.engine-not-found h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.engine-not-found p {
  color: #aaaacc;
  margin-bottom: 2rem;
  max-width: 500px;
  margin-left: auto;
  margin-right: auto;
  line-height: 1.5;
}

@media (-moz-device-pixel-ratio: 1.1) {
  .engine-hero {
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
  }
}

@supports (-webkit-touch-callout: none) {
  .start-link {
    padding: 1rem 1.5rem; 
  }
}

@media (max-width: 768px) {
  .engine-wrapper {
    padding: 1rem;
  }
  
  .engine-hero {
    flex-direction: column;
    text-align: center;
    padding: 2rem;
    gap: 1.5rem;
  }
  
  .engine-icon-big {
    width: 100px;
    height: 100px;
    font-size: 4rem;
  }
  
  .engine-title-block h1 {
    font-size: 2rem;
  }
  
  .engine-subtitle {
    font-size: 1.1rem;
  }
  
  .engine-actions {
    flex-direction: column;
  }
  
  .action-btn {
    width: 100%;
  }
}
</style>