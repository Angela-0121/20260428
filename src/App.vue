<script setup>
import { ref } from 'vue'
import RandomPicker from './components/RandomPicker.vue'
import Scoreboard from './components/Scoreboard.vue'
import Timer from './components/Timer.vue'
import ExamSystem from './components/ExamSystem.vue'
import RealtimeQA from './components/RealtimeQA.vue'
import Whiteboard from './components/Whiteboard.vue'

const currentTool = ref('picker')
</script>

<template>
  <div class="forest-app-root">
    <!-- 全螢幕動態背景 -->
    <div class="forest-bg-wrapper">
      <div class="sun-rays"></div>
      <div class="moving-leaves"></div>
      <!-- 螢火蟲特效 -->
      <div class="firefly" style="top: 25%; left: 15%; animation-delay: 0s;"></div>
      <div class="firefly" style="top: 45%; left: 85%; animation-delay: 1.5s;"></div>
      <div class="firefly" style="top: 65%; left: 25%; animation-delay: 3s;"></div>
      <div class="firefly" style="top: 15%; left: 70%; animation-delay: 4.5s;"></div>
    </div>

    <!-- 頂部導覽列 -->
    <nav class="forest-nav">
      <div class="menu-side left"> <!-- 左側選單 -->
        <button 
          :class="{ active: currentTool === 'picker' }" 
          @click="currentTool = 'picker'"
        >
          <span class="btn-icon">🍃</span> 隨機抽籤
        </button>
        <button 
          :class="{ active: currentTool === 'score' }" 
          @click="currentTool = 'score'"
        >
          <span class="btn-icon">🏆</span> 小組計分
        </button>
        <button 
          :class="{ active: currentTool === 'timer' }" 
          @click="currentTool = 'timer'"
        >
          <span class="btn-icon">⏱️</span> 報告計時
        </button>
      </div>
      
      <div class="nav-brand">
        <span class="nav-icon">🌲</span>
        <h1>森林教學工具箱</h1>
      </div>

      <div class="menu-side right">
        <button 
          :class="{ active: currentTool === 'exam' }" 
          @click="currentTool = 'exam'"
        >
          <span class="btn-icon">📝</span> 數位測驗
        </button>
        <button 
          :class="{ active: currentTool === 'qa' }" 
          @click="currentTool = 'qa'"
        >
          <span class="btn-icon">📊</span> 即時反饋
        </button>
        <button 
          :class="{ active: currentTool === 'whiteboard' }" 
          @click="currentTool = 'whiteboard'"
        >
          <span class="btn-icon">🎨</span> 森林黑板
        </button>
      </div>
    </nav>

    <!-- 主要內容區域，根據 currentTool 顯示不同元件 -->
    <main class="content">
      <Transition name="fade" mode="out-in">
        <div :key="currentTool" class="tool-wrapper"> <!-- 使用 key 觸發元件重新渲染/銷毀 -->
          <RandomPicker v-if="currentTool === 'picker'" />
          <Scoreboard v-else-if="currentTool === 'score'" />
          <Timer v-else-if="currentTool === 'timer'" />
          <ExamSystem v-else-if="currentTool === 'exam'" />
          <RealtimeQA v-else-if="currentTool === 'qa'" /> 
          <Whiteboard v-else-if="currentTool === 'whiteboard'" />
        </div>
      </Transition>
    </main>
  </div>
</template>

<style>
:root {
  --forest-green: #1b4332;
  --leaf-green: #40916c;
  --accent-green: #95d5b2;
  --wood-brown: #6d4c41;
  --earth-tan: #f8f9fa;
  --glass-bg: rgba(255, 255, 255, 0.85);
  --card-shadow: 0 20px 60px rgba(0, 0, 0, 0.12);
}

body {
  margin: 0;
  background: #081c15; /* 深色基調 */
  min-height: 100vh;
  font-family: 'Inter', 'PingFang TC', system-ui, -apple-system, sans-serif;
  color: var(--forest-green);
}

.forest-app-root {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  position: relative;
  overflow-x: hidden;
}

/* 動態背景容器 */
.forest-bg-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  background: linear-gradient(180deg, #1b4332 0%, #081c15 100%);
  overflow: hidden;
}

/* 模擬陽光射入 */
.sun-rays {
  position: absolute;
  top: -50%;
  left: -20%;
  width: 150%;
  height: 200%;
  background: radial-gradient(circle at center, rgba(149, 213, 178, 0.15) 0%, transparent 70%);
  filter: blur(80px);
  animation: sun-move 20s infinite alternate ease-in-out;
}

