<script setup>
import { ref, reactive, computed } from 'vue'

// 模擬投票數據
const pollState = reactive({
  isActive: false,
  question: '',
  options: ['', ''],
  votes: []
})

const newQuestion = ref('你覺得今天的森林探險難度如何？')
const tempOptions = ref(['太簡單了 🌿', '剛剛好 🌲', '有點挑戰 🌋', '迷路中 🐾'])

const startPoll = () => {
  pollState.question = newQuestion.value
  pollState.options = [...tempOptions.value]
  pollState.votes = new Array(tempOptions.value.length).fill(0)
  pollState.isActive = true
}

const stopPoll = () => {
  pollState.isActive = false
}

const castVote = (index) => {
  pollState.votes[index]++
}

const totalVotes = computed(() => pollState.votes.reduce((a, b) => a + b, 0))

const getPercentage = (count) => {
  if (totalVotes.value === 0) return 0
  return Math.round((count / totalVotes.value) * 100)
}
</script>

<template>
  <div class="realtime-qa card">
    <h2>📊 森林即時反饋</h2>

    <!-- 教師設定介面 -->
    <div v-if="!pollState.isActive" class="setup-area">
      <div class="input-group">
        <label>設定問題：</label>
        <input v-model="newQuestion" type="text" placeholder="輸入您的問題...">
      </div>
      <div class="options-setup">
        <label>投票選項：</label>
        <div v-for="(opt, idx) in tempOptions" :key="idx" class="opt-input">
          <input v-model="tempOptions[idx]" type="text" :placeholder="'選項 ' + (idx + 1)">
        </div>
      </div>
      <button @click="startPoll" class="action-btn">發起即時投票</button>
    </div>

    <!-- 進行中介面 (模擬學生端/投影看板) -->
    <div v-else class="poll-active">
      <div class="poll-header">
        <h3>{{ pollState.question }}</h3>
        <span class="vote-count">目前累積票數：{{ totalVotes }}</span>
      </div>

      <div class="poll-main">
        <!-- 投票按鈕 (模擬學生點擊) -->
        <div class="vote-buttons">
          <button 
            v-for="(opt, idx) in pollState.options" 
            :key="idx"
            @click="castVote(idx)"
            class="vote-btn"
          >
            {{ opt }}
          </button>
        </div>

        <!-- 統計圖表 (投影用) -->
        <div class="results-chart">
          <div v-for="(opt, idx) in pollState.options" :key="'res' + idx" class="result-row">
            <div class="label-info">
              <span>{{ opt }}</span>
              <span>{{ pollState.votes[idx] }} 票 ({{ getPercentage(pollState.votes[idx]) }}%)</span>
            </div>
            <div class="progress-bar">
              <div 
                class="progress-fill" 
                :style="{ width: getPercentage(pollState.votes[idx]) + '%' }"
              ></div>
            </div>
          </div>
        </div>
      </div>

      <button @click="stopPoll" class="action-btn outline">結束並重設</button>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  padding: 5rem;
  border-radius: 24px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.08);
  max-width: 1000px;
  margin: 0 auto;
  text-align: center;
}

.card h2 { font-size: 2.5rem; margin-bottom: 2rem; color: var(--forest-green); }

.input-group, .options-setup {
  text-align: left;
  margin-bottom: 1.5rem;
}

.input-group label, .options-setup label { font-size: 1.2rem; font-weight: 600; }

input[type="text"] {
  width: 100%;
  padding: 15px;
  font-size: 1.1rem;
  border: 2px solid var(--earth-tan);
  border-radius: 8px;
  margin-top: 5px;
}

.opt-input { margin-bottom: 8px; }

.action-btn {
  background: var(--forest-green);
  color: white;
  border: none;
  padding: 1.5rem 5rem;
  font-size: 1.6rem;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s;
}

.action-btn.outline {
  background: transparent;
  border: 2px solid var(--wood-brown);
  color: var(--wood-brown);
  margin-top: 2rem;
}

.poll-header {
  margin-bottom: 2rem;
  border-bottom: 2px solid var(--earth-tan);
  padding-bottom: 1rem;
}

.vote-count {
  font-size: 0.9rem;
  color: var(--leaf-green);
  font-weight: bold;
}

.poll-header h3 { font-size: 2.5rem; margin-bottom: 0.5rem; }
.vote-count { font-size: 1.3rem; }

.vote-buttons {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 2.5rem;
}

.vote-btn {
  padding: 25px;
  background: var(--earth-tan);
  border: 1px solid #ddd;
  border-radius: 16px;
  cursor: pointer;
  font-weight: 700;
  font-size: 1.5rem;
  transition: all 0.2s;
}

.result-row {
  margin-bottom: 15px;
  text-align: left;
}

.label-info {
  display: flex;
  justify-content: space-between;
  font-size: 1.2rem;
  margin-bottom: 5px;
}

.progress-bar {
  height: 35px;
  background: #eee;
  border-radius: 20px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: var(--leaf-green);
  transition: width 0.5s ease-out;
}
</style>