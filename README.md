
# Banking Analytics Dashboard using SQL Server & AI Tools (Power BI)

*(SQL Server | Power BI | Data Cleaning | AI-Assisted Analytics | DAX)*

---
### Dashboard Link : https://app.powerbi.com/links/5MpGyghrHD?ctid=bc5b2879-3fac-469a-b8c4-994705bc09d7&pbi_source=linkShare


## Project Overview

This project demonstrates an **end-to-end Banking Analytics solution** built using **SQL Server as the data source** and **Power BI for visualization**, with **AI tools (Perplexity)** used to assist in:

- Dataset design  
- KPI selection  
- DAX measure recommendations  

A **synthetic banking dataset (~10,000 records)** was created intentionally with **data quality issues** (dirty dates, inconsistent formats, nulls, duplicates, outliers, referential mismatches) to **practice real-world data cleaning and transformation** using **SQL and Power Query Editor**.

The final outcome is a **2-page Power BI dashboard** with **10 meaningful KPIs (5 per page)**.

---

## Problem Statement

Banks deal with large volumes of customer, account, and transaction data that often contains:

- Inconsistent date formats  
- Missing values  
- Duplicate transactions  
- Outliers and negative balances  
- Broken relationships between tables  

The objective of this project is to:

- Design a **realistic banking dataset**
- Perform **data cleaning and standardization**
- Combine multiple tables into a single analytical dataset
- Build **business-ready KPIs**
- Visualize customer behavior, account health, and transaction trends

---

## Data Source & Architecture

### Database
- **Database Name:** `Power_BI2`
- **Database Engine:** Microsoft SQL Server

### Tables Created
- `Customers`
- `Accounts`
- `Transactions`

### Final Analytical Table
- `CombinedBankingDataset` (created using SQL JOINs)

---

## Dataset Design (with Data Quality Issues)

The dataset was intentionally created with **real-world data problems** to enable learning:

### Customers Table
- Mixed date formats in `DateOfBirth`
- NULL values in `Gender`, `Address`, `Email`
- Inconsistent name casing
- Invalid AccountID references

### Accounts Table
- Inconsistent account type casing (`SAVINGS`, `Savings`, `current`)
- Negative and outlier balances
- Mixed date formats in `OpenDate`
- Invalid CustomerID references

### Transactions Table
- ~10,000 records
- Mixed date formats in `TransactionDate`
- Duplicate TransactionIDs allowed
- Negative and extreme outlier amounts
- Inconsistent transaction types (`Credit`, `DEBIT`)
- Mixed currency values (`USD`, `usd`, `INR`)
- NULL descriptions

---

## Data Preparation & Cleaning (SQL)

### Key SQL Operations Performed
- Created database and tables
- Inserted sample + synthetic data
- Generated 10,000 transactions using system tables
- Standardized date formats using `TRY_CONVERT`
- Handled inconsistent casing and nulls
- Joined all tables into a single dataset

### Final Dataset Creation
```sql
SELECT
    t.TransactionID,
    t.AccountID AS Transaction_AccountID,
    t.TransactionDate,
    t.Type AS TransactionType,
    t.Amount,
    t.Description,
    t.Currency,
    a.AccountID AS Account_AccountID,
    a.CustomerID AS Account_CustomerID,
    a.Type AS AccountType,
    a.OpenDate,
    a.Balance,
    c.CustomerID,
    c.Name,
    c.Gender,
    c.DateOfBirth,
    c.Address,
    c.Email,
    c.Phone
INTO CombinedBankingDataset
FROM Transactions t
LEFT JOIN Accounts a ON t.AccountID = a.AccountID
LEFT JOIN Customers c ON a.CustomerID = c.CustomerID;
```
### Role of AI (Perplexity)

Perplexity AI was used throughout this project to accelerate the analytics workflow while maintaining analytical control. Specifically, AI was used to:

- Design a realistic **banking dataset schema**
- Suggest **business-relevant KPIs**
- Recommend appropriate **Power BI visuals**
- Propose **DAX measures** for analytical calculations  

This demonstrates how AI can **speed up BI development** without replacing core analytical thinking and domain understanding.

---

## KPIs & Visuals

### Page 1: Transactions & Account Overview

| KPI | Description | Recommended Visual |
|---|---|---|
| Transactions by Type | Credit vs Debit distribution | Pie / Donut Chart |
| Monthly Transaction Amount | Total transaction value by month | Line / Area Chart |
| Top Customers by Transaction Value | Customers with highest transaction values | Top-N Bar Chart |
| Total Balance by Account Type | Savings vs Current account balance | Clustered Column Chart |
| Inactive Accounts | Accounts with no recent transactions | Line Chart / Table |

