<script setup>
import { ref, computed, onMounted, nextTick, watch } from 'vue'
import { Chart, registerables } from 'chart.js'
import DateRangePicker from './components/DateRangePicker.vue'
Chart.register(...registerables)

// ======== 数据存储 ========
const STORAGE_KEY = 'weight_tracker_data'
const HEIGHT_KEY = 'weight_tracker_height'
const HEIGHT_HISTORY_KEY = 'weight_tracker_height_history'

function loadData() {
  try { return JSON.parse(localStorage.getItem(STORAGE_KEY)) || {} }
  catch { return {} }
}
function saveData(data) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data))
}
function loadHeightHistory() {
  try { return JSON.parse(localStorage.getItem(HEIGHT_HISTORY_KEY)) || {} }
  catch { return {} }
}
function saveHeightHistory(data) {
  localStorage.setItem(HEIGHT_HISTORY_KEY, JSON.stringify(data))
}
function getCurrentHeight() {
  return parseFloat(localStorage.getItem(HEIGHT_KEY)) || 0
}
function getHeightForDate(date) {
  const history = loadHeightHistory()
  const dates = Object.keys(history).sort()
  let h = getCurrentHeight()
  for (let i = dates.length - 1; i >= 0; i--) {
    if (dates[i] <= date) { h = history[dates[i]]; break }
  }
  return h
}
function calcBMI(weightJin, heightCm) {
  if (!weightJin || !heightCm) return null
  const kg = weightJin / 2
  const m = heightCm / 100
  return kg / (m * m)
}
function bmiCategory(bmi) {
  if (bmi < 18.5) return { label: '偏瘦', cls: 'underweight' }
  if (bmi < 24) return { label: '正常', cls: 'normal' }
  if (bmi < 28) return { label: '偏胖', cls: 'overweight' }
  return { label: '肥胖', cls: 'obese' }
}

// ======== 工具函数 ========
function formatDate(d) {
  const year = d.getFullYear()
  const month = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}
function todayStr() { return formatDate(new Date()) }
function getWeekStart(date) {
  const d = new Date(date)
  d.setDate(d.getDate() - d.getDay())
  d.setHours(0, 0, 0, 0)
  return d
}

// ======== 响应式状态 ========
const weightData = ref(loadData())
const inputDate = ref(todayStr())
const inputWeight = ref('')
const inputHeight = ref('')
const heightSaved = ref(false)
const calcDateStart = ref('')
const calcDateEnd = ref(todayStr())
const currentMonth = ref(new Date())
const currentWeekStart = ref(getWeekStart(new Date()))
const toastMsg = ref('')
const toastVisible = ref(false)
let toastTimer = null
let chartInstance = null

// 图表筛选
const chartMode = ref('all')
const chartCustomStart = ref('')
const chartCustomEnd = ref(todayStr())

// 折叠状态
const collapsed = ref({
  height: false,
  input: false,
  stats: false,
  calc: false,
  chart: false,
  monthCal: false,
  weekCal: false,
  history: true
})
function toggleSection(key) {
  collapsed.value[key] = !collapsed.value[key]
}

// ======== Toast ========
function showToast(msg) {
  toastMsg.value = msg
  toastVisible.value = true
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => { toastVisible.value = false }, 2000)
}

// ======== 排序数据 ========
const sortedEntries = computed(() => {
  return Object.entries(weightData.value).sort((a, b) => a[0].localeCompare(b[0]))
})

const dateOptions = computed(() => {
  return sortedEntries.value.map(e => {
    const d = new Date(e[0])
    const weekDay = ['日','一','二','三','四','五','六'][d.getDay()]
    return {
      value: e[0],
      label: `${e[0]}（周${weekDay}）${e[1]}斤`
    }
  })
})
const dateOptionsReversed = computed(() => [...dateOptions.value].reverse())

// ======== 身高 ========
function initHeight() {
  const h = getCurrentHeight()
  if (h) {
    inputHeight.value = h
    heightSaved.value = true
  }
}
function saveHeight() {
  const h = parseFloat(inputHeight.value)
  if (isNaN(h) || h <= 0) { showToast('请输入有效身高'); return }
  localStorage.setItem(HEIGHT_KEY, h)
  const history = loadHeightHistory()
  history[todayStr()] = h
  saveHeightHistory(history)
  heightSaved.value = true
  showToast('身高已保存！')
}

