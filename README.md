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

