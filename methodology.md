# Methodology

[Back to project overview](README.md)

## 1. Establish the reporting scope

The 10Alytics brief called for an Excel analysis of Q3 cinema sales to support theatre scheduling, ticket pricing and marketing. The source workbook, `FimaxData (1).xlsx`, contains a single transaction sheet named `Data`. Each row represents one order, identifiable by `Sales_ID`. The dates run from 1 July through 30 September 2025.

## 2. Prepare and validate the data

My original write-up records checking missing values, removing duplicates, standardising dates and ticket-category labels, and deriving year from show date. The workbook supplied for verification contains 2,000 rows and 2,000 distinct Sales IDs. It has no exact duplicate rows or blank cells in the 10 source fields. All quantities, prices and revenues are positive, and every row satisfies `Tickets_Sold × Ticket_Price = Total_Revenue`. The copy reviewed does not establish how many rows were changed or removed during the original cleaning.

## 3. Interpret the source fields

| Source field | Meaning |
| --- | --- |
| `Sales_ID` | Unique numeric transaction identifier |
| `Movie_Name` | Film title as recorded in the dataset |
| `Show_Date` | Screening date, used to derive year, month and weekday |
| `Show_Time` | Morning, Afternoon, Evening or Late Night |
| `Ticket_Category` | Regular, VIP, Student, Couple or Family |
| `Tickets_Sold` | Number of tickets in the order |
| `Ticket_Price` | Price per ticket |
| `Payment_Method` | Payment type recorded for the order |
| `Cinema_Branch` | U.S. state used as the location in the workbook |
| `Total_Revenue` | Revenue in dollars for the order |

## 4. Summarise the business questions in Excel

| Analysis | Group by | Values |
| --- | --- | --- |
| KPI cards and monthly comparison | Month | Sum of revenue, count of Sales ID, sum of tickets |
| Weekday column chart | Weekday | Sum of revenue, arranged Monday to Sunday |
| Film revenue ranking | Movie | Sum of revenue, sorted descending |
| Ticket-category bars | Ticket category | Revenue and share of total revenue |
| Showtime doughnut chart | Showtime | Count of Sales ID, as confirmed against the chart values |
| U.S. map | Cinema branch state | Sum of revenue |

For attendance analysis, sum ticket quantities by date, month, movie or showtime. The supplied workbook is the transaction dataset. It does not contain the dashboard's original PivotTables, slicer connections or chart definitions.

## 5. Assemble and check the dashboard

I used KPI cards, charts and July–September slicers to create light and dark dashboard views. I reconciled the displayed totals to the supplied workbook and identified the chart label and month-over-month comparison documented in the [Excel calculations](excel-calculations.md).
