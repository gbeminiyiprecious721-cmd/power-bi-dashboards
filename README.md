# Power BI Dashboards — Retail Finance & Sales Performance

Two interactive Power BI portfolio reports built with sample data, demonstrating financial KPI reporting, sales analysis, dimensional data modelling and DAX time intelligence.

**Portfolio access:** view the retail finance Power BI Desktop PDF export in your browser, or download the editable `.pbix` files to explore the interactive reports locally. No publicly hosted interactive Power BI Service report is currently available.

| Report | Business question | Browser preview | Editable report |
|---|---|---|---|
| Retail finance | How are sales, margin and profitability trending against targets and prior periods? | [View PDF (5 pages)](docs/reports/retail-finance-dashboard.pdf) | [Download .pbix](retail-finance-dashboard.pbix) |
| Sales performance | Which employees, products and territories are driving performance, and how does YTD compare with the prior year? | Preview pending | [Download .pbix](sales-performance-dashboard.pbix) |

## 1. Retail finance dashboard

**Purpose:** assess commercial performance across stores, departments and product groups, highlighting sales versus target, profitability and year-on-year changes.

![Retail finance P&L dashboard with 2019 sales, margin and EBIT KPIs, period breakdown and trend comparison](docs/previews/finance-overview.png)

*Original Power BI Desktop export, 2019 sample data. The PDF export does not render every visual.*

### Report pages

| Page | What reviewers can explore |
|---|---|
| High Level View | Sales timeline against prior year, P&L by period, sales, gross margin, EBIT margin and YoY KPIs, state map and sales against target |
| Store View | Department and product-group treemap; department sales, margin and YoY growth; waterfall; store, department and state filters |
| Top Sellers | Top product groups over time, sales share and YoY growth, filtered by store type and state |
| Top Issues Identified | Example investigation note documenting a possible supply-chain issue |
| Sales by Department and Group | Sunburst view of sales composition |

**More report views:** [Store analysis](docs/previews/finance-store.png) · [Top sellers](docs/previews/finance-top-sellers.png) · [Issue note](docs/previews/finance-issues.png) · [Department composition](docs/previews/finance-department-view.png).

### Example headline results (2019 sample data)

| KPI | Reported value |
|---|---:|
| Sales | $1.39bn |
| Sales target | $1.22bn |
| Gross margin | 55.18% |
| EBIT margin | 17.62% |
| Sales YoY growth | 4.17% |

These figures describe the sample report, not actual business results or a commercial engagement.

**DAX measure coverage:** sales, prior-year sales, year-on-year growth (value and percentage), cost of sales, gross margin (value and percentage), EBIT margin, rent, gross-margin growth and EBIT growth.

## 2. Sales performance dashboard

**Purpose:** provide a sales performance view by employee, product category, territory and reseller, with period comparisons.

### Report pages

| Page | What reviewers can explore |
|---|---|
| Home | Employee table with photo, sales group, country and lifetime sales; filters for sales group, order year and country |
| Employee Dashboard | Employee profile, yearly sales and prior-year comparisons, YoY percentage and YTD, sales by category and subcategory, territory and reseller, YTD versus prior-year YTD |

**DAX measure coverage:** total sales, prior-year sales, YoY percentage, YTD, prior-year YTD and lifetime sales. The report uses Microsoft's Adventure Works sample dataset.

The exported Home view shows £51.77m sales versus £28.19m prior-year sales (83.61% YoY growth) under the selected order-year filters. The figures represent the sample-data view at export time, not a commercial impact claim.

## Technical skills demonstrated

- Power BI Desktop: interactive, multi-page report design; filters, navigation and drill-down.
- Data modelling: fact and dimension tables for business reporting.
- DAX: time intelligence, comparative measures, financial ratios and KPI reporting.
- Visualisation: KPI cards, time-series charts, geographic visuals, treemaps, waterfalls, ribbons and selected custom visuals.

## How to review

1. Open the retail finance PDF or page images above for a quick, sign-in-free review; the sales report preview is pending.
2. For an interactive review, download the relevant `.pbix` using the links at the top of this page and open it in Power BI Desktop on Windows.
3. Explore report pages and slicers; inspect Model view and DAX measures to understand the underlying logic.

The editable files are the source of truth for measure definitions and model relationships. The finance PDF and PNGs are static exports captured on 5 December 2026; they preserve the original filter selections. Some custom visuals may not appear in the PDF. A public online interactive report link will be added only if a suitable sharing option is available.

## Licence and data attribution

The report design, data model structure and DAX measures are released under the MIT Licence (see [LICENSE](LICENSE)). Underlying sample data remains subject to its original terms. The sales performance report uses the Microsoft Adventure Works sample dataset; the retail finance report uses sample retail data and is shared for demonstration only.
