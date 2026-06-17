# Stat0R Analytics Console

Stat0R is a compact browser-based statistics toolkit built with React, TypeScript, Vite, Tailwind CSS, Zustand, Recharts, and Framer Motion.

This version is prepared for Rakshithh Reddy and keeps the same core statistical functionality.

## Main Features

- Simple dashboard with dataset upload and dataset overview
- Built-in AI student impact demo dataset for quick review
- Persistent dataset storage in the browser using IndexedDB
- Numeric conversion helper for categorical, date, percentage, currency, and text variables
- Descriptive statistics
- Normality tests
- Core tests: t-test, z-test, chi-square, and ANOVA
- Hypothesis testing workflows
- Non-parametric tests: Mann-Whitney U, Kruskal-Wallis, Friedman, Wilcoxon Signed Rank, and Spearman Rank Correlation
- Correlation and regression modules
- Visualization center with chart descriptions based on the selected dataset columns
- Search bar for tests, charts, guide, and dataset columns
- PDF report download after each completed test
- Chart downloads as PNG and JPG after plotting
- Midnight Violet theme with dark mode support

## Reports

Stat0R downloads completed statistical results as PDF reports. The user details form has been removed for a simpler workflow.

## Charts Included

- Histogram
- Bar Chart
- Scatter Plot
- Line Chart
- Box Plot
- Violin Plot
- Heatmap
- Correlation Matrix
- QQ Plot
- KDE Plot

The Heatmap and Correlation Matrix are separate visualizations:

- Heatmap shows density counts between two selected numeric variables.
- Correlation Matrix shows Pearson correlation values across numeric columns.

## Demo Dataset

The project includes the AI student impact demo CSV:

```text
public/sample-data/ai_student_impact_dataset.csv
```

When the app opens with no saved dataset, Stat0R automatically loads this dataset so the dashboard, charts, and tests can be demonstrated immediately. Users can replace it with their own uploaded file.

## Running Locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite, usually:

```text
http://localhost:5173/
```

## Build

```bash
npm run build
```

## Netlify Deployment

The project includes `netlify.toml`.

Use these settings if Netlify asks manually:

```text
Build command: npm run build
Publish directory: dist
```

For manual deployment, run `npm run build` and drag the generated `dist` folder into Netlify.

## Note

All calculations run in the browser using the uploaded dataset. The statistical routines are suitable for a student toolkit and classroom demonstration. For formal research or publication-grade results, cross-check outputs with specialist statistical software such as R, Python, SPSS, JASP, or Jamovi.
