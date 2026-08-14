# DSA3050-PowerBI-Abdiqalaq-671243

# Global Superstore Business Intelligence Dashboard

## Power BI Data Analytics Project

This project presents an end-to-end Business Intelligence solution developed in Microsoft Power BI using the Global Superstore dataset.

The project transforms raw transactional sales data into a structured analytical model and a three-page interactive dashboard designed to support management decision-making.

The complete workflow includes:

- Data import and profiling
- Data cleaning and transformation using Power Query
- Data modelling using a Star Schema
- Creation of a dedicated Date Dimension
- DAX measures and business calculations
- Time intelligence analysis
- Product and profitability analysis
- Market performance analysis
- Diagnostic analysis
- Interactive Power BI dashboards

---

# 1. Project Overview

Global Superstore operates across multiple markets and sells products from several categories and sub-categories.

The raw transactional dataset contains detailed information about orders, customers, products, geographical markets, sales, profit, discounts, quantities and shipping.

Although the dataset contains valuable information, raw transactional records alone are difficult for management to interpret.

The objective of this project was therefore to develop an interactive Business Intelligence solution that converts the raw data into meaningful business insights.

The final solution enables decision-makers to answer questions such as:

- How much revenue and profit has the business generated?
- What is the overall profit margin?
- How are sales changing over time?
- Which product categories generate the highest sales and profit?
- Which products generate the highest revenue?
- Which products are making losses?
- Which markets are the most profitable?
- How does discounting relate to profitability?
- Which sub-categories contribute most to market profitability?
- How does performance change across years and markets?

---

# 2. Dataset

## Global Superstore Dataset

The project uses the **Global Superstore** dataset.

The dataset contains more than **50,000 transactional records** covering customer orders across multiple products, markets and geographical locations.

Important fields used in the analysis include:

### Order Information
- Order ID
- Order Date
- Ship Date
- Ship Mode

### Customer Information
- Customer ID
- Customer Name
- Segment

### Product Information
- Product ID
- Product Name
- Category
- Sub-Category

### Geographic Information
- Country
- State
- City
- Region
- Market

### Business Measures
- Sales
- Quantity
- Discount
- Profit

The combination of categorical, geographical, date and numerical variables makes the dataset suitable for multidimensional Business Intelligence analysis.

---

# 3. Business Problem

Management requires a centralized analytical solution that provides visibility into sales performance, profitability, customer activity, product performance and market behaviour.

The main business challenge is that transactional data contains thousands of individual records, making it difficult to identify patterns directly.

The Power BI solution therefore focuses on three levels of analysis:

### Executive Analysis
Provides an immediate overview of the company's overall performance.

### Product and Profitability Analysis
Examines which products and product groups are generating sales and profit.

### Diagnostic Analysis
Investigates potential causes of poor profitability, including discounting, market performance and loss-making products.

---

# 4. Tools and Technologies

The following technologies were used:

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Data modelling, DAX and dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Business calculations and analytical measures |
| GitHub | Project documentation and version-controlled submission |
| CSV | Original dataset format |

---

# 5. Project Workflow

The project followed the workflow below:

```text
Raw Global Superstore Dataset
            |
            v
       Power Query
            |
            v
Cleaning & Transformation
            |
            v
      Data Modelling
            |
            v
        Star Schema
            |
            v
       DAX Measures
            |
            v
Business & Time Intelligence
            |
            v
Interactive Dashboards
            |
            v
Business Insights & Recommendations
```

---

# 6. Data Import and Initial Profiling

The Global Superstore dataset was imported into Power BI and opened using Power Query Editor.

Before transformation, data profiling features were enabled to understand the quality and distribution of the dataset.

The following Power Query profiling tools were used:

- Column Quality
- Column Distribution
- Column Profile

These helped identify:

- Missing values
- Empty columns
- Data type problems
- Duplicate records
- Distribution of values
- Potential data quality issues

## Evidence