// ======== 添加/删除体重 ========
function addWeight() {
  const date = inputDate.value
  const weight = parseFloat(inputWeight.value)
  if (!date) { showToast('请选择日期'); return }
  if (isNaN(weight) || weight <= 0) { showToast('请输入有效体重'); return }
  const data = loadData()
  data[date] = weight
  saveData(data)
  weightData.value = { ...data }
  inputWeight.value = ''
  showToast('保存成功！')
}
function deleteWeight(date) {
  if (!confirm(`确定删除 ${date} 的记录？`)) return
  const data = loadData()
  delete data[date]
  saveData(data)
  weightData.value = { ...data }
  showToast('已删除')
}
function clickCalendarDay(dateStr) {
  const existing = weightData.value[dateStr]
  const msg = existing ? `当前 ${dateStr}: ${existing}斤，输入新体重（斤）:` : `输入 ${dateStr} 的体重（斤）:`
  const w = prompt(msg)
  if (w === null) return
  const weight = parseFloat(w)
  if (isNaN(weight) || weight <= 0) { showToast('请输入有效体重'); return }
  const data = loadData()
  data[dateStr] = weight
  saveData(data)
  weightData.value = { ...data }
  showToast('保存成功！')
}

// ======== 数据导出/导入 ========
function exportData() {
  const payload = {
    weight: loadData(),
    height: getCurrentHeight(),
    heightHistory: loadHeightHistory()
  }
  const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `体重数据_${todayStr()}.json`
  a.click()
  URL.revokeObjectURL(url)
  showToast('数据已导出！')
}
function importData() {
  const input = document.createElement('input')
  input.type = 'file'
  input.accept = '.json'
  input.onchange = (e) => {
    const file = e.target.files[0]
    if (!file) return
    const reader = new FileReader()
    reader.onload = (ev) => {
      try {
        const payload = JSON.parse(ev.target.result)
        if (payload.weight && typeof payload.weight === 'object') {
          const existing = loadData()
          const merged = { ...existing, ...payload.weight }
          saveData(merged)
          weightData.value = { ...merged }
        }
        if (payload.height) {
          localStorage.setItem(HEIGHT_KEY, payload.height)
          inputHeight.value = payload.height
          heightSaved.value = true
        }
        if (payload.heightHistory) {
          const existingH = loadHeightHistory()
          saveHeightHistory({ ...existingH, ...payload.heightHistory })
        }
        showToast(`导入成功！共 ${Object.keys(payload.weight || {}).length} 条记录`)
      } catch {
        showToast('导入失败：文件格式错误')
      }
    }
    reader.readAsText(file)
  }
  input.click()
}

// ======== 统计 ========
const stats = computed(() => {
  const entries = sortedEntries.value
  const today = todayStr()
  if (entries.length === 0) return { current: '--', max: '--', min: '--', total: '--', totalColor: '', days: '--', bmi: '--', bmiCat: null }
  const weights = entries.map(e => e[1])
  const todayEntry = weightData.value[today]
  const totalChange = weights[weights.length - 1] - weights[0]
  const h = getHeightForDate(today)
  let bmiVal = '--'
  let bmiCat = null
  if (todayEntry && h) {
    const bmi = calcBMI(todayEntry, h)
    bmiVal = bmi.toFixed(1)
    bmiCat = bmiCategory(bmi)
  }
  return {
    current: todayEntry ? todayEntry + '斤' : '--',
    max: Math.max(...weights).toFixed(1) + '斤',
    min: Math.min(...weights).toFixed(1) + '斤',
    total: (totalChange > 0 ? '+' : '') + totalChange.toFixed(1) + '斤',
    totalColor: totalChange > 0 ? '#e74c3c' : totalChange < 0 ? '#27ae60' : '#4a4a8a',
    days: entries.length + '天',
    bmi: bmiVal,
    bmiCat
  }
})

