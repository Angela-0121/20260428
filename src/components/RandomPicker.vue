<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import p5 from 'p5'

const STORAGE_KEY = 'forest-picker-names'
const HISTORY_KEY = 'forest-picker-history'
const defaultNames = "小明, 小華, 小紅, 阿強, 大為"

// 初始化：優先從本地儲存讀取名單，確保資料不因切換頁面消失
const savedNames = localStorage.getItem(STORAGE_KEY)
const namesInput = ref(savedNames || defaultNames)

// 監聽輸入變化：只要名單內容變動，就同步儲存到 localStorage
watch(namesInput, (newVal) => {
  localStorage.setItem(STORAGE_KEY, newVal)
})

// 歷史紀錄邏輯
const savedHistory = localStorage.getItem(HISTORY_KEY)
const drawnHistory = ref(savedHistory ? JSON.parse(savedHistory) : [])

watch(drawnHistory, (newVal) => {
  localStorage.setItem(HISTORY_KEY, JSON.stringify(newVal))
}, { deep: true })

const resetList = () => {
  if (confirm('🌳 森林提醒：確定要將抽籤名單重置，並清空歷史紀錄嗎？')) {
    namesInput.value = defaultNames
    drawnHistory.value = []
  }
}

const students = ref([])
const isRolling = ref(false)
const selectedName = ref('')
const p5Container = ref(null)
const nameDisplayRef = ref(null)
let p5Instance = null

// p5 慶祝動畫邏輯
const sketch = (p) => {
  let particles = []

  p.setup = () => {
    p.createCanvas(p.windowWidth, p.windowHeight).parent(p5Container.value)
  }

  p.draw = () => {
    p.clear()
    for (let i = particles.length - 1; i >= 0; i--) {
      particles[i].update()
      particles[i].show()
      if (particles[i].finished()) particles.splice(i, 1)
    }
  }

  p.windowResized = () => {
    p.resizeCanvas(p.windowWidth, p.windowHeight)
  }

  p.triggerConfetti = (originX, originY) => {
    for (let i = 0; i < 500; i++) {
      particles.push(new Particle(p, originX, originY))
    }
  }

  class Particle {
    constructor(p, originX, originY) {
      this.p = p
      this.x = originX
      this.y = originY
      this.vx = p.random(-25, 25)
      this.vy = p.random(-25, 25)
      this.w = p.random(6, 18)
      this.h = p.random(6, 18)
      this.angle = p.random(p.TWO_PI)
      this.angVel = p.random(-0.1, 0.1)
      this.alpha = 255
      this.color = [p.random(255), p.random(255), p.random(255)]
    }
    finished() { return this.alpha < 0 }
    update() {
      this.x += this.vx
      this.y += this.vy
      this.vy += 0.15 // 輕微重力
      this.vx *= 0.98 // 空氣阻力
      this.vy *= 0.98
      this.alpha -= 1.5 // 讓粒子存在久一點
      this.angle += this.angVel
    }
    show() {
      this.p.push()
      this.p.translate(this.x, this.y)
      this.p.rotate(this.angle)
      this.p.noStroke()
      this.p.fill(this.color[0], this.color[1], this.color[2], this.alpha)
      this.p.rectMode(this.p.CENTER)
      this.p.rect(0, 0, this.w, this.h)
      this.p.pop()
    }
  }
}

// 觸發背景金色閃爍
const triggerGoldenFlash = () => {
  document.body.classList.add('golden-flash')
  setTimeout(() => {
    document.body.classList.remove('golden-flash')
  }, 1500) // 動畫持續 1.5 秒
}

const startPick = () => {
  students.value = namesInput.value.split(',').map(n => n.trim()).filter(n => n)
  if (students.value.length === 0) return

  isRolling.value = true
  selectedName.value = ''
  
  let count = 0
  const maxCount = 20
  const interval = setInterval(() => {
    selectedName.value = students.value[Math.floor(Math.random() * students.value.length)]
    count++
    if (count > maxCount) {
      clearInterval(interval)
      isRolling.value = false
      if (p5Instance && nameDisplayRef.value) {
        const rect = nameDisplayRef.value.getBoundingClientRect()
        const centerX = rect.left + rect.width / 2
        const centerY = rect.top + rect.height / 2
        p5Instance.triggerConfetti(centerX, centerY)
      }
      triggerGoldenFlash() // 抽中時觸發金光閃爍
      drawnHistory.value.unshift(selectedName.value) // 加入歷史紀錄最前面
    }
  }, 100)
}

