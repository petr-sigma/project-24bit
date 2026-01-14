<template>
  <div class="test-page">
    <NavigationOne />
    
    <main class="test-layout">
      <div class="test-wrapper">
        <div class="test-card">
          <div v-if="!testCompleted" class="question-section">
            <div class="progress-info">
              <div class="progress">
                <div class="progress-bar" :style="{ width: progressPercentage + '%' }"></div>
              </div>
              <div class="progress-text">
                Вопрос {{ currentQuestionIndex + 1 }} из {{ testQuestions.length }} <!-- testQuestions -->
              </div>
            </div>
            
            <h2 class="question-title">
              {{ currentQuestion.text }}
            </h2>
            <p class="question-instruction">
              Выберите один вариант ответа
            </p>
            
            <div class="answers-grid">
              <div
                v-for="(answer, index) in currentQuestion.options"
                :key="index"
                :class="{ 'answer-option': true, 'answer-option--selected': selectedAnswerIndex === index }"
                @click="handleAnswerSelect(index)"
              >
                <div class="answer-number">{{ index + 1 }}</div>
                <div class="answer-text">{{ answer.text }}</div>
              </div>
            </div>
            
            <div class="navigation-buttons">
              <button 
                v-if="canGoBack"
                @click="goToPreviousQuestion"
                class="nav-button nav-button--secondary"
                type="button"
              >
                ← Назад
              </button>
              
              <button 
                @click="handleContinue"
                :disabled="!isAnswerSelected"
                class="nav-button nav-button--primary"
                type="button"
              >
                <template v-if="isLastQuestion">
                  Показать результат
                </template>
                <template v-else>
                  Далее →
                </template>
              </button>
            </div>
          </div>

          <div v-else class="results-section">
            <div class="results-header">
              <div class="results-icon">🎯</div>
              <h1>Рекомендация готова!</h1>
              <p class="results-subtitle">
                На основе ваших ответов мы подобрали движок:
              </p>
            </div>
            
            <div class="engine-recommendation">
              <div class="engine-icon-large">{{ recommendedEngine.icon }}</div>
              <h2 class="engine-name">{{ recommendedEngine.name }}</h2>
              <p class="engine-description">{{ recommendedEngine.description }}</p>
              
              <div class="engine-tags">
                <span v-for="(tag, index) in recommendedEngine.tags" :key="index" class="engine-tag">
                  {{ tag }}
                </span>
              </div>
              
              <div class="engine-explanation">
                <h3>Почему именно этот движок?</h3>
                <p>
                  На основе ваших ответов о опыте, целях и бюджете мы определили, 
                  что {{ recommendedEngine.name }} будет оптимальным выбором для начала.
                </p>
              </div>
              
              <router-link :to="`/engine/${recommendedEngine.id}`" class="engine-details-btn">
                Подробнее о {{ recommendedEngine.name }}
              </router-link>
            </div>
            
            <div class="results-footer">
              <button 
                @click="resetTest"
                class="action-button action-button--secondary"
                type="button"
              >
                ↻ Пройти тест заново
              </button>
              <router-link to="/" class="action-button action-button--primary">
                На главную
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import NavigationOne from '@/components/NavigationOne.vue'

const router = useRouter()

const ENGINE_KEYS = {
  UNITY: 'unity',
  UNREAL: 'unreal',
  GODOT: 'godot'
}

