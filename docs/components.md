# Component Documentation

## FileUpload

**Path**: `components/FileUpload.vue`

Handles file selection and parsing.

### Props
None

### Events
| Event | Payload | Description |
|-------|---------|-------------|
| `file-loaded` | `{ fileName, rows, columns }` | Emitted when file is successfully parsed |

### Usage
```vue
<FileUpload @file-loaded="handleFileLoaded" />
```

---

## DataInsights

**Path**: `components/DataInsights.vue`

Displays AI-powered insights about the data.

### Props
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `data` | `Array` | Yes | Array of data rows |
| `columns` | `Array` | Yes | Array of column names |

### Usage
```vue
<DataInsights :data="fileData" :columns="columns" />
```

---

## DataTable

**Path**: `components/DataTable.vue`

Interactive table with search, sort, and pagination.

### Props
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `data` | `Array` | Yes | Array of data rows |
| `columns` | `Array` | Yes | Array of column names |

### Features
- Full-text search across all columns
- Column sorting (click headers)
- Configurable rows per page (10, 25, 50, 100)
- Sticky header for scrolling

### Usage
```vue
<DataTable :data="fileData" :columns="columns" />
```

---

## DataCharts

**Path**: `components/DataCharts.vue`

Chart visualization component with multiple chart types.

### Props
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `data` | `Array` | Yes | Array of data rows |
| `columns` | `Array` | Yes | Array of column names |

### Features
- Chart type selector (bar, pie, line, doughnut)
- Category (X-axis) column selector
- Value (Y-axis) column selector
- Aggregation method selector

### Usage
```vue
<DataCharts :data="fileData" :columns="columns" />
```

---

## DataSummary

**Path**: `components/DataSummary.vue`

Statistical summary and data quality report.

### Props
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `data` | `Array` | Yes | Array of data rows |
| `columns` | `Array` | Yes | Array of column names |

### Statistics Provided

**Numeric Columns:**
- Min, Max, Average, Sum
- Median, Standard Deviation

**Text Columns:**
- Unique value count
- Most common value
- Top 5 values with frequency

### Usage
```vue
<DataSummary :data="fileData" :columns="columns" />
```
