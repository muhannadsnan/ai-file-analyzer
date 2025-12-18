# Features

## File Upload

### Supported Formats
- **CSV**: Automatically parsed with header detection
- **JSON**: Supports arrays and objects with data property

### Drag & Drop
Simply drag files onto the upload zone for quick file loading.

### Validation
- File type validation
- Parse error handling with clear error messages

## AI Insights

The system automatically analyzes your data and provides:

### Column Detection
- **Numeric columns**: Identified by checking if all values are numbers
- **Text columns**: Categorized for grouping and filtering

### Data Quality Metrics
- Total record count
- Data completeness percentage
- Missing value detection
- Category detection for columns with limited unique values

## Data Visualization

### Interactive Data Table

- **Search**: Filter data across all columns
- **Sort**: Click column headers to sort ascending/descending
- **Pagination**: Navigate through large datasets
- **Formatting**: Numbers formatted with locale settings

### Charts

Four chart types available:

| Type | Best For |
|------|----------|
| **Bar** | Comparing values across categories |
| **Pie** | Showing proportions of a whole |
| **Line** | Displaying trends over sequences |
| **Doughnut** | Similar to pie with center space |

### Aggregation Options

- **Sum**: Total of all values
- **Average**: Mean value
- **Count**: Number of occurrences
- **Min**: Minimum value
- **Max**: Maximum value

### Statistical Summary

For each numeric column:
- Minimum and Maximum values
- Average (Mean)
- Sum total
- Median
- Standard Deviation

For each text column:
- Unique value count
- Most common value
- Top 5 values with frequency bars

## Data Quality Report

Overall dataset health metrics:
- Total records
- Total columns
- Missing values count
- Completeness percentage
