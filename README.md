# Amazon Sales & Product Performance Analytics | Power BI

An interactive Power BI solution designed to help businesses understand sales performance, identify high-performing products, explore customer feedback, and investigate geographic trends.

> Independent portfolio project. This project is not affiliated with, endorsed by, or sponsored by Amazon.

## What business value does this dashboard provide?

The report turns sales and product data into insights that can support decisions across product management, sales, and operations.

With this dashboard, a business user can:

- **Understand sales performance:** monitor overall performance and explore how sales change over time.
- **Identify sales drivers:** discover which products, cities, and states contribute most to sales.
- **Compare product performance:** identify best-selling and highly rated products and investigate differences between them.
- **Explore discount patterns:** understand how sales volume is distributed across discount levels.
- **Monitor product availability:** review inventory information and investigate products with low or remaining stock.
- **Explore customer feedback:** use product ratings and review information to identify products that may deserve further attention.
- **Investigate individual products:** select a product and explore its geographic sales distribution.

The report is intended to support questions and investigation; it does not by itself establish causation or prescribe business decisions.

## Dashboard pages

### 1. Sales overview

A high-level view of sales performance, including headline KPIs, sales trends over time, geographic comparisons, and product/order-status filters.

**Outcome:** Quickly understand overall performance, spot changes in sales, and identify the locations contributing most to the business.

### 2. Product analysis

A product-focused view covering product rankings, discount patterns, ratings/reviews, inventory information, and product images.

**Outcome:** Identify products that perform well, compare product-level results, and find areas for further investigation across pricing, discounts, customer feedback, and stock.

### 3. Product view

An interactive product exploration page combining product selection with geographic sales information.

**Outcome:** Investigate where selected products are selling and compare their geographic performance to support product and market analysis.

## Business questions supported

- Which products and product groups contribute most to sales?
- Which cities and states are the strongest sales markets?
- How are sales changing over time?
- How do sales volumes vary across discount levels?
- Which products receive stronger or weaker customer ratings?
- Which products may require inventory attention?
- Where are selected products selling geographically?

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

- Power BI dashboard design and navigation
- KPI reporting, slicers, filters, and interactive visuals
- Sales and time-series analysis
- Geographic sales analysis
- Product ranking and performance analysis
- Customer ratings and review analysis
- Discount and inventory exploration

## Further development opportunities

- Document the data model, relationships, Power Query transformations, and key DAX measures.
- Add clear KPI definitions, units, currency, and date-grain information.
- Add period-over-period sales comparisons and growth analysis.
- Enrich the product detail view with product-level sales, units, average rating, and a sales trend.
- Improve visual hierarchy and replace space-heavy gauges with compact KPI cards where appropriate.
- Add screenshots of each report page so visitors can preview the dashboard without downloading the PBIX.

## Data and metric notes

KPI names and calculations should be checked against the underlying data model before being used for business reporting. In particular, confirm the definitions, units, and aggregation logic for sales-related fields, review measures, product ratings, and inventory fields. Results may change according to the selected filters and reporting period.
