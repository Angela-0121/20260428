<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const canvasRef = ref(null)
let ctx = null
let isDrawing = false
let lastX = 0
let lastY = 0

const currentColor = ref('#000000') // Default color is black
const currentWidth = ref(5) // Default brush size
const isEraser = ref(false) // 是否為橡皮擦模式

const colorPalette = [
  '#000000', // 黑色
  '#1b4332', // 深森林綠
  '#40916c', // 葉綠
  '#6d4c41', // 木褐
  '#f4a261', // 土黃
  '#e63946'  // 醒目紅
]

onMounted(() => {
  const canvas = canvasRef.value
  if (canvas) {
    ctx = canvas.getContext('2d')
    // Set canvas size to fill its parent or a reasonable default
    // We'll set it dynamically to fill the container
    const container = canvas.parentElement;
    canvas.width = container.offsetWidth;
    canvas.height = container.offsetHeight;

    ctx.lineJoin = 'round'
    ctx.lineCap = 'round'

    canvas.addEventListener('mousedown', startDrawing)
    canvas.addEventListener('mousemove', draw)
    canvas.addEventListener('mouseup', stopDrawing)
    canvas.addEventListener('mouseout', stopDrawing)

    // For touch devices
    canvas.addEventListener('touchstart', (e) => {
      e.preventDefault(); // Prevent scrolling
      const touch = e.touches[0];
      const rect = canvas.getBoundingClientRect();
      startDrawing({ offsetX: touch.clientX - rect.left, offsetY: touch.clientY - rect.top });
    });
    canvas.addEventListener('touchmove', (e) => {
      e.preventDefault();
      const touch = e.touches[0];
      const rect = canvas.getBoundingClientRect();
      draw({ offsetX: touch.clientX - rect.left, offsetY: touch.clientY - rect.top });
    });
    canvas.addEventListener('touchend', stopDrawing);
  }
})

onUnmounted(() => {
  const canvas = canvasRef.value
  if (canvas) {
    canvas.removeEventListener('mousedown', startDrawing)
    canvas.removeEventListener('mousemove', draw)
    canvas.removeEventListener('mouseup', stopDrawing)
    canvas.removeEventListener('mouseout', stopDrawing)

    canvas.removeEventListener('touchstart', startDrawing)
    canvas.removeEventListener('touchmove', draw)
    canvas.removeEventListener('touchend', stopDrawing)
  }
})

const startDrawing = (e) => {
  isDrawing = true
  ;[lastX, lastY] = [e.offsetX, e.offsetY]
}

const draw = (e) => {
  if (!isDrawing) return
  ctx.beginPath()
  // 切換模式：destination-out 為擦除模式，source-over 為正常繪圖
  ctx.globalCompositeOperation = isEraser.value ? 'destination-out' : 'source-over'
  ctx.strokeStyle = currentColor.value
  ctx.lineWidth = currentWidth.value
  ctx.moveTo(lastX, lastY)
  ctx.lineTo(e.offsetX, e.offsetY)
  ctx.stroke()
  ;[lastX, lastY] = [e.offsetX, e.offsetY]
}

const stopDrawing = () => {
  isDrawing = false
}

const clearCanvas = () => {
  if (ctx && canvasRef.value) {
    ctx.clearRect(0, 0, canvasRef.value.width, canvasRef.value.height)
  }
}

const changeColor = (color) => {
  currentColor.value = color
  isEraser.value = false // 切換顏色時自動關閉橡皮擦模式
}
</script>

<template>
  <div class="whiteboard card">
    <div class="card-header">
      <span class="title-icon">🎨</span>
      <h2>森林黑板</h2>
    </div>

    <div class="toolbar">
      <!-- 新增：工具模式切換 -->
      <div class="tool-group mode-toggle">
        <button 
          class="mode-btn" 
          :class="{ active: !isEraser }" 
          @click="isEraser = false"
          title="畫筆模式"
        >🖌️</button>
        <button 
          class="mode-btn" 
          :class="{ active: isEraser }" 
          @click="isEraser = true"
          title="橡皮擦模式"
        >🧽</button>
      </div>

      <div class="tool-group">
        <label>顏色：</label>
        <div class="palette">
          <button 
            v-for="color in colorPalette" 
            :key="color" 
            :style="{ backgroundColor: color }"
            :class="{ active: currentColor === color }"
            @click="changeColor(color)"
          ></button>
        </div>
        <input type="color" v-model="currentColor" title="自定義顏色" @input="isEraser = false">
      </div>

      <div class="tool-group brush-size">
        <label>粗細：</label>
        <input type="range" v-model="currentWidth" min="1" max="50">
        <span class="size-val">{{ currentWidth }}</span>
      </div>

      <button @click="clearCanvas" class="clear-btn">清空畫布</button>
    </div>

    <div class="canvas-container">
      <canvas ref="canvasRef"></canvas>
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
  max-width: 1200px;
  margin: 0 auto;
  text-align: center;
  display: flex;
  flex-direction: column;
  height: calc(100vh - 150px); /* Adjust height to fit screen without scroll */
}

.card-header { margin-bottom: 1rem; }
.card-header h2 { margin: 0; font-size: 2.2rem; color: var(--forest-green); font-weight: 800; }
.title-icon { font-size: 2rem; display: block; margin-bottom: 0.2rem; }

.toolbar {
  display: flex;
  justify-content: space-around;
  gap: 20px;
  margin-bottom: 1rem;
  align-items: center;
  background: rgba(255, 255, 255, 0.5);
  padding: 10px;
  border-radius: 15px;
}

.tool-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* 工具模式切換樣式 */
.mode-toggle {
  background: #f1f3f5;
  padding: 5px;
  border-radius: 12px;
  display: flex;
  gap: 5px;
}

.mode-btn {
  width: 40px;
  height: 40px;
  border: none;
  background: transparent;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1.3rem;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.mode-btn.active {
  background: white;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.mode-btn:hover:not(.active) {
  background: rgba(255,255,255,0.5);
}

.palette {
  display: flex;
  gap: 5px;
}

.palette button {
  width: 25px;
  height: 25px;
  border-radius: 50%;
  border: 2px solid transparent;
  cursor: pointer;
  transition: transform 0.2s;
}

.palette button.active {
  border-color: var(--forest-green);
  transform: scale(1.1);
}

.toolbar input[type="color"] {
  width: 30px;
  height: 30px;
  border: none;
  padding: 0;
  cursor: pointer;
  border-radius: 50%;
  overflow: hidden;
  background: transparent;
}

.toolbar input[type="color"]::-webkit-color-swatch-wrapper { padding: 0; }
.toolbar input[type="color"]::-webkit-color-swatch { border: none; border-radius: 50%; }

.brush-size input[type="range"] {
  cursor: pointer;
  accent-color: var(--leaf-green);
}

.size-val { min-width: 25px; font-weight: 600; }

.clear-btn {
  background: #ef5350;
  color: white;
  border: none;
  padding: 0.5rem 1.2rem;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 600;
}

.canvas-container {
  flex-grow: 1;
  background: #fdfdfd; /* Light background for drawing */
  border-radius: 10px;
  border: 1px solid #e0e0e0;
  overflow: hidden;
  position: relative;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
  cursor: crosshair;
}
</style>