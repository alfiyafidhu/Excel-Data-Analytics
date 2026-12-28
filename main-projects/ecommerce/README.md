# E-Commerce Revenue, Profitability & Operational Performance Analysis

**Tools:** Excel 365, Power Query, Power Pivot, DAX  
**Project type:** Business analytics training case study

## Objective

Analyze e-commerce revenue, profitability, discount effectiveness, customer/segment performance and order-related operational risks, and develop actionable recommendations.

## Workflow and evidence

The supplied final Excel workbook contains a 200,000-record source sheet, a 200,000-row transformed Orders table, a Calendar table, an embedded Power Pivot model, calculation and pivot sheets, charts, dashboard and insights sheets. The saved model/pivots contain named measures used for revenue, profitability, order and delivery reporting.

The saved dashboard presents a selection of 184,061 orders. An earlier full-dashboard preview shows 200,000 orders and different headline values. The selection criteria were not independently confirmed; the published figures below are the saved workbook view, not unfiltered source totals.

## Saved dashboard results

| Metric | Saved workbook value |
| --- | ---: |
| Net sales | $97,254,019.60 |
| Reported profit | $28,064,178.31 |
| Profit margin | 28.86% |
| Orders | 184,061 |
| Average order value | $528.38 |
| Customers | 64,151 |
| Loss-order rate | 23.50% |

The monthly, category and order-status summaries reconcile to the saved net-sales, profit and order totals.

## Interpretation and recommendations

- November has the highest saved monthly sales ($10.67M); plan inventory and fulfillment around observed demand.
- Electronics, mobile phones, and computers/accessories contribute the largest recorded category sales; review category concentration and margins.
- The saved loss-order rate is 11.97% for the zero-discount band and 67.72% for the 31–40% band. Compare the product and order mix before testing discount limits.
- The saved under-$25 order value band has a 91.41% loss-order rate; consider testing minimum basket values or bundles.
- Cancelled and returned order sales and failed-payment sales may overlap. Track payment and fulfillment status jointly rather than add exposure totals.

These are descriptive training-dataset findings, not causal estimates or verified financial records of a real company.

## Published project files

![Earlier full-dashboard preview showing 200,000 orders](dashboard.png)

- [Saved dashboard KPI export](aggregate/kpis.csv)
- [Monthly performance](aggregate/monthly.csv)
- [Category sales and profitability](aggregate/category.csv)
- [Discount-band loss-order rates](aggregate/discount-loss.csv)
- [Order-value-band loss-order rates](aggregate/order-value-loss.csv)
- [Order status analysis](aggregate/order-status.csv)

The aggregate CSVs were extracted from the saved original workbook's Calculations and Pivots sheets, not recomputed from source transactions. The workbook contains embedded row-level customer data and is over 100 MB; it is intentionally kept private. Exact DAX measure definitions, refresh behavior and source-data attribution remain to be validated.

[Back to main projects](../README.md) · [Excel portfolio](../../README.md)
