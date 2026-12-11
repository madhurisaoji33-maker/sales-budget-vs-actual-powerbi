# Sales Budget vs Actual Analysis (Power BI)

A two-page Power BI dashboard that compares budgeted and actual sales revenue and explains the gap through **price, volume and product mix** variance.

> **Note:** The budget is **simulated** from list prices using category assumptions. It is not company data, so the findings show the effect of those assumptions on the sales data.

## Dashboard

![Executive Summary](images/executive_summary.png)
![Price, Volume & Mix Variance](images/price_volume_mix.png)

## Key findings

| Measure | Result |
|---|---|
| Budget revenue | ₹38.11M |
| Actual revenue | ₹35.22M |
| Revenue variance | −₹2.89M (−7.59%) |
| Achievement | 92.41% |
| Price variance | −₹0.99M |
| Pure volume variance | −₹1.02M |
| Mix variance | −₹0.89M |

- **Furniture caused 71% of the shortfall** and Home Appliances 30%. Electronics beat budget (101.7%).
- All five regions achieved 92–93% of budget, so the gap is a product issue, not a regional one.
- Only about 2.7% fewer units were sold than budgeted, but the missed units were mostly high-value furniture and appliances, which is why mix costs ₹0.89M.

## Data

- 9,840 actual order lines, Sep 2024 – Feb 2025.
- 35 products, 7 categories, 5 regions.
- Budget at product × region × month level. Actual revenue reconciles to the order-level data (₹35,215,393).

## Budget assumptions (simulated)

- **Budget price** = list price × (1 + uplift): Furniture 4%, Apparel 3%, Home Appliances 2%, Sports 2%, others 0%. Actual sales were at list price.
- **Budget quantity** scaled by a category volume factor: Furniture 1.08, Home Appliances 1.05, Toys 1.04, Sports 1.03, Apparel 1.02, Books 1.00, Electronics 0.98.

## Method

- **Price variance** = (Actual price − Budget price) × Actual quantity
- **Volume variance** = (Actual quantity − Budget quantity) × Budget price, split into:
  - **Pure volume** = (Total actual qty − Total budget qty) × Budget average price per unit
  - **Mix** = Volume variance − Pure volume

Price + pure volume + mix equals total revenue variance.

## Data model

Star schema in Power BI: `Actual_Data`, `Budget_Data`, `DimMonth`, `DimProduct`, `DimRegion`, plus a `Bridge` table for the waterfall chart.

## Files

| File | Description |
|---|---|
| `Sales_Budget_vs_Actual_Analysis.pbix` | Power BI report (open in Power BI Desktop) |
| `Sales_Data.xlsx` | Source data: budget, actual and assumptions |
| `Sales_Budget_vs_Actual_Project_Summary.pdf` | One-page project note |

## Limitations

- Simulated budget, not a real planning process.
- Every product sold at a single list price, so price variance comes only from the budget uplift.
- No cost or margin data, so revenue only. Six months of data.
- Mix is meaningful only across multiple products.

## Tools

Power BI, DAX, Excel.
