# Amazon Sales & Product Performance Dashboard | Power BI

An interactive Power BI report for exploring sales performance, product rankings, customer reviews, order status, discounts, and geographic sales distribution.

> Independent portfolio project. This project is not affiliated with, endorsed by, or sponsored by Amazon.

## Dashboard overview

The report is organized into three navigable views.

### 1. Overview

The overview page combines headline KPIs, sales by shipping city and state, sales over time, and product/order-status filters.

Values visible in the current report screenshot:
- **Overall sales:** 1.09M
- **Overall sales price:** 277.45K
- **Number of reviews:** 56K

The page also includes a sales trend covering approximately April–June 2022. Confirm the KPI definitions, currency, and aggregation logic in the data model before using these values in external reporting.

### 2. Product analysis

The products page focuses on:
- Top-selling products by amount
- Units sold by discount percentage
- Top-rated products
- Inventory quantity
- Product images for visual identification

### 3. Product view

The product view combines a product gallery with geographic sales by shipping state and city. It is intended to help explore where selected products are selling.

## Business questions

This report is designed to help explore:
1. Which products contribute the most sales?
2. Which cities and states have the highest sales amounts?
3. How does sales amount change over time?
4. How are units sold distributed across discount levels?
5. Which products have the highest review counts or ratings?
6. How do product and order statuses relate to sales?

## Repository files

| File | Description |
|---|---|
| `Dashboard.pbix` | Power BI report |
| `Template.pbit` | Power BI template |
| `Dataset.rar` | Compressed dataset archive |

## Open the report

1. Download `Dashboard.pbix` from this repository.
2. Open it using Power BI Desktop.
3. If Power BI requests a data source, extract `Dataset.rar` and update the source path in Power Query.
4. Refresh the data and verify that all visuals load correctly.

## Tools and skills demonstrated

- Power BI report design and navigation
- KPI cards, slicers, filters, and interactive visuals
- Geographic sales analysis
- Product ranking and review analysis
- Time-series sales reporting
- Discount and inventory exploration

## Recommended next improvements

- Document the data model, relationships, Power Query steps, and key DAX measures.
- Add explicit KPI definitions, units, currency, and date-grain information.
- Add sales growth and period-over-period comparisons.
- Improve the product detail view with product-level sales, units, average rating, and a trend over time.
- Replace space-heavy gauge visuals with compact KPI cards where comparison is more useful.
- Add screenshots of each report page so visitors can preview the work without downloading the PBIX.

## Data and metric notes

The screenshots show displayed values and visual design, but do not establish the underlying business definitions. Confirm what **Overall sales price**, **Number of Reviews**, **Rated (5) products**, and **left_in_stock** represent, including their units and aggregation, before presenting them as formal business KPIs.
