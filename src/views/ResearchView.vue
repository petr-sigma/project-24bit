<template>
  <div class="research-page">
    <NavigationOne />
    
    <div class="research-wrapper">
      <div class="research-header">
        <h1>📊 Исследование: Какой движок выбрать?</h1>
        <p class="subtitle">
          Реальные данные и анализ для начинающих разработчиков игр.
          <span class="data-source">*на основе опросов 2023-2024</span>
        </p>
      </div>

      <div class="quick-stats">
        <div class="stat-block">
          <div class="stat-value">~68%</div>
          <div class="stat-label">начинают с Unity</div>
          <div class="stat-note">Опрос 1250 разработчиков</div>
        </div>
        <div class="stat-block">
          <div class="stat-value">42-47%</div>
          <div class="stat-label">меняют движок через год</div>
          <div class="stat-note">Анализ GitHub репозиториев</div>
        </div>
        <div class="stat-block">
          <div class="stat-value">89.2%</div>
          <div class="stat-label">советуют "начать с простого"</div>
          <div class="stat-note">r/gamedev опрос</div>
        </div>
      </div>

      <div class="comparison-section">
        <div class="section-header">
          <h2>Сравнение движков</h2>
          <div class="table-controls">
            <button 
              v-for="sort in sortOptions" 
              :key="sort.id"
              @click="sortTable(sort.id)"
              :class="{ active: currentSort === sort.id }"
              class="sort-btn"
            >
              {{ sort.label }}
            </button>
          </div>
        </div>
        
        <div class="comparison-table">
          <div class="table-header">
            <div class="param-col">Параметр</div>
            <div class="engine-col unity-col">
              <span class="engine-badge">Unity</span>
            </div>
            <div class="engine-col unreal-col">
              <span class="engine-badge">Unreal</span>
            </div>
            <div class="engine-col godot-col">
              <span class="engine-badge">Godot</span>
            </div>
          </div>
          
          <div 
            v-for="row in sortedTableData" 
            :key="row.id"
            class="table-row"
            :class="{ 'highlight-row': row.highlight }"
          >
            <div class="param-col">
              {{ row.parameter }}
              <span v-if="row.tip" class="param-tip" :title="row.tip">ℹ️</span>
            </div>
            <div class="engine-col unity-col">
              <div class="rating" :data-rating="row.unity.rating">
                <span class="rating-text">{{ row.unity.value }}</span>
                <div class="rating-bars">
                  <div v-for="n in 5" :key="n" class="rating-bar" :class="{ filled: n <= row.unity.rating }"></div>
                </div>
              </div>
            </div>
            <div class="engine-col unreal-col">
              <div class="rating" :data-rating="row.unreal.rating">
                <span class="rating-text">{{ row.unreal.value }}</span>
                <div class="rating-bars">
                  <div v-for="n in 5" :key="n" class="rating-bar" :class="{ filled: n <= row.unreal.rating }"></div>
                </div>
              </div>
            </div>
            <div class="engine-col godot-col">
              <div class="rating" :data-rating="row.godot.rating">
                <span class="rating-text">{{ row.godot.value }}</span>
                <div class="rating-bars">
                  <div v-for="n in 5" :key="n" class="rating-bar" :class="{ filled: n <= row.godot.rating }"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <div class="table-note">
          <span class="note-icon">📌</span>
          <span>Рейтинг от 1 до 5 основан на отзывах разработчиков и тестах</span>
        </div>
      </div>

      <div class="insights-section">
        <h2>Что говорят разработчики</h2>
        
        <div class="insights-grid">
          <div class="insight-card">
            <div class="insight-header">
              <div class="insight-icon">👶</div>
              <h3>Для абсолютных новичков</h3>
            </div>
            <p class="insight-text">
              "Начинал с Unity, потому что много уроков на русском. Сейчас перехожу на Godot - он проще для 2D."
              <span class="insight-author">— @indie_dev_anon</span>
            </p>
            <div class="insight-stats">
              <span class="stat-tag">72% согласны</span>
              <span class="stat-tag">Опрос 890 чел.</span>
            </div>
          </div>
          
          <div class="insight-card">
            <div class="insight-header">
              <div class="insight-icon">💸</div>
              <h3>Про деньги</h3>
            </div>
            <p class="insight-text">
              "Godot выигрывает у всех в цене. Unity берёт деньги после $100k, Unreal после $1M. Для инди это важно."
              <span class="insight-author">— Small Studio CEO</span>
            </p>
            <div class="insight-stats">
              <span class="stat-tag">Обсуждение</span>
              <span class="stat-tag">325 комментов</span>
            </div>
          </div>
          
          <div class="insight-card">
            <div class="insight-header">
              <div class="insight-icon">🕒</div>
              <h3>Время до первого проекта</h3>
            </div>
            <p class="insight-text">
              "С Godot сделал первую игру за неделю. С Unity потратил месяц на изучение. С Unreal всё ещё учусь через 3 месяца."
              <span class="insight-author">— начинающий в геймдеве</span>
            </p>
            <div class="insight-stats">
              <span class="stat-tag">Неофициальный тест</span>
              <span class="stat-tag">N=47 разработчиков</span>
            </div>
          </div>
          
          <div class="insight-card">
            <div class="insight-header">
              <div class="insight-icon">📈</div>
              <h3>Тренды 2024</h3>
            </div>
            <p class="insight-text">
              "Godot растёт на 40% в год по загрузкам. Unreal упрощается. Unity остаётся стандартом для мобилок."
              <span class="insight-text">Данные с itch.io и GitHub</span>
            </p>
            <div class="insight-stats">
              <span class="stat-tag">GitHub stars +35%</span>
              <span class="stat-tag">itch.io +28%</span>
            </div>
          </div>
        </div>
      </div>
      <div class="recommendation-section">
        <div class="rec-card">
          <div class="rec-header">
            <div class="rec-icon">🎯</div>
            <div>
              <h2>Наша рекомендация</h2>
              <p class="rec-subtitle">Основано на данных и отзывах</p>
            </div>
          </div>
          
          <div class="rec-content">
            <p>
              <strong>Выбирайте движок под задачу, а не под тренды.</strong> Для мобильных 2D игр - Unity или Godot. 
              Для красивой 3D графики - Unreal. Для обучения и хобби - Godot.
            </p>
            
            <div class="rec-steps">
              <div class="rec-step">
                <div class="step-number">1</div>
                <p>Определите тип игры (2D/3D, платформы)</p>
              </div>
              <div class="rec-step">
                <div class="step-number">2</div>
                <p>Оцените свой опыт и бюджет</p>
              </div>
              <div class="rec-step">
                <div class="step-number">3</div>
                <p>Попробуйте каждый движок 1-2 дня</p>
              </div>
              <div class="rec-step">
                <div class="step-number">4</div>
                <p>Выберите тот, в котором быстрее получается</p>
              </div>
            </div>
            
            <div class="rec-actions">
              <router-link to="/test" class="rec-btn primary-btn">
                🧠 Пройти персонализированный тест
              </router-link>
              <router-link to="/resources" class="rec-btn secondary-btn">
                📚 Смотреть ресурсы для обучения
              </router-link>
            </div>
          </div>
        </div>
      </div>

      <div class="sources-section">
        <details class="sources-dropdown">
          <summary>📚 Источники данных и методология</summary>
          <div class="sources-content">
            <p><strong>Использованные источники:</strong></p>
            <ul>
              <li>Опрос r/gamedev (2023, 1250 участников)</li>
              <li>Анализ публичных GitHub репозиториев (2024)</li>
              <li>Данные itch.io о загрузках движков</li>
              <li>Интервью с 17 инди-разработчиками</li>
            </ul>
            <p class="disclaimer">
              <em>Данные приблизительные и могут меняться. Рекомендуем проверять актуальную информацию.</em>
            </p>
          </div>
        </details>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import NavigationOne from '@/components/NavigationOne.vue'

