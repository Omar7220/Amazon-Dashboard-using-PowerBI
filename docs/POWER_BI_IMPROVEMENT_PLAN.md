# Power BI Visual Improvement Plan

This plan is based on the three screenshots of the current report. It is a change specification for the PBIX; it does not claim that the report visuals have already been edited.

## Design direction

Keep the existing Amazon-inspired orange/yellow accent, white canvas, three-page navigation, and product imagery. Improve hierarchy, analytical clarity, and use of space rather than replacing the report's visual identity.

## Page 1 — Overview

### Keep
- Headline sales/review KPIs
- Sales by shipping city and state
- Sales trend
- Status and product filtering

### Change
1. Keep the top KPI row, but standardize card height, number formatting, label size, and alignment.
2. Add a units-sold KPI if the underlying field and grain support it.
3. Add a sales growth KPI only after defining the comparison period and handling incomplete periods.
4. Reduce the width of the left product list/filter so the analytical visuals have more room. Prefer a dropdown or compact searchable slicer.
5. Keep city/state comparisons as horizontal bars. Use Top N plus an Other category where appropriate, and sort descending.
6. Replace the filled area trend with a line chart or column chart if the goal is to compare daily/monthly movement. Use a continuous date axis and a clear title that states the grain.
7. Add report-page tooltip details for city/state where useful.

### Validation before adding measures
- Confirm the meaning and currency of Total amount.
- Confirm whether the existing sales KPI is a sum of order-line amounts, order totals, or another calculation.
- Confirm the date field used by the trend and whether the date table is marked as a date table.

## Page 2 — Products

### Keep
- Top-selling products
- Discount analysis
- Top-rated products
- Inventory context
- Product imagery

### Change
1. Replace the two semicircle gauges with compact KPI cards or bullet-style indicators. The current gauges consume substantial space while providing limited comparison.
2. Add a product performance table with product name, sales amount, units sold, average selling price, and review/rating fields only where the source supports them.
3. For discount analysis, use discount bands on the axis and compare units sold and sales amount. Avoid treating a continuous discount percentage as a set of equally meaningful categories without checking its distribution.
4. Keep product ranking charts to a readable Top 10, with truncated labels available in tooltips.
5. Clarify what left_in_stock measures and its unit before relabeling the inventory gauge.
6. Ensure the page has a consistent grid, aligned visual edges, and enough room for titles and labels.

## Page 3 — Product view

### Keep
- Product gallery concept
- Geographic context
- Navigation from the other report pages

### Change
1. Make the selected product the clear focus: product image, full product name, category, and available descriptive attributes.
2. Add product-level KPI cards: sales amount, units sold, average selling price, average rating, and review count, subject to source-field availability.
3. Replace the crowded state chart with a Top N horizontal bar chart and an optional city/state drill-down.
4. Retain a map only if the location fields geocode reliably and the map answers a useful question. Otherwise use a ranked bar chart or filled map with a clear legend.
5. Replace the wide product strip with a compact searchable product selector or slicer.
6. Add a product sales trend over time, respecting the selected product and date filters.

## Cross-page usability

- Use consistent page titles, typography, spacing, and number formats.
- Make slicer behavior intentional and consistent across pages; use synced slicers where appropriate.
- Add a visible reset-filters action if the report has many interacting filters.
- Use descriptive visual titles and meaningful axis titles; avoid default aggregation labels such as "Sum of".
- Configure tooltips with the business context needed to interpret each chart.
- Check tab order, keyboard navigation, contrast, and alt text for important visuals.

## DAX and data-model work required

Before writing new measures, inspect the PBIX model and confirm table/column names and relationships. Then document measures for:
- Total sales amount
- Units sold
- Average selling price
- Total reviews and average rating
- Sales growth versus the previous comparable period
- Product sales rank
- Inventory quantity, if the data represents inventory rather than a proxy

Do not infer measure definitions from visual labels alone. Validate totals against the source data and test behavior under product, status, geography, and date filters.

## Acceptance checklist

- [ ] Every KPI has a documented definition, unit, and format.
- [ ] Totals reconcile to the source data for a known filter context.
- [ ] Product selection filters the intended visuals on the Product View page.
- [ ] City/state charts are sorted, readable, and not dominated by excessive categories.
- [ ] Discount analysis communicates the relationship being measured.
- [ ] All pages use consistent spacing, typography, titles, and number formats.
- [ ] The report is checked at common desktop page sizes.
- [ ] Screenshots of the final pages are added to the repository README.
