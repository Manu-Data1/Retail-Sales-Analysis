# Data Dictionary

> This document records project details established so far. Items marked **Confirm** need to be checked against the final Power BI model or source file before publication. Do not treat expected types or reference counts as validated results.

## Dataset details

- **Dataset/source name:** Sample Superstore retail transactions
- **File or connection:** CSV downloaded from Kaggle; exact local filename [Confirm]
- **Source owner/publisher:** The supplied project brief lists Kaggle contributor `vivek468`
- **Data period:** 2014–2017; the report scope is January 2014 through December 2017
- **Date accessed or refreshed:** 23-11-2026
- **Usage terms or license:** [Check and record Kaggle dataset terms before redistributing the raw file]
- **Reference size:** The project brief describes approximately 9,994 transaction lines and 21 columns. Confirm exact source-file counts.
- **Final FactSales row count:** 9994
- **Known limitations:** This is public sample data for a business simulation, not verified RetailCo data. Do not present results as actual RetailCo performance. Avoid publishing customer names or potentially identifying records unnecessarily.

During development, a row expansion was reported after a Geography merge, followed by a preview described as about 9,000 rows. The final exact source and FactSales counts have not been confirmed in this conversation; reconcile them before publishing results.

## Model table inventory

Table names below follow the names used in the project discussion. Confirm exact spelling in Power BI.

| Model table | Table role | Grain (what one row represents) | Primary key | Source query/table |
|---|---|---|---|---|
| `FactSales` | Sales fact table | One order-product transaction line | `Row ID` / `OrderLineKey` [Confirm exact field] | Sample Superstore source query |
| `Date` | Calendar dimension | One calendar date | `Date` | Power Query calendar covering 2014-01-01 through 2017-12-31 |
| `DimProducts` | Product dimension | One product | `Product ID` | Sample Superstore source query |
| `DimCustomers` | Customer dimension | One customer | `Customer ID` | Sample Superstore source query |
| `DimGeography` | Geography dimension | One distinct Country/State/City/Postal Code/Region combination | `GeographyKey` | Sample Superstore location fields |
| `DimShipMode` | Shipping-mode dimension | One shipping mode | `ShipModeKey` [Confirm exact field] | Sample Superstore source query |

## Column definitions

The definitions below describe fields identified in the assignment or project discussion. Confirm exact final column names, data types, and transformations in Power Query and Model view.