<img width="953" height="469" alt="01_raw_data" src="https://github.com/user-attachments/assets/8ad0c653-d58d-4d13-905c-e7b096e95cff" />


```markdown
<img width="947" height="392" alt="02_column_profiling" src="https://github.com/user-attachments/assets/5ed7b28f-5630-4739-938e-c0dbaf355251" />

```

---

# 7. Power Query Data Cleaning and Transformation

Several transformations were performed to prepare the dataset for analysis.

The primary query was renamed:

**FactSales**

This query became the central transactional table in the final analytical model.

---

## 7.1 Removal of Unnecessary Data

The **Postal Code** field contained a very high proportion of missing values and was not required for the final analysis.

It was therefore removed to improve data quality and reduce unnecessary model complexity.

<img width="956" height="472" alt="04_removed_postalcode" src="https://github.com/user-attachments/assets/5a932d95-cad1-4227-b536-1b93336dde1b" />


## 7.2 Duplicate Removal

Duplicate records were checked and removed where necessary.

Removing duplicates helps prevent duplicated transactions from incorrectly increasing measures such as:

- Total Sales
- Total Profit
- Quantity
- Order counts

<img width="956" height="473" alt="04_removed_duplicates" src="https://github.com/user-attachments/assets/f6b5c064-598f-4086-8f05-fce43024c603" />


## 7.3 Date Standardization Using Locale

The following fields were converted into proper Date data types:

- Order Date
- Ship Date

**Change Type Using Locale** was used to correctly interpret the date format and prevent conversion errors.

This transformation was particularly important because the Date fields are later used for:

- Date relationships
- Year analysis
- Monthly trends
- Time intelligence calculations

<img width="949" height="458" alt="05_corrected_date_columns" src="https://github.com/user-attachments/assets/21a26871-c1fa-4a10-b4f5-fd26d3bec3d3" />


## 7.4 Text Cleaning

Relevant text columns were cleaned using Power Query's **Trim** and **Clean** transformations.

Examples include:

- Customer Name
- Product Name
- Category
- Sub-Category
- City
- State
- Country
- Region
- Market
- Ship Mode
- Segment

**Trim** removes unnecessary leading and trailing spaces.

**Clean** removes unwanted non-printable characters.

This improves consistency when fields are used for filtering, grouping and visualization.

<img width="947" height="398" alt="06_trim_clean_text" src="https://github.com/user-attachments/assets/c8e19ebd-2528-43ab-af33-c26f944e4885" />



## 7.5 Shipping Days Calculation

A custom Power Query column called **Shipping Days** was created.

The calculation determines the number of days between the order date and shipping date.

<img width="949" height="452" alt="07_shipping_days_custom_column" src="https://github.com/user-attachments/assets/445a0e43-7643-4bca-ad6c-3fe0a1121daf" />

## 7.6 Date Attribute Extraction

Additional date attributes were derived from Order Date to support time-based analysis.

These included:

- Year
- Month
- Quarter

The attributes enable users to analyse business performance at different time granularities.

<img width="956" height="473" alt="08_date_parts_extracted" src="https://github.com/user-attachments/assets/d1eab870-3eac-44c8-b06f-1bda7d397077" />


# 8. Data Modelling

Rather than analysing the dataset as one large flat table, the Power BI model was structured using a **Star Schema**.

The model contains one central fact table and multiple dimension tables.

<img width="950" height="464" alt="13_star_schema_model png" src="https://github.com/user-attachments/assets/8991a76c-d303-469e-85f2-9b4ba13b9d7c" />


## Fact Table

### FactSales

The FactSales table contains transactional and numerical information such as:

- Order ID
- Customer ID
- Product ID
- Order Date
- Ship Date
- Ship Mode
- Sales
- Profit
- Quantity
- Discount
- Shipping Days

---

# 9. Dimension Tables

## DimCustomer

Contains:

- Customer ID
- Customer Name
- Segment

Duplicate customer records were removed so Customer ID could represent the customer dimension.

