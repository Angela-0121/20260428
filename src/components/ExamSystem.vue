<script setup>
import { ref, computed, watch } from 'vue'

const STORAGE_KEY = 'forest-quiz-data'

const generateId = () => Date.now() + Math.random()

const defaultQuizData = () => [
  {
    id: generateId(),
    type: 'single',
    question: '哪種樹木通常被稱為「森林之王」？',
    options: ['松樹', '橡樹', '白樺', '楓樹'],
    answer: 1, // 橡樹
    explanation: '在許多西方文化中，橡樹因其長壽、堅硬的木質和巨大的樹冠而被視為力量的象徵。'
  },
  {
    id: generateId(),
    type: 'multiple',
    question: '以下哪些是森林對環境的好處？（複選）',
    options: ['產生氧氣', '調節氣候', '保持水土', '增加城市噪音'],
    answer: [0, 1, 2],
    explanation: '森林能透過光合作用產生氧氣，並透過蒸騰作用調節氣候，根系則能有效抓緊土壤。'
  },
  {
    id: generateId(),
    type: 'boolean',
    question: '所有森林都分佈在赤道附近。',
    options: ['正確', '錯誤'],
    answer: 1, // 錯誤
    explanation: '森林分佈廣泛，除了熱帶雨林，還有溫帶落葉林和寒帶針葉林（如泰加林）。'
  }
]

// 安全的初始化函式
const getInitialQuizData = () => {
  try {
    const savedData = localStorage.getItem(STORAGE_KEY)
    if (!savedData) return defaultQuizData()

    const parsed = JSON.parse(savedData)
    if (!Array.isArray(parsed) || parsed.length === 0) {
      return defaultQuizData()
    }

    return parsed.map(q => ({
      ...q,
      id: q.id || generateId() // 確保每個題目都有 ID
    }))
  } catch (e) {
    console.error("讀取測驗資料失敗，恢復預設值", e)
    return defaultQuizData()
  }
}

const quizData = ref(getInitialQuizData())

// 監聽 quizData 變化並保存到 localStorage
watch(quizData, (newVal) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(newVal))
}, { deep: true })

const step = ref('start') // start, quiz, result, manage
const userAnswers = ref({})
const submitted = ref(false)
const score = ref(0)
const stats = ref({ total: 0, correct: 0, wrong: 0 })

// 題目管理相關狀態
const editingQuestion = ref(null) // null for new, object for editing
const newQuestion = ref({
  id: null,
  type: 'single',
  question: '',
  options: ['', '', '', ''],
  answer: null,
  explanation: ''
})

const resetNewQuestionForm = () => {
  editingQuestion.value = null
  newQuestion.value = {
    id: null,
    type: 'single',
    question: '',
    options: ['', '', '', ''],
    answer: null,
    explanation: ''
  }
}

const editQuestion = (q) => {
  editingQuestion.value = q.id
  newQuestion.value = JSON.parse(JSON.stringify(q)) // 深拷貝以避免直接修改原始數據
  step.value = 'manage'
}

const deleteQuestion = (id) => {
  if (confirm('確定要刪除這個題目嗎？')) {
    quizData.value = quizData.value.filter(q => q.id !== id)
  }
}

const removeOption = (idx) => {
  if (newQuestion.value.options.length <= 2) {
    alert('單選或複選題至少需要保留兩個選項！')
    return
  }
  newQuestion.value.options.splice(idx, 1)
  // 修正答案索引位移
  if (newQuestion.value.type === 'single') {
    if (newQuestion.value.answer === idx) {
      newQuestion.value.answer = null
    } else if (newQuestion.value.answer > idx) {
      newQuestion.value.answer--
    }
  } else if (newQuestion.value.type === 'multiple' && Array.isArray(newQuestion.value.answer)) {
    newQuestion.value.answer = newQuestion.value.answer
      .filter(val => val !== idx)
      .map(val => val > idx ? val - 1 : val)
  }
}

const startQuiz = () => {
  userAnswers.value = {}
  submitted.value = false
  score.value = 0
  step.value = 'quiz'
  if (quizData.value.length === 0) alert('目前沒有題目，請先新增題目！');
}

const handleMultipleChoice = (qId, optIdx) => {
  if (!userAnswers.value[qId]) userAnswers.value[qId] = []
  const index = userAnswers.value[qId].indexOf(optIdx)
  if (index > -1) {
    userAnswers.value[qId].splice(index, 1)
  } else {
    userAnswers.value[qId].push(optIdx)
  }
}

