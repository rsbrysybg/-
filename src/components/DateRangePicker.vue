<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  startDate: { type: String, default: '' },
  endDate: { type: String, default: '' },
  weightData: { type: Object, default: () => ({}) },
  placeholder: { type: String, default: '点击选择日期范围' }
})

const emit = defineEmits(['update:startDate', 'update:endDate'])

const showPicker = ref(false)
const pickerMonth = ref(new Date())
const selecting = ref('start')

function formatDate(d) {
  const year = d.getFullYear()
  const month = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}
function todayStr() { return formatDate(new Date()) }

const monthLabel = computed(() => {
  const y = pickerMonth.value.getFullYear()
  const m = pickerMonth.value.getMonth() + 1
  return `${y}年${m}月`
})

const calendarDays = computed(() => {
  const y = pickerMonth.value.getFullYear()
  const m = pickerMonth.value.getMonth()
  const firstDay = new Date(y, m, 1)
  const lastDay = new Date(y, m + 1, 0)
  const startDow = firstDay.getDay()
  const today = todayStr()
  const days = []
  for (let i = 0; i < startDow; i++) days.push({ empty: true })
  for (let d = 1; d <= lastDay.getDate(); d++) {
    const dateStr = `${y}-${String(m + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`
    const w = props.weightData[dateStr]
    const isToday = dateStr === today
    const isStart = dateStr === props.startDate
    const isEnd = dateStr === props.endDate
    const inRange = props.startDate && props.endDate && dateStr > props.startDate && dateStr < props.endDate
    days.push({ empty: false, num: d, dateStr, weight: w, isToday, isStart, isEnd, inRange, hasData: w !== undefined })
  }
  return days
})

function changeMonth(dir) {
  const d = new Date(pickerMonth.value)
  d.setMonth(d.getMonth() + dir)
  pickerMonth.value = d
}

function pickDate(dateStr) {
  if (selecting.value === 'start') {
    emit('update:startDate', dateStr)
    emit('update:endDate', '')
    selecting.value = 'end'
  } else {
    if (dateStr < props.startDate) {
      emit('update:startDate', dateStr)
      selecting.value = 'end'
    } else {
      emit('update:endDate', dateStr)
      selecting.value = 'start'
      showPicker.value = false
    }
  }
}

function openPicker() {
  showPicker.value = true
  selecting.value = 'start'
  if (props.startDate) {
    pickerMonth.value = new Date(props.startDate)
  } else {
    pickerMonth.value = new Date()
  }
}

function closePicker() {
  showPicker.value = false
}

const displayText = computed(() => {
  if (!props.startDate && !props.endDate) return ''
  if (props.startDate && !props.endDate) return `${props.startDate} → 请选结束日期`
  const sw = props.weightData[props.startDate]
  const ew = props.weightData[props.endDate]
  return `${props.startDate}${sw ? '(' + sw + '斤)' : ''} → ${props.endDate}${ew ? '(' + ew + '斤)' : ''}`
})

const stepHint = computed(() => {
  if (selecting.value === 'start') return '请点击起始日期'
  return '请点击结束日期'
})
</script>

