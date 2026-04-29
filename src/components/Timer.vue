<script setup>
import { ref, computed, onUnmounted } from 'vue'

const timeRemaining = ref(0) // in seconds
const isRunning = ref(false)
const isCountingUp = ref(false)
let intervalId = null

const customMinutes = ref(0)
const customSeconds = ref(0)

const setCustomTimer = () => {
  const totalSeconds = (Number(customMinutes.value) * 60) + (Number(customSeconds.value) || 0)
  if (totalSeconds > 0) {
    startTimer(totalSeconds)
  }
}

const formattedTime = computed(() => {
  const minutes = Math.floor(timeRemaining.value / 60)
  const seconds = timeRemaining.value % 60
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
})

const startTimer = (duration = 0) => {
  if (duration > 0) {
    timeRemaining.value = duration
    isCountingUp.value = false
  }

  if (timeRemaining.value <= 0 && !isCountingUp.value) return

  isRunning.value = true
  document.body.classList.remove('timer-alert') // 移除之前的閃爍

  intervalId = setInterval(() => {
    if (isCountingUp.value) {
      timeRemaining.value++
    } else {
      if (timeRemaining.value > 0) {
        timeRemaining.value--
      } else {
        stopTimer()
        triggerAlert()
      }
    }
  }, 1000)
}

const startStopwatch = () => {
  resetTimer()
  isCountingUp.value = true
  startTimer()
}

const pauseTimer = () => {
  isRunning.value = false
  clearInterval(intervalId)
}

const resetTimer = () => {
  stopTimer()
  timeRemaining.value = 0
  isCountingUp.value = false
  document.body.classList.remove('timer-alert')
}

const stopTimer = () => {
  isRunning.value = false
  clearInterval(intervalId)
  intervalId = null
}

const triggerAlert = () => {
  // 視覺閃爍提示
  document.body.classList.add('timer-alert')

  // 播放音效 (可選，需要一個音效檔案)
  // const audio = new Audio('/path/to/your/alert.mp3')
  // audio.play()

  // 閃爍一段時間後停止
  setTimeout(() => {
    document.body.classList.remove('timer-alert')
  }, 5000) // 閃爍 5 秒
}

onUnmounted(() => {
  stopTimer()
  document.body.classList.remove('timer-alert')
})
</script>

<template>
  <div class="timer card">
    <div class="timer-icon">⏱️</div>
    <h2>報告計時器</h2>
    
    <div class="timer-display" :class="{ warning: !isCountingUp && timeRemaining < 30 && timeRemaining > 0 }">
      {{ formattedTime }}
    </div>

    <div class="control-buttons">
      <button @click="startTimer()" :disabled="isRunning || timeRemaining <= 0" class="start-btn">
        {{ timeRemaining > 0 ? '繼續' : '開始' }}
      </button>
      <button @click="pauseTimer" :disabled="!isRunning" class="pause-btn">暫停</button>
      <button @click="resetTimer" :disabled="timeRemaining === 0 && !isRunning" class="reset-btn">重置</button>
    </div>

    <div class="preset-buttons">
      <button @click="startTimer(1 * 60)" :disabled="isRunning">1 分鐘</button>
      <button @click="startTimer(3 * 60)" :disabled="isRunning">3 分鐘</button>
      <button @click="startTimer(5 * 60)" :disabled="isRunning">5 分鐘</button>
      <button @click="startTimer(10 * 60)" :disabled="isRunning">10 分鐘</button>
      <button @click="startStopwatch" :disabled="isRunning" class="stopwatch-btn">⏱️ 秒錶模式</button>
    </div>

    <div class="custom-timer-input">
      <input v-model.number="customMinutes" type="number" min="0" placeholder="分">
      <span>分</span>
      <input v-model.number="customSeconds" type="number" min="0" max="59" placeholder="秒">
      <span>秒</span>
      <button @click="setCustomTimer" :disabled="isRunning" class="set-btn">設定時間</button>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  padding: 2rem 3rem;
  border-radius: 20px;
  box-shadow: var(--card-shadow);
  max-width: 650px;
  margin: 0 auto;
  text-align: center;
}

.timer-icon { font-size: 3rem; margin-bottom: 0.5rem; }
h2 { margin: 0 0 1.5rem 0; color: var(--forest-green); letter-spacing: 1px; font-size: 1.8rem; }

.timer-display {
  font-size: 7.5rem;
  font-weight: 800;
  margin: 2rem 0;
  line-height: 1;
  font-variant-numeric: tabular-nums;
  color: var(--forest-green);
  text-shadow: 0 4px 10px rgba(0,0,0,0.05);
  transition: color 0.3s ease;
}

.timer-display.warning { color: #e03131; animation: pulse 1s infinite; }
@keyframes pulse { 0% { transform: scale(1); } 50% { transform: scale(1.05); } 100% { transform: scale(1); } }

.control-buttons button, .preset-buttons button, .custom-timer-input button {
  background: var(--leaf-green);
  color: white;
  border: none;
  padding: 0.8rem 1.5rem;
  font-size: 1.1rem;
  border-radius: 30px;
  cursor: pointer;
  margin: 0.5rem;
  transition: background-color 0.3s;
}

.control-buttons button:hover:not(:disabled), .preset-buttons button:hover:not(:disabled), .custom-timer-input button:hover:not(:disabled) {
  background-color: #66bb6a;
}

.preset-buttons button {
  background: white;
  color: var(--forest-green);
  border: 1px solid var(--accent-green);
}

.stopwatch-btn {
  background: var(--accent-green) !important;
  color: var(--forest-green) !important;
}

.control-buttons button:disabled, .preset-buttons button:disabled, .custom-timer-input button:disabled {
  background-color: #e9ecef;
  color: #adb5bd;
  cursor: not-allowed;
}

.pause-btn { background-color: var(--wood-brown); }
.pause-btn:hover:not(:disabled) { background-color: #795548; }

.reset-btn { background-color: #ef5350; }
.reset-btn:hover:not(:disabled) { background-color: #e53935; }

.preset-buttons {
  margin-top: 2rem;
  border-top: 1px solid #eee;
  padding-top: 1.5rem;
}

.custom-timer-input {
  margin-top: 1.5rem;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  font-weight: 600;
  color: var(--forest-green);
}

.custom-timer-input input {
  width: 70px;
  padding: 8px;
  border: 2px solid var(--accent-green);
  border-radius: 12px;
  text-align: center;
  font-size: 1.2rem;
  background: rgba(255, 255, 255, 0.5);
  color: var(--forest-green);
  outline: none;
}

.custom-timer-input .set-btn {
  background: var(--wood-brown);
}
</style>

<style>
/* 全域樣式，用於時間結束時的閃爍效果 */
body.timer-alert {
  animation: timerFlash 0.5s infinite alternate;
}

@keyframes timerFlash {
  from { background-color: var(--earth-tan); }
  to { background-color: #ffe0b2; } /* 淺橘色閃爍 */
}
</style>