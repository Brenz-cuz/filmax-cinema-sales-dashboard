# Methodology

[Back to project overview](README.md)

1. **Prepare the transactions.** Review missing values, remove duplicates, standardise show dates and correct inconsistent ticket-category labels. Derive year, month and weekday from the show date.
2. **Build the PivotTables.** Aggregate revenue by month, weekday, movie, ticket category and cinema geography. Count transactions and sum ticket quantities separately. Group screenings by morning, afternoon, evening and late night.
3. **Build the dashboard.** Use KPI cards for revenue, orders and tickets, a weekday column chart, movie and ticket-category comparisons, a showtime doughnut chart and a U.S. revenue map. Add monthly slicers and light and dark layouts.
4. **Check the interpretation.** Revenue rankings answer sales questions. Ticket quantities and capacity are needed to assess attendance and occupancy, and cost data is needed to assess profitability. The showtime breakdown totals 2,000, matching orders rather than the 6,026 ticket KPI. Check the underlying PivotTable value field before using the chart for attendance decisions.

[View Excel calculations](excel-calculations.md)
