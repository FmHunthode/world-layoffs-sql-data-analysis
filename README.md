# world-layoffs-sql-data-analysis
An exploratory analysis of global company layoffs using MySQL. This project focuses on transforming raw data into a structured dataset and uncovering patterns across companies, industries, countries, and time periods.


## Objectives
- Clean and prepare raw layoffs data.
- Identify duplicate and missing records.
- Analyse layoffs across different dimensions.
- Identify trends using SQL aggregation and window functions.

## Tools Used
- MySQL
- MySQL Workbench

## Data Set

### Table: `layoffs` (Raw Data)

| Column Name             | Data Type | Description                                     |
|------------------------|-----------|-------------------------------------------------|
| `company`              | TEXT      | Name of the company                             |
| `location`             | TEXT      | Location of the company                         |
| `industry`             | TEXT      | Industry the company belongs to                 |
| `total_laid_off`       | INT       | Number of employees laid off                    |
| `percentage_laid_off`  | TEXT      | Proportion of the workforce laid off            |
| `date`                 | TEXT      | Layoff event date (in string format)            |
| `stage`                | TEXT      | Startup funding stage (e.g., Seed, Series B)    |
| `country`              | TEXT      | Country where the layoff occurred               |
| `funds_raised_millions`| INT       | Total funds raised by the company (in millions) |

---

## Project Sections
1. Data Cleaning
2. Exploratory Data Analysis

## 1. Data Cleaning
- Created staging tables.
- Identified and removed duplicates using ROW_NUMBER().
- Standardized company, industry and country names.
- Converted text dates into SQL DATE format.
- Handled NULL and blank values.
- Removed records with insufficient layoff information.
- Removed unnecessary columns.

## 2. Exploratory Data Analysis
This report outlines the ten SQL exploratory data analysis (EDA) queries executed against the cleaned layoffs_staging2 table. Overall, the script moves from a full-table inspection to dimensional rollups (company, industry, country), time-series aggregations (year, month, and cumulative rolling totals), and ranked yearly leaderboards (top five companies per year).
#### Breakdown of Queries Executed
- Full dataset inspection: Ran SELECT * on layoffs_staging2 to verify the cleaned table structure and confirm records were ready for analysis.

- Company-level totals: Aggregated SUM(total_laid_off) by company and sorted descending to surface the largest cumulative workforce reductions.

![Company-level totals](https://github.com/FmHunthode/world-layoffs-sql-data-analysis/blob/38fa53024405f3cedae16692d8ea3e602d8ddba6/Company-level%20totals.png)

- Observation window: Checked MIN(date) and MAX(date) to establish the exact start and end dates covered by the dataset.

![Observation window](https://github.com/FmHunthode/world-layoffs-sql-data-analysis/blob/38fa53024405f3cedae16692d8ea3e602d8ddba6/Observation%20window.png)

- Industry-level totals: Grouped SUM(total_laid_off) by industry (descending) to identify which sectors absorbed the heaviest layoffs.

![Industry-level totals](https://github.com/FmHunthode/world-layoffs-sql-data-analysis/blob/38fa53024405f3cedae16692d8ea3e602d8ddba6/Industry-level%20totals.png)

- Country-level totals: Grouped SUM(total_laid_off) by country (descending) to compare geographic impact.

![Country-level totals](https://github.com/FmHunthode/world-layoffs-sql-data-analysis/blob/38fa53024405f3cedae16692d8ea3e602d8ddba6/Country-level%20totals.png)

- Annual totals: Extracted YEAR(date) and summed total_laid_off, ordered by year descending to compare yearly layoff volume.

![Annual totals](https://github.com/FmHunthode/world-layoffs-sql-data-analysis/blob/40f38326286afc5f5e2161d3ada2e02a9d77211d/Annual%20totals.png)

- Monthly totals: Sliced YYYY-MM via SUBSTRING(date, 1, 7), filtered out nulls, and summed total_laid_off in chronological (ASC) order.

- Cumulative rolling monthly total: Used a rolling_total CTE with SUM(total_off) OVER (ORDER BY month) to track running layoffs month over month.

![Cumulative rolling monthly total](https://github.com/FmHunthode/world-layoffs-sql-data-analysis/blob/38fa53024405f3cedae16692d8ea3e602d8ddba6/Cumulative%20rolling%20monthly%20total.png)

- Company-by-year breakdown: Grouped SUM(total_laid_off) by both company and YEAR(date) (ordered by total descending) to separate single-year spikes from multi-year totals.

- Top 5 companies per year: Chained company_year and company_year_rank CTEs using DENSE_RANK() OVER (PARTITION BY years ORDER BY total_laid_off DESC), excluding null years and filtering to ranking <= 5.

![Top 5 companies per year](https://github.com/FmHunthode/world-layoffs-sql-data-analysis/blob/38fa53024405f3cedae16692d8ea3e602d8ddba6/Top%205%20companies%20per%20year.png)

## File Structure

- `README.md` - Project documentation (you’re here!)
- `exploratory data analysis for layoffs.sql` - SQL script for EDA
- `layoff staging data cleaning.sql` - SQL script for data cleaning
- `layoffs.csv` - Dataset
