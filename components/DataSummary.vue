<template>
  <div class="summary-section">
    <div class="summary-grid">
      <!-- Numeric Column Statistics -->
      <div v-for="col in numericStats" :key="col.name" class="stat-card">
        <div class="stat-header">
          <div class="stat-icon stat-icon-numeric">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/>
            </svg>
          </div>
          <h4 class="stat-title">{{ col.name }}</h4>
          <span class="stat-badge">Numeric</span>
        </div>
        <div class="stat-grid">
          <div class="stat-item">
            <span class="stat-label">Min</span>
            <span class="stat-value">{{ formatNumber(col.min) }}</span>
          </div>
          <div class="stat-item">
            <span class="stat-label">Max</span>
            <span class="stat-value">{{ formatNumber(col.max) }}</span>
          </div>
          <div class="stat-item">
            <span class="stat-label">Average</span>
            <span class="stat-value">{{ formatNumber(col.avg) }}</span>
          </div>
          <div class="stat-item">
            <span class="stat-label">Sum</span>
            <span class="stat-value">{{ formatNumber(col.sum) }}</span>
          </div>
          <div class="stat-item">
            <span class="stat-label">Median</span>
            <span class="stat-value">{{ formatNumber(col.median) }}</span>
          </div>
          <div class="stat-item">
            <span class="stat-label">Std Dev</span>
            <span class="stat-value">{{ formatNumber(col.stdDev) }}</span>
          </div>
        </div>
        <div class="stat-glow"></div>
      </div>

      <!-- Text Column Statistics -->
      <div v-for="col in textStats" :key="col.name" class="stat-card">
        <div class="stat-header">
          <div class="stat-icon stat-icon-text">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="4 7 4 4 20 4 20 7"/><line x1="9" y1="20" x2="15" y2="20"/><line x1="12" y1="4" x2="12" y2="20"/>
            </svg>
          </div>
          <h4 class="stat-title">{{ col.name }}</h4>
          <span class="stat-badge stat-badge-text">Text</span>
        </div>
        <div class="text-stats">
          <div class="stat-row">
            <div class="stat-item">
              <span class="stat-label">Unique Values</span>
              <span class="stat-value">{{ col.uniqueCount }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">Most Common</span>
              <span class="stat-value stat-value-text">{{ col.mostCommon }}</span>
            </div>
          </div>
          <div class="top-values">
            <span class="top-values-label">Top Values</span>
            <div class="value-bars">
              <div
                v-for="(item, idx) in col.topValues"
                :key="idx"
                class="value-bar"
              >
                <div class="bar-label">{{ item.value }}</div>
                <div class="bar-track">
                  <div
                    class="bar-fill"
                    :style="{ width: `${(item.count / col.topValues[0].count) * 100}%` }"
                  ></div>
                </div>
                <div class="bar-count">{{ item.count }}</div>
              </div>
            </div>
          </div>
        </div>
        <div class="stat-glow stat-glow-text"></div>
      </div>
    </div>

    <!-- Data Quality Report -->
    <div class="quality-report">
      <div class="quality-header">
        <div class="quality-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
            <polyline points="22 4 12 14.01 9 11.01"/>
          </svg>
        </div>
        <h4>Data Quality Report</h4>
      </div>
      <div class="quality-grid">
        <div class="quality-item">
          <div class="quality-value-wrapper">
            <span class="quality-value">{{ data.length.toLocaleString() }}</span>
          </div>
          <span class="quality-label">Total Records</span>
        </div>
        <div class="quality-item">
          <div class="quality-value-wrapper">
            <span class="quality-value">{{ columns.length }}</span>
          </div>
          <span class="quality-label">Total Columns</span>
        </div>
        <div class="quality-item">
          <div class="quality-value-wrapper">
            <span class="quality-value" :class="{ 'quality-warning': missingCount > 0 }">{{ missingCount.toLocaleString() }}</span>
          </div>
          <span class="quality-label">Missing Values</span>
        </div>
        <div class="quality-item">
          <div class="quality-value-wrapper">
            <span class="quality-value quality-success">{{ completeness }}%</span>
            <div class="quality-progress">
              <div class="quality-progress-bar" :style="{ width: completeness + '%' }"></div>
            </div>
          </div>
          <span class="quality-label">Completeness</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  data: { type: Array, required: true },
  columns: { type: Array, required: true }
})

const numericColumns = computed(() => {
  return props.columns.filter(col => {
    const values = props.data.map(row => row[col]).filter(v => v !== '' && v !== null)
    return values.length > 0 && values.every(v => !isNaN(parseFloat(v)))
  })
})

const textColumns = computed(() => {
  return props.columns.filter(col => !numericColumns.value.includes(col))
})

const numericStats = computed(() => {
  return numericColumns.value.map(col => {
    const values = props.data
      .map(row => parseFloat(row[col]))
      .filter(v => !isNaN(v))
      .sort((a, b) => a - b)

    const sum = values.reduce((a, b) => a + b, 0)
    const avg = sum / values.length
    const median = values.length % 2 === 0
      ? (values[values.length / 2 - 1] + values[values.length / 2]) / 2
      : values[Math.floor(values.length / 2)]

    const squaredDiffs = values.map(v => Math.pow(v - avg, 2))
    const variance = squaredDiffs.reduce((a, b) => a + b, 0) / values.length
    const stdDev = Math.sqrt(variance)

    return {
      name: col,
      min: Math.min(...values),
      max: Math.max(...values),
      avg,
      sum,
      median,
      stdDev
    }
  })
})