const saveQuestion = () => {
  if (!newQuestion.value.question.trim()) {
    alert('題目內容不能為空！');
    return;
  }
  if (['single', 'multiple'].includes(newQuestion.value.type) && newQuestion.value.options.filter(o => o.trim()).length < 2) {
    alert('單選或複選題至少需要兩個選項！');
    return;
  }
  if (newQuestion.value.answer === null || (Array.isArray(newQuestion.value.answer) && newQuestion.value.answer.length === 0)) {
    alert('請設定正確答案！');
    return;
  }

  if (editingQuestion.value) {
    const index = quizData.value.findIndex(q => q.id === editingQuestion.value)
    if (index !== -1) quizData.value[index] = JSON.parse(JSON.stringify(newQuestion.value))
  } else {
    newQuestion.value.id = generateId()
    quizData.value.push(JSON.parse(JSON.stringify(newQuestion.value)))
  }
  resetNewQuestionForm()
}

const isCorrectAnswer = (q) => {
  const uAns = userAnswers.value[q.id]
  if (q.type === 'multiple') {
    return Array.isArray(uAns) && 
           uAns.length === q.answer.length && 
           uAns.every(v => q.answer.includes(v))
  } else {
    return uAns === q.answer
  }
}

const submitQuiz = () => {
  let correct = 0
  quizData.value.forEach(q => {
    if (isCorrectAnswer(q)) {
      correct++
    }
  })
  stats.value = {
    total: quizData.value.length,
    correct: correct,
    wrong: quizData.value.length - correct
  }
  score.value = quizData.value.length > 0 ? Math.round((correct / quizData.value.length) * 100) : 0
  submitted.value = true
  step.value = 'result'
}
</script>