<img width="952" height="472" alt="08_DimCustomer" src="https://github.com/user-attachments/assets/7299d973-282b-420d-bf4d-eaf1d5b9815d" />


## DimProduct

Contains:

- Product ID
- Product Name
- Category
- Sub-Category

This dimension supports product-level and category-level analysis.

<img width="943" height="452" alt="09_DimProduct" src="https://github.com/user-attachments/assets/911a51d1-0f37-42fb-bf05-1d9c36196173" />


## DimShipMode

Contains the unique shipping modes available in the dataset.

This allows shipping method to be used as a clean filtering dimension.
<img width="946" height="467" alt="11_DimShipMode" src="https://github.com/user-attachments/assets/aa9eff09-be08-4d38-bf22-cd32a6ff302c" />


## DimDate

A dedicated Date Dimension was created using DAX.

```DAX
DimDate =
ADDCOLUMNS(
    CALENDAR(
        MIN(FactSales[Order Date]),
        MAX(FactSales[Order Date])
    ),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMMM"),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "Day", DAY([Date])
)
```

Using `CALENDAR()` ensures that every date between the minimum and maximum Order Date exists in the Date Dimension.

This is necessary for reliable time intelligence analysis.

The Date column was subsequently marked as the model's official **Date Table**.

---

# 10. Star Schema

The final model follows the structure:

```text
                         DimDate
                            |
                            |
                            1
                            |
                            *
DimCustomer   1 -------- * FactSales * -------- 1   DimProduct
                            *
                            |
                            1
                       DimShipMode
```

The relationships use **one-to-many (1:*) cardinality**, where each dimension contains unique dimension records and FactSales contains multiple transactions.

Single-direction filtering is used from dimensions toward the fact table.

This structure improves:

- Model organization
- Filter behaviour
- DAX calculations
- Query performance
- Maintainability
- Analytical clarity

## Final Model Evidence

<img width="950" height="464" alt="13_star_schema_model png" src="https://github.com/user-attachments/assets/950869e0-266c-4ad6-8494-1f63c493e3f6" />


# 11. DAX Measures

DAX measures were developed to calculate business KPIs dynamically according to the user's current filter context.

A combination of basic aggregation, ratio calculations, ranking and time intelligence functions was implemented.

---

## 11.1 Total Sales

```DAX
Total Sales =
SUM(FactSales[Sales])
```

Calculates total revenue generated from sales transactions.

---

## 11.2 Total Profit

```DAX
Total Profit =
SUM(FactSales[Profit])
```

Calculates the total profit generated by the business.

---

## 11.3 Total Orders

```DAX
Total Orders =
DISTINCTCOUNT(FactSales[Order ID])
```

Uses `DISTINCTCOUNT` to determine the number of unique customer orders rather than counting individual transaction rows.

---

## 11.4 Total Customers

```DAX
Total Customers =
DISTINCTCOUNT(FactSales[Customer ID])
```

Calculates the number of unique customers represented in the current filter context.

---

## 11.5 Total Quantity

```DAX
Total Quantity =
SUM(FactSales[Quantity])
```

Calculates the total number of product units sold.

---

## 11.6 Average Shipping Days

```DAX
Average Shipping Days =
AVERAGE(FactSales[Shipping Days])
```

Measures the average time between placing an order and shipping it.

---

## 11.7 Profit Margin %

```DAX
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

Profit Margin measures how much profit is generated relative to sales.

`DIVIDE()` was used rather than the `/` operator because it provides safer handling of division-by-zero scenarios.

---

## 11.8 Average Order Value

```DAX
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

Measures the average sales value generated by each unique order.

---

## 11.9 Previous Year Sales

```DAX
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DimDate[Date])
)
```

Calculates sales for the equivalent period in the previous year.

This measure demonstrates the use of:

- `CALCULATE`
- Filter context modification
- Time intelligence

---

## 11.10 Year-over-Year Growth %

```DAX
YoY Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
)
```

Measures the percentage increase or decrease in sales compared with the corresponding period of the previous year.