const gameEngines = {
  [ENGINE_KEYS.UNITY]: {
    name: 'Unity',
    id: ENGINE_KEYS.UNITY,
    icon: '🎮',
    description: 'Универсальный движок для 2D и 3D игр. Отлично подходит для начинающих благодаря большому сообществу и обилию обучающих материалов.',
    tags: ['C#', 'Кроссплатформа'],
    strengths: ['2D/3D игры', 'Мобильные игры', 'VR/AR проекты']
  },
  [ENGINE_KEYS.UNREAL]: {
    name: 'Unreal Engine',
    id: ENGINE_KEYS.UNREAL,
    icon: '🚀',
    description: 'Мощный движок для создания игр с фотореалистичной графикой. Blueprint позволяет создавать логику без написания кода.',
    tags: ['C++', 'Blueprint'],
    strengths: ['AAA-графика', 'Визуальное программирование', 'Кинематографичность']
  },
  [ENGINE_KEYS.GODOT]: {
    name: 'Godot',
    id: ENGINE_KEYS.GODOT,
    icon: '🌱',
    description: 'Бесплатный и открытый движок с простым интерфейсом. Идеален для 2D игр и обучения программированию игр.',
    tags: ['GDScript', 'Бесплатно'],
    strengths: ['Легковесность', 'Открытый исходный код', 'Быстрый старт']
  }
}

// ВАЖНОOOOOOOOOOOOOOO: Переменная называется testQuestions а не questions
const testQuestions = [
  {
    id: 1,
    text: 'Какой у вас опыт в программировании?',
    options: [
      {
        text: 'Новичок: только начинаю или совсем нет опыта',
        impact: {
          [ENGINE_KEYS.UNITY]: 3,
          [ENGINE_KEYS.UNREAL]: 1,
          [ENGINE_KEYS.GODOT]: 3
        }
      },
      {
        text: 'Есть основы: знаю базовые концепции программирования',
        impact: {
          [ENGINE_KEYS.UNITY]: 2,
          [ENGINE_KEYS.UNREAL]: 2,
          [ENGINE_KEYS.GODOT]: 2
        }
      },
      {
        text: 'Опытный: уверенно пишу код, изучал языки программирования',
        impact: {
          [ENGINE_KEYS.UNITY]: 1,
          [ENGINE_KEYS.UNREAL]: 3,
          [ENGINE_KEYS.GODOT]: 1
        }
      }
    ]
  },
  {
    id: 2,
    text: 'Какой тип игры вы хотите создать?',
    options: [
      {
        text: '2D или мобильную игру (платформер, головоломка, аркада)',
        impact: {
          [ENGINE_KEYS.UNITY]: 3,
          [ENGINE_KEYS.UNREAL]: 1,
          [ENGINE_KEYS.GODOT]: 3
        }
      },
      {
        text: '3D игру с хорошей графикой (экшен, RPG, шутер)',
        impact: {
          [ENGINE_KEYS.UNITY]: 2,
          [ENGINE_KEYS.UNREAL]: 3,
          [ENGINE_KEYS.GODOT]: 1
        }
      },
      {
        text: 'Небольшой инди-проект для портфолио или хобби',
        impact: {
          [ENGINE_KEYS.UNITY]: 2,
          [ENGINE_KEYS.UNREAL]: 1,
          [ENGINE_KEYS.GODOT]: 3
        }
      }
    ]
  },
  {
    id: 3,
    text: 'Какой бюджет вы готовы выделить на инструменты?',
    options: [
      {
        text: 'Только бесплатные инструменты (студент или начинающий)',
        impact: {
          [ENGINE_KEYS.UNITY]: 2,
          [ENGINE_KEYS.UNREAL]: 1,
          [ENGINE_KEYS.GODOT]: 3
        }
      },
      {
        text: 'Готов платить, если проект начнёт приносить доход',
        impact: {
          [ENGINE_KEYS.UNITY]: 3,
          [ENGINE_KEYS.UNREAL]: 2,
          [ENGINE_KEYS.GODOT]: 2
        }
      },
      {
        text: 'Коммерческий проект с планами на продажу игры',
        impact: {
          [ENGINE_KEYS.UNITY]: 3,
          [ENGINE_KEYS.UNREAL]: 3,
          [ENGINE_KEYS.GODOT]: 1
        }
      }
    ]
  },
  {
    id: 4,
    text: 'Насколько важна для вас простота освоения?',
    options: [
      {
        text: 'Очень важна: хочу начать быстро с минимумом сложностей',
        impact: {
          [ENGINE_KEYS.UNITY]: 3,
          [ENGINE_KEYS.UNREAL]: 1,
          [ENGINE_KEYS.GODOT]: 3
        }
      },
      {
        text: 'Средняя важность: готов потратить время на изучение',
        impact: {
          [ENGINE_KEYS.UNITY]: 2,
          [ENGINE_KEYS.UNREAL]: 2,
          [ENGINE_KEYS.GODOT]: 2
        }
      },
      {
        text: 'Не очень важна: главное — возможности и мощность',
        impact: {
          [ENGINE_KEYS.UNITY]: 1,
          [ENGINE_KEYS.UNREAL]: 3,
          [ENGINE_KEYS.GODOT]: 1
        }
      }
    ]
  }
]

