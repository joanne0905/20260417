<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

// 狀態設定
const isCountdown = ref(false)
const showZhuyin = ref(false)
const isDarkMode = ref(false)
const currentTime = ref(new Date())
const countdownSeconds = ref(0)
let timerInterval = null

// 資料輸入
const formData = ref({
  time: '',
  subject: '',
  teacher: ''
})

// 更新時間與倒數
const updateClock = () => {
  currentTime.value = new Date()
  if (isCountdown.value && countdownSeconds.value > 0) {
    countdownSeconds.value--
  }
}

onMounted(() => {
  timerInterval = setInterval(updateClock, 1000)
})

onUnmounted(() => {
  clearInterval(timerInterval)
})

// 切換功能
const toggleTimeMode = () => {
  isCountdown.value = !isCountdown.value
  if (isCountdown.value) {
    // 設定倒數秒數 (假設輸入的是分鐘)
    countdownSeconds.value = parseInt(formData.value.time || 0) * 60
  }
}

const toggleZhuyin = () => {
  showZhuyin.value = !showZhuyin.value
}

const toggleDarkMode = () => {
  isDarkMode.value = !isDarkMode.value
}

// 格式化時間
const formatTime = (date) => {
  return date.toLocaleTimeString('zh-TW', { hour12: false })
}

const formatCountdown = (totalSeconds) => {
  const hrs = Math.floor(totalSeconds / 3600)
  const mins = Math.floor((totalSeconds % 3600) / 60)
  const secs = totalSeconds % 60
  return `${hrs.toString().padStart(2, '0')}:${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}
</script>

<template>
  <div :class="['app-container', { 'dark-mode': isDarkMode }]">
    <!-- 標題欄 -->
    <header class="header">
      <a href="https://www.et.tku.edu.tw/" target="_blank" class="nav-btn">淡江教科系</a>
      <h1 class="title">互動程式設計_413730945</h1>
    </header>

    <!-- 工具按鈕 -->
    <nav class="tool-bar">
      <button @click="toggleTimeMode" class="action-btn">
        {{ isCountdown ? '切換為現在時間' : '切換為倒數計時' }}
      </button>
      <button @click="toggleZhuyin" class="action-btn">
        {{ showZhuyin ? '隱藏注音' : '顯示注音' }}
      </button>
      <button @click="toggleDarkMode" class="action-btn">
        {{ isDarkMode ? '淺色模式' : '深色模式' }}
      </button>
    </nav>

    <!-- 時間顯示區域 -->
    <main class="main-content">
      <div class="display-box">
        <h2 class="display-label">
          <ruby v-if="showZhuyin">目前狀態<rt>ㄇㄨˋ ㄑㄧㄢˊ ㄓㄨhuangˋ ㄊㄞˋ</rt></ruby>
          <span v-else>目前狀態</span>: {{ isCountdown ? '倒數中' : '現在時間' }}
        </h2>
        <div class="time-text">
          {{ isCountdown ? formatCountdown(countdownSeconds) : formatTime(currentTime) }}
        </div>
      </div>

      <!-- 輸入區域 -->
      <section class="input-section">
        <div class="form-group">
          <label>倒數時間 (分鐘):</label>
          <input v-model="formData.time" type="number" placeholder="例如: 60" />
        </div>
        <div class="form-group">
          <label>考試科目:</label>
          <input v-model="formData.subject" type="text" placeholder="輸入科目" />
        </div>
        <div class="form-group">
          <label>監考老師:</label>
          <input v-model="formData.teacher" type="text" placeholder="老師姓名" />
        </div>
      </section>

      <!-- 資訊呈現區域 -->
      <section class="info-display">
        <p>
          <ruby v-if="showZhuyin">科目<rt>ㄎㄜ ㄇㄨˋ</rt></ruby><span v-else>科目</span>: 
          <strong>{{ formData.subject || '尚未輸入' }}</strong>
        </p>
        <p>
          <ruby v-if="showZhuyin">監考老師<rt>ㄐㄧㄢ ㄎㄠˇ ㄌㄠˇ ㄕ</rt></ruby><span v-else>監考老師</span>: 
          <strong>{{ formData.teacher || '尚未輸入' }}</strong>
        </p>
      </section>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  font-family: Arial, sans-serif;
  transition: background-color 0.3s, color 0.3s;
  padding: 20px;
  background-color: #ffffff;
  color: #000000;
}

.dark-mode {
  background-color: #121212;
  color: #ffffff;
}

.header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.nav-btn {
  padding: 8px 16px;
  background-color: #4e79a7;
  color: white;
  text-decoration: none;
  border-radius: 4px;
}

.tool-bar {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.action-btn {
  padding: 10px 15px;
  cursor: pointer;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.display-box {
  text-align: center;
  margin-bottom: 40px;
}

.time-text {
  font-size: 4rem;
  font-weight: bold;
  font-family: monospace;
}

.input-section {
  max-width: 500px;
  margin: 0 auto 30px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

input {
  padding: 8px;
  border-radius: 4px;
  border: 1px solid #ccc;
}

.info-display {
  text-align: center;
  font-size: 1.2rem;
  padding: 20px;
  border: 1px dashed #ccc;
  max-width: 500px;
  margin: 0 auto;
}

ruby rt {
  font-size: 0.6em;
  color: #ff4757;
}
</style>
