# Data Integrity & Recovery Pipeline
## Project Overview

This project focuses on designing a SQL-driven data cleaning and recovery pipeline for corrupted transactional data using a hybrid Python + SQLite workflow.

The dataset originates from a deliberately dirty café sales dataset, containing missing values, inconsistent categorical labels, invalid numeric entries ("ERROR", "UNKNOWN"), and mathematical inconsistencies between transaction fields.

## Why this project?
Instead of relying solely on Pandas-based cleaning, I designed this pipeline to simulate a more real-world data engineering scenario, where data transformations are executed directly at the database level using SQL. This approach emphasizes data integrity, reproducibility, and scalability.

The project demonstrates how raw, unreliable data can be transformed into a fully validated analytical dataset, followed by an insight layer that extracts business-relevant conclusions.

## Core Objectives
* Detect and quantify data quality issues
* Recover corrupted numerical and categorical values
* Ensure full mathematical consistency across transactional data
* Perform SQL-based feature engineering
* Build a clean dataset suitable for analysis
* Extract business insights through EDA and visualization

## Key Components
1. Raw Dataset (KaggleHub)
   
     Dirty transactional data containing:
    * Missing values
    * "ERROR" / "UNKNOWN" placeholders
    * Inconsistent categories
    * Broken numerical relationships

2. Data Pipeline (Notebook)
    
    End-to-end workflow including:
   * Data loading into in-memory SQLite
   * SQL-based cleaning & transformation
   * Validation layer
   * Exploratory analysis

## Data Cleaning Strategy
1. Quantitative Data Audit
    * Row count validation
    * Missing value detection (NULL / empty strings)
    * Detection of corrupted entries ("ERROR", "UNKNOWN")
    * Identification of mathematical inconsistencies:
      * Quantity × Price ≠ Total Spent
    
2. Numerical Recovery (Hybrid Approach)
    * Created SQL-safe numeric columns (Q_Clean, P_Clean)
    * Used sentinel values (-1) for invalid entries
    * Applied skewness-based imputation:
      * Mean for symmetric distributions
      * Median for skewed distributions
    * Executed corrections directly in SQL:
      * Replaced invalid and zero values
      * Recalculated all Total Spent values
    
3. Categorical & Temporal Cleaning
    * Extracted: Day_of_Week & Month using SQL (strftime)
    * Imputed categorical values using mode (most frequent value):
      * Payment Method
      * Location
    * Recovered missing Item values using:
      * Price-based mapping logic
      * Most frequent item per price point
    
4. Data Validation Layer

    Final dataset was verified using SQL checks:
    * No negative or zero values
    * Full mathematical consistency
    * No remaining corrupted categorical values

This ensures the dataset is analysis-ready and internally consistent.

## Exploratory Data Analysis (EDA)

After cleaning, the dataset was analyzed using SQL aggregations + Python (Matplotlib).

### Key Analyses
* Top-selling products
* Revenue distribution across weekdays
* Payment method usage
* Location-based revenue performance

### Key Insights
1. Product Performance
   
    Top-selling items dominate transaction volume, indicating strong product concentration.

    → Opportunity: Promote lower-performing items to balance sales.

2. Revenue Patterns (Weekly Trends)

    Revenue varies significantly across weekdays.

     → Peak days can inform staffing and inventory planning, while low-performing days highlight opportunities for targeted promotions.

3. Customer Payment Behavior

    Payment method distribution reflects customer preferences between cash and digital options.

    → A higher share of digital payments suggests smoother checkout experiences.

4. Location Performance

    Clear differences in revenue across locations reveal:
    
    * High-performing “core” locations
    * Underperforming branches

    → Useful for operational optimization and expansion strategy.

## Technologies Used
* Python
    * pandas
    * matplotlib
* SQL (SQLite)
    * Data cleaning (DML)
    * Feature engineering
    * Validation queries
* KaggleHub
    * Dataset access
      
## Key Strengths Demonstrated
* SQL-first data cleaning approach
* Hybrid Python + SQL workflow
* Data quality auditing and validation
* Statistical imputation logic
* End-to-end pipeline thinking
* Business-oriented data storytelling

## Future Improvements
* Add automated pipeline structure (modular Python scripts)
* Introduce logging and versioning for transformations
* Extend analysis with time-series trends
* Build interactive dashboard (Streamlit)

## Summary
This project demonstrates how to transform corrupted transactional data into a reliable analytical dataset using a structured, SQL-driven pipeline.

Beyond cleaning, it highlights the importance of:

* data integrity
* validation
* and business-focused analysis

making it a strong example of practical data engineering + analytics integration.
