# AI File Analyzer

An AI-powered file analysis tool built with **Nuxt 3** and **Vue 3** that transforms your data files into interactive visualizations, tables, and insights.

![Nuxt 3](https://img.shields.io/badge/Nuxt-3.x-00DC82?style=flat&logo=nuxt.js)
![Vue 3](https://img.shields.io/badge/Vue-3.x-4FC08D?style=flat&logo=vue.js)
![Chart.js](https://img.shields.io/badge/Chart.js-4.x-FF6384?style=flat&logo=chart.js)

## Features

- **File Upload**: Drag & drop support for CSV and JSON files
- **AI Insights**: Automatic data type detection and quality analysis
- **Interactive Tables**: Search, sort, and paginate your data
- **Chart Visualizations**: Bar, Pie, Line, and Doughnut charts
- **Statistical Summary**: Min, Max, Average, Median, Standard Deviation

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Usage

1. Navigate to the **Analyze** page
2. Upload a CSV or JSON file (drag & drop or click to browse)
3. Explore your data:
   - **Table View**: Browse and search your data
   - **Charts**: Create visualizations by selecting columns
   - **Summary**: View statistical analysis

## Sample Data

A sample CSV file is included for testing at `/public/sample-data.csv`:

```csv
Product,Category,Price,Quantity,Sales,Region
Laptop Pro,Electronics,1299.99,150,194998.50,North
Wireless Mouse,Electronics,29.99,500,14995.00,North
...
```

## Project Structure

```
├── app.vue                 # Root component
├── nuxt.config.ts          # Nuxt configuration
├── components/
│   ├── FileUpload.vue      # File upload handler
│   ├── DataInsights.vue    # AI insights display
│   ├── DataTable.vue       # Interactive data table
│   ├── DataCharts.vue      # Chart visualizations
│   └── DataSummary.vue     # Statistical summary
├── pages/
│   ├── index.vue           # Landing page
│   └── analyze.vue         # Analysis page
└── docs/                   # Documentation
```

## Documentation

See the [docs folder](./docs/) for detailed documentation:

- [Getting Started](./docs/getting-started.md)
- [Features](./docs/features.md)
- [Components](./docs/components.md)
- [API Reference](./docs/api-reference.md)

## Tech Stack

- [Nuxt 3](https://nuxt.com/) - Vue framework
- [Vue 3](https://vuejs.org/) - Composition API
- [Chart.js](https://www.chartjs.org/) - Charts
- [vue-chartjs](https://vue-chartjs.org/) - Vue wrapper for Chart.js
- [PapaParse](https://www.papaparse.com/) - CSV parsing

## License

MIT