const currentQuestionIndex = ref(0)
const selectedAnswerIndex = ref(null)
const userAnswers = ref([])
const testCompleted = ref(false)

const currentQuestion = computed(() => testQuestions[currentQuestionIndex.value]) // Здесь testQuestions
const isLastQuestion = computed(() => currentQuestionIndex.value === testQuestions.length - 1) // И здесь
const isAnswerSelected = computed(() => selectedAnswerIndex.value !== null)
const canGoBack = computed(() => currentQuestionIndex.value > 0)
const progressPercentage = computed(() => 
  ((currentQuestionIndex.value + 1) / testQuestions.length) * 100 // И здесь
)

const recommendedEngine = computed(() => {
  const scores = {
    [ENGINE_KEYS.UNITY]: 0,
    [ENGINE_KEYS.UNREAL]: 0,
    [ENGINE_KEYS.GODOT]: 0
  }

  userAnswers.value.forEach(answer => {
    if (!answer) return
    
    Object.entries(answer.impact).forEach(([engineKey, points]) => {
      scores[engineKey] += points
    })
  })

  const winningEngineKey = Object.keys(scores).reduce((leader, current) => {
    return scores[current] > scores[leader] ? current : leader
  })

  return gameEngines[winningEngineKey]
})

const handleAnswerSelect = (index) => {
  selectedAnswerIndex.value = index
  userAnswers.value[currentQuestionIndex.value] = currentQuestion.value.options[index]
}

const handleContinue = () => {
  if (!isAnswerSelected.value) return
  
  if (isLastQuestion.value) {
    testCompleted.value = true
  } else {
    goToNextQuestion()
  }
}

const goToNextQuestion = () => {
  if (currentQuestionIndex.value < testQuestions.length - 1) {
    currentQuestionIndex.value++
    selectedAnswerIndex.value = null
  }
}

const goToPreviousQuestion = () => {
  if (currentQuestionIndex.value > 0) {
    currentQuestionIndex.value--
    const previousAnswer = userAnswers.value[currentQuestionIndex.value]
    selectedAnswerIndex.value = previousAnswer 
      ? currentQuestion.value.options.findIndex(opt => opt.text === previousAnswer.text)
      : null
  }
}