/* 漂浮的葉子與塵埃 */
.moving-leaves::before, .moving-leaves::after {
  content: "🍃";
  position: absolute;
  font-size: 2rem;
  opacity: 0.2;
  animation: leaf-float 15s infinite linear;
}

.moving-leaves::after {
  content: "🌿";
  left: 80%;
  animation-duration: 25s;
  animation-delay: -5s;
}

.forest-nav {
  background: rgba(8, 28, 21, 0.7);
  backdrop-filter: blur(15px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  color: white;
  padding: 0.75rem 2rem;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 2rem;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}

/* 導航欄兩側的裝飾性葉子線條 */
.forest-nav::before, .forest-nav::after {
  position: absolute;
  font-size: 3.5rem;
  opacity: 0.1;
  pointer-events: none;
  filter: brightness(0) invert(1); /* 轉為白色的線條剪影感 */
  line-height: 1;
}

.forest-nav::before {
  content: "🌿";
  left: 3rem;
  transform: rotate(-20deg);
}

.forest-nav::after {
  content: "🍃";
  right: 3rem;
  transform: rotate(20deg);
}

.nav-brand { display: flex; align-items: center; gap: 10px; min-width: 250px; justify-content: center; }
.nav-brand h1 { font-size: 1.3rem; margin: 0; font-weight: 800; letter-spacing: 0.5px; color: #ffffff; }
.nav-icon { 
  font-size: 1.5rem; 
  color: #ffffff; 
  animation: icon-breath 3s infinite ease-in-out;
  display: inline-block;
} /* 確保主品牌圖示為純白色並增加呼吸感 */

.menu-side { display: flex; align-items: center; gap: 0.75rem; flex: 1; }
.menu-side.left { justify-content: flex-end; }
.menu-side.right { justify-content: flex-start; }

.menu-side button {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.8);
  padding: 0.6rem 1.2rem;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 125px;
  gap: 6px;
  font-weight: 500;
  font-size: 0.95rem;
  backdrop-filter: blur(4px);
}
.menu-side button .btn-icon {
  color: #ffffff; /* 讓按鈕內的圖示也為純白色 */
}

.menu-side button.active {
  background: linear-gradient(135deg, #ffffff 0%, #f0fdf4 100%);
  color: var(--forest-green);
  transform: translateY(-3px);
  border-color: rgba(255, 255, 255, 0.8);
  box-shadow: 
    0 0 15px rgba(149, 213, 178, 0.6), 
    0 0 30px rgba(64, 145, 108, 0.2),
    inset 0 0 8px rgba(255, 255, 255, 0.8);
}

.menu-side button:hover:not(.active) {
  background: rgba(255, 255, 255, 0.15);
  color: white;
  border-color: rgba(255, 255, 255, 0.4);
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.1);
  transform: translateY(-1px);
}

.content {
  flex: 1;
  padding: 2rem;
  display: flex;
  justify-content: center;
  align-items: flex-start; /* 頂部對齊，避免過度拉伸 */
}

.tool-wrapper {
  width: 100%;
  max-width: 1100px; /* 恢復黃金視覺寬度 */
}

/* 切換動畫 */
.fade-enter-active, .fade-leave-active {
  transition: all 0.4s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

/* 動畫定義 */
@keyframes sun-move {
  from { transform: translate(-5%, -5%) rotate(0deg); }
  to { transform: translate(5%, 5%) rotate(5deg); }
}

@keyframes leaf-float {
  0% { transform: translateY(110vh) translateX(0) rotate(0deg); opacity: 0; }
  10% { opacity: 0.2; }
  90% { opacity: 0.2; }
  100% { transform: translateY(-10vh) translateX(50px) rotate(360deg); opacity: 0; }
}

/* 標題圖示呼吸動畫 */
@keyframes icon-breath {
  0%, 100% { transform: scale(1); filter: drop-shadow(0 0 2px rgba(255,255,255,0.5)); }
  50% { transform: scale(1.2); filter: drop-shadow(0 0 10px var(--accent-green)); }
}

/* 螢火蟲樣式 */
.firefly {
  position: absolute;
  width: 4px;
  height: 4px;
  background: #fff;
  border-radius: 50%;
  box-shadow: 0 0 12px 3px var(--accent-green);
  opacity: 0;
  animation: firefly-glow 6s infinite ease-in-out;
  pointer-events: none;
  z-index: 0;
}

@keyframes firefly-glow {
  0%, 100% { opacity: 0; transform: translate(0, 0) scale(0.5); }
  30%, 70% { opacity: 0.5; }
  50% { opacity: 0.8; transform: translate(40px, -50px) scale(1.2); }
}
</style>
