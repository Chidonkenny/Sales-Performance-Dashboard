[README.md](https://github.com/user-attachments/files/36975561/README.md)
# Sales Analysis Dashboard (Power BI)

An analysis of 2025 sales data in Power BI, covering revenue, units sold, product performance and customers. All money values are in Nigerian naira (₦).

<img width="1144" height="644" alt="Dashboard" src="https://github.com/user-attachments/assets/b2fb0143-099d-4b11-a170-12a67c2e5d9d" />

## Questions answered

1. How much revenue was generated, in total and by month and quarter?
2. Which products sell the most units, and which earn the most?
3. How many units were sold, and to how many customers?

## Tools

Power BI Desktop, Power Query and DAX.

## Data

The analysis uses the `SalesMerge` table (100 rows), which holds sales records with their exchange rates.

| Column | Description |
|---|---|
| `Cust_ID` | ID on each record |
| `Customer Name`, `Age` | Customer details |
| `Date` | Transaction date |
| `Product`, `Quantity`, `Price` | Item sold |
| `Currency`, `Exchange Rate.RateToNGN` | Currency and conversion rate |
| `Sales_with_rate` | Unit price in naira |
| `Revenue` | Price × Quantity × exchange rate |
| `Month Name`, `Quarter` | Period labels |

## DAX measures

```dax
Total Revenue (NGN) = SUM ( SalesMerge[Revenue] )

Quarterly Revenue (NGN) =
TOTALQTD ( [Total Revenue (NGN)], SalesMerge[Date].[Date] )

Monthly Revenue (NGN) =
TOTALMTD ( [Total Revenue (NGN)], SalesMerge[Date].[Date] )

Total Products Sold = SUM ( SalesMerge[Quantity] )

Monthly Products Sold =
TOTALMTD ( [Total Products Sold], SalesMerge[Date].[Date] )

Total Customers = DISTINCTCOUNT ( SalesMerge[Cust_ID] )

Top 3 Selling Products =
VAR TopProducts =
    TOPN ( 3, VALUES ( SalesMerge[Product] ),
        CALCULATE ( SUM ( SalesMerge[Quantity] ) ), DESC )
RETURN
    CONCATENATEX ( TopProducts, SalesMerge[Product], ", ",
        CALCULATE ( SUM ( SalesMerge[Quantity] ) ), DESC )

Revenue Contribution % =
DIVIDE (
    [Total Revenue (NGN)],
    CALCULATE ( [Total Revenue (NGN)], ALLSELECTED ( SalesMerge[Product] ) )
)
```

## Key findings

| Metric | Result |
|---|---|
| Total revenue | ₦24,847,950 |
| Units sold | 348 |
| Unique `Cust_ID` values | 100 |
| Top 3 by units | Smart Watch (46), Monitor (34), Tablet (32) |
| Top product by revenue | Keyboard, ₦16,496,650 (66.39%) |

| Quarter (2025) | Revenue |
|---|---|
| Q1 | ₦20,600,800 |
| Q2 | ₦1,266,100 |
| Q3 | ₦702,950 |
| Q4 | ₦2,278,100 |

February alone brought in ₦17,835,600, about 72% of the year's revenue.

## Data caveats

- Revenue is heavily concentrated in Keyboard sales and in February. These records should be verified before drawing business conclusions.
- There are 100 unique `Cust_ID` values but only 25 distinct customer names, so `Cust_ID` may identify transactions rather than people.

## Dashboard layout

- **KPI cards:** total revenue, units sold, customers, top 3 products
- **Charts:** monthly revenue trend, monthly units, quarterly revenue, revenue by product, top 3 products
- **Slicers:** product, currency, quarter

## Repository structure

```text
sales-analysis-powerbi/
├── README.md
├── data/
│   └── sales_data_sample.xlsx    # anonymised data only
├── report/
│   └── Sales.pbix
├── dax/
│   └── measures.dax
└── images/
    └── dashboard.png
```

## How to use

1. Clone or download this repository.
2. Open `report/Sales.pbix` in Power BI Desktop.
3. Use the slicers to filter by product, currency or quarter.

### Watch Here

https://github.com/user-attachments/assets/b12707b4-cbf5-41e3-a498-2eb65db28c7f

## Author

**Nnamani Chimaobi Kenneth**, Data Analyst

**Chimaobikenneth6@gmail.com**
