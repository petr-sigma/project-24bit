<template>
  <div class="resources-page">
    <NavigationOne />
    
    <main class="resources-wrapper">
      <header class="resources-header">
        <h1>📚 Ресурсы для обучения</h1>
        <p class="subtitle">
          Подборка материалов для начинающих разработчиков игр.
          <span class="note">Все ресурсы бесплатны или имеют бесплатные варианты</span>
        </p>
      </header>

      <nav class="engine-tabs">
        <button 
          v-for="engine in engines" 
          :key="engine.id"
          @click="selectEngine(engine.id)"
          :class="{ 'engine-tab': true, 'active': selectedEngine === engine.id }"
          :aria-label="`Показать ресурсы для ${engine.name}`"
        >
          <span class="tab-icon">{{ engine.icon }}</span>
          <span class="tab-name">{{ engine.name }}</span>
        </button>
      </nav>

      <div class="resources-content">
        <div v-if="selectedEngine === 'unity'" class="engine-resources">
          <section class="resource-section">
            <h3><span class="section-icon">🎓</span> Официальное обучение</h3>
            <div class="resource-list">
              <a href="https://learn.unity.com" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">U</div>
                <div class="resource-info">
                  <h4>Unity Learn</h4>
                  <p>Бесплатные курсы от создателей Unity</p>
                  <span class="resource-tag">Рекомендовано</span>
                </div>
              </a>
              <a href="https://docs.unity3d.com/Manual/index.html" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">📖</div>
                <div class="resource-info">
                  <h4>Документация Unity</h4>
                  <p>Официальная документация на английском</p>
                </div>
              </a>
            </div>
          </section>

          <section class="resource-section">
            <h3><span class="section-icon">🎬</span> YouTube каналы</h3>
            <div class="resource-list">
              <a href="https://www.youtube.com/c/Brackeys" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">▶️</div>
                <div class="resource-info">
                  <h4>Brackeys</h4>
                  <p>Легендарный канал с туториалами (ENG)</p>
                  <span class="resource-tag">8.5M подписчиков</span>
                </div>
              </a>
              <a href="https://www.youtube.com/c/Unity" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">▶️</div>
                <div class="resource-info">
                  <h4>Официальный канал Unity</h4>
                  <p>Новости, анонсы, туториалы</p>
                </div>
              </a>
            </div>
          </section>
        </div>

        <div v-if="selectedEngine === 'unreal'" class="engine-resources">
          <section class="resource-section">
            <h3><span class="section-icon">🎓</span> Официальное обучение</h3>
            <div class="resource-list">
              <a href="https://dev.epicgames.com/community/learning" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">U</div>
                <div class="resource-info">
                  <h4>Unreal Online Learning</h4>
                  <p>Бесплатные курсы от Epic Games</p>
                  <span class="resource-tag">Рекомендовано</span>
                </div>
              </a>
              <a href="https://docs.unrealengine.com/5.3/en-US/" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">📖</div>
                <div class="resource-info">
                  <h4>Документация Unreal Engine 5</h4>
                  <p>Полное руководство по UE5</p>
                </div>
              </a>
            </div>
          </section>

          <section class="resource-section">
            <h3><span class="section-icon">🎬</span> YouTube каналы</h3>
            <div class="resource-list">
              <a href="https://www.youtube.com/c/UnrealEngine" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">▶️</div>
                <div class="resource-info">
                  <h4>Официальный канал Unreal</h4>
                  <p>Туториалы, демо, новости</p>
                  <span class="resource-tag">1.2M подписчиков</span>
                </div>
              </a>
              <a href="https://www.youtube.com/c/PrismaticDev" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">▶️</div>
                <div class="resource-info">
                  <h4>Prismatic Games</h4>
                  <p>Глубокие туториалы по Blueprint</p>
                </div>
              </a>
            </div>
          </section>
        </div>

        <div v-if="selectedEngine === 'godot'" class="engine-resources">
          <section class="resource-section">
            <h3><span class="section-icon">🎓</span> Официальное обучение</h3>
            <div class="resource-list">
              <a href="https://docs.godotengine.org/en/stable/getting_started/step_by_step/index.html" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">G</div>
                <div class="resource-info">
                  <h4>Step by Step руководство</h4>
                  <p>Официальное пошаговое обучение</p>
                  <span class="resource-tag">Есть на русском</span>
                </div>
              </a>
              <a href="https://docs.godotengine.org/en/stable/" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">📖</div>
                <div class="resource-info">
                  <h4>Документация Godot</h4>
                  <p>Полная документация на русском</p>
                </div>
              </a>
            </div>
          </section>

          <section class="resource-section">
            <h3><span class="section-icon">🎬</span> YouTube каналы</h3>
            <div class="resource-list">
              <a href="https://www.youtube.com/c/GDQuest" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">▶️</div>
                <div class="resource-info">
                  <h4>GDQuest</h4>
                  <p>Лучший канал по Godot (ENG)</p>
                  <span class="resource-tag">220K подписчиков</span>
                </div>
              </a>
              <a href="https://www.youtube.com/c/GameDevProsto" target="_blank" rel="noopener noreferrer" class="resource-card">
                <div class="resource-icon">▶️</div>
                <div class="resource-info">
                  <h4>GameDev Просто</h4>
                  <p>Туториалы на русском языке</p>
                </div>
              </a>
            </div>
          </section>
        </div>
        <section class="general-resources">
          <h2><span class="section-icon">🌐</span> Общие ресурсы</h2>
          
          <div class="resource-grid">
            <a href="https://itch.io" target="_blank" rel="noopener noreferrer" class="general-card">
              <div class="general-icon">🎮</div>
              <div>
                <h3>itch.io</h3>
                <p>Публикация инди-игр, game jams</p>
              </div>
            </a>
            
            <a href="https://www.reddit.com/r/gamedev/" target="_blank" rel="noopener noreferrer" class="general-card">
              <div class="general-icon">💬</div>
              <div>
                <h3>r/gamedev</h3>
                <p>Сообщество разработчиков на Reddit</p>
              </div>
            </a>
            
            <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="general-card">
              <div class="general-icon">💻</div>
              <div>
                <h3>GitHub</h3>
                <p>Исходный код проектов, collaboration</p>
              </div>
            </a>
            
            <a href="https://opengameart.org" target="_blank" rel="noopener noreferrer" class="general-card">
              <div class="general-icon">🎨</div>
              <div>
                <h3>OpenGameArt</h3>
                <p>Бесплатные ассеты для игр</p>
              </div>
            </a>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import NavigationOne from '@/components/NavigationOne.vue'