onMounted(() => {
  p5Instance = new p5(sketch)
})

onUnmounted(() => {
  if (p5Instance) p5Instance.remove()
})
</script>

<template>
  <div class="random-picker card">
    <h2>🍃 森林隨機抽籤機</h2>
    
    <div class="input-area">
      <textarea v-model="namesInput" placeholder="輸入名單 (用逗號隔開)"></textarea>
      <button @click="resetList" class="reset-list-btn">🔄 重置名單</button>
    </div>

    <div class="display-area">
      <div ref="nameDisplayRef" class="name-display" :class="{ rolling: isRolling }">
        {{ selectedName || '準備抽籤...' }}
      </div>
      <button @click="startPick" :disabled="isRolling" class="pick-btn">
        {{ isRolling ? '跳轉中...' : '開始抽籤' }}
      </button>
    </div>

    <!-- 歷史抽中名單 -->
    <div v-if="drawnHistory.length > 0" class="history-section">
      <h3>📜 歷史抽中名單</h3>
      <div class="history-tags">
        <span v-for="(name, idx) in drawnHistory" :key="idx" class="history-tag">{{ name }}</span>
      </div>
    </div>

    <div ref="p5Container" class="celebration-canvas"></div>
  </div>
</template>

<style scoped>
.card {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  padding: 2rem;
  border-radius: 20px;
  box-shadow: var(--card-shadow);
  max-width: 800px;
  margin: 0 auto;
  text-align: center;
}

textarea {
  width: 100%;
  height: 80px;
  border: 2px solid #ddd;
  border-radius: 10px;
  padding: 15px;
  font-size: 1.2rem;
  margin-bottom: 10px;
}

.reset-list-btn {
  background: rgba(255, 255, 255, 0.5);
  border: 1px solid #ddd;
  padding: 6px 16px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.9rem;
  color: var(--wood-brown);
  margin-bottom: 20px;
  transition: all 0.3s;
}
.reset-list-btn:hover { 
  background: #f8f9fa; 
  transform: translateY(-2px);
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}

.name-display {
  font-size: 4.5rem;
  font-weight: bold;
  height: 140px;
  color: var(--wood-brown);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 10px 0;
}

.rolling { color: var(--leaf-green); transform: scale(1.1); }

.pick-btn {
  background: var(--leaf-green);
  color: white;
  border: none;
  padding: 1rem 3rem;
  font-size: 1.5rem;
  border-radius: 50px;
  cursor: pointer;
}

.history-section {
  margin-top: 30px;
  padding-top: 20px;
  border-top: 2px dashed rgba(0,0,0,0.05);
  text-align: left;
}

.history-section h3 {
  font-size: 1.1rem;
  color: var(--wood-brown);
  margin-bottom: 10px;
}

.history-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.history-tag {
  background: rgba(255, 255, 255, 0.6);
  padding: 4px 12px;
  border-radius: 15px;
  font-size: 0.9rem;
  border: 1px solid #eee;
  color: var(--forest-green);
}

.celebration-canvas { position: fixed; top: 0; left: 0; width: 100%; pointer-events: none; }
</style>

<style>
/* 全域金色閃爍特效 */
body.golden-flash::after {
  content: "";
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(255, 215, 0, 0.3); /* 金色透明層 */
  pointer-events: none;
  z-index: 90; /* 位於內容上方，但導航列 (100) 下方 */
  animation: goldenFlashEffect 1.5s ease-out forwards;
}

@keyframes goldenFlashEffect {
  0% { opacity: 0; }
  20% { opacity: 1; filter: brightness(1.5); }
  100% { opacity: 0; }
}
</style>