---

## 11.11 Year-to-Date Sales

```DAX
YTD Sales =
TOTALYTD(
    [Total Sales],
    DimDate[Date]
)
```

Calculates cumulative sales from the beginning of the year up to the current date context.

---

## 11.12 Product Rank

```DAX
Product Rank =
RANKX(
    ALL(DimProduct[Product Name]),
    [Total Sales],
    ,
    DESC
)
```

Ranks products according to total sales, with the highest-selling product receiving the highest ranking.

---

# 12. Important DAX Functions Demonstrated

The project demonstrates the practical use of several important DAX functions:

| Function | Application |
|---|---|
| `SUM()` | Sales, profit and quantity aggregation |
| `AVERAGE()` | Average shipping performance |
| `DISTINCTCOUNT()` | Unique customers and orders |
| `DIVIDE()` | Profit margin and average order value |
| `CALCULATE()` | Modification of filter context |
| `SAMEPERIODLASTYEAR()` | Previous-year comparison |
| `TOTALYTD()` | Year-to-date analysis |
| `RANKX()` | Product ranking |
| `ALL()` | Removal of product filter context during ranking |

## DAX Evidence

<img width="942" height="460" alt="14_Core_DAX_Measures" src="https://github.com/user-attachments/assets/3d6741cf-6705-43d2-a30d-3b2de4bbbaaf" />

<img width="955" height="465" alt="15_Advanced_DAX_YoY_Growth" src="https://github.com/user-attachments/assets/7783eeee-b638-40ac-b110-7c6c72ae57d0" />

# 13. Dashboard Design

The final Power BI report contains **three analytical pages**.

A consistent visual design was maintained across the report.

### Design Theme

- Light blue-grey page background: `#E9EEF5`
- White visual containers
- Blue visual accents
- Dark readable titles
- Consistent spacing
- Interactive slicers
- Clear visual hierarchy

The three pages were designed to move from high-level performance monitoring to detailed and diagnostic analysis.

---

# 14. Dashboard Page 1 — Executive Sales Overview

The first dashboard provides senior management with a high-level overview of business performance.

## Key Performance Indicators

Five KPI cards are displayed:

- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Profit Margin %

The overall unfiltered dashboard showed approximately:

- **Total Sales: 12.64M**
- **Total Profit: 1.47M**
- **Total Orders: 26K**
- **Total Customers: 17K**
- **Profit Margin: 11.61%**

## Visualizations

### Sales Trend Over Time

A line chart displays monthly sales across the available years.

This allows management to identify:

- Growth patterns
- Seasonal behaviour
- High-performing periods
- Low-performing periods

### Sales by Category

Compares revenue across:

- Technology
- Furniture
- Office Supplies

### Sales by Market

Compares total sales performance across geographical markets.

## Interactive Slicers

The dashboard includes:

- Year
- Market
- Category

These allow users to dynamically investigate specific portions of the business.

## Dashboard Screenshot

<img width="509" height="331" alt="16_Executive_Overview png" src="https://github.com/user-attachments/assets/c4c2eb32-2e89-4dfa-82b2-1b7822caf6e7" />


# 15. Dashboard Page 2 — Product & Profit Analysis

The second dashboard moves from executive-level monitoring into detailed product and profitability analysis.

## Visualizations

### Total Profit by Category

Compares the profitability of the major product categories.

### Profit by Sub-Category

Provides a deeper breakdown of profitability and makes it possible to identify high-profit and low-profit product groups.

### Sales vs Profit by Product

A scatter plot compares product sales with product profitability.

This helps identify:

- High-sales/high-profit products
- Low-sales/low-profit products
- High-sales/low-profit products
- Potential product outliers

### Top 10 Products by Sales

A Top N filter identifies the ten products generating the highest sales.

This helps management focus on the products with the greatest revenue contribution.

## Interactive Slicers

- Category
- Year

## Dashboard Screenshot

