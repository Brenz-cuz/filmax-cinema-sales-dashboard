# Excel calculations

[Back to project overview](README.md)

These example formulas use the exact field names from the source workbook and an illustrative Excel Table named `Sales`. The dashboard workbook was unavailable, so these show how to reproduce the results.

| Metric | Excel calculation or PivotTable setup |
| --- | --- |
| Revenue | `=SUM(Sales[Total_Revenue])` |
| Orders | `=COUNT(Sales[Sales_ID])` for this source, where each ID is numeric and unique |
| Tickets sold | `=SUM(Sales[Tickets_Sold])` |
| Average order value | `=SUM(Sales[Total_Revenue])/COUNT(Sales[Sales_ID])` |
| Average tickets per order | `=SUM(Sales[Tickets_Sold])/COUNT(Sales[Sales_ID])` |
| Ticket category revenue share | Add Sum of Total_Revenue to a ticket-category PivotTable and set **Show Values As → % of Grand Total** |
| Month-over-month change | `=IF(OR(C2="",D2="",D2=0),"",C2/D2-1)`, where C2 is current month and D2 is prior month |

For month, year and weekday keys, use `=MONTH([@Show_Date])`, `=YEAR([@Show_Date])` and `=WEEKDAY([@Show_Date],2)`. For a chronological month key that works across years, use `=DATE(YEAR([@Show_Date]),MONTH([@Show_Date]),1)`. Use the connected PivotTable results for filtered KPIs.

| Period | Revenue | Orders | Tickets |
| --- | ---: | ---: | ---: |
| July 2025 | $30,089 | 638 | 1,932 |
| August 2025 | $34,915 | 720 | 2,169 |
| September 2025 | $30,761 | 642 | 1,925 |
| Q3 2025 | $95,765 | 2,000 | 6,026 |
| September vs August | −11.90% | −10.83% | −11.25% |

The dashboard rounds these declines to 12%, 11% and 11%. Q3 revenue divided by orders is $47.88, and Q3 tickets divided by orders is 3.01.

| Showtime | Orders shown in dashboard | Tickets verified from source | Revenue |
| --- | ---: | ---: | ---: |
| Evening | 978 | 2,954 | $48,122 |
| Late Night | 373 | 1,117 | $17,370 |
| Afternoon | 353 | 1,052 | $16,071 |
| Morning | 296 | 903 | $14,202 |
| Total | 2,000 | 6,026 | $95,765 |

To make the visual match its existing numbers, label it **Orders by showtime**. To report attendance volume, use **Sum of Tickets_Sold**.
