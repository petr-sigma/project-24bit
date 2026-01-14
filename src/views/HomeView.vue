<template>
  <div class="home">
    <NavigationOne />
    
    <main>
      <section class="hero">
        <div class="hero-content">
          <div class="hero-badge">Для начинающих</div>
          <h1>
            Создай свою <span class="highlight">первую игру</span>
            <span class="hero-emoji">🎮</span>
          </h1>
          <p class="hero-sub">
            Не знаешь, с какого движка начать? Мы поможем выбрать инструмент.
          </p>
          
          <div class="hero-btns">
            <router-link to="/test" class="btn main-btn">
              <span class="btn-icon">🎯</span>
              Пройти тест
              <span class="btn-hint">2 минуты</span>
            </router-link>
            
            <div class="hero-scroll" @click="scrollToEngines">
              Или изучи варианты
              <div class="scroll-arrow">↓</div>
            </div>
          </div>
        </div>
        
        <div class="hero-stats">
          <div class="stat">
            <div class="stat-top">
              <span class="stat-number">3</span>
              <span class="stat-plus">+</span>
            </div>
            <div class="stat-label">Популярных движка</div>
          </div>
          
          <div class="stat">
            <div class="stat-top">
              <span class="stat-number">100%</span>
            </div>
            <div class="stat-label">Бесплатных материалов</div>
          </div>
          
          <div class="stat">
            <div class="stat-top">
              <span class="stat-number">5</span>
              <span class="stat-step">шагов</span>
            </div>
            <div class="stat-label">От новичка до разработчика</div>
          </div>
        </div>
      </section>

      <section id="engines" class="engines" ref="enginesSection">
        <div class="section-header">
          <h2>Игровые движки</h2>
          <p class="section-sub">
            Каждый инструмент имеет свои сильные стороны.
          </p>
        </div>
        
        <div class="engine-grid">
          <div class="engine-card unity-card" @click="goToEngine('unity')">
            <div class="engine-header">
              <div class="engine-icon" style="background: linear-gradient(135deg, #1a1a3a, #2a2a5a)">U</div>
              <div class="engine-badge">Самый популярный</div>
            </div>
            <div class="engine-content">
              <h3>Unity</h3>
              <div class="engine-rating">
                <span class="rating-label">Для новичков:</span>
                <div class="rating-stars">★★★★★</div>
              </div>
              <p class="engine-desc">
                Универсальный движок для 2D и 3D игр. Более 50% мобильных игр созданы на Unity.
              </p>
              <div class="engine-features">
                <span class="feature">C#</span>
                <span class="feature">Asset Store</span>
                <span class="feature">Кроссплатформа</span>
              </div>
            </div>
            <div class="engine-footer">
              <span class="engine-more">Подробнее →</span>
            </div>
          </div>
          
          <div class="engine-card unreal-card" @click="goToEngine('unreal')">
            <div class="engine-header">
              <div class="engine-icon" style="background: linear-gradient(135deg, #0a0a1a, #1a1a3a)">U</div>
              <div class="engine-badge epic">Epic Games</div>
            </div>
            <div class="engine-content">
              <h3>Unreal Engine</h3>
              <div class="engine-rating">
                <span class="rating-label">Для графики:</span>
                <div class="rating-stars">★★★★★</div>
              </div>
              <p class="engine-desc">
                Мощный движок для AAA-проектов с фотореалистичной графикой.
              </p>
              <div class="engine-features">
                <span class="feature">C++</span>
                <span class="feature">Blueprint</span>
                <span class="feature">Высокая графика</span>
              </div>
            </div>
            <div class="engine-footer">
              <span class="engine-more">Подробнее →</span>
            </div>
          </div>
          
          <div class="engine-card godot-card" @click="goToEngine('godot')">
            <div class="engine-header">
              <div class="engine-icon" style="background: linear-gradient(135deg, #1a3a1a, #2a5a2a)">G</div>
              <div class="engine-badge free">Бесплатно</div>
            </div>
            <div class="engine-content">
              <h3>Godot</h3>
              <div class="engine-rating">
                <span class="rating-label">Для обучения:</span>
                <div class="rating-stars">★★★★★</div>
              </div>
              <p class="engine-desc">
                Полностью бесплатный и открытый движок. Весит всего 60 МБ.
              </p>
              <div class="engine-features">
                <span class="feature">GDScript</span>
                <span class="feature">Открытый код</span>
                <span class="feature">Простой</span>
              </div>
            </div>
            <div class="engine-footer">
              <span class="engine-more">Подробнее →</span>
            </div>
          </div>
        </div>
        
        <div class="engines-note">
          <div class="note-icon">💡</div>
          <p>
            Не можешь выбрать? <router-link to="/test">Пройди тест</router-link>.
          </p>
        </div>
      </section>

      <section class="steps">
        <div class="section-header">
          <h2>Путь разработчика игр</h2>
          <p class="section-sub">
            5 шагов от новичка до создателя первой игры
          </p>
        </div>
        
        <div class="steps-timeline">
          <div class="step">
            <div class="step-marker">
              <div class="step-number">1</div>
              <div class="step-line"></div>
            </div>
            <div class="step-content">
              <h3>Изучение основ программирования</h3>
              <p>
                Начни с базовых концепций: переменные, условия, циклы, функции.
              </p>
              <div class="step-tip">
                <strong>Совет:</strong> Попробуй курс на Stepik
              </div>
            </div>
          </div>
          
          <div class="step">
            <div class="step-marker">
              <div class="step-number">2</div>
              <div class="step-line"></div>
            </div>
            <div class="step-content">
              <h3>Выбор и освоение движка</h3>
              <p>
                Пройди наш тест, чтобы определить подходящий движок.
              </p>
              <div class="step-tip">
                <strong>Совет:</strong> Выдели неделю на изучение
              </div>
            </div>
          </div>
          
          <div class="step">
            <div class="step-marker">
              <div class="step-number">3</div>
            </div>
            <div class="step-content">
              <h3>Создание первого проекта</h3>
              <p>
                Начни с простой игры: Pong, змейка или платформер.
              </p>
              <div class="step-tip">
                <strong>Совет:</strong> Не пытайся сделать уникальное
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="faq">
        <div class="section-header">
          <h2>Частые вопросы</h2>
        </div>
        
        <div class="faq-grid">
          <div class="faq-card">
            <div class="faq-icon">❓</div>
            <h3>С какого движка лучше начать?</h3>
            <p>
              Для новичков рекомендуем Unity или Godot.
            </p>
          </div>
          
          <div class="faq-card">
            <div class="faq-icon">💰</div>
            <h3>Нужны ли деньги для начала?</h3>
            <p>
              Нет, все три движка бесплатны для начинающих.
            </p>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="footer-content">
        <div class="footer-top">
          <div class="footer-logo">
            <span class="logo-icon">🎮</span>
            <span class="logo-text">GameGuide</span>
          </div>
        </div>
        
        <div class="footer-bottom">
          <p class="copyright">
             GameGuide | Проект для конкурса "24 BIT"
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import NavigationOne from '@/components/NavigationOne.vue'

