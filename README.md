# Online Retail II Analytics

A Power BI project for exploring historical UK online retail sales, products, customers, markets, returns and cancellations. The source is invoice-line data: one invoice can contain multiple rows.

## Project files

| File | Purpose |
| --- | --- |
| [Online_Retail_II_Analytics_SRD.pdf](Online_Retail_II_Analytics_SRD.pdf) | Requirements, KPI definitions, cleaning rules and acceptance criteria. |
| [online_retail_II.xlsx](online+retail+ii/online_retail_II.xlsx) | Original workbook with the two historical worksheets. Preserve it as the raw source. |
| [powerBI_ecommerce.pbix](online+retail+ii/powerBI_ecommerce.pbix) | Power BI report and embedded model. |

## Current status

The saved report contains the five named analytical pages below, plus a `Page 1` page containing KPI cards. Review that extra page as a possible development page before final delivery; the SRD calls for five presentation pages.

1. Executive Overview
2. Sales Performance & Trends
3. Product Performance Analysis
4. Customer & Geographic Analysis
5. Returns, Cancellations & Transaction Quality

The saved model layout includes `Fact Sales`, `Dim Date`, `Dim Product`, `Dim Customer`, `Dim Country` and `_Measures`. Report visuals reference measures for sales, orders, customers, products, growth and adjustments. Their presence does not establish that their formulas or relationships have been validated.

## Open and refresh

1. Open the PBIX in Power BI Desktop.
2. If the source location has changed, use **Transform data → Data source settings** to point the workbook source at `online+retail+ii/online_retail_II.xlsx` on your computer.
3. In Power Query, review the applied steps, then choose **Close & Apply**. Refresh in Desktop when needed.
4. In Model view, check relationships and verify the report with a small date or invoice selection before relying on the totals.

## Preparation and model checks

- Append both worksheets into `Fact Sales`. Retain the source workbook unchanged and keep intermediate queries from loading as extra fact tables.
- Keep signed line value (`Quantity × Price`), invoice date and time. Classify cancellations, returns or credits, sales and records needing review without counting a cancellation twice.
- Retain transactions with missing customer IDs for overall sales; exclude missing IDs from identified-customer counts. Investigate missing descriptions, unusual prices and quantities, and exact duplicates before deciding on exclusions.
- Each dimension key should occur once. Relate `Dim Date[Date]` to `Fact Sales[InvoiceDate]`, `Dim Product[StockCode]` to `Fact Sales[StockCode]`, `Dim Customer[Customer ID]` to `Fact Sales[Customer ID]`, and `Dim Country[Country]` to `Fact Sales[Country]`. Use one-to-many relationships with single-direction filtering from each dimension to the fact table.
- If `Dim Product` has a `Filtered Rows` step selecting only null descriptions for investigation, remove that step from the full dimension before applying. Null descriptions do not determine relationship cardinality; uniqueness of `StockCode` does. Review conflicting descriptions when choosing one label per code.

## KPI definitions and validation

The SRD defines gross sales as qualifying positive sales lines and net sales as gross sales less validated credits, returns and cancellations. Total Sales is validated net sales in GBP. Orders count distinct qualifying invoices; customers count distinct identified IDs; products count distinct valid stock codes. Average order value is net sales divided by qualifying orders. The return/credit rate needs a documented sales base.

Before sign-off, reconcile line values and adjustment classifications against the source, check dimension key uniqueness and relationship cardinality, and independently verify the DAX measures under date and country filters. Document row counts, missing values, duplicates, exclusions and reasons in a cleaning log. December 2011 covers only the first nine days, so compare like periods or label incomplete periods clearly. The dataset has no verified product costs; it cannot establish profit or margin.

## Remaining deliverables

- Confirm the four relationships and validate the KPI formulas and report interactions.
- Resolve the extra `Page 1` page and confirm exactly five final presentation pages.
- Complete the before/after data quality report, cleaning log, data dictionary and model documentation.
- Write the analytical report from verified findings, including limitations and recommendations; capture evidence and complete the SRD acceptance checklist.

## Source attribution

Chen, D. (2012). [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii). UCI Machine Learning Repository. [DOI: 10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D). The SRD identifies the dataset license as CC BY 4.0.
