# CedarCup: Coffee Shop Performance in Power BI

A three-page Power BI report over one simulated year (2025) of a fictional three-store coffee chain: 26,400 tickets, 37,626 drinks, 4.06M EGP in sales. The report answers three questions an operator actually asks: how is each store doing, which menu items make money, and where does service slow down at rush hour.

![Store overview](preview/01-store-overview.png)

## Report pages

### 1. Store overview
Filters: Quarter, Store, Service.

| Visual | Field |
| --- | --- |
| Cards | Sales, Orders, Average ticket, Gross margin |
| Sales by month | line chart, EGP |
| Orders by service | donut, share |
| Sales by store | column chart, EGP |
| Drinks by category | bar chart, cups |
| Orders by daypart | column chart, orders |

### 2. Menu performance
Filters: Quarter, Store, Category.

| Visual | Field |
| --- | --- |
| Cards | Drinks, Gross profit, Pastry rate, Profit per order |
| Profit by category | bar chart, EGP |
| Drink performance | table: orders, drinks, sales, gross profit, margin, pastry rate |
| Pastry rate by category | column chart, % |
| Monthly drink volume | area chart, cups |

### 3. Rush hours
Filters: Quarter, Store, Service.

| Visual | Field |
| --- | --- |
| Cards | Average prep time, orders within 6 min, slow orders, drinks per order |
| Order volume by hour | column chart, orders |
| Prep time by daypart | bar chart, minutes |
| Served within six minutes | line chart by weekday, % |
| Service by store | table: orders, average prep, within 6 min, slow orders, average ticket |

## Data model

Star schema with five tables. Each ticket is one order with one main drink and an optional pastry add-on.

| Table | Rows | Columns | Role |
| --- | --- | --- | --- |
| Tickets | 26,400 | 13 | fact, one row per ticket |
| Dates | 365 | 7 | calendar |
| Menu | 14 | 5 | drinks and prices |
| Stores | 3 | 3 | branches |
| Hours | 16 | 4 | hour and daypart |

Relationships (one to many, filter flows from the dimension to `Tickets`):

```
Dates[DayKey]    (1) -> (*) Tickets[DayKey]
Menu[ItemKey]    (1) -> (*) Tickets[ItemKey]
Stores[StoreKey] (1) -> (*) Tickets[StoreKey]
Hours[HourKey]   (1) -> (*) Tickets[HourKey]
```

Sort orders: `Dates[Month]` by `MonthNo`, `Dates[Weekday]` by `DayNo`, `Hours[Daypart]` by `PartNo`.

## Measures and full-year results

| Measure | DAX | 2025 |
| --- | --- | --- |
| Orders | `COUNTROWS('Tickets')` | 26,400 |
| Drinks | `SUM('Tickets'[Cups])` | 37,626 |
| Sales | `SUM('Tickets'[SaleAmount])` | 4,057,590 EGP |
| Food cost | `SUM('Tickets'[CostAmount])` | 1,600,036 EGP |
| Gross profit | `[Sales] - [Food cost]` | 2,457,554 EGP |
| Gross margin | `DIVIDE([Gross profit], [Sales])` | 60.6% |
| Avg ticket | `DIVIDE([Sales], [Orders])` | 153.7 EGP |
| Pastries | `SUM('Tickets'[Pastry])` | 7,784 |
| Pastry rate | `DIVIDE([Pastries], [Orders])` | 29.5% |
| Drinks per order | `DIVIDE([Drinks], [Orders])` | 1.43 |
| Fast orders | `SUM('Tickets'[WithinSix])` | 18,905 |
| Within 6 min | `DIVIDE([Fast orders], [Orders])` | 71.6% |
| Avg prep | `AVERAGE('Tickets'[PrepMinutes])` | 5.40 min |
| Slow orders | `[Orders] - [Fast orders]` | 7,495 |
| Profit per order | `DIVIDE([Gross profit], [Orders])` | 93.1 EGP |

## Files

| File | What it is |
| --- | --- |
| `CedarCup.pbix` | the report, data embedded, opens straight in Power BI Desktop |
| `CedarCup.xlsx` | the five tables as Excel tables |
| `Model.txt` | page notes, relationships, sort orders and every measure with its result |
| `CedarCup-Preview.pdf` | static three-page preview of the report |
| `Start-Here-AR.txt` | the Arabic note that shipped with the files |
| `design/` | the three page designs as SVG |
| `preview/` | the three pages as PNG |

## Open it

1. Install Power BI Desktop (free, Windows).
2. Open `CedarCup.pbix`. The data is inside the file, so nothing else is needed.
3. Use the slicers at the top of each page, or click a bar or slice to cross-filter.

## Rebuild it from the Excel file

1. Get Data > Excel workbook > `CedarCup.xlsx`, and load all five tables.
2. Create the four relationships listed above.
3. Set the three sort orders.
4. Paste the measures from `Model.txt` into a new measure table.

## About the data

The business is fictional and every row is simulated for 2025. Amounts are in Egyptian pounds (EGP). Gross profit deducts ingredients and packaging. A ticket counts as fast service when it is prepared within six minutes.