| Table | Column | Data type | Definition/business meaning | Key or relationship role | Transformation or validation |
|---|---|---|---|---|---|
| `FactSales` | `Row ID` / `OrderLineKey` | Confirm | Source line identifier for a transaction row | Fact row key, if retained | Confirm uniqueness and final name |
| `FactSales` | `Order ID` | Confirm | Order identifier; multiple transaction lines may share an order | Order reference; used for distinct order count | Confirm not used as a unique line key |
| `FactSales` | `Order Date` | Date expected; confirm | Date the order was placed | Active relationship to `Date[Date]` | Confirm type and relationship |
| `FactSales` | `Ship Date` | Date expected; confirm | Date the order line was shipped | Inactive relationship to `Date[Date]` | Confirm type and relationship |
| `FactSales` | `Customer ID` | Confirm | Identifies the customer associated with a sales line | Foreign key to `DimCustomers[Customer ID]` | Confirm matching types and customer-key coverage |
| `FactSales` | `Product ID` | Confirm | Identifies the product on a sales line | Foreign key to `DimProducts[Product ID]` | Confirm matching types and product-key coverage |
| `FactSales` | `GeographyKey` | Confirm | Identifies the location associated with a sales line | Foreign key to `DimGeography[GeographyKey]` | Confirm one key per source location and no unmatched rows |
| `FactSales` | `ShipModeKey` | Confirm | Identifies the shipping method used for a sales line | Foreign key to `DimShipMode` | Confirm exact key name and no unmatched rows |
| `FactSales` | `Sales` | Confirm | Sales amount supplied by the source | Additive numeric measure | Confirm numeric type and totals |
| `FactSales` | `Profit` | Confirm | Profit amount supplied by the source | Additive numeric measure; may include losses | Confirm numeric type and totals |
| `FactSales` | `Quantity` | Confirm | Units recorded on the sales line | Additive quantity measure | Confirm numeric type and totals |
| `FactSales` | `Discount` | Confirm | Discount value supplied on the sales line | Input to average discount analysis | Confirm numeric type and scale |
| `Date` | `Date` | Date (specified in M code) | Calendar date | Date dimension key | Generated daily from 2014-01-01 through 2017-12-31 |
| `Date` | `Year` | Whole number (specified in M code) | Calendar year | Reporting attribute | Derived from `Date` |
| `Date` | `Month No` | Whole number (specified in M code) | Calendar month number, 1–12 | Sort/helper attribute | Derived from `Date` |
| `Date` | `Month` | Text (specified in M code) | Month label formatted as `MMM yyyy` | Reporting attribute | Sort chronologically using a year-month sort field if used on an axis |
| `Date` | `Quarter` | Text (specified in M code) | Calendar quarter label | Reporting attribute | Derived from `Date` |
| `Date` | `Weekday` | Text (specified in M code) | Name of the weekday | Reporting attribute | Derived from `Date`; exact language follows Power Query locale |
| `DimProducts` | `Product ID` | Confirm | Source product identifier | Dimension primary key; referenced by FactSales | Confirm uniqueness |
| `DimProducts` | `Product Name` | Confirm | Product description/name | Product reporting attribute | Confirm nulls and text cleanup |
| `DimProducts` | `Category` | Confirm | Product category | Category reporting attribute | Confirm distinct values |
| `DimProducts` | `Sub-Category` | Confirm | Product subcategory | Subcategory reporting attribute | Confirm exact source/model spelling |
| `DimCustomers` | `Customer ID` | Confirm | Source customer identifier | Dimension primary key; referenced by FactSales | Confirm uniqueness |
| `DimCustomers` | `Customer Name` | Confirm | Customer name supplied by source | Customer reporting attribute | Avoid publishing names unnecessarily |
| `DimCustomers` | `Segment` | Confirm | Customer segment supplied by source | Customer reporting attribute | Confirm distinct values |
| `DimGeography` | `GeographyKey` | Confirm | Surrogate identifier for a distinct location combination | Dimension primary key; referenced by FactSales | Must be unique; generated after location combinations are deduplicated |
| `DimGeography` | `Country`, `State`, `City`, `Postal Code`, `Region` | Confirm | Location attributes associated with a sales line | Geography reporting and grouping attributes | Confirm postal code handling and location-combination uniqueness |
| `DimShipMode` | `ShipModeKey` | Confirm | Surrogate identifier for a shipping mode | Dimension primary key; referenced by FactSales | Confirm uniqueness |
| `DimShipMode` | `Ship Mode` | Confirm | Shipping method supplied by source | Shipping-mode reporting attribute | One dimension row per distinct shipping mode |

## Relationships

The following reflects the project model described so far. Confirm exact key names, cardinality, and filter direction in Model view.

| One-side table and column | Many-side table and column | Cardinality | Filter direction | Active/inactive | Purpose |
|---|---|---|---|---|---|
| `DimCustomers[Customer ID]` | `FactSales[Customer ID]` | 1 to many | Dimension to fact, single direction | Active, as reported | Filter sales by customer and segment |
| `DimProducts[Product ID]` | `FactSales[Product ID]` | 1 to many | Dimension to fact, single direction | Active, as reported | Filter sales by product and category |
| `Date[Date]` | `FactSales[Order Date]` | 1 to many | Dimension to fact, single direction | Active, as reported | Default date analysis by order date |
| `Date[Date]` | `FactSales[Ship Date]` | 1 to many | Dimension to fact, single direction | Inactive, as reported | Date analysis by ship date using `USERELATIONSHIP` |
| `DimGeography[GeographyKey]` | `FactSales[GeographyKey]` | 1 to many | Dimension to fact, single direction | Confirm in Model view | Filter sales by location |
| `DimShipMode[ShipModeKey]` | `FactSales[ShipModeKey]` | 1 to many | Dimension to fact, single direction | Confirm in Model view | Filter sales by shipping method |

## Data quality checks

| Check | Method | Result | Resolution or follow-up |
|---|---|---|---|
| Source and FactSales row counts | Compare exact counts from source and final fact query | [Record exact values; source reference is approximately 9,994 rows] | Reconcile any difference before publishing |
| FactSales grain | Confirm one row per order-product line, using the source line identifier where available | [Record result] | Check for duplicated or missing line identifiers |
| Dimension key uniqueness and blanks | Check each dimension primary key | [Record result] | Resolve duplicate or blank keys before relying on relationships |
| Geography merge | Compare row count before/after merge; check unmatched GeographyKeys | [Record final result] | A row expansion was previously reported; confirm each fact row matches exactly one geography row (many fact rows may share a geography row) |
| Missing values | Profile relevant columns, including Postal Code and keys | [Record result] | Record treatment; do not invent missing values |
| Data types and conversion errors | Review Power Query type icons and error indicators | [Record result] | Record any locale or conversion fixes |
| Measure reconciliation | Compare key totals to independent source aggregations | [Record result] | Record method and outcome before reporting findings |

