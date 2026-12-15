# Student Performance Data Analysis and Visualization

## Project Description
This project analyzes student performance data using Python, Pandas, and Matplotlib. It demonstrates data cleaning (missing values, duplicates), summary statistics, and multiple visualizations across grades, majors, cities, and age groups.

## Libraries Used
- Pandas
- Matplotlib

## Dataset
`student_data.csv` — 100 rows (before cleaning), 7 columns:
- Student ID, Name, Age, Grade, Major, GPA, City

Data quality issues handled:
- Missing values in `Grade`, `Name`, `City`
- Duplicate rows (IDs 99 and 100 repeated)
- UTF-8 BOM prefix on the first column

## Project Features
- BOM-safe CSV loading (`encoding='utf-8-sig'`)
- Data quality checks: missing values, duplicates
- Data cleaning: drop duplicates, fill missing values
- Derived columns: `GPA_Category`, `Age_Group`
- Overall summary statistics
- Grade distribution (bar chart)
- Major distribution (bar chart)
- Average GPA per Major (bar chart)
- GPA category distribution (pie chart)
- Age group distribution (bar chart)
- GPA histogram
- Age vs GPA scatter plot
- Top 10 cities by student count (bar chart)

## How to Run
1. Upload `student_data.csv` and the notebook to Google Colab or Jupyter
2. Run all cells in order