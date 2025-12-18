# Getting Started

## Prerequisites

- Node.js 18+ (recommended: Node.js 20 LTS)
- npm, yarn, or pnpm

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd ai-file-analyzer
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser at `http://localhost:3000`

## First Steps

### Upload a File

1. Navigate to the **Analyze** page
2. Drag and drop a CSV or JSON file, or click to browse
3. Wait for the file to be processed

### Explore Your Data

Once uploaded, you can:

- **View Data Table**: Browse your data with search, sort, and pagination
- **Create Charts**: Generate bar, pie, line, or doughnut charts
- **View Summary**: See statistical analysis for each column

## Supported File Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| CSV | `.csv` | Comma-separated values with header row |
| JSON | `.json` | Array of objects or object with `data` array |

## Sample Data

A sample CSV file is included at `/public/sample-data.csv` for testing. It contains product sales data with:

- Product names
- Categories
- Prices
- Quantities
- Sales amounts
- Regional data

## Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Generate static site
npm run generate
```