// ======== 减重计算器（傻瓜式：下拉选日期） ========
const calcResult = computed(() => {
  const start = calcDateStart.value
  const end = calcDateEnd.value
  if (!start || !end) return { text: '请选择起始和结束日期', cls: '' }
  if (start > end) return { text: '起始日期不能晚于结束日期', cls: '' }
  const startWeight = weightData.value[start]
  const endWeight = weightData.value[end]
  if (!startWeight || !endWeight) return { text: '所选日期没有记录', cls: '' }
  const diff = endWeight - startWeight
  const days = Math.round((new Date(end) - new Date(start)) / 86400000)
  const avgPerDay = days > 0 ? Math.abs(diff / days).toFixed(2) : '0.00'
  const startLabel = `${startWeight}斤`
  const endLabel = `${endWeight}斤`
  if (diff < 0) return { text: `${startLabel} → ${endLabel}，${days}天减了 ${Math.abs(diff).toFixed(1)} 斤（日均 -${avgPerDay} 斤）🎉`, cls: 'negative' }
  if (diff > 0) return { text: `${startLabel} → ${endLabel}，${days}天增了 ${diff.toFixed(1)} 斤（日均 +${avgPerDay} 斤）`, cls: 'positive' }
  return { text: `${days}天内体重没变`, cls: '' }
})

// ======== 快捷选择 ========
function findClosestDate(targetDate) {
  const entries = sortedEntries.value
  if (entries.length === 0) return ''
  let closest = entries[0][0]
  let minDist = Infinity
  for (const [d] of entries) {
    const dist = Math.abs(new Date(d) - new Date(targetDate))
    if (dist < minDist) { minDist = dist; closest = d }
  }
  return closest
}
function calcQuick(type) {
  const entries = sortedEntries.value
  if (entries.length === 0) return
  calcDateEnd.value = entries[entries.length - 1][0]
  if (type === '7d') {
    const d = new Date(); d.setDate(d.getDate() - 7)
    calcDateStart.value = findClosestDate(formatDate(d))
  } else if (type === '30d') {
    const d = new Date(); d.setDate(d.getDate() - 30)
    calcDateStart.value = findClosestDate(formatDate(d))
  } else if (type === '90d') {
    const d = new Date(); d.setDate(d.getDate() - 90)
    calcDateStart.value = findClosestDate(formatDate(d))
  } else if (type === 'all') {
    calcDateStart.value = entries[0][0]
  }
}

// ======== 图表筛选后的数据 ========
const chartEntries = computed(() => {
  const entries = sortedEntries.value
  if (entries.length === 0) return []
  const today = new Date()
  if (chartMode.value === 'week') {
    const start = new Date(today); start.setDate(start.getDate() - 7)
    return entries.filter(e => e[0] >= formatDate(start))
  } else if (chartMode.value === 'month') {
    const start = new Date(today); start.setDate(start.getDate() - 30)
    return entries.filter(e => e[0] >= formatDate(start))
  } else if (chartMode.value === 'custom') {
    const s = chartCustomStart.value
    const e = chartCustomEnd.value
    if (!s || !e) return entries
    return entries.filter(x => x[0] >= s && x[0] <= e)
  }
  return entries
})

// ======== 折线图（带差值标注） ========
const diffLabelsPlugin = {
  id: 'diffLabels',
  afterDatasetsDraw(chart) {
    const { ctx } = chart
    const meta = chart.getDatasetMeta(0)
    if (!meta || meta.data.length < 2) return
    const dataset = chart.data.datasets[0].data
    ctx.save()
    ctx.font = 'bold 11px sans-serif'
    ctx.textAlign = 'center'
    for (let i = 1; i < meta.data.length; i++) {
      const prev = meta.data[i - 1]
      const curr = meta.data[i]
      const diff = dataset[i] - dataset[i - 1]
      if (diff === 0) continue
      const midX = (prev.x + curr.x) / 2
      const midY = (prev.y + curr.y) / 2 - 12
      ctx.fillStyle = diff < 0 ? '#27ae60' : '#e74c3c'
      const label = diff < 0 ? `↓${Math.abs(diff).toFixed(1)}` : `↑${diff.toFixed(1)}`
      ctx.fillText(label, midX, midY)
    }
    ctx.restore()
  }
}

