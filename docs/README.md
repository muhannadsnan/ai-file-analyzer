# AI File Analyzer Documentation

An AI-powered file analysis tool built with Nuxt 3 and Vue 3 that transforms your data files into interactive visualizations and insights.

## Table of Contents

- [Getting Started](./getting-started.md)
- [Features](./features.md)
- [Components](./components.md)
- [API Reference](./api-reference.md)

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Tech Stack

- **Framework**: Nuxt 3
- **UI**: Vue 3 with Composition API
- **Charts**: Chart.js + vue-chartjs
- **CSV Parsing**: PapaParse
- **Styling**: Scoped CSS with CSS Variables

## Project Structure

```
ai-file-analyzer/
├── app.vue                 # Root component
├── nuxt.config.ts          # Nuxt configuration
├── package.json            # Dependencies
├── assets/
│   └── css/
│       └── main.css        # Global styles
├── components/
│   ├── FileUpload.vue      # File upload with drag & drop
│   ├── DataInsights.vue    # AI-powered insights
│   ├── DataTable.vue       # Interactive data table
│   ├── DataCharts.vue      # Chart visualizations
│   └── DataSummary.vue     # Statistical summary
├── layouts/
│   └── default.vue         # Main layout with nav
├── pages/
│   ├── index.vue           # Landing page
│   └── analyze.vue         # Analysis page
├── public/
│   └── sample-data.csv     # Sample data for testing
└── docs/                   # Documentation
```

## License

MIT