<img width="508" height="286" alt="Screenshot 2026-08-14 204532" src="https://github.com/user-attachments/assets/e357ac33-0f7c-4286-97cb-d589e9a3b9f9" />


# 16. Dashboard Page 3 — Diagnostic & Market Insights

The third page was designed as a diagnostic dashboard.

Instead of simply describing performance, this page investigates potential reasons behind profitability differences.

## Discount vs Profit by Product

A scatter plot compares:

**Average Discount vs Total Profit**

This visualization is designed to investigate whether products receiving larger discounts tend to produce weaker profitability.

Using average discount rather than total discount provides a more meaningful product-level comparison.

---

## Profit by Market

This chart compares profitability across the different markets.

It enables management to identify:

- Strong markets
- Weak markets
- Markets requiring further investigation

---

## Profit by Sub-Category and Market

A stacked bar chart decomposes sub-category profit by market.

This allows the analysis to move beyond identifying a weak market and investigate **which product groups within each market contribute to its performance**.

---

## Loss-Making Products

Products with:

```text
Total Profit < 0
```

were isolated using visual-level filtering.

This allows management to identify products directly reducing overall profitability.

---

## Interactive Slicers

- Year
- Market

## Dashboard Screenshot

<img width="504" height="285" alt="Screenshot 2026-08-14 204622" src="https://github.com/user-attachments/assets/2906f842-e533-4234-af70-39363bbf5cd3" />


# 17. Key Business Insights

The dashboard provides several important business insights.

## 1. The business is profitable overall

The full dataset generated approximately **12.64M in sales** and **1.47M in profit**, representing an overall profit margin of approximately **11.61%**.

This indicates that the company is profitable at the aggregate level.

---

## 2. Revenue performance differs across product categories

The Sales by Category visualization shows that sales are not evenly distributed across Technology, Furniture and Office Supplies.

Management should therefore avoid treating all product categories as equally important contributors to revenue.

---

## 3. High sales do not automatically mean high profitability

The Sales vs Profit scatter plot demonstrates why revenue alone should not be used to evaluate product performance.

Some products may generate substantial sales while producing comparatively weak profits.

Management should therefore evaluate both **sales and profitability simultaneously**.

---

## 4. Profitability varies substantially at the sub-category level

Breaking profit down by sub-category reveals differences that are hidden when only analysing broad categories.

This demonstrates the importance of drilling down from Category to Sub-Category when investigating profitability.

---

## 5. Some products generate negative profit

The diagnostic dashboard identifies products with negative total profit.

These products require investigation because they reduce the profitability generated by stronger products.

---

## 6. Discounting should be evaluated alongside profitability

The Discount vs Profit visualization enables management to examine whether aggressive discounting is associated with poor profitability.

Discount decisions should therefore consider their effect on margins rather than focusing only on sales volume.

---

## 7. Market performance is not uniform

Sales and profitability vary across markets.

This means that business strategy may need to differ by geographical market rather than applying the same strategy globally.

---

# 18. Business Recommendations

Based on the analysis, the following actions are recommended.

### 1. Review loss-making products

Management should investigate products consistently generating negative profit.

Possible actions include:

- Reviewing pricing
- Reducing unnecessary discounts
- Reviewing supplier costs
- Reviewing shipping costs
- Discontinuing persistently unprofitable products

---

### 2. Monitor discount strategy

Discounts should be evaluated based on their impact on both revenue and profit.

High discounts that increase sales but destroy margins may not create long-term value.

---

### 3. Prioritize profitable products

High-sales/high-profit products should receive appropriate:

- Inventory availability
- Marketing support
- Sales attention
- Distribution resources

---

### 4. Investigate high-sales but low-profit products

Products with strong revenue but weak profitability may indicate:

- Excessive discounting
- High operating costs
- High fulfilment costs
- Weak pricing strategy

These products should be reviewed separately from genuinely high-performing products.

---

### 5. Develop market-specific strategies

Because performance varies by market, management should use regional analysis when making:

- Pricing decisions
- Marketing decisions
- Product assortment decisions
- Discount decisions
- Resource allocation decisions