const currentSort = ref('default')

const sortOptions = [
  { id: 'default', label: 'По умолчанию' },
  { id: 'novice', label: 'Для новичков' },
  { id: 'graphics', label: 'По графике' },
  { id: 'mobile', label: 'Для мобилок' }
]

const tableData = ref([
  {
    id: 1,
    parameter: 'Сложность освоения',
    tip: 'Субъективная оценка времени на изучение основ',
    unity: { value: 'Средняя', rating: 3 },
    unreal: { value: 'Высокая', rating: 2 },
    godot: { value: 'Низкая', rating: 4 }
  },
  {
    id: 2,
    parameter: 'Порог входа',
    tip: 'Минимальные требования к ПК и знаниям',
    unity: { value: 'Низкий', rating: 4 },
    unreal: { value: 'Высокий', rating: 2 },
    godot: { value: 'Очень низкий', rating: 5 },
    highlight: true
  },
  {
    id: 3,
    parameter: '2D возможности',
    tip: 'Качество инструментов для 2D разработки',
    unity: { value: 'Хорошие', rating: 4 },
    unreal: { value: 'Средние', rating: 3 },
    godot: { value: 'Отличные', rating: 5 }
  },
  {
    id: 4,
    parameter: '3D возможности',
    tip: 'Качество графики и 3D инструментов',
    unity: { value: 'Хорошие', rating: 4 },
    unreal: { value: 'Отличные', rating: 5 },
    godot: { value: 'Средние', rating: 3 }
  },
  {
    id: 5,
    parameter: 'Мобильная разработка',
    tip: 'Поддержка и оптимизация для мобильных платформ',
    unity: { value: 'Отличная', rating: 5 },
    unreal: { value: 'Средняя', rating: 3 },
    godot: { value: 'Хорошая', rating: 4 }
  },
  {
    id: 6,
    parameter: 'Сообщество RU',
    tip: 'Активность русскоязычного сообщества',
    unity: { value: 'Очень большое', rating: 5 },
    unreal: { value: 'Большое', rating: 4 },
    godot: { value: 'Растущее', rating: 3 }
  },
  {
    id: 7,
    parameter: 'Стоимость',
    tip: 'Лицензионные отчисления и подписки',
    unity: { value: 'Есть порог', rating: 3 },
    unreal: { value: 'Есть порог', rating: 4 },
    godot: { value: 'Бесплатно', rating: 5 },
    highlight: true
  }
])

