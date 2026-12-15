# Methodology

[Back to project overview](README.md)

## 1. Establish the reporting scope

I analysed cinema sales from 1 July to 30 September 2025 to inform scheduling, pricing and promotions. The dataset is organised at order level. Each row has a unique `Sales_ID`.

## 2. Prepare and validate the data

I checked for missing values and duplicates, standardised the screening dates and ticket categories, and derived year, month and weekday from the screening date. The dataset used for analysis contains 2,000 rows and 2,000 distinct sales IDs, with no exact duplicate rows or blank cells across the 10 fields. All recorded quantities, prices and revenues are positive. On every row, `Tickets_Sold × Ticket_Price` equals `Total_Revenue`.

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

For attendance analysis, sum ticket quantities by date, month, movie or showtime.

## 5. Assemble and check the dashboard

I used KPI cards, charts and July–September slicers to create light and dark dashboard views. The [Excel calculations](excel-calculations.md) document the monthly comparison and show the difference between orders and tickets by showtime.