const textStats = computed(() => {
  return textColumns.value.map(col => {
    const valueCounts = {}
    props.data.forEach(row => {
      const value = row[col] || '(empty)'
      valueCounts[value] = (valueCounts[value] || 0) + 1
    })

    const sorted = Object.entries(valueCounts)
      .sort((a, b) => b[1] - a[1])

    return {
      name: col,
      uniqueCount: Object.keys(valueCounts).length,
      mostCommon: sorted[0]?.[0] || 'N/A',
      topValues: sorted.slice(0, 5).map(([value, count]) => ({ value, count }))
    }
  })
})

const missingCount = computed(() => {
  let count = 0
  props.data.forEach(row => {
    props.columns.forEach(col => {
      if (row[col] === '' || row[col] === null || row[col] === undefined) {
        count++
      }
    })
  })
  return count
})

const completeness = computed(() => {
  const totalCells = props.data.length * props.columns.length
  return Math.round(((totalCells - missingCount.value) / totalCells) * 100)
})

function formatNumber(num) {
  if (num === undefined || num === null || isNaN(num)) return 'N/A'
  if (Math.abs(num) >= 1000000) {
    return (num / 1000000).toFixed(2) + 'M'
  }
  if (Math.abs(num) >= 1000) {
    return (num / 1000).toFixed(2) + 'K'
  }
  return num.toFixed(2)
}
</script>

<style scoped>
.summary-section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 1.5rem;
}

.stat-card {
  position: relative;
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 20px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.stat-card:hover {
  background: rgba(255, 255, 255, 0.04);
  border-color: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

.stat-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.25rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}

.stat-icon {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
}

.stat-icon-numeric {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(99, 102, 241, 0.1));
  border: 1px solid rgba(99, 102, 241, 0.3);
  color: #818cf8;
}

.stat-icon-text {
  background: linear-gradient(135deg, rgba(236, 72, 153, 0.2), rgba(236, 72, 153, 0.1));
  border: 1px solid rgba(236, 72, 153, 0.3);
  color: #f472b6;
}

.stat-title {
  flex: 1;
  font-size: 1rem;
  font-weight: 600;
  color: white;
}

.stat-badge {
  padding: 0.25rem 0.625rem;
  background: rgba(99, 102, 241, 0.15);
  border: 1px solid rgba(99, 102, 241, 0.25);
  border-radius: 6px;
  font-size: 0.7rem;
  font-weight: 600;
  color: #a5b4fc;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.stat-badge-text {
  background: rgba(236, 72, 153, 0.15);
  border-color: rgba(236, 72, 153, 0.25);
  color: #f9a8d4;
}

.stat-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.stat-item {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.stat-label {
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.45);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.stat-value {
  font-size: 1.125rem;
  font-weight: 600;
  color: white;
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
}

.stat-value-text {
  font-family: inherit;
  font-size: 0.95rem;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.text-stats {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.stat-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.top-values {
  margin-top: 0.5rem;
}

.top-values-label {
  display: block;
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.45);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.75rem;
}

.value-bars {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.value-bar {
  display: grid;
  grid-template-columns: 100px 1fr 40px;
  align-items: center;
  gap: 0.75rem;
}

.bar-label {
  font-size: 0.85rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: rgba(255, 255, 255, 0.8);
}

.bar-track {
  height: 6px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 3px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  background: linear-gradient(90deg, #6366f1, #8b5cf6, #ec4899);
  border-radius: 3px;
  transition: width 0.5s ease;
}

.bar-count {
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.5);
  text-align: right;
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
}

.stat-glow {
  position: absolute;
  width: 150px;
  height: 150px;
  border-radius: 50%;
  filter: blur(50px);
  opacity: 0.2;
  top: -50px;
  right: -50px;
  background: #6366f1;
  pointer-events: none;
}

.stat-glow-text {
  background: #ec4899;
}

/* Quality Report */
.quality-report {
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 20px;
}

.quality-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.quality-icon {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(16, 185, 129, 0.2), rgba(16, 185, 129, 0.1));
  border: 1px solid rgba(16, 185, 129, 0.3);
  border-radius: 12px;
  color: #34d399;
}

.quality-header h4 {
  font-size: 1.125rem;
  font-weight: 600;
}

.quality-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1.5rem;
}

.quality-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 0.5rem;
}

.quality-value-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.quality-value {
  font-size: 2rem;
  font-weight: 700;
  background: linear-gradient(135deg, #fff, rgba(255, 255, 255, 0.8));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.quality-success {
  background: linear-gradient(135deg, #34d399, #10b981);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.quality-warning {
  background: linear-gradient(135deg, #fbbf24, #f59e0b);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.quality-label {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.5);
}

.quality-progress {
  width: 80px;
  height: 4px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 2px;
  overflow: hidden;
}

.quality-progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #10b981, #34d399);
  border-radius: 2px;
  transition: width 0.5s ease;
}

@media (max-width: 640px) {
  .summary-grid {
    grid-template-columns: 1fr;
  }

  .stat-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .value-bar {
    grid-template-columns: 80px 1fr 35px;
  }
}
</style>
