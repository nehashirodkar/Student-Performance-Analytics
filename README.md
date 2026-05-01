# Student Performance Analytics: Correlating Attendance & Grades

An end-to-end Python data-analysis project that explores the relationship between student attendance and academic performance. Built as the mini project for **IST 652 — Scripting for Data Analysis** at Syracuse University.

## Overview

The project ingests two raw student datasets, cleans and merges them on a common key, derives per-student metrics, and quantifies the correlation between attendance and grades. Findings are visualized with seaborn/matplotlib and exported to CSV for downstream use.

## Datasets

| File | Description |
|------|-------------|
| `Grades Data.csv` | Raw student grades by subject |
| `Attendance Data.csv` | Raw classes attended vs. total classes per student |

### Generated outputs

| File | Description |
|------|-------------|
| `merged_student_data.csv` | Unified dataset joined on `Student Name` with derived attendance % |
| `average_grade.csv` | Mean grade per student across all subjects |
| `attendance_percentage.csv` | Attendance rate per student |

## Workflow

1. **Ingest** the two raw CSVs with pandas.
2. **Clean** — drop rows with missing values.
3. **Merge** grades and attendance on `Student Name`.
4. **Engineer features** — average grade per student, attendance percentage.
5. **Analyze** — Pearson correlation between grade and attendance.
6. **Visualize** — scatter plot (Grade vs. Attendance %) and line plot (per-student trends).
7. **Export** the cleaned and derived datasets.

## Tech stack

- **Python 3**
- **pandas**, **NumPy** — data wrangling and analysis
- **matplotlib**, **seaborn** — visualization
- **Jupyter Notebook** — reproducible workflow

## Running it

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Mini_Project.ipynb
```

Run the cells top-to-bottom to reproduce the analysis and regenerate the output CSVs.

## Files

- [`Mini_Project.ipynb`](Mini_Project.ipynb) — full analysis notebook
- [`IST 652 Mini Project Report.docx`](IST%20652%20Mini%20Project%20Report.docx) — written report with methodology and findings

## Author

Neha Shirodkar — IST 652, Syracuse University