const router = useRouter()
const enginesSection = ref(null)
const loadingUnreal = ref(false)

const checkOldAndroid = () => {
  if (/Android [4-6]/.test(navigator.userAgent)) {
    document.documentElement.style.fontSize = '14px'
  }
}

const goToEngine = (engine) => {
  if (engine === 'unreal') {
    loadingUnreal.value = true
    setTimeout(() => {
      loadingUnreal.value = false
      router.push(`/engine/${engine}`)
    }, 150)
  } else {
    router.push(`/engine/${engine}`)
  }
}

const scrollToEngines = () => {
  if (enginesSection.value) {
    enginesSection.value.scrollIntoView({ 
      behavior: 'smooth',
      block: 'start'
    })
  }
}

onMounted(() => {
  checkOldAndroid()
  
  if (/Safari/.test(navigator.userAgent) && !/Chrome/.test(navigator.userAgent)) {
    document.querySelectorAll('.engine-card').forEach(card => {
      card.style.transition = 'transform 0.2s'
    })
  }
})
</script>

<style scoped>
.home {
  background: #0a0a1a;
  color: white;
  min-height: 100vh;
}

.hero {
  padding: 2rem 1.5rem 4rem;
  background: #0a0a1a;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: -100px;
  right: -100px;
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(74, 111, 255, 0.15) 0%, transparent 70%);
}

@media (-moz-device-pixel-ratio: 1.1) {
  .hero::before {
    filter: blur(1px);
  }
}

.hero-content {
  max-width: 700px;
  margin: 0 auto 3rem;
  text-align: center;
}

.hero-badge {
  display: inline-block;
  background: rgba(74, 111, 255, 0.15);
  color: #4a6fff;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 500;
  margin-bottom: 1.5rem;
  border: 1px solid rgba(74, 111, 255, 0.3);
}

.hero h1 {
  font-size: clamp(2.2rem, 5vw, 3rem);
  line-height: 1.2;
  margin-bottom: 1rem;
}