function renderChart() {
  const canvas = document.getElementById('weightChart')
  if (!canvas) return
  if (chartInstance) chartInstance.destroy()
  const entries = chartEntries.value
  if (entries.length === 0) {
    chartInstance = null
    return
  }
  chartInstance = new Chart(canvas.getContext('2d'), {
    type: 'line',
    data: {
      labels: entries.map(e => e[0]),
      datasets: [{
        label: '体重 (斤)',
        data: entries.map(e => e[1]),
        borderColor: '#667eea',
        backgroundColor: 'rgba(102,126,234,0.08)',
        borderWidth: 3,
        pointBackgroundColor: '#667eea',
        pointRadius: 5,
        pointHoverRadius: 8,
        fill: true,
        tension: 0.3
      }]
    },
    plugins: [diffLabelsPlugin],
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: {
          callbacks: {
            label: ctx => ctx.parsed.y.toFixed(1) + ' 斤'
          }
        }
      },
      scales: {
        x: { grid: { display: false } },
        y: { beginAtZero: false, ticks: { callback: v => v + '斤' } }
      }
    }
  })
}

// ======== 月日历 ========
const monthLabel = computed(() => {
  const y = currentMonth.value.getFullYear()
  const m = currentMonth.value.getMonth() + 1
  return `${y}年${m}月`
})
const monthDays = computed(() => {
  const y = currentMonth.value.getFullYear()
  const m = currentMonth.value.getMonth()
  const firstDay = new Date(y, m, 1)
  const lastDay = new Date(y, m + 1, 0)
  const startDow = firstDay.getDay()
  const today = todayStr()
  const days = []
  for (let i = 0; i < startDow; i++) days.push({ empty: true })
  for (let d = 1; d <= lastDay.getDate(); d++) {
    const dateStr = `${y}-${String(m + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`
    const w = weightData.value[dateStr]
    const h = getHeightForDate(dateStr)
    const bmi = (w !== undefined && h) ? calcBMI(w, h) : null
    days.push({ empty: false, num: d, dateStr, weight: w, bmi, isToday: dateStr === today })
  }
  return days
})
function changeMonth(dir) {
  const d = new Date(currentMonth.value)
  d.setMonth(d.getMonth() + dir)
  currentMonth.value = d
}

// ======== 周日历 ========
const weekLabel = computed(() => {
  const end = new Date(currentWeekStart.value)
  end.setDate(end.getDate() + 6)
  return `${formatDate(currentWeekStart.value)} ~ ${formatDate(end)}`
})
const weekDays = computed(() => {
  const dayNames = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
  const today = todayStr()
  const days = []
  for (let i = 0; i < 7; i++) {
    const d = new Date(currentWeekStart.value)
    d.setDate(d.getDate() + i)
    const dateStr = formatDate(d)
    const w = weightData.value[dateStr]
    const h = getHeightForDate(dateStr)
    const bmi = (w !== undefined && h) ? calcBMI(w, h) : null
    const prevDate = new Date(d)
    prevDate.setDate(prevDate.getDate() - 1)
    const prevW = weightData.value[formatDate(prevDate)]
    let diff = null
    if (w !== undefined && prevW !== undefined) diff = w - prevW
    days.push({ name: dayNames[i], dateLabel: `${d.getMonth() + 1}/${d.getDate()}`, dateStr, weight: w, bmi, diff, isToday: dateStr === today })
  }
  return days
})
function changeWeek(dir) {
  const d = new Date(currentWeekStart.value)
  d.setDate(d.getDate() + dir * 7)
  currentWeekStart.value = d
}

// ======== 历史记录 ========
const tableEntries = computed(() => {
  const entries = [...sortedEntries.value].reverse()
  return entries.map((e, i) => {
    const [date, weight] = e
    let diff = null
    if (i < entries.length - 1) diff = weight - entries[i + 1][1]
    const h = getHeightForDate(date)
    const bmi = h ? calcBMI(weight, h) : null
    return { date, weight, diff, bmi }
  })
})

// ======== 生命周期 ========
watch([weightData, chartMode, chartCustomStart, chartCustomEnd], () => {
  nextTick(() => renderChart())
}, { deep: true })

onMounted(() => {
  initHeight()
  nextTick(() => renderChart())
})
</script>