const selectedEngine = ref('unity')

const engines = [
  { id: 'unity', name: 'Unity', icon: '🎮' },    
  { id: 'unreal', name: 'Unreal', icon: '🚀' },  
  { id: 'godot', name: 'Godot', icon: '🌱' }     
]

const selectEngine = (engineId) => {
  selectedEngine.value = engineId

}
</script>

<style scoped>

.resources-page {
  background: #0a0a1a;
  min-height: 100vh;
  color: #ffffff;
  font-family: 'Segoe UI', system-ui, sans-serif;
}

.resources-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem 4rem;
}

.resources-header {
  text-align: center;
  margin-bottom: 3rem;
  padding-top: 1rem;
}

.resources-header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.8rem;
  background: linear-gradient(90deg, #ffffff, #a0a0ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 700;
}

.subtitle {
  color: #b0b0d0;
  font-size: 1.1rem;
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.6;
}

.note {
  display: block;
  font-size: 0.9rem;
  color: #4caf50;
  margin-top: 0.5rem;
  font-style: italic;
}

.engine-tabs {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.engine-tab {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  background: rgba(25, 25, 45, 0.9);
  border: 2px solid #2a2a4a;
  padding: 1rem 2rem;
  border-radius: 12px;
  color: #b0b0d0;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1rem;
  font-weight: 500;
  min-width: 140px;
  justify-content: center;
}

.engine-tab:hover {
  background: rgba(35, 35, 55, 1);
  border-color: #5a7fff;
  transform: translateY(-2px);
}

.engine-tab.active {
  background: rgba(74, 111, 255, 0.2);
  border-color: #5a7fff;
  color: #ffffff;
  box-shadow: 0 4px 12px rgba(90, 127, 255, 0.2);
}

.tab-icon {
  font-size: 1.3rem;
}

.resource-section {
  margin-bottom: 3.5rem;
}

.resource-section h3 {
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.7rem;
  color: #5a7fff;
  font-weight: 600;
}

.section-icon {
  font-size: 1.4rem;
}

.resource-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.8rem;
}

