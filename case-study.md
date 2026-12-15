# Filmax Cinemas | Q3 2025 case study

[Back to project overview](README.md)

## Business brief

The 10Alytics brief describes Filmax as a cinema chain operating in California, Florida, New York and Texas. Management wanted clearer answers about overall sales, the films and branches driving revenue, the ticket categories contributing most, and the screening periods and weekdays that could benefit from changes to pricing or scheduling.

I reviewed the transaction data, prepared time fields, summarised revenue and order volumes in PivotTables and built Excel dashboard views with month slicers. The [methodology](methodology.md) describes the workflow and the [calculations](excel-calculations.md) show how the results reconcile.

## Findings

### Sales and weekday trends

Q3 generated $95,765 from 2,000 orders and 6,026 tickets. August led with $34,915. September returned $30,761, down 11.9% from August. All three metrics fell in September, although September revenue remained above July's $30,089.

Saturday ($23,645) and Sunday ($22,123) contributed 47.8% of Q3 revenue combined. Wednesday was the lowest day at $7,938. A small midweek pricing test could show whether discounts increase total revenue after allowing for the lower price per ticket.

### Ticket categories

| Category | Revenue | Share |
| --- | ---: | ---: |
| Regular | $36,360 | 38.0% |
| VIP | $21,575 | 22.5% |
| Family | $17,910 | 18.7% |
| Couple | $12,720 | 13.3% |
| Student | $7,200 | 7.5% |

Regular led, with VIP the second-largest category by revenue. Test VIP upgrades and targeted Student, Couple or Family bundles on selected screenings. Measure the additional revenue and margin generated and check whether customers switch from full-price tickets. A higher VIP share is a proposed target, and the dataset contains no campaign results.

### Movie performance

| Film as recorded in the workbook | Revenue | Tickets |
| --- | ---: | ---: |
| Guardians of the Galaxy Vol. 4 | $17,581 | 1,082 |
| Barbie | $13,461 | 816 |
| Mission Impossible 8 | $12,015 | 745 |
| Oppenheimer | $11,245 | 702 |
| Avatar 3 | $10,870 | 696 |
| John Wick 5 | $10,844 | 697 |
| The Flash | $10,388 | 668 |
| Fast X | $9,361 | 620 |

The leading film ranked first by both revenue and tickets sold. Fast X ranked last on both measures among the eight titles. Evaluate tickets per screening and seats available before reallocating screens, since raw totals depend on how often each film was shown.

### Showtime and scheduling

Evening led with 978 orders, 2,954 tickets and $48,122 in revenue. Morning was lowest with 296 orders and 903 tickets. The dashboard chart uses order counts. For scheduling, use ticket quantities alongside screening frequency and capacity to estimate occupancy. Test off-peak offers before committing to staffing or screen changes.

### Location performance

| State | Revenue | Orders | Tickets |
| --- | ---: | ---: | ---: |
| New York | $34,613 | 740 | 2,210 |
| California | $22,537 | 470 | 1,398 |
| Florida | $19,787 | 397 | 1,222 |
| Texas | $18,828 | 393 | 1,196 |

New York led across all three metrics. The workbook covers only these four states and gives state names as branch values. To compare individual cinemas or explain the geographic differences, obtain site-level identifiers, screening capacity and local market data.

## What the analysis supports

Use the results to choose where to test promotions and examine scheduling. Costs and capacity are needed to measure profitability and occupancy, and customer identifiers would be needed to measure repeat visits or evaluate a loyalty programme.
