# SWYNEX – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the **UCI Online Retail Dataset** as part of the SWYNEX Data Analyst Internship.

The objective is to analyze retail transaction data, understand sales performance, identify customer purchasing patterns, evaluate cancellation trends, investigate unusual transactions, and extract actionable business insights using Python.

## Project Objectives

- Understand the structure and quality of the retail dataset.
- Calculate revenue and analyze overall business performance.
- Identify monthly revenue trends and patterns.
- Discover top-performing products and countries.
- Analyze customer purchasing behaviour and revenue contribution.
- Investigate cancellation patterns and their financial impact.
- Identify unusual transactions and potential data anomalies.
- Present findings through meaningful visualizations and business insights.

## Dataset Information

- **Dataset:** UCI Online Retail Dataset
- **Source:** UCI Machine Learning Repository
- **Original Records:** 541,909
- **Records After Data Cleaning:** 536,641
- **Columns:** 8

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

Note: December 2011 contains data only through December 9, so it represents a partial month.

### 3. Top 10 Products by Revenue

Identified the highest revenue-generating product and transaction-description entries.

| Product / Description | Revenue |
|---|---:|
| DOTCOM POSTAGE | £206,248.77 |
| REGENCY CAKESTAND 3 TIER | £174,156.54 |
| PAPER CRAFT, LITTLE BIRDIE | £168,469.60 |
| WHITE HANGING HEART T-LIGHT HOLDER | £106,236.72 |
| PARTY BUNTING | £99,445.23 |

Note: The ranking includes service and transaction-description entries such as postage, not exclusively physical products.

### 4. Country-wise Revenue Analysis

Identified the leading countries by sales revenue.

| Country | Revenue |
|---|---:|
| United Kingdom | £9,001,744.09 |
| Netherlands | £285,446.34 |
| EIRE | £283,140.52 |
| Germany | £228,678.40 |
| France | £209,625.37 |

### 5. Quantity Analysis

Analyzed positive and negative quantity records to understand sales and return-related transaction patterns.

| Metric | Value |
|---|---:|
| Total Records | 536,641 |
| Positive Quantity Records | 526,054 |
| Negative Quantity Records | 10,587 |
| Total Positive Units | 5,645,019 |
| Total Negative Units | -482,517 |

### 6. Customer Analysis

Analyzed customer-level revenue, order frequency, and purchasing behaviour using records with available CustomerID values.

| Metric | Value |
|---|---:|
| Identified Customers | 4,338 |
| Average Revenue per Customer | £2,048.69 |
| Average Orders per Customer | 4.27 |
| Highest Customer Revenue | £280,206.02 |

### 7. Cancellation Analysis

Investigated cancellation transactions and their financial impact.

| Metric | Value |
|---|---:|
| Cancellation Records | 9,251 |
| Unique Cancelled Invoices | 3,836 |
| Total Cancelled Units | -275,560 |
| Total Cancellation Value | -£893,979.73 |
| Cancellation Records as % of Total Records | 1.72% |

### 8. Customer Revenue Contribution

The top 10 customers generated **£1,537,659.21**, contributing approximately **17.30%** of total revenue from identified customers.

### 9. Anomaly Investigation

Investigated an unusual transaction involving **PAPER CRAFT, LITTLE BIRDIE**:

- Sales quantity: 80,995 units.
- Cancellation quantity: -80,995 units.
- Both transactions involved CustomerID 16446.
- Transactions occurred within 12 minutes.
- Unit price: £2.08.
- Net financial impact of the pair: £0.00.

This transaction pair was flagged for further investigation rather than assumed to be an error or fraudulent activity.

## Visualizations

### 1. Monthly Net Revenue Trend

![Monthly Net Revenue Trend](charts/monthly_net_revenue_trend.png)

### 2. Top 10 Products by Revenue

![Top 10 Products](charts/top_10_products.png)

### 3. Top 10 Countries by Revenue

![Top 10 Countries](charts/top_10_countries.png)

### 4. Positive vs Negative Quantity Records

![Quantity Distribution](charts/quantity_distribution.png)

### 5. Top 10 Customers by Revenue

![Top 10 Customers](charts/top_10_customers.png)

### 6. Top Cancellation Entries by Value

![Top Cancellations](charts/top_cancellations.png)

### 7. Monthly Cancellation Value Trend

![Monthly Cancellation Trend](charts/monthly_cancellations.png)

## Key Business Insights

1. The dataset generated approximately **£9.73 million in net revenue** after accounting for cancellation values.
2. The **United Kingdom** was the leading market, contributing approximately £9 million in sales revenue.
3. **DOTCOM POSTAGE** was the highest revenue-generating transaction description in the analysis.
4. November 2011 recorded the highest monthly net revenue of approximately £1.46 million.
5. Cancellation transactions accounted for 1.72% of all records, with a total cancellation value of approximately £893,979.73.
6. The top 10 identified customers contributed 17.30% of identified-customer revenue.
7. An unusual 80,995-unit sale and corresponding cancellation occurred within 12 minutes, resulting in zero net financial impact.

## Limitations and Considerations

- Customer-level analysis excludes transactions with missing CustomerID values.
- December 2011 contains only partial-month data through December 9.
- Product revenue rankings include service and adjustment descriptions, not just physical products.
- Unusual transactions were flagged for investigation and not automatically classified as errors.
- Revenue figures are calculated from Quantity multiplied by UnitPrice and are presented in GBP (£).

## Conclusion

This Exploratory Data Analysis project helped uncover meaningful patterns in retail sales, customer behaviour, country-wise performance, and cancellation activity.

Using Python, Pandas, and Matplotlib, the analysis transformed raw transaction data into measurable business insights and visual reports.

The project strengthened practical skills in data analysis, data interpretation, anomaly investigation, and business-focused reporting.

## Project Repository

**GitHub Repository:** [SWYNEX – Exploratory Data Analysis](https://github.com/TarunMallepogu/SWYNEX-Exploratory-Data-Analysis)

**Internship:** SWYNEX Technologies – Data Analyst Internship