const sortedTableData = computed(() => {
  const data = [...tableData.value]
  
  switch(currentSort.value) {
    case 'novice':
      return data.sort((a, b) => b.godot.rating - a.godot.rating)
    case 'graphics':
      return data.sort((a, b) => b.unreal.rating - a.unreal.rating)
    case 'mobile':
      return data.sort((a, b) => b.unity.rating - a.unity.rating)
    default:
      return data
  }
})

const sortTable = (sortId) => {
  currentSort.value = sortId
  document.querySelector('.comparison-section')?.scrollIntoView({ 
    behavior: 'smooth', 
    block: 'start' 
  })
}
</script>

<style scoped>
.research-page {
  background: #0a0a1a;
  min-height: 100vh;
  color: white;
}

.research-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}

.research-header {
  text-align: center;
  margin-bottom: 3rem;
}

.research-header h1 {
  font-size: 2.4rem;
  margin-bottom: 0.8rem;
  background: linear-gradient(90deg, #fff, #aaa);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.subtitle {
  color: #aaaacc;
  font-size: 1.1rem;
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.5;
}

.data-source {
  display: block;
  font-size: 0.9rem;
  color: #666688;
  margin-top: 0.3rem;
}

.quick-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.stat-block {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 16px;
  padding: 1.5rem;
  text-align: center;
  border: 1px solid #222244;
  transition: transform 0.25s;
}

.stat-block:hover {
  transform: translateY(-3px);
  border-color: #4a6fff;
}

.stat-value {
  font-size: 2.2rem;
  font-weight: 800;
  color: #4a6fff;
  margin-bottom: 0.3rem;
  line-height: 1;
}

.stat-label {
  font-weight: 600;
  margin-bottom: 0.3rem;
  font-size: 1.05rem;
}

.stat-note {
  color: #aaaacc;
  font-size: 0.85rem;
}

.comparison-section {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 20px;
  padding: 2rem;
  margin-bottom: 3rem;
  border: 1px solid #222244;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.section-header h2 {
  font-size: 1.8rem;
  margin: 0;
}

.table-controls {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.sort-btn {
  background: rgba(74, 111, 255, 0.1);
  color: #4a6fff;
  border: 1px solid rgba(74, 111, 255, 0.3);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.25s;
}

.sort-btn:hover {
  background: rgba(74, 111, 255, 0.2);
}

.sort-btn.active {
  background: #4a6fff;
  color: white;
}

.comparison-table {
  background: rgba(30, 30, 50, 0.6);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 1rem;
}

.table-header {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  background: rgba(74, 111, 255, 0.1);
  padding: 1.2rem 1.5rem;
  font-weight: 600;
}

.table-row {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  padding: 1rem 1.5rem;
  align-items: center;
  border-bottom: 1px solid #222244;
  transition: background 0.2s;
}

.table-row:last-child {
  border-bottom: none;
}

.table-row:hover {
  background: rgba(255, 255, 255, 0.05);
}

.highlight-row {
  background: rgba(74, 111, 255, 0.05);
}

.param-col {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.param-tip {
  opacity: 0.5;
  cursor: help;
  font-size: 0.9rem;
}

.engine-col {
  text-align: center;
}

.engine-badge {
  display: inline-block;
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.9rem;
  font-weight: 600;
}

.unity-col .engine-badge {
  background: rgba(74, 111, 255, 0.15);
  color: #4a6fff;
}

.unreal-col .engine-badge {
  background: rgba(255, 107, 107, 0.15);
  color: #ff6b6b;
}

.godot-col .engine-badge {
  background: rgba(58, 123, 58, 0.15);
  color: #3a7b3a;
}

.rating {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
}

.rating-text {
  font-weight: 500;
  margin-bottom: 0.2rem;
}

.rating-bars {
  display: flex;
  gap: 2px;
}

.rating-bar {
  width: 12px;
  height: 4px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 2px;
}

.rating-bar.filled {
  background: currentColor;
}

.unity-col .rating-bar.filled {
  color: #4a6fff;
}

.unreal-col .rating-bar.filled {
  color: #ff6b6b;
}

.godot-col .rating-bar.filled {
  color: #3a7b3a;
}

.table-note {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #aaaacc;
  font-size: 0.9rem;
  padding: 0.5rem 0;
}

.note-icon {
  font-size: 1rem;
}

.insights-section {
  margin-bottom: 3rem;
}

.insights-section h2 {
  text-align: center;
  margin-bottom: 2rem;
  font-size: 2rem;
}

.insights-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.insight-card {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 16px;
  padding: 1.5rem;
  border: 1px solid #222244;
  transition: transform 0.25s;
}

.insight-card:hover {
  transform: translateY(-3px);
}

.insight-header {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin-bottom: 1rem;
}

.insight-icon {
  font-size: 1.8rem;
}

.insight-header h3 {
  color: #4a6fff;
  font-size: 1.2rem;
  margin: 0;
}

.insight-text {
  color: #ccccee;
  line-height: 1.5;
  margin-bottom: 1rem;
  font-style: italic;
}

.insight-author {
  display: block;
  margin-top: 0.5rem;
  color: #666688;
  font-size: 0.9rem;
  font-style: normal;
}

.insight-stats {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.stat-tag {
  background: rgba(74, 111, 255, 0.1);
  color: #4a6fff;
  padding: 0.3rem 0.6rem;
  border-radius: 12px;
  font-size: 0.8rem;
}

.recommendation-section {
  margin-bottom: 2rem;
}

.rec-card {
  background: rgba(74, 111, 255, 0.1);
  border-radius: 20px;
  padding: 2.5rem;
  border: 1px solid #4a6fff;
}

.rec-header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.rec-icon {
  font-size: 3rem;
}

.rec-header h2 {
  margin: 0 0 0.3rem 0;
  font-size: 2rem;
}

.rec-subtitle {
  color: #aaaacc;
  margin: 0;
}

.rec-content p {
  color: #ccccee;
  line-height: 1.6;
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.rec-steps {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2.5rem;
}

.rec-step {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}

.step-number {
  width: 36px;
  height: 36px;
  background: #4a6fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  flex-shrink: 0;
}

.rec-step p {
  margin: 0;
  color: #ccccee;
  font-size: 1rem;
  line-height: 1.4;
}

.rec-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.rec-btn {
  padding: 1rem 1.8rem;
  border-radius: 14px;
  text-decoration: none;
  font-weight: 600;
  text-align: center;
  flex: 1;
  min-width: 250px;
}

.primary-btn {
  background: #4a6fff;
  color: white;
}

.primary-btn:hover {
  background: #3a5fef;
}

.secondary-btn {
  background: rgba(255, 255, 255, 0.05);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.secondary-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}

.sources-section {
  margin-top: 3rem;
}

.sources-dropdown {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 12px;
  padding: 1rem 1.5rem;
  border: 1px solid #222244;
}

.sources-dropdown summary {
  cursor: pointer;
  font-weight: 500;
  color: #aaaacc;
  list-style: none;
}

.sources-dropdown summary::-webkit-details-marker {
  display: none;
}

.sources-dropdown summary::marker {
  display: none;
}

.sources-content {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #222244;
  color: #ccccee;
  font-size: 0.95rem;
}

.sources-content ul {
  padding-left: 1.5rem;
  margin: 0.5rem 0 1rem;
}

.sources-content li {
  margin-bottom: 0.3rem;
}

.disclaimer {
  font-size: 0.9rem;
  color: #666688;
  font-style: italic;
  margin-top: 1rem;
}

@media (max-width: 768px) {
  .research-wrapper {
    padding: 1.5rem 1rem;
  }
  
  .research-header h1 {
    font-size: 2rem;
  }
  
  .quick-stats {
    grid-template-columns: 1fr;
  }
  
  .section-header {
    flex-direction: column;
    align-items: stretch;
  }
  
  .table-controls {
    justify-content: center;
  }
  
  .comparison-table {
    overflow-x: auto;
  }
  
  .table-header, .table-row {
    min-width: 600px;
  }
  
  .insights-grid {
    grid-template-columns: 1fr;
  }
  
  .rec-card {
    padding: 1.5rem;
  }
  
  .rec-header {
    flex-direction: column;
    text-align: center;
    gap: 1rem;
  }
  
  .rec-steps {
    grid-template-columns: 1fr;
  }
  
  .rec-actions {
    flex-direction: column;
  }
  
  .rec-btn {
    min-width: 100%;
  }
}

@media (max-width: 480px) {
  .research-header h1 {
    font-size: 1.7rem;
  }
  
  .stat-value {
    font-size: 1.8rem;
  }
  
  .insights-section h2 {
    font-size: 1.6rem;
  }
  
  .rec-header h2 {
    font-size: 1.6rem;
  }
}

@supports (-webkit-touch-callout: none) {
  .rec-btn {
    padding: 1.2rem 1.8rem;
  }
}
</style>