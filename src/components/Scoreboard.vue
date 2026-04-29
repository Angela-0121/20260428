<script setup>
import { ref, computed, watch } from 'vue'

const STORAGE_KEY = 'forest-scoreboard-data'

const generateId = () => Date.now() + Math.random()

const defaultGroups = () => [
  { id: generateId() + 1, name: '貓頭鷹組', score: 0 },
  { id: generateId() + 2, name: '小狐狸組', score: 0 },
  { id: generateId() + 3, name: '松鼠組', score: 0 }
]

// 安全的初始化函式
const getInitialData = () => {
  try {
    const savedData = localStorage.getItem(STORAGE_KEY)
    if (!savedData) return defaultGroups()

    const parsed = JSON.parse(savedData)
    // 如果存儲的不是陣列，或是空陣列，就恢復預設值
    if (!Array.isArray(parsed) || parsed.length === 0) {
      return defaultGroups()
    }

    // 修復資料：確保每一組都有唯一的 id
    return parsed.map(g => ({
      ...g,
      id: g.id || generateId()
    }))
  } catch (e) {
    console.error("讀取計分板資料失敗，恢復預設值", e)
    return defaultGroups()
  }
}

const groups = ref(getInitialData())

const newGroupName = ref('')

const addGroup = () => {
  if (newGroupName.value.trim()) {
    groups.value.push({
      id: generateId(),
      name: newGroupName.value.trim(),
      score: 0
    })
    newGroupName.value = ''
  }
}

const removeGroup = (id) => {
  if (confirm('確定要刪除這個小組嗎？')) {
    const index = groups.value.findIndex(g => g.id === id)
    if (index !== -1) {
      groups.value.splice(index, 1)
    }
  }
}

// 監聽數據變化：只要分數變動，就同步到 localStorage
watch(() => groups.value, (newVal) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(newVal))
}, { deep: true })

const sortedGroups = computed(() => {
  return [...(groups.value || [])].sort((a, b) => b.score - a.score)
})

const updateScore = (group, amount) => {
  group.score += amount
}

// 手動重置功能
const resetScores = () => {
  if (confirm('🌳 森林守護者提醒：確定要清空所有小組的分數嗎？')) {
    groups.value.forEach(g => g.score = 0)
  }
}
</script>

<template>
  <div class="scoreboard card">
    <div class="card-header">
      <span class="title-icon">🏆</span>
      <h2>森林競賽計分板</h2>
    </div>
    
    <TransitionGroup name="list" tag="div" class="group-list">
      <div v-for="(group, index) in sortedGroups" :key="group.id" class="group-item" :class="{ leader: index === 0 && group.score > 0 }">
        <div class="rank-badge">{{ index + 1 }}</div>
        <input v-model="group.name" class="group-name-input" placeholder="輸入組名">
        <div class="score-controls">
          <button @click="updateScore(group, -1)" class="btn-sub">-</button>
          <span class="score-number">{{ group.score }}</span>
          <button @click="updateScore(group, 1)" class="btn-add">+</button>
          <button @click="updateScore(group, 5)" class="btn-bonus">+5</button>
          <button @click="removeGroup(group.id)" class="btn-delete" title="刪除組別">×</button>
        </div>
      </div>
    </TransitionGroup>

    <div class="admin-controls">
      <div class="add-group-form">
        <input v-model="newGroupName" placeholder="新組別名稱..." @keyup.enter="addGroup">
        <button @click="addGroup" class="add-btn">➕ 新增組別</button>
      </div>
      <button @click="resetScores" class="reset-all-btn">
        <span class="icon">🔄</span> 重置所有計分
      </button>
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
  max-width: 950px;
  margin: 0 auto;
}

.card-header { margin-bottom: 1rem; }
.card-header h2 { margin: 0; font-size: 2.2rem; color: var(--forest-green); font-weight: 800; }
.title-icon { font-size: 2rem; display: block; margin-bottom: 0.2rem; }

.group-list { margin-top: 10px; }

.group-item {
  display: flex;
  align-items: center;
  padding: 1rem 2rem;
  background: white;
  margin-bottom: 1rem;
  border-radius: 16px;
  transition: all 0.3s ease;
  border: 1px solid #edf2f4;
}

.group-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
}

.group-item.leader {
  border: 2px solid var(--accent-green);
  background: #f7fffb;
  transform: scale(1.02);
  box-shadow: 0 4px 15px rgba(64, 145, 108, 0.1);
}

.rank-badge {
  width: 45px;
  height: 45px;
  background: var(--earth-tan);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1.5rem;
  margin-right: 1.5rem;
  color: var(--wood-brown);
}

.leader .rank-badge { background: var(--leaf-green); color: white; }

.group-name-input { 
  font-size: 1.8rem; 
  font-weight: 700; 
  flex: 1; 
  text-align: center; 
  border: none; 
  background: transparent;
  color: var(--forest-green);
  padding: 8px;
  border-radius: 8px;
  width: 100%;
  transition: all 0.2s;
  margin: 0 1rem;
}
.group-name-input:hover { background: rgba(0,0,0,0.02); }
.group-name-input:focus { background: rgba(0,0,0,0.05); outline: none; box-shadow: inset 0 -2px 0 var(--accent-green); }

.score-number { font-size: 2.8rem; font-weight: 900; min-width: 100px; color: var(--leaf-green); font-family: 'Inter', sans-serif; }

.score-controls { display: flex; align-items: center; gap: 10px; }
.score-controls button {
  border: none;
  width: 45px;
  height: 40px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 700;
  font-size: 1.2rem;
  transition: all 0.2s;
}

.btn-sub { background: #f1f3f5; color: #666; }
.btn-add { background: var(--wood-brown); color: white; }
.btn-bonus { background: var(--leaf-green); color: white; width: auto !important; padding: 0 15px; }
.btn-delete { 
  background: #ff8787 !important; 
  color: white !important; 
  font-size: 1.5rem !important;
  line-height: 1;
  margin-left: 10px;
}
.score-controls button:hover { opacity: 0.9; transform: scale(1.05); }

.list-move {
  transition: transform 0.5s ease;
}

.admin-controls {
  margin-top: 30px;
  padding-top: 20px;
  border-top: 2px dashed var(--earth-tan);
}

.add-group-form {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-bottom: 20px;
}

.add-group-form input {
  padding: 10px 15px;
  border: 2px solid var(--accent-green);
  border-radius: 20px;
  outline: none;
}

.add-btn {
  background: var(--leaf-green);
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 600;
}

.reset-all-btn {
  background: #e57373 !important; /* 淡淡的紅色提醒 */
  color: white;
  border: none;
  padding: 10px 25px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: opacity 0.3s;
}
</style>