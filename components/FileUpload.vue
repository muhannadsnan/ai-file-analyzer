<template>
  <div
    class="upload-zone"
    :class="{ dragging: isDragging }"
    @dragover.prevent="isDragging = true"
    @dragleave="isDragging = false"
    @drop.prevent="handleDrop"
    @click="triggerUpload"
  >
    <input
      ref="fileInput"
      type="file"
      accept=".csv,.json,.xlsx,.xls"
      class="file-input"
      @change="handleFileSelect"
    />

    <!-- Animated background elements -->
    <div class="upload-bg">
      <div class="bg-circle bg-circle-1"></div>
      <div class="bg-circle bg-circle-2"></div>
    </div>

    <div class="upload-content">
      <div class="upload-icon-wrapper">
        <div class="upload-icon-bg"></div>
        <svg class="upload-icon" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="url(#upload-grad)" stroke-width="1.5">
          <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
          <polyline points="17 8 12 3 7 8"/>
          <line x1="12" y1="3" x2="12" y2="15"/>
          <defs>
            <linearGradient id="upload-grad" x1="3" y1="3" x2="21" y2="21">
              <stop stop-color="#6366f1"/><stop offset="1" stop-color="#ec4899"/>
            </linearGradient>
          </defs>
        </svg>
      </div>

      <h3 class="upload-title">Drop your file here</h3>
      <p class="upload-subtitle">or click anywhere to browse</p>

      <div class="supported-formats">
        <span class="format-badge">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
          </svg>
          CSV
        </span>
        <span class="format-badge">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
          </svg>
          JSON
        </span>
        <span class="format-badge">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
          </svg>
          Excel
        </span>
      </div>
    </div>

    <button class="btn btn-primary upload-btn" @click.stop="triggerUpload">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
        <polyline points="17 8 12 3 7 8"/>
        <line x1="12" y1="3" x2="12" y2="15"/>
      </svg>
      Select File
    </button>

    <!-- Loading Overlay -->
    <Transition name="fade">
      <div v-if="loading" class="loading-overlay">
        <div class="loader">
          <div class="loader-ring"></div>
          <div class="loader-ring"></div>
          <div class="loader-ring"></div>
        </div>
        <p class="loading-text">Processing file...</p>
      </div>
    </Transition>

    <!-- Error Message -->
    <Transition name="slide">
      <div v-if="error" class="error-message">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="12" cy="12" r="10"/><line x1="15" y1="9" x2="9" y2="15"/><line x1="9" y1="9" x2="15" y2="15"/>
        </svg>
        {{ error }}
      </div>
    </Transition>
  </div>
</template>

<script setup>
import Papa from 'papaparse'

const emit = defineEmits(['file-loaded'])

const fileInput = ref(null)
const isDragging = ref(false)
const loading = ref(false)
const error = ref('')

function triggerUpload() {
  fileInput.value?.click()
}

function handleDrop(e) {
  isDragging.value = false
  const file = e.dataTransfer.files[0]
  if (file) processFile(file)
}

function handleFileSelect(e) {
  const file = e.target.files[0]
  if (file) processFile(file)
}

async function processFile(file) {
  loading.value = true
  error.value = ''

  try {
    const extension = file.name.split('.').pop().toLowerCase()
    let result

    if (extension === 'csv') {
      result = await parseCSV(file)
    } else if (extension === 'json') {
      result = await parseJSON(file)
    } else {
      throw new Error('Unsupported file format. Please use CSV or JSON.')
    }

    emit('file-loaded', {
      fileName: file.name,
      rows: result.data,
      columns: result.columns
    })
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

function parseCSV(file) {
  return new Promise((resolve, reject) => {
    Papa.parse(file, {
      header: true,
      skipEmptyLines: true,
      complete: (results) => {
        if (results.errors.length > 0) {
          reject(new Error('Error parsing CSV: ' + results.errors[0].message))
        } else {
          resolve({
            data: results.data,
            columns: results.meta.fields || []
          })
        }
      },
      error: (err) => reject(err)
    })
  })
}

function parseJSON(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = (e) => {
      try {
        let data = JSON.parse(e.target.result)

        if (!Array.isArray(data)) {
          if (data.data && Array.isArray(data.data)) {
            data = data.data
          } else {
            data = [data]
          }
        }

        const columns = data.length > 0 ? Object.keys(data[0]) : []
        resolve({ data, columns })
      } catch (err) {
        reject(new Error('Invalid JSON format'))
      }
    }
    reader.onerror = () => reject(new Error('Error reading file'))
    reader.readAsText(file)
  })
}
</script>