<template>
  <div class="exam-system card">
    <div class="card-header">
      <span class="title-icon">📝</span>
      <h2>森林生態知識測驗</h2>
    </div>

    <!-- 開始畫面 -->
    <div v-if="step === 'start'" class="intro">
      <p>準備好挑戰你的森林知識了嗎？</p>
      <button @click="startQuiz" class="action-btn">開始測驗</button>
      <button @click="step = 'manage'" class="action-btn outline">管理題目</button>
    </div>

    <!-- 測驗內容 -->
    <div v-else-if="step === 'quiz'" class="quiz-container">
      <div v-for="(q, idx) in quizData" :key="q.id" class="question-block">
        <div class="q-header">
          <span class="q-badge">{{ q.type === 'multiple' ? '複選' : q.type === 'single' ? '單選' : '是非' }}</span>
          <h3>{{ idx + 1 }}. {{ q.question }} <span v-if="q.type === 'multiple'">(多選題)</span></h3>
        </div>

        <div class="options-list">
          <div v-for="(opt, optIdx) in q.options" :key="optIdx" class="option-item">
            <label :class="{ selected: q.type === 'multiple' ? userAnswers[q.id]?.includes(optIdx) : userAnswers[q.id] === optIdx }">
              <input 
                :type="q.type === 'multiple' ? 'checkbox' : 'radio'" 
                :name="'q' + q.id"
                @change="q.type === 'multiple' ? handleMultipleChoice(q.id, optIdx) : (userAnswers[q.id] = optIdx)"
              >
              {{ opt }}
            </label>
          </div>
        </div>
      </div>
      <button @click="submitQuiz" class="action-btn">提交試卷</button>
    </div>

    <!-- 結果畫面 -->
    <div v-else-if="step === 'result'" class="result-container">
      <div class="score-board">
        <h3>測驗完成！</h3>
        <div class="final-score">{{ score }}</div>
        <p>分</p>
      </div>

      <div class="stats-summary">
        <div class="stat-box">
          <div class="stat-num">{{ stats.total }}</div>
          <div class="stat-label">總題數</div>
        </div>
        <div class="stat-box">
          <div class="stat-num correct">{{ stats.correct }}</div>
          <div class="stat-label">答對</div>
        </div>
        <div class="stat-box">
          <div class="stat-num wrong">{{ stats.wrong }}</div>
          <div class="stat-label">答錯</div>
        </div>
      </div>

      <div class="review-area">
        <div v-for="(q, idx) in quizData" :key="q.id" class="review-block">
          <p><strong>問：{{ q.question }}</strong></p>
        <template v-if="isCorrectAnswer(q)">
          <p class="encouragement">🌟 太棒了！答對囉！你對這部分的知識掌握得很好！</p>
        </template>
        <template v-else>
          <p class="ans-row">
            正確答案：<span class="correct-ans">{{ Array.isArray(q.answer) ? q.answer.map(i => q.options[i]).join(', ') : q.options[q.answer] }}</span>
          </p>
          <div class="explanation">
            💡 解析：{{ q.explanation }}
          </div>
        </template>
        </div>
      </div>
      <button @click="step = 'start'" class="action-btn outline">返回</button>
    </div>

    <!-- 題目管理介面 -->
    <div v-else-if="step === 'manage'" class="manage-container">
      <h3>{{ editingQuestion ? '編輯題目' : '新增題目' }}</h3>
      <div class="question-form">
        <div class="form-group">
          <label>題目內容:</label>
          <textarea v-model="newQuestion.question" placeholder="請輸入題目內容"></textarea>
        </div>

        <div class="form-group">
          <label>題型:</label>
          <select v-model="newQuestion.type" @change="newQuestion.answer = null">
            <option value="single">單選題</option>
            <option value="multiple">複選題</option>
            <option value="boolean">是非題</option>
          </select>
        </div>

        <!-- 選項與答案 (單選/複選) -->
        <div v-if="newQuestion.type !== 'boolean'" class="form-group">
          <label>選項:</label>
          <div v-for="(opt, optIdx) in newQuestion.options" :key="optIdx" class="option-input-group">
            <input type="text" v-model="newQuestion.options[optIdx]" :placeholder="'選項 ' + (optIdx + 1)">
            <input 
              v-if="newQuestion.type === 'single'" 
              type="radio" 
              :name="'new-answer'" 
              :value="optIdx" 
              v-model="newQuestion.answer"
            >
            <input 
              v-else-if="newQuestion.type === 'multiple'" 
              type="checkbox" 
              :value="optIdx" 
              v-model="newQuestion.answer"
            >
            <label v-if="newQuestion.type === 'single'">正確</label>
            <label v-else-if="newQuestion.type === 'multiple'">正確</label>
            <button @click="removeOption(optIdx)" class="remove-opt-btn" title="刪除選項">×</button>
          </div>
          <button @click="newQuestion.options.push('')" class="add-option-btn">新增選項</button>
        </div>

        <!-- 答案 (是非題) -->
        <div v-else class="form-group">
          <label>答案:</label>
          <div class="boolean-options">
            <input type="radio" id="true-ans" :value="0" v-model="newQuestion.answer">
            <label for="true-ans">正確</label>
            <input type="radio" id="false-ans" :value="1" v-model="newQuestion.answer">
            <label for="false-ans">錯誤</label>
          </div>
        </div>

        <div class="form-group">
          <label>解析:</label>
          <textarea v-model="newQuestion.explanation" placeholder="請輸入題目解析 (選填)"></textarea>
        </div>

        <div class="form-actions">
          <button @click="saveQuestion" class="action-btn">{{ editingQuestion ? '保存修改' : '新增題目' }}</button>
          <button @click="resetNewQuestionForm" class="action-btn outline">取消/清空</button>
        </div>
      </div>

      <hr>

      <h3>所有題目列表 (共 {{ quizData.length }} 題)</h3>
      <div class="question-list">
        <div v-for="(q, idx) in quizData" :key="q.id" class="question-item">
          <div class="item-content">
            <span class="q-badge">{{ q.type === 'multiple' ? '複選' : q.type === 'single' ? '單選' : '是非' }}</span>
            <p>{{ idx + 1 }}. {{ q.question }}</p>
          </div>
          <div class="item-actions">
            <button @click="editQuestion(q)" class="edit-btn">編輯</button>
            <button @click="deleteQuestion(q.id)" class="delete-btn">刪除</button>
          </div>
        </div>
        <p v-if="quizData.length === 0" class="no-questions">目前沒有題目，請新增題目。</p>
      </div>

      <button @click="step = 'start'" class="action-btn outline back-to-start">返回主頁</button>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  padding: 2.5rem;
  border-radius: 20px;
  box-shadow: var(--card-shadow);
  max-width: 900px;
  margin: 0 auto;
  text-align: center;
}

.action-btn {
  background: var(--forest-green);
  color: white;
  border: none;
  padding: 1rem 4rem;
  font-size: 1.4rem;
  border-radius: 50px;
  cursor: pointer;
  transition: transform 0.2s;
}

