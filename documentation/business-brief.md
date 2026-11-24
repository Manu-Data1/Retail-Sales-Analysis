# Business Brief

## Project information

- **Project title:** Retail Sales and Profitability Analysis Using Power BI
- **Portfolio series:** Power BI Portfolio Project 01
- **Prepared by:** Kipkoech Emmanuel
- **Date prepared:** 24-11-2026
- **Status:** In progress

## Client and business context

RetailCo is a fictional retail and distribution company used for this portfolio assignment. It operates in the retail and consumer goods industry and sells office supplies, furniture, and technology products through multiple regional branches in the United States.

This project is a business simulation using a public sample dataset. The analysis must not be presented as actual RetailCo transaction history or verified RetailCo performance.

## Business problem

The assignment brief identifies these management concerns for investigation:

1. Revenue is increasing, but profit margins are inconsistent.
2. Some products generate substantial revenue but contribute little profit.
3. Management cannot easily identify the most profitable regions.
4. Discounting may be negatively affecting profitability.
5. Sales performance varies across months and product categories.

These are questions and concerns supplied in the brief; they are not confirmed findings from the analysis.

## Business objective

Develop an interactive Power BI reporting solution that helps management monitor revenue, profitability, product performance, customer segments, and regional sales. The report should turn the transaction data into evidence that supports commercial decisions.

## Stakeholders and intended use

| Stakeholder or role | Information needed, as specified by the assignment | Intended use |
|---|---|---|
| Chief Executive Officer | Overall sales and profitability performance | Monitor business performance and identify areas requiring attention |
| Finance Manager | Profit, margin, and discount performance | Review profitability and investigate margin pressure |
| Sales Manager | Sales trends, customer segments, and product performance | Assess sales performance and identify commercial opportunities |
| Regional Managers | Regional and state sales and profit performance | Compare locations and investigate local performance |
| Product Managers | Product, category, and subcategory sales and profitability | Identify products contributing to or reducing profit |

## Scope

- **Reporting period:** January 2014 through December 2017
- **Geographic scope:** Multiple United States regions, with state-level analysis where supported by the dataset
- **Currency:** USD, as supplied by the dataset
- **Included business areas:** Revenue, profit and margin, products and categories, customers and segments, geography, discounts, order and ship dates, and shipping mode
- **Out of scope:** Claims about actual RetailCo performance; the dataset is not verified live RetailCo data

## Questions to answer

| Area | Management question | Measure or evidence planned |
|---|---|---|
| Revenue | How much revenue are we generating? | Total Sales; monthly sales trend |
| Profitability | Are we actually making money? | Total Profit; Profit Margin %; profit trend |
| Products | Which products generate the highest profit? | Total Profit; Profit Rank; Bottom Profit Rank |
| Categories | Which categories contribute most to revenue and profit? | Total Sales; Total Profit; Profit Contribution % |
| Geography | Which regions perform best and worst? | Total Sales, Total Profit, and Profit Margin % by region and state |
| Customers | Which customer segments are most valuable? | Total Sales, Total Profit, Average Order Value, and Customer Revenue Contribution % |
| Discounts | Are discounts reducing profitability? | Average Discount % compared with Total Profit and Profit Margin % |
| Time | How does performance change over time? | Monthly trends, Sales YTD, Sales LY, Sales YoY Growth %, and Profit YoY Growth % |
| Shipping | How do sales perform by ship date and shipping mode? | Sales by Ship Date, Total Sales, and Total Profit by Ship Mode |

## Data source

| Source | Owner/publisher | Coverage | Known limitations or terms |
|---|---|---|---|
| Sample Superstore retail transactions, CSV | Public dataset listed in the supplied brief under Kaggle contributor `vivek468` | The brief describes approximately 9,994 transaction lines and 21 columns covering 2014–2017 | Public sample data, not verified RetailCo data. Check usage terms before redistributing the raw file. Avoid publishing customer names or other potentially identifying records unnecessarily. |

The final imported row and column counts, data-quality results, and dataset terms should be recorded after validation against the file actually used.

## Deliverables and current status

| Deliverable | Format/location | Status |
|---|---|---|
| Interactive dashboard | Power BI `.pbix` file | In progress; Executive Overview page designed, remaining report pages to complete |
| Cleaned data and transformations | Power Query within the Power BI model | Created; final validation details to document |
| Dimensional data model | Power BI model | Created; final validation details to document |
| DAX measures | Dedicated Measures table in Power BI | Core and requested analytical measures created |
| Business insights | `documentation/business-insights.md` | Pending analysis and validation |
| Management recommendations | `documentation/business-insights.md` | Pending supported findings |
| Portfolio documentation | `README.md` and files under `documentation/` | In progress |
| Report screenshots | `screenshots/` | To be added after the report pages are complete |

## Assumptions, constraints, and open items

| Item | Type | Evidence or source | Status |
|---|---|---|---|
| RetailCo is fictional for this portfolio assignment | Constraint | Supplied project brief | Established |
| Sample Superstore data is not verified RetailCo transaction data | Constraint | Supplied project brief | Established; disclose in portfolio materials |
| Dataset is described as approximately 9,994 rows and 21 columns | Reference value | Supplied project brief | Confirm exact counts against the file used |
| Dataset usage terms must be checked before raw-file redistribution | Open item | Supplied project brief | To be checked before publication |
| Customer names and potentially identifying records should not be published unnecessarily | Constraint | Supplied project brief | Apply when preparing public screenshots or data files |
| Final data-quality and measure validation evidence | Open item | Project work | Record before publishing business conclusions |
| Business findings and recommendations | Open item | Project work | Complete after report analysis and validation |