---

### Page 2: Customer & Account Insights

| KPI | Description | Recommended Visual |
|---|---|---|
| Customer Gender Distribution | Male / Female / Unknown customers | Donut Chart |
| Customers by Age Group | Age-wise customer segmentation | Column Chart |
| Accounts by Account Type | Number of accounts by type | Treemap |
| Transaction Trend by Month | Monthly transaction volume | Line Chart |
| Customer Location Distribution | Geographic customer spread | Map / Filled Map |

---

## DAX Measures (Examples)

```DAX
Transactions by Type =
COUNT(CombinedBankingDataset[TransactionID])
```
```DAX
Monthly Transaction Amount =
CALCULATE(
    SUM(CombinedBankingDataset[Amount]),
    ALLEXCEPT(
        CombinedBankingDataset,
        CombinedBankingDataset[TransactionDate].[Month]
    )
)
```
```DAX
Total Balance =
SUM(CombinedBankingDataset[Balance])
```
```DAX
Inactive Accounts =
CALCULATE(
    DISTINCTCOUNT(CombinedBankingDataset[Account_AccountID]),
    FILTER(
        VALUES(CombinedBankingDataset[Account_AccountID]),
        CALCULATE(MAX(CombinedBankingDataset[TransactionDate])) < TODAY() - 90
    )
)
```
```Dax
Customer Count by Gender =
DISTINCTCOUNT(CombinedBankingDataset[CustomerID])
```
```DAX
Customer Age =
DATEDIFF(
    CombinedBankingDataset[DateOfBirth],
    TODAY(),
    YEAR
)
```
```DAX
Customer Age Group =
SWITCH(
    TRUE(),
    [Customer Age] <= 25, "≤25",
    [Customer Age] <= 35, "26-35",
    [Customer Age] <= 50, "36-50",
    "51+"
)
```
```DAX
Account Count by Type =
COUNT(CombinedBankingDataset[Account_AccountID])
```
```DAX
Transactions by Month =
CALCULATE(
    COUNT(CombinedBankingDataset[TransactionID]),
    ALLEXCEPT(
        CombinedBankingDataset,
        CombinedBankingDataset[TransactionDate].[Month]
    )
)
```
## Dashboard Pages Explanation

### Page 1: Transactions & Account Overview
- Transaction distribution by type  
- Monthly transaction trends  
- Top customers by transaction value  
- Account balances by account type  
- Identification of inactive accounts  

 **Focus:** Transaction behavior and account health
 
<img width="1501" height="807" alt="Image" src="https://github.com/user-attachments/assets/1372e410-3247-4a73-9354-6e6c3e7ee277" />

---

### Page 2: Customer & Demographic Insights
- Customer gender distribution  
- Age group segmentation  
- Account type distribution  
- Monthly transaction trends  
- Geographic customer spread  

 **Focus:** Customer profiling and segmentation
 
<img width="1495" height="835" alt="Image" src="https://github.com/user-attachments/assets/01b6124c-e7d3-452c-96f0-6e947ac4fa71" />

---

## Key Insights
- Credit and Debit transactions are evenly distributed  
- Certain months show transaction spikes, indicating seasonal behavior  
- A small group of customers contributes disproportionately to total transaction value  
- Negative and outlier balances highlight potential risk or data quality issues  
- A measurable number of accounts remain inactive for extended periods  

---

## Deployment
- SQL Server used as the primary data source  
- Data loaded into **Power BI Desktop**  
- Data cleaned and transformed using **Power Query Editor**  
- Final report published to **Power BI Service**  

---

## Skills Demonstrated
- SQL Server (DDL, DML, joins, data cleaning)  
- Synthetic data generation  
- Power BI Desktop & Power BI Service  
- Power Query Editor  
- KPI design and data visualization  
- AI-assisted analytics (Perplexity)  
- End-to-end Business Intelligence project development  

---

## Conclusion
This project demonstrates a **real-world banking analytics workflow**, starting from **dirty data generation** and ending with **clean, insight-driven dashboards**.  
It highlights the ability to combine **SQL Server, Power BI, and AI tools** to build **scalable, business-ready analytics solutions**, making it highly relevant for **Data Analyst, Business Analyst, and Banking/FinTech roles**.
