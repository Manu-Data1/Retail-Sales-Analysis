# Retail Sales & Profitability Analytics

An intermediate Power BI portfolio project that turns Sample Superstore transactions into a business-facing view of sales, profit, products, customers, and regional performance.

> **Project status:** In progress. The data model and core measures are in place, and the Executive Overview page has been designed. Product & Profitability and Regional & Customer Analysis are the next report pages to complete. Business findings and recommendations will be added after the full report is reviewed.

## Project overview

RetailCo is a fictional US retail and distribution company selling office supplies, furniture, and technology products. Management has transaction records but needs a clearer way to understand where revenue is coming from, whether sales are profitable, and how products, discounts, regions, and customer segments affect results.

This project simulates a Power BI consulting engagement. It is intended to demonstrate data preparation, dimensional modelling, DAX, report design, and business interpretation.

## Business questions

The report is designed to help management answer:

- How much revenue is being generated, and how is it changing over time?
- Is the business profitable, and how do profit and margin vary?
- Which products and categories contribute the most profit or generate losses?
- Which regions and states perform best and worst?
- Which customer segments and customers contribute most to revenue?
- How are discounts associated with profit?
- How do sales vary by order date, ship date, and shipping mode?

## Dataset and scope

- **Dataset:** Sample Superstore retail transactions, publicly available through Kaggle.
- **Period:** January 2014–December 2017.
- **Market:** United States.
- **Currency:** USD, as supplied in the dataset.
- **Source grain:** One row per order-product transaction line.

The Sample Superstore file is sample data used for a business simulation. It is **not verified RetailCo data** and should not be described as actual company performance. Check the dataset's usage terms before redistributing the raw file. Avoid publishing customer names or other potentially identifying records unnecessarily.

## Data model

The report uses a star schema with `FactSales` at the center and dimension tables for filtering and grouping:

| Table | Role | Example attributes |
|---|---|---|
| `FactSales` | Order-line facts and measures | Order ID, sales, profit, quantity, discount, date and dimension keys |
| `DimDate` | Calendar and date analysis | Date, year, quarter, month, weekday |
| `DimProducts` | Product analysis | Product ID, product name, category, subcategory |
| `DimCustomers` | Customer analysis | Customer ID, customer name, segment |
| `DimGeography` | Location analysis | Geography key, country, state, city, postal code, region |
| `DimShipMode` | Shipping analysis | Ship mode key, shipping mode |

The intended relationships are one-to-many from each dimension to `FactSales`, with single-direction filtering. `DimDate[Date]` relates actively to Order Date and inactively to Ship Date for shipping-date analysis.

## Measures

The dedicated Measures table contains explicit DAX measures for consistent aggregation across visuals. Core measures include:

- Total Sales, Total Profit, Units Sold, Total Orders, and Total Customers
- Profit Margin %, Average Order Value, and Average Discount %
- Sales YTD, Sales LY, Sales YoY Growth %, Profit LY, and Profit YoY Growth %
- Sales by Ship Date
- Product Sales Rank, Product Profit Rank, Bottom Profit Rank, and Customer Sales Rank
- Profit Contribution %, Customer Revenue Contribution %, and Loss-Making Products

## Report pages

### 1. Executive Overview

![Executive Overview Screenshot](<Executive Overview.png>)

Designed to give leaders a quick view of overall performance. It includes KPI cards for sales, profit, margin, and orders; a monthly sales and profit trend; sales by region; profit by category; sales by customer segment; and date, region, and category slicers.

### 2. Product & Profitability Analysis

![Product and profitability Screenshot](<Product and Profitability.png>)

Planned visuals include Top 10 products by sales, Top 10 by profit, Bottom 10 by profit, a discount-versus-profit scatter plot, and a category/subcategory/product profitability matrix. Measures include Total Sales, Total Profit, Profit Margin %, Average Discount %, Total Quantity, and the product ranking measures.

### 3. Regional & Customer Analysis

![Regional and customer analysis screenshot](<Regional and Customer analysis.png>)

Planned visuals include a region-to-state performance matrix, customer segment comparison, Top 10 customers with revenue contribution, shipping-mode performance, and a sales-by-ship-date trend. Measures include Total Sales, Total Profit, Profit Margin %, Average Order Value, Total Customers, Customer Revenue Contribution %, Customer Sales Rank, and Sales by Ship Date.

## Business findings and recommendations

Findings and management recommendations will be documented after the completed report has been checked against the source data. No RetailCo-specific conclusions are claimed from the public sample dataset at this stage.

## Tools

- Power BI Desktop
- Power Query (M) for data preparation
- DAX for measures and time-based analysis

## Repository structure

The final portfolio repository is planned to use this structure:

```text
retail_sales_analysis/
├── data/
├── powerbi/
│   └── Retail_Analytics.pbix
├── documentation/
│   ├── business-brief.md
│   ├── data-dictionary.md
│   └── business-insights.md
├── screenshots/
│   ├── executive overview.png
│   ├── product and profitability.png
│   └── regional and customer analysis.png
└── README.md
```