.highlight {
  background: linear-gradient(90deg, #4a6fff, #8a6fff);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-emoji {
  display: inline-block;
  animation: bounce 2s infinite;
  margin-left: 0.3rem;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.hero-sub {
  font-size: 1.05rem;
  color: #ccccee;
  max-width: 500px;
  margin: 0 auto 2rem;
  line-height: 1.5;
}

.hero-btns {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.2rem;
}

.main-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.8rem;
  background: linear-gradient(135deg, #4a6fff, #8a6fff);
  color: white;
  padding: 1.1rem 2rem;
  border-radius: 30px;
  font-weight: 600;
  font-size: 1rem;
  text-decoration: none;
  transition: all 0.3s;
  box-shadow: 0 6px 20px rgba(74, 111, 255, 0.25);
}

.main-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(74, 111, 255, 0.35);
}

.btn-icon {
  font-size: 1.2rem;
}

.btn-hint {
  background: rgba(255, 255, 255, 0.2);
  padding: 0.25rem 0.6rem;
  border-radius: 12px;
  font-size: 0.85rem;
  font-weight: 500;
  margin-left: 0.5rem;
}

.hero-scroll {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  color: #aaaacc;
  cursor: pointer;
  transition: color 0.3s;
  font-size: 0.95rem;
}

.hero-scroll:hover {
  color: white;
}

.scroll-arrow {
  animation: bounceDown 1.5s infinite;
}

@keyframes bounceDown {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(4px); }
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1.5rem;
  max-width: 700px;
  margin: 0 auto;
}

.stat {
  text-align: center;
  padding: 1.2rem;
  background: rgba(20, 20, 40, 0.6);
  border-radius: 14px;
  border: 1px solid #222244;
}

.stat-top {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 0.2rem;
  margin-bottom: 0.4rem;
}

.stat-number {
  font-size: 2rem;
  font-weight: 700;
  color: #4a6fff;
}

.stat-plus {
  color: #4a6fff;
  font-size: 1.3rem;
}

.stat-step {
  color: #aaaacc;
  font-size: 0.9rem;
  margin-left: 0.2rem;
}

.stat-label {
  color: #ccccee;
  font-size: 0.9rem;
  line-height: 1.3;
}

section {
  padding: 3rem 1.5rem;
}

.section-header {
  text-align: center;
  max-width: 700px;
  margin: 0 auto 2.5rem;
}

h2 {
  font-size: clamp(1.8rem, 4vw, 2.2rem);
  margin-bottom: 0.8rem;
}

.section-sub {
  color: #aaaacc;
  font-size: 1.05rem;
  line-height: 1.4;
}

.engines {
  background: #0f0f1f;
}

.engine-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.8rem;
  max-width: 900px;
  margin: 0 auto 2.5rem;
}

.engine-card {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 18px;
  border: 1px solid #222244;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.25s;
}

.engine-card:hover {
  transform: translateY(-6px);
  border-color: #4a6fff;
  box-shadow: 0 12px 25px rgba(0, 0, 0, 0.25);
}

.unity-card:hover {
  transform: translateY(-5px) scale(1.01);
}

.unreal-card:hover {
  transform: translateY(-7px);
}

.godot-card:hover {
  transform: translateY(-4px) rotate(0.5deg);
}

.unreal-card.graphics-loading {
  opacity: 0.8;
}