const resetTest = () => {
  currentQuestionIndex.value = 0
  selectedAnswerIndex.value = null
  userAnswers.value = []
  testCompleted.value = false
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<style scoped>
.test-page {
  background: linear-gradient(135deg, #0a0a1a 0%, #1a1a2e 100%);
  min-height: 100vh;
  padding-bottom: 2rem;
}

.test-layout {
  max-width: 720px;
  margin: 0 auto;
  padding: 1rem;
}

.test-wrapper {
  position: relative;
}

.back-link {
  display: inline-block;
  color: var(--color-text-secondary);
  text-decoration: none;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
  transition: color 0.2s ease;
  padding: 0.5rem 0;
}

.back-link:hover {
  color: var(--color-primary);
}

.test-card {
  background: rgba(25, 25, 40, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 24px;
  padding: 2.5rem;
  border: 1px solid rgba(74, 111, 255, 0.1);
  box-shadow: 0 20px 40px rgba(0, 0, 20, 0.3);
  animation: cardAppear 0.6s ease-out;
}

@keyframes cardAppear {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.question-section {
  animation: fadeIn 0.4s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.question-title {
  font-size: 1.9rem;
  text-align: center;
  margin: 2rem 0 0.75rem;
  line-height: 1.3;
  font-weight: 600;
  color: var(--color-text-primary);
}

.question-instruction {
  text-align: center;
  color: var(--color-text-secondary);
  margin-bottom: 2.5rem;
  font-size: 1rem;
  opacity: 0.9;
}

.answers-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 3rem;
}

.navigation-buttons {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
}

.nav-button {
  flex: 1;
  padding: 1.1rem;
  border-radius: 14px;
  font-size: 1.05rem;
  font-weight: 600;
  cursor: pointer;
  border: 2px solid transparent;
  transition: all 0.25s ease;
  font-family: inherit;
  min-height: 56px;
}

.nav-button--secondary {
  background: rgba(74, 111, 255, 0.1);
  color: var(--color-primary);
  border-color: rgba(74, 111, 255, 0.3);
}

.nav-button--secondary:hover:not(:disabled) {
  background: rgba(74, 111, 255, 0.2);
  border-color: var(--color-primary);
  transform: translateY(-2px);
}

.nav-button--primary {
  background: var(--color-primary);
  color: white;
  box-shadow: 0 4px 20px rgba(74, 111, 255, 0.3);
}

.nav-button--primary:hover:not(:disabled) {
  background: var(--color-primary-dark);
  transform: translateY(-2px);
  box-shadow: 0 6px 25px rgba(74, 111, 255, 0.4);
}

.nav-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none !important;
}

.nav-button:active:not(:disabled) {
  transform: translateY(0);
}

.results-section {
  animation: slideIn 0.5s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.results-header {
  text-align: center;
  margin-bottom: 3rem;
}

.results-icon {
  font-size: 4.5rem;
  margin-bottom: 1.5rem;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.results-header h1 {
  font-size: 2.4rem;
  margin-bottom: 0.75rem;
  background: linear-gradient(135deg, var(--color-primary), #8a2be2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.results-subtitle {
  color: var(--color-text-secondary);
  font-size: 1.15rem;
  max-width: 500px;
  margin: 0 auto;
  line-height: 1.5;
}

.results-footer {
  display: flex;
  gap: 1rem;
  margin-top: 3rem;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.action-button {
  flex: 1;
  padding: 1.1rem;
  border-radius: 14px;
  font-size: 1.05rem;
  font-weight: 600;
  cursor: pointer;
  border: none;
  text-align: center;
  text-decoration: none;
  transition: all 0.25s ease;
  min-height: 56px;
}

.action-button--secondary {
  background: rgba(255, 255, 255, 0.08);
  color: var(--color-text-primary);
}

.action-button--secondary:hover {
  background: rgba(255, 255, 255, 0.12);
  transform: translateY(-2px);
}

.action-button--primary {
  background: var(--color-primary);
  color: white;
  box-shadow: 0 4px 20px rgba(74, 111, 255, 0.3);
}

.action-button--primary:hover {
  background: var(--color-primary-dark);
  transform: translateY(-2px);
  box-shadow: 0 6px 25px rgba(74, 111, 255, 0.4);
}

@media (max-width: 768px) {
  .test-layout {
    padding: 0.75rem;
  }
  
  .test-card {
    padding: 1.75rem;
    border-radius: 20px;
  }
  
  .question-title {
    font-size: 1.6rem;
  }
  
  .navigation-buttons,
  .results-footer {
    flex-direction: column;
  }
  
  .results-header h1 {
    font-size: 2rem;
  }
  
  .results-icon {
    font-size: 3.5rem;
  }
}

@media (max-width: 480px) {
  .test-card {
    padding: 1.5rem;
  }
  
  .question-title {
    font-size: 1.4rem;
  }
  
  .nav-button,
  .action-button {
    padding: 1rem;
    font-size: 1rem;
  }
}

@media (min-width: 769px) {
  .back-link {
    display: none;
  }
}

:root {
  --color-primary: #4a6fff;
  --color-primary-dark: #3a5fef;
  --color-text-primary: #ffffff;
  --color-text-secondary: #a0a0c0;
}
</style>