---

### 6. Continue monitoring performance over time

The dedicated Date Dimension and time intelligence measures should be used to monitor:

- Year-over-year growth
- Year-to-date sales
- Monthly trends
- Changes in profitability

This allows management to detect changes early rather than relying only on historical totals.

---

# 19. Interactivity

The report was designed as an interactive analytical solution rather than a collection of static charts.

Slicers allow users to filter the dashboards according to dimensions such as:

- Year
- Market
- Category

Visuals dynamically respond to filter context, allowing users to move from overall business performance to specific analytical questions.

---

# 20. Project Evidence

The project repository contains screenshots documenting the major stages of development.

```text
Screenshots/
│
├── 01_power_query_initial.png
├── 02_removed_postalcode.png
├── 03_removed_duplicates.png
├── 04_corrected_date_columns.png
├── 05_trim_clean_text.png
├── 06_shipping_days.png
├── 07_date_parts.png
├── 08_DimCustomer.png
├── 09_DimProduct.png
├── 11_DimShipMode.png
├── 13_Final_Star_Schema.png
├── 14_Core_DAX_Measures.png
├── 15_Advanced_DAX_YoY_Growth.png
├── 16_Executive_Overview.png
├── 17_Product_Profit_Analysis.png
└── 18_Diagnostic_Market_Insights.png
```

---

# 21. Repository Structure

A recommended repository structure is:

```text
Global-Superstore-PowerBI/
│
├── README.md
│
├── Global_Superstore_Dashboard.pbix
│
├── Dataset/
│   └── global_superstore.csv
│
└── Screenshots/
    ├── 01_power_query_initial.png
    ├── 02_removed_postalcode.png
    ├── 03_removed_duplicates.png
    ├── 04_corrected_date_columns.png
    ├── 05_trim_clean_text.png
    ├── 06_shipping_days.png
    ├── 07_date_parts.png
    ├── 08_DimCustomer.png
    ├── 09_DimProduct.png
    ├── 11_DimShipMode.png
    ├── 13_Final_Star_Schema.png
    ├── 14_Core_DAX_Measures.png
    ├── 15_Advanced_DAX_YoY_Growth.png
    ├── 16_Executive_Overview.png
    ├── 17_Product_Profit_Analysis.png
    └── 18_Diagnostic_Market_Insights.png
```

---

# 22. Skills Demonstrated

This project demonstrates practical skills in:

### Data Preparation
- Data profiling
- Missing value handling
- Duplicate handling
- Data type correction
- Text cleaning
- Custom columns
- Date transformations

### Data Modelling
- Fact and dimension modelling
- Star Schema design
- Relationship management
- Cardinality
- Filter direction
- Dedicated Date Dimension

### DAX
- Aggregation measures
- Distinct counting
- Ratios
- Ranking
- Filter context
- Time intelligence
- Year-over-year analysis
- Year-to-date analysis

### Data Visualization
- KPI cards
- Line charts
- Bar charts
- Scatter plots
- Stacked charts
- Top N analysis
- Interactive slicers
- Diagnostic dashboards

### Business Intelligence
- KPI development
- Product performance analysis
- Profitability analysis
- Market analysis
- Diagnostic analysis
- Business recommendations

---

# 23. Conclusion

This project demonstrates a complete Business Intelligence workflow using Microsoft Power BI.

Raw Global Superstore transactional data was cleaned and transformed using Power Query, structured into an analytical Star Schema, enhanced with DAX calculations and presented through three interactive dashboards.

The **Executive Sales Overview** provides high-level performance monitoring.

The **Product & Profit Analysis** dashboard provides detailed insight into product and category performance.

The **Diagnostic & Market Insights** dashboard investigates potential drivers of profitability, including discounts, markets, sub-categories and loss-making products.

The final solution demonstrates how Power BI can transform raw transactional data into an interactive decision-support system that enables management to monitor performance, identify problems and make more informed business decisions.