.engine-header {
  padding: 1.2rem 1.2rem 0;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.engine-icon {
  width: 54px;
  height: 54px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6rem;
  font-weight: 700;
  color: white;
}

.engine-badge {
  background: rgba(74, 111, 255, 0.15);
  color: #4a6fff;
  padding: 0.35rem 0.7rem;
  border-radius: 10px;
  font-size: 0.8rem;
  font-weight: 500;
}

.engine-badge.epic {
  background: rgba(255, 107, 107, 0.15);
  color: #ff6b6b;
}

.engine-badge.free {
  background: rgba(58, 123, 58, 0.15);
  color: #3a7b3a;
}

.engine-content {
  padding: 1.2rem;
}

.engine-card h3 {
  font-size: 1.4rem;
  margin-bottom: 0.8rem;
}

.engine-rating {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  margin-bottom: 0.8rem;
  flex-wrap: wrap;
}

.rating-label {
  color: #aaaacc;
  font-size: 0.85rem;
}

.rating-stars {
  color: #ffd700;
  font-size: 0.95rem;
}

.engine-desc {
  color: #ccccee;
  margin-bottom: 1.2rem;
  line-height: 1.4;
  font-size: 0.92rem;
}

.engine-features {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.feature {
  background: rgba(74, 111, 255, 0.1);
  color: #4a6fff;
  padding: 0.35rem 0.7rem;
  border-radius: 10px;
  font-size: 0.8rem;
}

.engine-footer {
  padding: 0.8rem 1.2rem;
  border-top: 1px solid #222244;
  background: rgba(0, 0, 0, 0.15);
}

.engine-more {
  color: #4a6fff;
  font-weight: 500;
  font-size: 0.9rem;
}

.engines-note {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  background: rgba(74, 111, 255, 0.1);
  border-radius: 14px;
  padding: 1.2rem;
  max-width: 700px;
  margin: 0 auto;
  border: 1px solid rgba(74, 111, 255, 0.2);
}

.note-icon {
  font-size: 1.8rem;
}

.engines-note p {
  color: #ccccee;
  line-height: 1.4;
  font-size: 0.95rem;
}

.engines-note a {
  color: #4a6fff;
  text-decoration: none;
  font-weight: 500;
}

.steps {
  background: #0a0a1a;
}

.steps-timeline {
  max-width: 700px;
  margin: 0 auto;
}

.step {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 2.2rem;
}

.step:last-child {
  margin-bottom: 0;
}

.step-marker {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex-shrink: 0;
}

.step-number {
  width: 44px;
  height: 44px;
  background: linear-gradient(135deg, #4a6fff, #8a6fff);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 0.8rem;
}

.step-line {
  flex: 1;
  width: 2px;
  background: linear-gradient(to bottom, #4a6fff, transparent);
}

.step:last-child .step-line {
  display: none;
}

.step-content h3 {
  color: #4a6fff;
  margin-bottom: 0.6rem;
  font-size: 1.2rem;
}

.step-content p {
  color: #ccccee;
  margin-bottom: 0.8rem;
  line-height: 1.5;
  font-size: 0.95rem;
}

.step-tip {
  background: rgba(20, 20, 40, 0.6);
  border-radius: 10px;
  padding: 0.8rem;
  border-left: 3px solid #4a6fff;
  font-size: 0.9rem;
}

.step-tip strong {
  color: #4a6fff;
}

.faq-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
  max-width: 700px;
  margin: 0 auto;
}

.faq-card {
  background: rgba(20, 20, 40, 0.8);
  border-radius: 16px;
  padding: 1.5rem;
  border: 1px solid #222244;
  transition: transform 0.25s;
}

.faq-card:hover {
  transform: translateY(-3px);
  border-color: #4a6fff;
}

.faq-icon {
  font-size: 2rem;
  margin-bottom: 0.8rem;
}

.faq-card h3 {
  color: #4a6fff;
  margin-bottom: 0.6rem;
  font-size: 1.2rem;
}

.faq-card p {
  color: #ccccee;
  line-height: 1.4;
  font-size: 0.92rem;
}

.footer {
  background: #0a0a1a;
  border-top: 1px solid #222244;
  padding: 2.5rem 1.5rem 1.5rem;
  margin-top: 2rem;
}

.footer-content {
  max-width: 1000px;
  margin: 0 auto;
}

.footer-top {
  text-align: center;
  margin-bottom: 2rem;
}

.footer-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  margin-bottom: 0.8rem;
}

.logo-icon {
  font-size: 1.8rem;
}

.logo-text {
  font-size: 1.3rem;
  font-weight: 700;
}

.footer-bottom {
  text-align: center;
  padding-top: 1.5rem;
  border-top: 1px solid #222244;
}

.copyright {
  color: #666688;
  font-size: 0.85rem;
}

@media (max-width: 768px) {
  .hero {
    padding: 1.5rem 1rem 2.5rem;
  }
  
  section {
    padding: 2.5rem 1rem;
  }
  
  .hero-stats {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .engine-grid {
    grid-template-columns: 1fr;
    gap: 1.2rem;
  }
  
  .step {
    flex-direction: column;
    gap: 0.8rem;
    margin-bottom: 2rem;
  }
  
  .step-marker {
    flex-direction: row;
    gap: 0.8rem;
    align-items: center;
  }
  
  .step-number {
    margin-bottom: 0;
  }
  
  .step-line {
    width: 30px;
    height: 2px;
    background: linear-gradient(to right, #4a6fff, transparent);
  }
  
  .faq-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
}

@media (max-width: 480px) {
  .hero h1 {
    font-size: 1.8rem;
  }
  
  .main-btn {
    padding: 1rem 1.5rem;
    font-size: 0.95rem;
  }
  
  .engine-card, .faq-card {
    padding: 1.2rem;
  }
  
  .stat {
    padding: 1rem;
  }
}

@media not all and (min-resolution: 0.001dpcm) {
  @supports (-webkit-appearance: none) {
    .engine-card:hover {
      transform: translateY(-4px);
    }
  }
}
</style>