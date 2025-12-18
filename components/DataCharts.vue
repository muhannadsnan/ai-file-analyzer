<template>
  <div class="charts-section">
    <div class="chart-controls">
      <div class="control-group">
        <label>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
            <path d="M3 9h18"/>
            <path d="M9 21V9"/>
          </svg>
          Chart Type
        </label>
        <select v-model="chartType">
          <option value="bar">Bar Chart</option>
          <option value="pie">Pie Chart</option>
          <option value="line">Line Chart</option>
          <option value="doughnut">Doughnut Chart</option>
        </select>
      </div>
      <div class="control-group">
        <label>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="4" y1="21" x2="4" y2="14"/><line x1="4" y1="10" x2="4" y2="3"/>
            <line x1="12" y1="21" x2="12" y2="12"/><line x1="12" y1="8" x2="12" y2="3"/>
            <line x1="20" y1="21" x2="20" y2="16"/><line x1="20" y1="12" x2="20" y2="3"/>
          </svg>
          Category (X-Axis)
        </label>
        <select v-model="categoryColumn">
          <option v-for="col in textColumns" :key="col" :value="col">{{ col }}</option>
        </select>
      </div>
      <div class="control-group">
        <label>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/>
          </svg>
          Value (Y-Axis)
        </label>
        <select v-model="valueColumn">
          <option v-for="col in numericColumns" :key="col" :value="col">{{ col }}</option>
        </select>
      </div>
      <div class="control-group">
        <label>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>
          </svg>
          Aggregation
        </label>
        <select v-model="aggregation">
          <option value="sum">Sum</option>
          <option value="avg">Average</option>
          <option value="count">Count</option>
          <option value="min">Min</option>
          <option value="max">Max</option>
        </select>
      </div>
    </div>

    <div class="chart-container">
      <div class="chart-glow"></div>
      <ClientOnly>
        <component
          v-if="chartData.labels.length > 0"
          :is="chartComponent"
          :data="chartData"
          :options="chartOptions"
        />
        <div v-else class="no-data">
          <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/>
          </svg>
          <p>Select columns to generate chart</p>
        </div>
      </ClientOnly>
    </div>
  </div>
</template>

<script setup>
import { Bar, Pie, Line, Doughnut } from 'vue-chartjs'
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
  ArcElement,
  PointElement,
  LineElement
} from 'chart.js'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
  ArcElement,
  PointElement,
  LineElement
)

const props = defineProps({
  data: { type: Array, required: true },
  columns: { type: Array, required: true }
})

const chartType = ref('bar')
const categoryColumn = ref('')
const valueColumn = ref('')
const aggregation = ref('sum')

const chartComponents = {
  bar: Bar,
  pie: Pie,
  line: Line,
  doughnut: Doughnut
}

const chartComponent = computed(() => chartComponents[chartType.value])

const numericColumns = computed(() => {
  return props.columns.filter(col => {
    const values = props.data.map(row => row[col]).filter(v => v !== '' && v !== null)
    return values.length > 0 && values.every(v => !isNaN(parseFloat(v)))
  })
})

const textColumns = computed(() => {
  return props.columns.filter(col => !numericColumns.value.includes(col))
})

watch([numericColumns, textColumns], () => {
  if (!categoryColumn.value && textColumns.value.length > 0) {
    categoryColumn.value = textColumns.value[0]
  }
  if (!valueColumn.value && numericColumns.value.length > 0) {
    valueColumn.value = numericColumns.value[0]
  }
}, { immediate: true })

const chartData = computed(() => {
  if (!categoryColumn.value || !valueColumn.value) {
    return { labels: [], datasets: [] }
  }

  const grouped = {}
  props.data.forEach(row => {
    const category = row[categoryColumn.value] || 'Unknown'
    const value = parseFloat(row[valueColumn.value]) || 0

    if (!grouped[category]) {
      grouped[category] = { sum: 0, count: 0, values: [] }
    }
    grouped[category].sum += value
    grouped[category].count++
    grouped[category].values.push(value)
  })

  const labels = Object.keys(grouped).slice(0, 20)
  const values = labels.map(label => {
    const g = grouped[label]
    switch (aggregation.value) {
      case 'sum': return g.sum
      case 'avg': return g.sum / g.count
      case 'count': return g.count
      case 'min': return Math.min(...g.values)
      case 'max': return Math.max(...g.values)
      default: return g.sum
    }
  })

  // Modern gradient colors
  const colors = labels.map((_, i) => {
    const gradients = [
      'rgba(99, 102, 241, 0.8)',
      'rgba(139, 92, 246, 0.8)',
      'rgba(236, 72, 153, 0.8)',
      'rgba(6, 182, 212, 0.8)',
      'rgba(16, 185, 129, 0.8)',
      'rgba(245, 158, 11, 0.8)',
      'rgba(239, 68, 68, 0.8)',
      'rgba(168, 85, 247, 0.8)',
    ]
    return gradients[i % gradients.length]
  })

  return {
    labels,
    datasets: [{
      label: `${aggregation.value.toUpperCase()} of ${valueColumn.value}`,
      data: values,
      backgroundColor: colors,
      borderColor: colors.map(c => c.replace('0.8', '1')),
      borderWidth: 2,
      borderRadius: chartType.value === 'bar' ? 8 : 0,
      tension: 0.4
    }]
  }
})

const chartOptions = computed(() => ({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      position: chartType.value === 'pie' || chartType.value === 'doughnut' ? 'right' : 'top',
      labels: {
        color: 'rgba(255, 255, 255, 0.8)',
        padding: 20,
        font: {
          size: 12,
          weight: 500
        }
      }
    },
    tooltip: {
      backgroundColor: 'rgba(15, 15, 26, 0.95)',
      titleColor: 'white',
      bodyColor: 'rgba(255, 255, 255, 0.8)',
      borderColor: 'rgba(99, 102, 241, 0.3)',
      borderWidth: 1,
      padding: 12,
      cornerRadius: 8,
      displayColors: true
    }
  },
  scales: chartType.value === 'pie' || chartType.value === 'doughnut' ? {} : {
    x: {
      ticks: {
        color: 'rgba(255, 255, 255, 0.6)',
        font: { size: 11 }
      },
      grid: {
        color: 'rgba(255, 255, 255, 0.05)',
        drawBorder: false
      }
    },
    y: {
      ticks: {
        color: 'rgba(255, 255, 255, 0.6)',
        font: { size: 11 }
      },
      grid: {
        color: 'rgba(255, 255, 255, 0.05)',
        drawBorder: false
      }
    }
  }
}))
</script>

<style scoped>
.charts-section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.chart-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 16px;
}

.control-group {
  flex: 1;
  min-width: 160px;
}

.control-group label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
  font-size: 0.8rem;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.6);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.control-group select {
  width: 100%;
  padding: 0.75rem 1rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  color: white;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.control-group select:focus {
  outline: none;
  border-color: rgba(99, 102, 241, 0.5);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.15);
}

.control-group select option {
  background: #1a1a2e;
}

.chart-container {
  position: relative;
  height: 420px;
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.chart-glow {
  position: absolute;
  top: -100px;
  right: -100px;
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.15) 0%, transparent 70%);
  pointer-events: none;
}

.no-data {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  color: rgba(255, 255, 255, 0.4);
  text-align: center;
}

.no-data svg {
  opacity: 0.3;
}

.no-data p {
  font-size: 0.95rem;
}
</style>