.action-btn:hover {
  transform: scale(1.05);
}

.action-btn.outline {
  background: transparent;
  border: 2px solid var(--forest-green);
  color: var(--forest-green);
  margin-top: 1rem;
}

.action-btn.outline.back-to-start {
  margin-top: 2rem;
}

.question-block {
  text-align: left;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px dashed #ddd;
}

.q-badge {
  background: var(--leaf-green);
  color: white;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.8rem;
  margin-bottom: 0.5rem;
  font-weight: bold;
  display: inline-block;
}

.question-block h3 {
  font-size: 1.5rem;
}

.options-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
  margin-top: 1.2rem;
}

.option-item label {
  display: block;
  padding: 15px;
  border: 2px solid #eee;
  border-radius: 10px;
  cursor: pointer;
  font-size: 1.1rem;
  transition: all 0.2s;
}

.option-item input {
  display: none;
}

.option-item label.selected {
  border-color: var(--leaf-green);
  background: #f1f8e9;
}

/* 結果樣式 */
.final-score {
  font-size: 5rem;
  font-weight: 900;
  color: var(--leaf-green);
  line-height: 1;
}

.stats-summary {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin: 1.5rem 0;
}

.stat-box {
  background: white;
  padding: 1rem;
  border-radius: 12px;
  min-width: 100px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
}

.stat-num { font-size: 1.8rem; font-weight: 800; color: var(--wood-brown); }
.stat-num.correct { color: var(--leaf-green); }
.stat-num.wrong { color: #e03131; }
.stat-label { font-size: 0.9rem; color: #666; margin-top: 5px; }

.encouragement {
  color: var(--leaf-green);
  font-weight: bold;
  margin-top: 0.5rem;
}

.review-area {
  margin-top: 2rem;
  text-align: left;
}

.review-block {
  background: #f9f9f9;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
}

.ans-row {
  color: #666;
  font-size: 0.9rem;
}

.correct-ans {
  color: var(--forest-green);
  font-weight: bold;
}

.explanation {
  margin-top: 0.5rem;
  padding-top: 0.5rem;
  border-top: 1px solid #eee;
  font-size: 0.85rem;
  color: #555;
  line-height: 1.5;
}

.intro p {
  margin-bottom: 2rem;
}

/* 題目管理介面樣式 */
.manage-container {
  text-align: left;
}

.manage-container h3 {
  font-size: 1.8rem;
  color: var(--forest-green);
  margin-bottom: 1.5rem;
  text-align: center;
}

.question-form {
  background: rgba(255, 255, 255, 0.7);
  padding: 2rem;
  border-radius: 15px;
  margin-bottom: 2rem;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  font-weight: bold;
  margin-bottom: 0.5rem;
  color: var(--wood-brown);
}

.question-form textarea,
.question-form input[type="text"],
.question-form select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 1rem;
  background: white;
}

.question-form textarea {
  min-height: 80px;
  resize: vertical;
}

.option-input-group {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}

.option-input-group input[type="text"] {
  flex: 1;
}

.option-input-group input[type="radio"],
.option-input-group input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.boolean-options {
  display: flex;
  gap: 20px;
  align-items: center;
}

.boolean-options input {
  width: 20px;
  height: 20px;
}

.add-option-btn {
  background: var(--accent-green);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  cursor: pointer;
  margin-top: 10px;
}

.remove-opt-btn {
  background: #ff8787;
  color: white;
  border: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  transition: all 0.2s;
  flex-shrink: 0;
}

.remove-opt-btn:hover {
  background: #e03131;
  transform: scale(1.1);
}

.form-actions {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 2rem;
}

hr {
  border: none;
  border-top: 1px dashed #ddd;
  margin: 2rem 0;
}

.question-list {
  margin-top: 1.5rem;
}

.question-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: rgba(255, 255, 255, 0.8);
  padding: 1rem 1.5rem;
  border-radius: 10px;
  margin-bottom: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.03);
}

.item-content { flex: 1; display: flex; align-items: center; gap: 10px; }
.item-content p { margin: 0; font-size: 1.1rem; color: var(--forest-green); }
.item-actions button {
  background: var(--wood-brown);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  cursor: pointer;
  margin-left: 10px;
}
.edit-btn { background: var(--leaf-green); }
.delete-btn { background: #e03131; }

.no-questions {
  text-align: center;
  color: #666;
  margin-top: 2rem;
}
</style>