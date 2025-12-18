# API Reference

## Data Structures

### ParsedFile

Returned by the FileUpload component when a file is loaded.

```typescript
interface ParsedFile {
  fileName: string      // Original file name
  rows: DataRow[]       // Array of parsed data rows
  columns: string[]     // Column names from header
}
```

### DataRow

A single row of data represented as a key-value object.

```typescript
interface DataRow {
  [columnName: string]: string | number | null
}
```

## Utility Functions

### CSV Parsing

Uses PapaParse under the hood:

```javascript
import Papa from 'papaparse'

Papa.parse(file, {
  header: true,           // First row as headers
  skipEmptyLines: true,   // Ignore empty rows
  complete: (results) => {
    // results.data - parsed rows
    // results.meta.fields - column names
  }
})
```

### JSON Parsing

Handles multiple JSON formats:

```javascript
// Array format
[
  { "name": "Product A", "price": 10 },
  { "name": "Product B", "price": 20 }
]

// Object with data property
{
  "data": [
    { "name": "Product A", "price": 10 },
    { "name": "Product B", "price": 20 }
  ]
}
```

## Chart.js Configuration

### Registered Components

```javascript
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
```

### Chart Options

```javascript
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      position: 'top',
      labels: { color: 'rgba(255, 255, 255, 0.8)' }
    }
  },
  scales: {
    x: {
      ticks: { color: 'rgba(255, 255, 255, 0.6)' },
      grid: { color: 'rgba(255, 255, 255, 0.1)' }
    },
    y: {
      ticks: { color: 'rgba(255, 255, 255, 0.6)' },
      grid: { color: 'rgba(255, 255, 255, 0.1)' }
    }
  }
}
```

## Composables & State

### Page State (analyze.vue)

```javascript
const fileData = ref(null)      // Parsed data rows
const fileName = ref('')        // Current file name
const columns = ref([])         // Column names
const activeTab = ref('table')  // Current view tab
```

### Computed Properties

```javascript
// Detect numeric columns
const numericColumns = computed(() => {
  return columns.filter(col => {
    const values = data.map(row => row[col]).filter(v => v !== '')
    return values.every(v => !isNaN(parseFloat(v)))
  })
})

// Text columns (non-numeric)
const textColumns = computed(() => {
  return columns.filter(col => !numericColumns.includes(col))
})
```

## Events

### FileUpload Events

| Event | Payload |
|-------|---------|
| `file-loaded` | `{ fileName: string, rows: DataRow[], columns: string[] }` |

## CSS Variables

The project uses CSS variables for theming:

```css
/* Colors */
--primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
--bg-card: rgba(255, 255, 255, 0.05);
--border-color: rgba(255, 255, 255, 0.1);
--text-primary: #fff;
--text-secondary: rgba(255, 255, 255, 0.7);
--text-muted: rgba(255, 255, 255, 0.5);
```
