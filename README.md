# Power BI Dashboards — Retail Finance & Sales Performance

Two interactive Power BI portfolio reports built with sample data, demonstrating financial KPI reporting, sales analysis, dimensional data modelling and DAX time intelligence.

**Portfolio access:** these reports are Power BI Desktop files. No publicly hosted Power BI Service report is currently available. Download the editable files to explore the interactive reports locally.

| Report | Business question | Editable report |
|---|---|---|
| Retail finance | How are sales, margin and profitability trending against targets and prior periods? | [Retail finance dashboard (.pbix)](retail-finance-dashboard.pbix) |
| Sales performance | Which employees, products and territories are driving performance, and how does YTD compare with the prior year? | [Sales performance dashboard (.pbix)](sales-performance-dashboard.pbix) |

## 1. Retail finance dashboard

**Purpose:** assess commercial performance across stores, departments and product groups, highlighting sales versus target, profitability and year-on-year changes.

### Report pages

| Page | What reviewers can explore |
|---|---|
| High Level View | Sales timeline against prior year, P&L by period, sales, gross margin, EBIT margin and YoY KPIs, state map and sales against target |
| Store View | Department and product-group treemap; department sales, margin and YoY growth; waterfall; store, department and state filters |
| Top Sellers | Top product groups over time, sales share and YoY growth, filtered by store type and state |

### Example headline results (2019 sample data)

| KPI | Reported value |
|---|---:|
| Sales | $1.39bn |
| Sales target | $1.22bn |
| Gross margin | 55.18% |
| EBIT margin | 17.62% |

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

## Technical skills demonstrated

- Power BI Desktop: interactive, multi-page report design; filters, navigation and drill-down.
- Data modelling: fact and dimension tables for business reporting.
- DAX: time intelligence, comparative measures, financial ratios and KPI reporting.
- Visualisation: KPI cards, time-series charts, geographic visuals, treemaps, waterfalls, ribbons and selected custom visuals.

## How to review

1. Download the relevant .pbix using the links at the top of this page.
2. Open the file in Power BI Desktop on Windows.
3. Explore report pages and slicers; inspect Model view and DAX measures to understand the underlying logic.

The editable files are the source of truth for measure definitions and model relationships. Screenshot and PDF previews have not yet been published; a public online report link will be added only if a suitable sharing option is available.

## Licence and data attribution

The report design, data model structure and DAX measures are released under the MIT Licence (see [LICENSE](LICENSE)). Underlying sample data remains subject to its original terms. The sales performance report uses the Microsoft Adventure Works sample dataset; the retail finance report uses sample retail data and is shared for demonstration only.
