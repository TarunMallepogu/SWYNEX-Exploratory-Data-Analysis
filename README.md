# SWYNEX – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the **UCI Online Retail Dataset** as part of the SWYNEX Data Analyst Internship.

The objective is to analyze retail transaction data, understand sales performance, identify customer purchasing patterns, evaluate cancellation trends, investigate unusual transactions, and extract actionable business insights using Python.

## Project Objectives

- Understand the structure and quality of the retail dataset.
- Calculate revenue and analyze overall business performance.
- Identify monthly revenue trends and seasonal patterns.
- Discover top-performing products and countries.
- Analyze customer purchasing behaviour and revenue contribution.
- Investigate cancellation patterns and their financial impact.
- Identify unusual transactions and potential data anomalies.
- Present findings through meaningful visualizations and business insights.

## Dataset Information

**Dataset:** UCI Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Original records:** 541,909

**Records after Task 1 data cleaning:** 536,641

**Columns:** 8

| Column | Description |
|---|---|
| InvoiceNo | Transaction invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of units purchased or cancelled |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per unit |
| CustomerID | Customer identification number |
| Country | Customer's country |

## Tools and Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- Excel
- GitHub

## Data Preparation

The cleaned dataset from the previous SWYNEX internship task was used for this analysis.

Key preparation details:

- Removed 5,268 exact duplicate records.
- Filled missing product descriptions using matching StockCode descriptions where possible.
- Used `Unknown Description` for remaining missing descriptions.
- Retained missing CustomerID values rather than inventing customer identities.
- Final dataset contains 536,641 records and 8 columns.

## Exploratory Data Analysis Performed

### 1. Revenue Analysis

Calculated transaction revenue using Quantity multiplied by UnitPrice.

| Metric | Value |
|---|---:|
| Gross Sales Revenue | £10,619,986.68 |
| Cancellation Value | -£893,979.73 |
| Net Revenue | £9,726,006.95 |

### 2. Monthly Revenue Analysis

Analyzed monthly sales, cancellation values, and net revenue to understand business performance over time.

**Highest monthly net revenue:** November 2011 – £1,456,145.80.

### 3. Top 10 Products by Revenue

Identified the highest revenue-generating product and transaction-description entries.

| Product / Description | Revenue |
|---|---:|
| DOTCOM POSTAGE | £206,248.77 |
| REGENCY CAKESTAND 3 TIER | £174,156.54 |
| PAPER CRAFT, LITTLE BIRDIE | £168,469.60 |
| WHITE HANGING HEART T-LIGHT HOLDER | £106,236.72 |
| PARTY BUNTING | £99,445.23 |

