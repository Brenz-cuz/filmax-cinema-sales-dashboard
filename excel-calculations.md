# Excel calculations

[Back to project overview](README.md)

These examples document the KPI logic using an illustrative Excel table named `Sales`. The source workbook was unavailable to verify its exact formulas. The full-quarter examples assume one cleaned transaction per populated Sales ID.

| Metric | Example Excel calculation |
| --- | --- |
| Total revenue | `=SUM(Sales[Revenue])` |
| Total orders | `=COUNTA(Sales[Sales ID])` |
| Tickets sold | `=SUM(Sales[Tickets Sold])` |
| Average order value | `=IF(B3=0,"",B2/B3)` |
| Average tickets per order | `=IF(B3=0,"",B4/B3)` |
| Month-over-month change | `=IF(OR(C2="",D2="",D2=0),"",C2/D2-1)` |

For the average formulas, place revenue in B2, orders in B3 and tickets sold in B4. For month-over-month change, C2 holds the current month's value and D2 holds the prior month's value for the same metric. Format the result as a percentage. Apply the same comparison to revenue, orders and tickets sold.

For slicer-driven calculations, use values from connected PivotTables. Set the revenue field in the ticket-category PivotTable to **Show Values As → % of Grand Total** to express each category's share of selected revenue. Use **Count of Sales ID** for order counts and **Sum of Tickets Sold** for ticket counts. If the data can contain multiple rows per order, use a distinct count of the order identifier instead.

## Reconcile the dashboard totals

- $95,765 ÷ 2,000 orders = $47.88 average order value, rounded to cents.
- 6,026 tickets ÷ 2,000 orders = 3.01 tickets per order, rounded to two decimal places.
- 978 + 373 + 353 + 296 = 2,000 showtime counts. The screenshots alone cannot confirm the chart's aggregation field.
