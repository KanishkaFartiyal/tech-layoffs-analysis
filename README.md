#  Tech Industry Layoffs & Data Science Salary Analysis

## Overview
End-to-end SQL + Python analysis combining two real-world datasets:
- 1,700+ tech company layoffs (2020–2025)
- Global data science salaries (2025)

Answered 8 business questions using advanced SQL in both SQL Server 
Management Studio and Python, with visualizations built in Seaborn.

## Key Findings
- **746,809 employees** laid off across **1,703 companies** from 2020–2025
- **2025 is already the worst year** for tech layoffs
- **14 companies** shut down completely despite raising millions in funding
- **Full Remote** roles pay significantly more than on-site positions
- Highest paying data science role: **Research Team Lead** at avg $157K+
- Average data science salary: **$157,527**
- High funding does NOT guarantee job security
- Layoffs spiked post-ChatGPT launch (2023)
- US data science salaries far exceed India salaries
- Some industries recovered while others kept cutting
- Total of 12 SQL queries with advanced visualizations

## Business Questions Answered
| # | Question |
|---|----------|
| Q1 | Which companies laid off the most employees? |
| Q2 | Which industries were hit hardest? |
| Q3 | How did layoffs trend year over year? |
| Q4 | Which countries were most affected? |
| Q5 | Which companies shut down completely? |
| Q6 | What are the highest paying data science roles? |
| Q7 | Does remote work affect salary? |
| Q8 | Which roles pay most by experience level? |

## SQL Concepts Demonstrated
- `GROUP BY` + `HAVING` + `ORDER BY`
- `TOP` + `COUNT DISTINCT`
- `CASE WHEN` for label mapping
- CTEs (Common Table Expressions)
- `RANK()` Window Function with `PARTITION BY`
- NULL filtering and aggregations

## Tech Stack
`Python` · `SQL Server` · `SSMS` · `SQLAlchemy` · `Pandas` · `Seaborn` · `Matplotlib` · `Jupyter Notebook`

## How to Run
```bash
pip install pyodbc sqlalchemy pandas matplotlib seaborn
```
- Create database `tech_analysis` in SSMS
- Update connection string in Cell 1 with your server name
- Run all cells in `notebooks/sql_analysis.ipynb`

## Datasets
- [Tech Layoffs 2020-2025](https://www.kaggle.com/datasets/ulrikeherold/tech-layoffs-2020-2024)
- [Data Science Salaries 2025](https://www.kaggle.com/datasets/adilshamim8/salaries-for-data-science-jobs)