<template>
  <div class="drp-wrapper">
    <div class="drp-trigger" @click="openPicker">
      <span v-if="displayText" class="drp-value">{{ displayText }}</span>
      <span v-else class="drp-placeholder">{{ placeholder }}</span>
      <span class="drp-icon">📅</span>
    </div>

    <div v-if="showPicker" class="drp-overlay" @click.self="closePicker">
      <div class="drp-popup">
        <div class="drp-hint">{{ stepHint }}</div>
        <div class="drp-nav">
          <button @click="changeMonth(-1)">◀</button>
          <span>{{ monthLabel }}</span>
          <button @click="changeMonth(1)">▶</button>
        </div>
        <div class="drp-grid">
          <div class="drp-dh" v-for="name in ['日','一','二','三','四','五','六']" :key="name">{{ name }}</div>
          <template v-for="(day, idx) in calendarDays" :key="idx">
            <div v-if="day.empty" class="drp-dc drp-empty"></div>
            <div v-else
                 class="drp-dc"
                 :class="{
                   'drp-has-data': day.hasData,
                   'drp-today': day.isToday,
                   'drp-start': day.isStart,
                   'drp-end': day.isEnd,
                   'drp-in-range': day.inRange
                 }"
                 @click="pickDate(day.dateStr)">
              <span class="drp-num">{{ day.num }}</span>
              <span v-if="day.weight !== undefined" class="drp-w">{{ day.weight }}</span>
            </div>
          </template>
        </div>
        <div class="drp-footer">
          <button class="drp-close-btn" @click="closePicker">关闭</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.drp-wrapper { position: relative; }
.drp-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 14px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  cursor: pointer;
  background: #fff;
  min-width: 280px;
  transition: border-color 0.2s;
  gap: 8px;
}
.drp-trigger:hover { border-color: #667eea; }
.drp-value { font-size: 0.92em; color: #333; font-weight: 500; }
.drp-placeholder { font-size: 0.92em; color: #aaa; }
.drp-icon { font-size: 1.1em; }

.drp-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.35);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
}
.drp-popup {
  background: #fff;
  border-radius: 16px;
  padding: 20px;
  box-shadow: 0 8px 40px rgba(0,0,0,0.2);
  min-width: 340px;
  max-width: 95vw;
}
.drp-hint {
  text-align: center;
  color: #667eea;
  font-weight: 700;
  font-size: 0.95em;
  margin-bottom: 10px;
  padding: 6px 12px;
  background: #f0f4ff;
  border-radius: 8px;
}
.drp-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}
.drp-nav button {
  background: #667eea;
  color: #fff;
  border: none;
  border-radius: 8px;
  padding: 5px 14px;
  cursor: pointer;
  font-size: 1em;
}
.drp-nav button:hover { background: #5a6fd6; }
.drp-nav span { font-size: 1.05em; font-weight: 700; color: #4a4a8a; }

.drp-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 3px;
}
.drp-dh {
  text-align: center;
  font-weight: 700;
  color: #888;
  padding: 6px 0;
  font-size: 0.82em;
}
.drp-dc {
  text-align: center;
  padding: 6px 2px;
  border-radius: 8px;
  min-height: 44px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1px;
  cursor: pointer;
  transition: all 0.12s;
}
.drp-dc:not(.drp-empty):hover { background: #e8ecff; }
.drp-dc.drp-empty { cursor: default; }
.drp-dc.drp-has-data { background: #f8f9ff; }
.drp-dc.drp-today { border: 2px solid #667eea; }
.drp-dc.drp-start {
  background: #667eea !important;
  color: #fff;
  border-radius: 8px 0 0 8px;
}
.drp-dc.drp-start .drp-num,
.drp-dc.drp-start .drp-w { color: #fff; }
.drp-dc.drp-end {
  background: #667eea !important;
  color: #fff;
  border-radius: 0 8px 8px 0;
}
.drp-dc.drp-end .drp-num,
.drp-dc.drp-end .drp-w { color: #fff; }
.drp-dc.drp-in-range {
  background: #e0e7ff;
}
.drp-dc.drp-start.drp-end {
  border-radius: 8px;
}
.drp-num { font-weight: 600; font-size: 0.9em; color: #555; }
.drp-w { font-size: 0.7em; color: #667eea; font-weight: 700; }

.drp-footer {
  margin-top: 10px;
  text-align: center;
}
.drp-close-btn {
  padding: 6px 20px;
  border: none;
  border-radius: 8px;
  background: #f0f0f0;
  color: #666;
  font-size: 0.9em;
  cursor: pointer;
  font-weight: 600;
}
.drp-close-btn:hover { background: #e0e0e0; }
</style>