## Measures

Formulas below are the project definitions discussed so far. Confirm the saved DAX and exact table names in Power BI. Formats are intended display formats, not verified current model settings.

| Measure | Definition/business purpose | DAX expression or reference | Format | Validation |
|---|---|---|---|---|
| Total Sales | Revenue across the current filter context | `SUM ( 'FactSales'[Sales] )` | USD | Confirm against source aggregation |
| Total Profit | Profit across the current filter context | `SUM ( 'FactSales'[Profit] )` | USD | Confirm against source aggregation |
| Units Sold / Total Quantity | Total units on sales lines | `SUM ( 'FactSales'[Quantity] )` | Whole number | Confirm against source aggregation |
| Total Orders | Distinct order count | `DISTINCTCOUNT ( 'FactSales'[Order ID] )` | Whole number | Confirm distinct-order result |
| Total Customers | Distinct customers with sales in context | `DISTINCTCOUNT ( 'FactSales'[Customer ID] )` | Whole number | Confirm distinct-customer result |
| Profit Margin % | Profit as a share of sales | `DIVIDE ( [Total Profit], [Total Sales] )` | Percentage | Confirm division and blank/zero behavior |
| Average Order Value | Sales divided by distinct orders | `DIVIDE ( [Total Sales], [Total Orders] )` | USD | Confirm against an independent calculation |
| Average Discount % | Average line discount | `AVERAGE ( 'FactSales'[Discount] )` | Percentage | Confirm source scale and averaging definition |
| Sales YTD | Year-to-date sales using the Date table | `TOTALYTD ( [Total Sales], 'Date'[Date] )` | USD | Confirm date context |
| Sales LY | Sales for the equivalent prior-year period | `CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )` | USD | Confirm date context |
| Profit LY | Profit for the equivalent prior-year period | `CALCULATE ( [Total Profit], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )` | USD | Confirm date context |
| Sales YoY Growth % | Change in sales versus the prior-year period | `DIVIDE ( [Total Sales] - [Sales LY], [Sales LY] )` | Percentage | Confirm prior-year handling |
| Profit YoY Growth % | Change in profit versus the prior-year period | `DIVIDE ( [Total Profit] - [Profit LY], [Profit LY] )` | Percentage | Interpret carefully when prior-year profit is zero or negative |
| Sales Rank | Rank products by sales, highest first | `RANKX ( ALLSELECTED ( 'DimProducts' ), [Total Sales], , DESC, DENSE )` | Whole number | Confirm ranking responds as intended to slicers |
| Profit Rank | Rank products by profit, highest first | `RANKX ( ALLSELECTED ( 'DimProducts' ), [Total Profit], , DESC, DENSE )` | Whole number | Confirm ranking responds as intended to slicers |
| Bottom Profit Rank | Rank products from lowest profit upward | `RANKX ( ALLSELECTED ( 'DimProducts' ), [Total Profit], , ASC, DENSE )` | Whole number | Confirm ranking responds as intended to slicers |
| Customer Sales Rank | Rank customers by sales, highest first | `RANKX ( ALLSELECTED ( 'DimCustomers' ), [Total Sales], , DESC, DENSE )` | Whole number | Confirm ranking responds as intended to slicers |
| Sales by Ship Date | Sales evaluated using the inactive Ship Date relationship | `CALCULATE ( [Total Sales], USERELATIONSHIP ( 'Date'[Date], 'FactSales'[Ship Date] ) )` | USD | Confirm date filters use Ship Date |
| Profit Contribution % | Profit share of selected products/categories | `DIVIDE ( [Total Profit], CALCULATE ( [Total Profit], ALLSELECTED ( 'DimProducts' ) ) )` | Percentage | Confirm denominator under slicers |
| Customer Revenue Contribution % | Sales share of selected customers | `DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], ALLSELECTED ( 'DimCustomers' ) ) )` | Percentage | Confirm denominator under slicers |
| Loss-Making Products | Count of products with negative profit in context | `COUNTROWS ( FILTER ( VALUES ( 'DimProducts'[Product ID] ), [Total Profit] < 0 ) )` | Whole number | Confirm product count under filters |
