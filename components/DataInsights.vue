<template>
  <div class="insights-section">
    <div class="insights-header">
      <div class="header-icon">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M12 2a10 10 0 1 0 10 10H12V2z"/>
          <path d="M12 2a10 10 0 0 1 10 10"/>
          <circle cx="12" cy="12" r="6"/>
        </svg>
      </div>
      <h3 class="header-title">AI Insights</h3>
      <span class="header-badge">Auto-detected</span>
    </div>

    <div class="insights-grid">
      <div class="insight-card">
        <div class="insight-icon insight-icon-numeric">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/>
          </svg>
        </div>
        <div class="insight-content">
          <span class="insight-value">{{ numericColumns.length }}</span>
          <span class="insight-label">Numeric Columns</span>
        </div>
        <div class="insight-glow insight-glow-numeric"></div>
      </div>

      <div class="insight-card">
        <div class="insight-icon insight-icon-text">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="4 7 4 4 20 4 20 7"/><line x1="9" y1="20" x2="15" y2="20"/><line x1="12" y1="4" x2="12" y2="20"/>
          </svg>
        </div>
        <div class="insight-content">
          <span class="insight-value">{{ textColumns.length }}</span>
          <span class="insight-label">Text Columns</span>
        </div>
        <div class="insight-glow insight-glow-text"></div>
      </div>

      <div class="insight-card">
        <div class="insight-icon insight-icon-records">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
          </svg>
        </div>
        <div class="insight-content">
          <span class="insight-value">{{ data.length.toLocaleString() }}</span>
          <span class="insight-label">Total Records</span>
        </div>
        <div class="insight-glow insight-glow-records"></div>
      </div>

      <div class="insight-card">
        <div class="insight-icon insight-icon-quality">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
            <polyline points="22 4 12 14.01 9 11.01"/>
          </svg>
        </div>
        <div class="insight-content">
          <span class="insight-value">{{ completenessPercent }}%</span>
          <span class="insight-label">Data Completeness</span>
        </div>
        <div class="insight-progress">
          <div class="progress-bar" :style="{ width: completenessPercent + '%' }"></div>
        </div>
        <div class="insight-glow insight-glow-quality"></div>
      </div>
    </div>

    <div v-if="detectedCategories.length > 0" class="categories-section">
      <h4 class="categories-title">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"/>
          <line x1="7" y1="7" x2="7.01" y2="7"/>
        </svg>
        Detected Categories
      </h4>
      <div class="category-tags">
        <span v-for="cat in detectedCategories" :key="cat" class="category-tag">
          {{ cat }}
        </span>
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

const completenessPercent = computed(() => {
  const totalCells = props.data.length * props.columns.length
  let filledCells = 0

  props.data.forEach(row => {
    props.columns.forEach(col => {
      if (row[col] !== '' && row[col] !== null && row[col] !== undefined) {
        filledCells++
      }
    })
  })

  return Math.round((filledCells / totalCells) * 100)
})

const detectedCategories = computed(() => {
  const categories = new Set()

  textColumns.value.forEach(col => {
    const uniqueValues = [...new Set(props.data.map(row => row[col]))]
    if (uniqueValues.length <= 10 && uniqueValues.length > 1) {
      uniqueValues.forEach(v => {
        if (v && v.toString().trim()) {
          categories.add(v.toString().trim())
        }
      })
    }
  })

  return [...categories].slice(0, 12)
})
</script>

<style scoped>
.insights-section {
  margin-bottom: 2rem;
}

.insights-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.25rem;
}

.header-icon {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(139, 92, 246, 0.2));
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 10px;
  color: #a5b4fc;
}

.header-title {
  font-size: 1.125rem;
  font-weight: 600;
}

.header-badge {
  padding: 0.25rem 0.625rem;
  background: rgba(16, 185, 129, 0.15);
  border: 1px solid rgba(16, 185, 129, 0.3);
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 500;
  color: #34d399;
}

.insights-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.insight-card {
  position: relative;
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.insight-card:hover {
  background: rgba(255, 255, 255, 0.04);
  border-color: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

.insight-icon {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  flex-shrink: 0;
}

.insight-icon-numeric {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(99, 102, 241, 0.1));
  border: 1px solid rgba(99, 102, 241, 0.3);
  color: #818cf8;
}

.insight-icon-text {
  background: linear-gradient(135deg, rgba(236, 72, 153, 0.2), rgba(236, 72, 153, 0.1));
  border: 1px solid rgba(236, 72, 153, 0.3);
  color: #f472b6;
}

.insight-icon-records {
  background: linear-gradient(135deg, rgba(6, 182, 212, 0.2), rgba(6, 182, 212, 0.1));
  border: 1px solid rgba(6, 182, 212, 0.3);
  color: #22d3ee;
}

.insight-icon-quality {
  background: linear-gradient(135deg, rgba(16, 185, 129, 0.2), rgba(16, 185, 129, 0.1));
  border: 1px solid rgba(16, 185, 129, 0.3);
  color: #34d399;
}

.insight-content {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.insight-value {
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, #fff, rgba(255, 255, 255, 0.8));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.insight-label {
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.5);
  white-space: nowrap;
}

.insight-progress {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: rgba(255, 255, 255, 0.05);
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #10b981, #34d399);
  border-radius: 0 3px 0 0;
  transition: width 0.5s ease;
}

.insight-glow {
  position: absolute;
  width: 100px;
  height: 100px;
  border-radius: 50%;
  filter: blur(40px);
  opacity: 0.3;
  top: -30px;
  right: -30px;
  pointer-events: none;
}

.insight-glow-numeric { background: #6366f1; }
.insight-glow-text { background: #ec4899; }
.insight-glow-records { background: #06b6d4; }
.insight-glow-quality { background: #10b981; }

/* Categories Section */
.categories-section {
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 16px;
}

.categories-title {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 1rem;
}

.category-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.category-tag {
  padding: 0.375rem 0.875rem;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.15), rgba(139, 92, 246, 0.15));
  border: 1px solid rgba(99, 102, 241, 0.25);
  border-radius: 20px;
  font-size: 0.8rem;
  color: #c4b5fd;
  transition: all 0.2s ease;
}

.category-tag:hover {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.25), rgba(139, 92, 246, 0.25));
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-1px);
}
</style>
