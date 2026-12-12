# Inside the Global Layoff Wave
### A Data-Driven Analysis of Global Workforce Reductions (2020–2023)

## 📌 Project Overview

This project explores global workforce reductions between 2020 and 2023 using SQL and Power BI. It examines layoff patterns across companies, industries, countries, funding stages, and time periods to understand how workforce reductions were distributed and how they changed over time.

The project follows an end-to-end data analytics workflow, beginning with raw data cleaning and transformation in MySQL, followed by exploratory data analysis (EDA), and concluding with an interactive Power BI dashboard.

The objective is to transform raw layoff data into meaningful insights that help stakeholders better understand global workforce trends.

## 🎯 Business Problem Statement

### Inside the Global Layoff Wave: Uncovering the Trends Behind Workforce Reductions

Between 2020 and 2023, companies across the world experienced workforce reductions at varying scales. These layoffs differed across industries, geographical regions, company sizes, funding stages, and time periods.

However, understanding the global layoff landscape requires more than looking at individual layoff announcements. It requires identifying patterns, comparing affected organizations, and examining how workforce reductions relate to broader business characteristics.

This project uses SQL and Power BI to analyze global layoff data, identify major layoff trends, understand which industries and regions were most affected, and explore the relationship between company funding and workforce reductions.

## 🎯 Project Objectives

- Clean and prepare raw layoff data for reliable analysis.
- Identify and remove duplicate records and handle missing or inconsistent values.
- Analyze layoffs across companies, industries, countries, and funding stages.
- Identify companies with the highest workforce reductions.
- Examine yearly and monthly layoff trends.
- Identify companies with 100% workforce reductions.
- Explore the relationship between funding levels and employee layoffs.
- Build an interactive Power BI dashboard to communicate key findings.

## 📂 Dataset

