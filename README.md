# SmartView

**Client-side spreadsheet analytics tool that turns raw CSV and Excel files into instant profiles, cleaned exports, and interactive Plotly charts — directly in the browser.**

- **Live Demo:** [smartview-six.vercel.app](https://smartview-six.vercel.app/)
- **Privacy Model:** 100% browser-side processing — uploaded spreadsheets never leave the user's tab.

---

## 1. Project Overview

SmartView removes the friction of initial exploratory data analysis (EDA) by giving analysts and students a zero-setup web workspace to inspect, clean, question, and visualize tabular data.

## 2. Problem Statement

Before writing SQL queries or Python notebooks, analysts repeatedly perform the same first-pass checks: column typing, missing-value counts, duplicate detection, quick group-by aggregations, and basic distribution charts. SmartView automates that workflow in a single HTML file.

## 3. Objectives

- Parse `.csv`, `.xls`, and `.xlsx` spreadsheets locally in the browser with no backend required.
- Automatically detect column types (`number`, `text`, date-like fields), missing cells, and duplicate rows.
- Provide reversible, one-click data cleaning and clean CSV export.
- Enable interactive chart exploration and simple natural-language lookups.

## 4. Features

| Tab | Implemented Functionality |
| :--- | :--- |
| **Dashboard** | Automated multi-chart Plotly.js overview (categorical breakdowns, histograms, correlations, trends when date columns exist) |
| **Ask** | Client-side **rule-based Q&A** parser (`ask(q)`) that translates common questions (totals, group sums, rankings, trends) into instant answers and charts *(no external LLM/API)* |
| **Overview** | KPI summary cards (Rows, Columns, Missing cells, Duplicate rows) and column-level profile table with type badges and missingness bars |
| **Explorer** | Interactive tabular preview of the loaded dataset |
| **Clean** | Impute missing numeric values with the **median**, fill missing text with the **mode**, restore original data, and download `cleaned.csv` |

Includes a built-in synthetic `sample_sales` dataset for instant testing without uploading a file.

## 5. Workflow

```text
CSV / XLS / XLSX Upload  (or built-in sample_sales)
        │
        ▼
In-Browser Parsing (PapaParse / SheetJS)
        │
        ▼
Type Detection & Data Profiling (Overview KPIs + Missing/Duplicate Counts)
        │
        ├──► Cleaning (Median / Mode Imputation, Restore Original) ──► Export cleaned.csv
        │
        ├──► Automated Interactive Dashboard (Plotly.js)
        │
        └──► Rule-Based "Ask" Query Engine ──► Instant Summary + Chart
```

## 6. Technology Stack

- **UI & Logic:** Semantic HTML5, CSS3, Vanilla JavaScript (single-file zero-build architecture)
- **Visualizations:** [Plotly.js 2.27.0](https://plotly.com/javascript/) (CDN)
- **CSV Parsing:** [PapaParse 5.4.1](https://www.papaparse.com/) (CDN)
- **Excel Parsing:** [SheetJS (`xlsx` 0.18.5)](https://sheetjs.com/) (CDN)
- **Typography:** Google Fonts (`Bricolage Grotesque`, `IBM Plex Sans`)
- **Hosting:** Vercel

## 7. Dataset Description

SmartView accepts any user-provided CSV or Excel workbook (reads the first sheet for Excel files). The optional **"Try the sample sales data"** button generates an in-browser seeded synthetic sales dataset (`sample_sales`) strictly for demonstration.

## 8. Limitations & Honesty Note

- The **Ask** tab uses deterministic JavaScript keyword/column matching rather than a generative AI/LLM model.
- Large workbooks (>50k rows) depend on browser tab memory because processing is fully client-side.

## 9. Installation & Execution

No build step or package manager required:

```bash
git clone https://github.com/Rajvardhan-21/SmartView.git
cd SmartView
# Open index.html in any modern browser, or visit https://smartview-six.vercel.app/
```

*(Note: Requires internet access to load Plotly.js, PapaParse, SheetJS, and Google Fonts from CDN.)*

## 10. Project Structure

```text
SmartView/
├── index.html   # Complete client-side application (renamed from "Ask My Data (1).html")
├── .gitignore
├── LICENSE
└── README.md
```

## 11. Screenshots

*Genuine UI screenshots pending capture from the live Vercel deployment.*

## 12. Future Improvements

- Duplicate-row removal toggle and outlier detection (IQR / Z-score) inside the Clean tab.
- Multi-sheet Excel selector.
- Exportable EDA summary report (HTML/PDF).
- Optional modular JS separation (`src/`) with Vitest unit tests.

## 13. Author & License

**Rajvardhan Yadav** · B.Sc. Data Science Student, VSIT Mumbai  
[GitHub](https://github.com/Rajvardhan-21) · [LinkedIn](https://www.linkedin.com/in/rajvardhan-yadav-496926370/) · [Portfolio](https://rajvardhan-phi.vercel.app/)  
Licensed under the [MIT License](./LICENSE).