<template>
  <div class="container">
    <h1>🏋️ 体重追踪器</h1>

    <!-- 身高设置 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('height')">
        <div class="card-title">📏 身高设置</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.height }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.height }">
        <div class="bmi-section">
          <div class="form-group">
            <label>身高 (cm)</label>
            <input type="number" v-model="inputHeight" step="0.1" min="50" max="250" placeholder="例: 170">
          </div>
          <button class="btn btn-primary" @click="saveHeight">{{ heightSaved ? '更新' : '保存' }}</button>
          <div class="bmi-display" v-if="stats.bmiCat">
            BMI: {{ stats.bmi }} <span class="bmi-tag" :class="stats.bmiCat.cls">{{ stats.bmiCat.label }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 录入体重 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('input')">
        <div class="card-title">📝 记录体重</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.input }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.input }">
        <div class="input-section">
          <div class="form-group">
            <label>日期</label>
            <input type="date" v-model="inputDate">
          </div>
          <div class="form-group">
            <label>体重 (斤)</label>
            <input type="number" v-model="inputWeight" step="0.1" min="0" max="500" placeholder="例: 150.5" @keyup.enter="addWeight">
          </div>
          <button class="btn btn-primary" @click="addWeight">保存</button>
        </div>
      </div>
    </div>

    <!-- 统计摘要 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('stats')">
        <div class="card-title">📊 统计摘要</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.stats }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.stats }">
        <div class="stats-row">
          <div class="stat-box"><div class="stat-value">{{ stats.current }}</div><div class="stat-label">今日体重</div></div>
          <div class="stat-box"><div class="stat-value">{{ stats.max }}</div><div class="stat-label">最高体重</div></div>
          <div class="stat-box"><div class="stat-value">{{ stats.min }}</div><div class="stat-label">最低体重</div></div>
          <div class="stat-box"><div class="stat-value" :style="{ color: stats.totalColor }">{{ stats.total }}</div><div class="stat-label">累计变化</div></div>
          <div class="stat-box"><div class="stat-value">{{ stats.days }}</div><div class="stat-label">记录天数</div></div>
          <div class="stat-box"><div class="stat-value">{{ stats.bmi }}</div><div class="stat-label">今日BMI</div></div>
        </div>
      </div>
    </div>

    <!-- 减重计算器 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('calc')">
        <div class="card-title">🧮 减重计算器</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.calc }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.calc }">
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px;">
          <button class="btn btn-sm btn-primary" @click="calcQuick('7d')">最近7天</button>
          <button class="btn btn-sm btn-primary" @click="calcQuick('30d')">最近30天</button>
          <button class="btn btn-sm btn-primary" @click="calcQuick('90d')">最近90天</button>
          <button class="btn btn-sm btn-primary" @click="calcQuick('all')">全部记录</button>
        </div>
        <div style="margin-bottom:14px;">
          <DateRangePicker
            v-model:startDate="calcDateStart"
            v-model:endDate="calcDateEnd"
            :weightData="weightData"
            placeholder="点击日历选择起止日期"
          />
        </div>
        <div class="calc-result" :class="calcResult.cls">{{ calcResult.text }}</div>
      </div>
    </div>

    <!-- 折线图 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('chart')">
        <div class="card-title">📈 体重趋势</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.chart }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.chart }">
        <div class="chart-filters">
          <div class="chart-mode-btns">
            <button :class="{ active: chartMode === 'all' }" @click="chartMode = 'all'">全部</button>
            <button :class="{ active: chartMode === 'month' }" @click="chartMode = 'month'">近一月</button>
            <button :class="{ active: chartMode === 'week' }" @click="chartMode = 'week'">近一周</button>
            <button :class="{ active: chartMode === 'custom' }" @click="chartMode = 'custom'">自定义</button>
          </div>
          <div v-if="chartMode === 'custom'" style="flex:1;min-width:280px;">
            <DateRangePicker
              v-model:startDate="chartCustomStart"
              v-model:endDate="chartCustomEnd"
              :weightData="weightData"
              placeholder="点击日历选择图表范围"
            />
          </div>
        </div>
        <div class="chart-container">
          <canvas id="weightChart"></canvas>
        </div>
      </div>
    </div>

    <!-- 月日历 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('monthCal')">
        <div class="card-title">📅 月日历</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.monthCal }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.monthCal }">
        <div class="calendar-header">
          <button @click="changeMonth(-1)">◀ 上月</button>
          <span>{{ monthLabel }}</span>
          <button @click="changeMonth(1)">下月 ▶</button>
        </div>
        <div class="calendar-grid">
          <div class="day-header" v-for="name in ['日','一','二','三','四','五','六']" :key="name">{{ name }}</div>
          <template v-for="(day, idx) in monthDays" :key="idx">
            <div v-if="day.empty" class="day-cell empty"></div>
            <div v-else class="day-cell"
                 :class="{ 'has-data': day.weight !== undefined, today: day.isToday }"
                 @click="clickCalendarDay(day.dateStr)">
              <span class="day-num">{{ day.num }}</span>
              <span v-if="day.weight !== undefined" class="day-weight">{{ day.weight }}斤</span>
              <span v-if="day.bmi !== null" class="day-bmi">{{ day.bmi.toFixed(1) }}</span>
            </div>
          </template>
        </div>
      </div>
    </div>

    <!-- 周日历 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('weekCal')">
        <div class="card-title">📆 本周视图</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.weekCal }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.weekCal }">
        <div class="calendar-header">
          <button @click="changeWeek(-1)">◀ 上周</button>
          <span>{{ weekLabel }}</span>
          <button @click="changeWeek(1)">下周 ▶</button>
        </div>
        <div class="week-grid">
          <div v-for="day in weekDays" :key="day.dateStr"
               class="week-cell"
               :class="{ 'has-data': day.weight !== undefined, today: day.isToday }"
               @click="clickCalendarDay(day.dateStr)">
            <span class="week-day">{{ day.name }}</span>
            <span class="week-date">{{ day.dateLabel }}</span>
            <span class="week-weight">{{ day.weight !== undefined ? day.weight + '斤' : '--' }}</span>
            <span v-if="day.bmi !== null" class="week-bmi">BMI:{{ day.bmi.toFixed(1) }}</span>
            <span v-if="day.diff !== null && day.diff < 0" class="week-diff down">↓{{ Math.abs(day.diff).toFixed(1) }}</span>
            <span v-else-if="day.diff !== null && day.diff > 0" class="week-diff up">↑{{ day.diff.toFixed(1) }}</span>
            <span v-else-if="day.diff === 0" class="week-diff">→0</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 历史记录 -->
    <div class="card">
      <div class="card-header" @click="toggleSection('history')">
        <div class="card-title">🗂️ 历史记录</div>
        <span class="card-toggle" :class="{ collapsed: collapsed.history }">▼</span>
      </div>
      <div class="card-body" :class="{ collapsed: collapsed.history }">
        <div style="display:flex;gap:8px;margin-bottom:12px;flex-wrap:wrap;">
          <button class="btn btn-primary btn-sm" @click="exportData">📤 导出数据</button>
          <button class="btn btn-primary btn-sm" @click="importData">📥 导入数据</button>
        </div>
        <div class="data-list-container">
          <table class="data-table">
            <thead><tr><th>日期</th><th>体重 (斤)</th><th>BMI</th><th>变化</th><th>操作</th></tr></thead>
            <tbody>
              <tr v-if="tableEntries.length === 0">
                <td colspan="5" style="color:#aaa;padding:20px;">暂无记录</td>
              </tr>
              <tr v-for="entry in tableEntries" :key="entry.date">
                <td>{{ entry.date }}</td>
                <td>{{ entry.weight }} 斤</td>
                <td>{{ entry.bmi !== null ? entry.bmi.toFixed(1) : '--' }}</td>
                <td>
                  <span v-if="entry.diff !== null && entry.diff < 0" style="color:#27ae60">↓{{ Math.abs(entry.diff).toFixed(1) }}</span>
                  <span v-else-if="entry.diff !== null && entry.diff > 0" style="color:#e74c3c">↑{{ entry.diff.toFixed(1) }}</span>
                  <span v-else-if="entry.diff === 0" style="color:#888">→0</span>
                  <span v-else>--</span>
                </td>
                <td><button class="btn btn-danger btn-sm" @click="deleteWeight(entry.date)">删除</button></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div class="toast" :class="{ show: toastVisible }">{{ toastMsg }}</div>
</template>