**Source:** [Global Layoffs Dataset – Kaggle](https://www.kaggle.com/datasets/swaptr/layoffs-2022)

The dataset contains information about company layoffs, including:

- Company
- Location
- Industry
- Total employees laid off
- Percentage of workforce laid off
- Date of layoff
- Company funding stage
- Country
- Funds raised (in millions)

**Analysis period:** 2020–2023

## 🛠️ Tools and Technologies

- **MySQL:** Data cleaning, transformation, and exploratory data analysis.
- **SQL:** Joins, CTEs, aggregate functions, window functions, ranking, and date functions.
- **Power BI:** Dashboard development and data visualization.
- **Microsoft Excel / CSV:** Dataset storage and initial inspection.
- **GitHub:** Project documentation and version control.

## 🔹 Phase 1: Data Cleaning (MySQL)

The raw dataset was imported into MySQL, and a staging table was created to preserve the original data.

The following cleaning operations were performed:

1. **Duplicate Removal**
   - Identified duplicate records using the dataset's columns.
   - Applied `ROW_NUMBER()` with window functions to identify duplicate rows.
   - Removed duplicate records while retaining one instance of each record.

2. **Handling Missing and Blank Values**
   - Identified NULL and blank values.
   - Converted empty industry values into NULL.
   - Populated missing industry information using matching company records where the industry could be reliably identified.

3. **Data Standardization**
   - Standardized inconsistent industry names, including cryptocurrency-related categories.
   - Removed unwanted trailing punctuation from country names.

4. **Date Formatting**
   - Converted text-based date values into the proper SQL DATE format.

5. **NULL Value Assessment**
   - Examined missing values in layoff-related and funding columns.
   - Removed records where both total employees laid off and percentage laid off were missing, based on the project's analysis scope.

6. **Final Validation**
   - Reviewed the cleaned data.
   - Removed the temporary row-number column used for duplicate identification.

**Outcome:** A cleaned and standardized dataset ready for exploratory analysis.

## 🔹 Phase 2: Exploratory Data Analysis (MySQL)

Exploratory data analysis was performed to uncover patterns and trends in global layoffs.

### Key Areas of Analysis

**1. Overview of Layoffs**
- Identified the maximum number of employees laid off in a single record.
- Examined the maximum and minimum layoff percentages.
- Identified companies that reported 100% workforce reductions.

**2. Company-Level Analysis**
- Identified the companies with the highest total layoffs.
- Examined the largest individual layoff events.
- Ranked the top three companies by layoffs for each year.

**3. Geographical Analysis**
- Analyzed total layoffs by location.
- Identified countries with the highest reported workforce reductions.

**4. Industry Analysis**
- Compared layoffs across industries.
- Identified industries with the highest total workforce reductions.

**5. Funding Stage Analysis**
- Examined layoffs across different company funding stages.
- Explored whether funding levels showed any relationship with workforce reductions.

**6. Time-Based Analysis**
- Analyzed yearly layoff totals.
- Examined monthly layoff trends.
- Calculated cumulative layoffs using SQL window functions to understand how total layoffs accumulated over time.

**Outcome:** SQL queries were used to identify major layoff patterns and prepare insights for dashboard visualization.

## 🔹 Phase 3: Power BI Dashboard

The cleaned data and SQL analysis were used to develop an interactive Power BI dashboard.

### Dashboard Page 1: Global Layoffs Overview And Funding vs. Layoffs Analysis

This page provides a high-level view of global workforce reductions.

**Key visualizations:**
- KPI cards for total layoffs, companies affected, and average layoff percentage.
- Monthly layoffs trend.
- Top 10 companies by total layoffs.
- Layoffs by industry.
- Layoffs by country.
- Layoffs by funding stage.
- Scatter plot comparing company funding with total layoffs at company level.
- Top funded companies with reported layoffs.
- Companies with 100% workforce reductions.
- Yearly layoffs segmented by funding stage.
- Supporting company-level details.

**Interactive filters:**
- Year
- Industry
- Country
- Funding Stage

**Outcome:** An interactive dashboard that allows users to explore layoff trends and compare workforce reductions across different business dimensions.

## 📊 Key Business Questions Explored

- Which companies experienced the highest total workforce reductions?
- Which industries were most affected by layoffs?
- Which countries reported the highest number of layoffs?
- How did global layoffs change between 2020 and 2023?
- Which companies reported 100% workforce reductions?
- How did layoffs vary across different funding stages?
- Is there an observable relationship between company funding and total layoffs?

## ⚠️ Data Limitations

- The dataset records reported layoffs and does not necessarily capture every workforce reduction.
- Funds raised represent reported funding, not necessarily the cash available to a company when layoffs occurred.
- The dataset does not contain sufficient information about revenue, profitability, cash flow, operating expenses, or cash burn to establish the actual reasons behind layoffs.
- Funding and layoffs may be recorded at different points in time.
- The relationship between funding and layoffs should be interpreted as an association, not proof of causation.
- Company-level funding comparisons require care because funding amounts may be repeated across multiple layoff records.

## 📁 Project Structure

```text
World-Layoffs-SQL-PowerBI/
│
├── Data/
│   └── layoffs.csv
│
├── SQL/
│   ├── Data_Cleaning.sql
│   └── Exploratory_Data_Analysis.sql
│
├── PowerBI/
│   └── World_Layoffs_Dashboard.pbix
│
├── Screenshots/
│   ├── Dashboard_Overview.png
│   └── Funding_vs_Layoffs.png
│
└── README.md
```

## 🚀 Final Outcome

This project demonstrates an end-to-end data analytics workflow using MySQL and Power BI.

It showcases practical skills in data cleaning, SQL querying, exploratory data analysis, business-oriented problem solving, and interactive dashboard development.

By analyzing global workforce reductions across multiple dimensions, the project aims to turn raw data into meaningful business insights and communicate those insights through data visualization.

## 👨‍💻 Author

MALLESH

Aspiring Data Analyst | SQL | MySQL | Power BI | Data Visualization