.resource-card {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  background: rgba(25, 25, 45, 0.9);
  border: 1px solid #2a2a4a;
  border-radius: 16px;
  padding: 1.5rem;
  text-decoration: none;
  color: inherit;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.resource-card:hover {
  transform: translateY(-4px);
  border-color: #5a7fff;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
}

.resource-card:hover .resource-icon {
  transform: scale(1.05);
}

.resource-icon {
  width: 56px;
  height: 56px;
  background: linear-gradient(135deg, #5a7fff, #9d7fff);
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6rem;
  font-weight: bold;
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

.resource-info h4 {
  font-size: 1.15rem;
  margin-bottom: 0.4rem;
  color: #ffffff;
  font-weight: 600;
}

.resource-info p {
  color: #b0b0d0;
  font-size: 0.95rem;
  margin-bottom: 0.6rem;
  line-height: 1.5;
}

.resource-tag {
  display: inline-block;
  background: rgba(90, 127, 255, 0.15);
  color: #8ba3ff;
  padding: 0.25rem 0.75rem;
  border-radius: 12px;
  font-size: 0.85rem;
  font-weight: 500;
  border: 1px solid rgba(90, 127, 255, 0.3);
}

.general-resources {
  margin-top: 5rem;
  padding-top: 3rem;
  border-top: 1px solid #2a2a4a;
}

.general-resources h2 {
  font-size: 1.9rem;
  margin-bottom: 2.5rem;
  display: flex;
  align-items: center;
  gap: 0.7rem;
  color: #ffffff;
}

.resource-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 2rem;
}

.general-card {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  background: rgba(25, 25, 45, 0.9);
  border: 1px solid #2a2a4a;
  border-radius: 16px;
  padding: 1.5rem;
  text-decoration: none;
  color: inherit;
  transition: all 0.3s ease;
}

.general-card:hover {
  transform: translateY(-3px);
  border-color: #5a7fff;
  background: rgba(35, 35, 55, 0.95);
}

.general-icon {
  font-size: 2.2rem;
  flex-shrink: 0;
}

.general-card h3 {
  font-size: 1.15rem;
  margin-bottom: 0.4rem;
  color: #8ba3ff;
  font-weight: 600;
}

.general-card p {
  color: #b0b0d0;
  font-size: 0.9rem;
  line-height: 1.5;
}

@media (max-width: 900px) {
  .resource-list {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .resources-wrapper {
    padding: 1.5rem 1rem 3rem;
  }
  
  .resources-header h1 {
    font-size: 2rem;
  }
  
  .engine-tabs {
    flex-direction: column;
    align-items: stretch;
    max-width: 400px;
    margin-left: auto;
    margin-right: auto;
  }
  
  .engine-tab {
    min-width: auto;
  }
  
  .resource-grid {
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 1.5rem;
  }
}

@media (max-width: 480px) {
  .resources-header h1 {
    font-size: 1.8rem;
  }
  
  .subtitle {
    font-size: 1rem;
  }
  
  .resource-card,
  .general-card {
    padding: 1.2rem;
    flex-direction: column;
    text-align: center;
    gap: 1rem;
  }
  
  .resource-icon {
    width: 50px;
    height: 50px;
    font-size: 1.4rem;
  }
  
  .resource-info {
    text-align: center;
  }
  
  .resource-grid {
    grid-template-columns: 1fr;
  }
}
</style>
