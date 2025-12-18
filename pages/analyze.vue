<template>
  <div class="container">
    <div class="page-header">
      <h1 class="page-title">
        <span class="title-icon">
          <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="url(#title-grad)" stroke-width="2">
            <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>
            <defs>
              <linearGradient id="title-grad" x1="3" y1="3" x2="21" y2="21">
                <stop stop-color="#6366f1"/><stop offset="1" stop-color="#ec4899"/>
              </linearGradient>
            </defs>
          </svg>
        </span>
        Analyze Your Data
      </h1>
      <p class="page-subtitle" v-if="!fileData">
        Upload a file to get started with AI-powered analysis
      </p>
    </div>

    <!-- File Upload Section -->
    <div v-if="!fileData" class="upload-section animate-fade-in">
      <FileUpload @file-loaded="handleFileLoaded" />
    </div>

    <!-- Analysis Results Section -->
    <div v-else class="results-section">
      <div class="results-header card">
        <div class="file-info">
          <div class="file-icon">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
              <polyline points="14 2 14 8 20 8"/>
            </svg>
          </div>
          <div class="file-details">
            <h2>{{ fileName }}</h2>
            <div class="file-meta">
              <span class="meta-item">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M12 20V10"/><path d="M18 20V4"/><path d="M6 20v-4"/>
                </svg>
                {{ fileData.length.toLocaleString() }} rows
              </span>
              <span class="meta-divider"></span>
              <span class="meta-item">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
                  <line x1="3" y1="9" x2="21" y2="9"/>
                  <line x1="9" y1="21" x2="9" y2="9"/>
                </svg>
                {{ columns.length }} columns
              </span>
            </div>
          </div>
        </div>
        <button class="btn btn-secondary" @click="resetAnalysis">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
            <polyline points="17 8 12 3 7 8"/>
            <line x1="12" y1="3" x2="12" y2="15"/>
          </svg>
          Upload New File
        </button>
      </div>

      <!-- Data Insights -->
      <DataInsights :data="fileData" :columns="columns" />

      <!-- Visualization Tabs -->
      <div class="tabs-wrapper">
        <div class="visualization-tabs">
          <button
            v-for="tab in tabs"
            :key="tab.id"
            :class="['tab-btn', { active: activeTab === tab.id }]"
            @click="activeTab = tab.id"
          >
            <span class="tab-icon" v-html="tab.icon"></span>
            <span class="tab-label">{{ tab.label }}</span>
          </button>
        </div>
      </div>

      <!-- Tab Content -->
      <div class="tab-content animate-fade-in" :key="activeTab">
        <DataTable v-if="activeTab === 'table'" :data="fileData" :columns="columns" />
        <DataCharts v-if="activeTab === 'charts'" :data="fileData" :columns="columns" />
        <DataSummary v-if="activeTab === 'summary'" :data="fileData" :columns="columns" />
      </div>
    </div>
  </div>
</template>

<script setup>
const fileData = ref(null)
const fileName = ref('')
const columns = ref([])
const activeTab = ref('table')

const tabs = [
  {
    id: 'table',
    label: 'Data Table',
    icon: '<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="3" y1="15" x2="21" y2="15"/><line x1="9" y1="9" x2="9" y2="21"/><line x1="15" y1="9" x2="15" y2="21"/></svg>'
  },
  {
    id: 'charts',
    label: 'Charts',
    icon: '<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>'
  },
  {
    id: 'summary',
    label: 'Summary',
    icon: '<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>'
  }
]

function handleFileLoaded(data) {
  fileData.value = data.rows
  fileName.value = data.fileName
  columns.value = data.columns
}

function resetAnalysis() {
  fileData.value = null
  fileName.value = ''
  columns.value = []
  activeTab.value = 'table'
}
</script>

<style scoped>
.page-header {
  text-align: center;
  margin-bottom: 2.5rem;
}

.page-title {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  font-size: 2.25rem;
  margin-bottom: 0.5rem;
}

.title-icon {
  display: flex;
}

.page-subtitle {
  color: rgba(255, 255, 255, 0.5);
  font-size: 1.1rem;
}

.upload-section {
  max-width: 650px;
  margin: 0 auto;
}

/* Results Header */
.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 1.5rem;
  margin-bottom: 1.5rem;
}

.file-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.file-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(139, 92, 246, 0.2));
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 12px;
  color: #a5b4fc;
}

.file-details h2 {
  font-size: 1.125rem;
  margin-bottom: 0.25rem;
}

.file-meta {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.875rem;
  color: rgba(255, 255, 255, 0.5);
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 0.375rem;
}

.meta-divider {
  width: 4px;
  height: 4px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
}

.results-header .btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Tabs */
.tabs-wrapper {
  margin-bottom: 1.5rem;
}

.visualization-tabs {
  display: inline-flex;
  gap: 0.5rem;
  padding: 0.375rem;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 14px;
}

.tab-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.25rem;
  background: transparent;
  border: none;
  border-radius: 10px;
  color: rgba(255, 255, 255, 0.6);
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 500;
  transition: all 0.3s ease;
}

.tab-icon {
  display: flex;
  opacity: 0.7;
}

.tab-btn:hover {
  color: rgba(255, 255, 255, 0.9);
  background: rgba(255, 255, 255, 0.05);
}

.tab-btn:hover .tab-icon {
  opacity: 1;
}

.tab-btn.active {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.3), rgba(139, 92, 246, 0.3));
  color: white;
  box-shadow: 0 4px 15px rgba(99, 102, 241, 0.2);
}

.tab-btn.active .tab-icon {
  opacity: 1;
}

/* Tab Content */
.tab-content {
  min-height: 400px;
}

/* Responsive */
@media (max-width: 640px) {
  .results-header {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }

  .file-info {
    flex-direction: column;
  }

  .visualization-tabs {
    width: 100%;
    justify-content: center;
  }

  .tab-label {
    display: none;
  }

  .tab-btn {
    padding: 0.75rem;
  }
}
</style>