<style scoped>
.upload-zone {
  position: relative;
  text-align: center;
  padding: 3rem 2rem;
  background: rgba(255, 255, 255, 0.02);
  border: 2px dashed rgba(99, 102, 241, 0.3);
  border-radius: 24px;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.upload-zone::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.05) 0%, rgba(139, 92, 246, 0.05) 50%, rgba(236, 72, 153, 0.05) 100%);
  opacity: 0;
  transition: opacity 0.4s ease;
}

.upload-zone:hover,
.upload-zone.dragging {
  border-color: rgba(99, 102, 241, 0.6);
  transform: translateY(-2px);
  box-shadow: 0 20px 40px rgba(99, 102, 241, 0.15);
}

.upload-zone:hover::before,
.upload-zone.dragging::before {
  opacity: 1;
}

.upload-zone.dragging {
  border-style: solid;
}

/* Background animated elements */
.upload-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.bg-circle {
  position: absolute;
  border-radius: 50%;
  opacity: 0.3;
  filter: blur(40px);
}

.bg-circle-1 {
  width: 200px;
  height: 200px;
  background: rgba(99, 102, 241, 0.4);
  top: -50px;
  right: -50px;
  animation: float1 8s ease-in-out infinite;
}

.bg-circle-2 {
  width: 150px;
  height: 150px;
  background: rgba(236, 72, 153, 0.3);
  bottom: -30px;
  left: -30px;
  animation: float2 10s ease-in-out infinite;
}

@keyframes float1 {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(-20px, 20px); }
}

@keyframes float2 {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(20px, -20px); }
}

.file-input {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
  z-index: 2;
}

.upload-content {
  position: relative;
  z-index: 1;
}

.upload-icon-wrapper {
  position: relative;
  width: 80px;
  height: 80px;
  margin: 0 auto 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.upload-icon-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.15), rgba(139, 92, 246, 0.15));
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 20px;
  transition: all 0.3s ease;
}

.upload-zone:hover .upload-icon-bg {
  transform: scale(1.1) rotate(5deg);
  box-shadow: 0 0 30px rgba(99, 102, 241, 0.3);
}

.upload-icon {
  position: relative;
  z-index: 1;
}

.upload-title {
  font-size: 1.375rem;
  margin-bottom: 0.5rem;
  background: linear-gradient(135deg, #fff, rgba(255, 255, 255, 0.8));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.upload-subtitle {
  color: rgba(255, 255, 255, 0.5);
  margin-bottom: 1.5rem;
}

.supported-formats {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.format-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  padding: 0.375rem 0.75rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.6);
}

.upload-btn {
  position: relative;
  z-index: 3;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}

/* Loading Overlay */
.loading-overlay {
  position: absolute;
  inset: 0;
  background: rgba(15, 15, 26, 0.95);
  backdrop-filter: blur(10px);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-radius: 24px;
  z-index: 10;
}

.loader {
  position: relative;
  width: 60px;
  height: 60px;
  margin-bottom: 1rem;
}

.loader-ring {
  position: absolute;
  inset: 0;
  border: 3px solid transparent;
  border-radius: 50%;
}

.loader-ring:nth-child(1) {
  border-top-color: #6366f1;
  animation: spin 1s linear infinite;
}

.loader-ring:nth-child(2) {
  border-right-color: #8b5cf6;
  animation: spin 1.5s linear infinite reverse;
  inset: 6px;
}

.loader-ring:nth-child(3) {
  border-bottom-color: #ec4899;
  animation: spin 2s linear infinite;
  inset: 12px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.loading-text {
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.95rem;
}

/* Error Message */
.error-message {
  position: absolute;
  bottom: 1rem;
  left: 1rem;
  right: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.875rem 1rem;
  background: rgba(239, 68, 68, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.3);
  border-radius: 12px;
  color: #fca5a5;
  font-size: 0.9rem;
  z-index: 10;
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>
