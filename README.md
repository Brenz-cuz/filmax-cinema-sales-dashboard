# Filmax Cinemas | Q3 Sales Dashboard

I built an Excel dashboard to help Filmax compare cinema sales by month, weekday, movie, showtime, ticket category and location. The July, August and September slicers let users explore the quarter. I designed light and dark versions of the dashboard.

![Filmax Q3 sales dashboard in light mode](dashboard-light.webp)

[View the dark-mode dashboard](dashboard-dark.webp)

## Q3 results

| Metric | Result |
| --- | ---: |
| Revenue | $95,765 |
| Orders | 2,000 |
| Tickets sold | 6,026 |
| Average order value | $47.88 |
| Average tickets per order | 3.01 |

The dashboard displays month-over-month declines of 12% for revenue and 11% each for orders and tickets. The supplied screenshots do not identify the comparison months.

## Findings and business recommendations

- **Saturday led weekday revenue, followed by Sunday. Wednesday had the lowest revenue.** Test a midweek offer and compare the lift in tickets and revenue with the discount cost.
- **Regular tickets generated 38% of revenue and VIP tickets generated 23%.** Regular tickets were the largest category. Test VIP upgrades and track incremental revenue and margin. Category shares are rounded individually.
- **Guardians of the Galaxy Vol. 4 led movie revenue in the dataset, followed by Barbie and Mission Impossible 8.** Review tickets sold and seats available before assigning more screens to a film.
- **Evening was the largest showtime group in the displayed breakdown.** The four showtime counts add to 2,000, matching the order KPI. Use ticket quantities or occupancy data to confirm attendance by showtime before changing staffing or screen allocation.

## How I built it

I cleaned and standardised cinema transaction records in Excel, derived reporting periods from show dates and used PivotTables to drive the KPI cards and visuals. The report also includes a U.S. revenue map.

[Methodology](methodology.md) · [Excel calculations](excel-calculations.md)

The repository contains the case study and screenshots. The source workbook and transaction dataset were unavailable.
