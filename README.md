# Bibitor LLC - Brand Profitability Dashboard
Power BI dashboard for Bibitor LLC brand profitability analysis

## Project Overview

This Power BI dashboard was developed for Bibitor LLC's CFO to analyze brand profitability across 60 retail locations with $450-500 million in annual sales. The dashboard provides insights into store performance, product profitability, seasonal trends, and county-level sales patterns.

---

## Business Problem

Bibitor's CFO needs to understand:
- Store-level performance with emphasis on sales per square foot
- Top-performing product categories and individual products
- Products with low gross margins (below 10%, especially ≤0%)
- Seasonal sales patterns for new product launch timing
- County-level sales by product class for targeted marketing

---

## Dashboard Features

### Executive Summary Page
- **KPI Cards:** Total Sales ($490M), Gross Profit ($143M), Gross Margin (29.2%), Total Units
- **Sales Trend:** Year-over-year comparison with prior period
- **Top 5 Product Categories:** ClassName performance by sales

### Store Performance Page
- Store efficiency ranking using **Sales per Square Foot** metric
- Store-level table with City, County, Sales, Gross Margin %, Units Sold
- Map visualization for geographic performance analysis

### Product Analysis Page
- Product performance table (Description, Sales, Gross Margin %, Gross Profit, Units)
- **Conditional formatting** highlights products with:
  - Gross margin < 10% (yellow)
  - Gross margin ≤ 0% (red)
- Top 5 products by sales and by gross profit

### Time Trends Page
- Monthly sales by fiscal year for seasonality detection
- Weekly performance trends
- Quarterly comparison views

### County Analysis Page
- Sales by Product Class (Spirit/Wine) for Top 5 counties
- County demographic overlay (median income, population)

---

## Data Sources

| File | Description |
|------|-------------|
| `WeeklyStoreSales.csv` | Weekly sales transactions (units, revenue, store, brand) |
| `BrandClassification.csv` | Brand mapping to Class and ClassCategory |
| `ClassCategories.csv` | Class category descriptions (Spirit, Wine) |
| `StandardPurchasePrices.csv` | Product cost by brand and fiscal year |
| `StoreLocations.csv` | Store city, county, square footage |
| `CountyDemographics.csv` | County income and population data (2020 census) |
| `Vendors.csv` | Vendor names for reference |

---


### Key Relationships
- `Date[Date]` → `WeeklyStoreSales[WeekEndDate]`
- `Brand_Dim[Brand]` → `WeeklyStoreSales[Brand]`
- `Store_Dim[Store]` → `WeeklyStoreSales[Store]`
- `Store_Dim[CountyNo]` → `CountyDemographics[CountyNo]`
- `StandardPurchasePrices[BrandFiscalKey]` → `WeeklyStoreSales[BrandFiscalKey]`

---

## Key DAX Measures
### Core Measures
```dax
Total Sales = SUMX(WeeklyStoreSales, [Units] * [AverageSalesPrice])
Total Cost = SUMX(WeeklyStoreSales, [Units] * RELATED(StandardPurchasePrices[PurchasePrice]))
Gross Profit = [Total Sales] - [Total Cost]
Gross Margin % = DIVIDE([Gross Profit], [Total Sales], 0)
Sales per Sq Ft = DIVIDE([Total Sales], SUM(Store_Dim[SquareFootage]), 0)

###Time Intelligence
Prior Year Sales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
Sales Growth % = DIVIDE([Total Sales] - [Prior Year Sales], [Prior Year Sales], 0)

Key Insights from Analysis
Top Performing Products: Tito's Handmade Vodka leads sales at $17.6M, followed by Jack Daniel's ($7.0M) and Captain Morgan ($6.3M)
Store Efficiency Range: Sales per square foot varies from $1,045 to $3,416 across locations - significant opportunity for improvement
Seasonality: Peak sales occur in November-December (holiday), trough in January-February
Margin Health: Overall gross margin of 29.2% is healthy, with Baileys Irish Cream leading at 42.4%
County Performance: Tribich County generates highest sales, followed by Baker and Maslow counties
