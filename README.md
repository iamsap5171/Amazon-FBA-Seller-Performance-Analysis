# Amazon FBA Seller Performance Analytics

An end-to-end data analytics project simulating the role of an analyst supporting an Amazon FBA (Fulfillment by Amazon) seller — covering data modeling, DAX-driven analysis, and an interactive Power BI dashboard.

![Dashboard snapshot](dashboard_snapshot.png)

## Problem Statement

Amazon FBA sellers manage multiple products at once, each generating data across sales, advertising (PPC), and inventory. Without a way to bring this data together, sellers often struggle to answer basic but important questions: which products are actually profitable, whether ad spend is being used efficiently, and whether they're at risk of running out of stock.

This project builds a small analytics system to answer exactly those questions, using a realistic 90-day dataset across 10 products.

**Objectives:**
- Identify which products generate the most profit, and which are underperforming
- Evaluate advertising (PPC) efficiency — ad spend versus the revenue it generates
- Track inventory levels to flag products at risk of stockouts or overstocking
- Present findings in a clear, interactive Power BI dashboard

Full problem statement: [`Problem_Statement.docx`](./Problem_Statement.docx)

## About the data

The dataset is synthetic — generated with Python (via Claude AI) rather than sourced from a real seller, since real Seller Central data isn't publicly available. It was deliberately built to behave like real data: each product has its own popularity level, natural day-to-day variance, a weekend sales boost, and an inventory simulation with realistic reorder-point logic (stock drains with sales, then automatically restocks when it drops below a 15-day supply threshold).

Because the data was generated programmatically, it required minimal cleaning — a handful of standard checks (missing values, duplicates, impossible negative values, referential integrity between tables) were still run and passed cleanly, which is documented below. This is a deliberate contrast to the author's other two portfolio projects, which use real-world datasets and involved substantially more hands-on data cleaning.

## Data model

The dataset follows a star schema — one dimension table at the center, connected to three fact tables via `SKU`:

| Table | Type | Contents |
|---|---|---|
| `dim_products` | Dimension | 10 products and their SKUs |
| `fact_sales` | Fact | Daily sales — units sold, price, revenue (90 days) |
| `fact_ads` | Fact | Daily PPC activity — impressions, clicks, ad spend, ad sales (90 days) |
| `fact_inventory` | Fact | Daily stock levels — units in stock, units inbound, days of supply (90 days) |

Full column-level documentation is in [`data_dictionary.xlsx`](./data_dictionary.xlsx).

**Data validation performed:** no missing values, no duplicate rows, no negative/impossible values, correct row counts (10 + 900 × 3), and full SKU referential integrity across all fact tables.

## Dashboard

Built in Power BI, organized into four sections:

**1. Revenue Overview** — total revenue, 90-day revenue trend, revenue by product

**2. Profitability** — units sold by product, a price-vs-volume scatter plot, and Top Performer / Needs Attention KPIs (via DAX)

**3. Ad Performance** — Ad Spend vs Ad Sales combo chart, overall ACOS (Advertising Cost of Sales), CTR trend over time

**4. Inventory Health** — days of supply by product, a product slicer paired with a stock-level trend line (visibly showing the restock sawtooth pattern), and a count of products below the reorder threshold

## Key insights

- **Bluetooth Earbuds** is the clear top revenue performer, but its ad spend-to-sales ratio is comparatively weaker than the account average — worth a closer look for the seller
- Overall **ACOS sits at 21.86%**, a healthy figure (generally, under 30% is considered efficient ad spend)
- As of the latest date in the dataset, **zero products** are below the 15-day reorder threshold — the simulated restock logic is successfully keeping all products adequately stocked
- Price alone doesn't cleanly predict sales volume across the 10 products — the scatter plot shows a fairly scattered relationship, suggesting other factors (demand, necessity, competition) play a larger role

## Challenges and debugging

A few real issues came up during the build — documented here rather than glossed over, since working through them was as much a part of the project as the final dashboard:

**Inactive relationship bug.** Early on, `fact_sales` and `dim_products` shared two matching columns (`SKU` and `Product Name`), which caused Power BI to silently create two relationships between them and keep only one active. After removing the redundant `Product Name` column from `fact_sales` via Power Query (to keep the fact table clean, per proper star-schema design), the remaining SKU-based relationship was left inactive rather than auto-promoted — meaning every product row was returning the same ungrouped grand total instead of its own value. Diagnosed by cross-checking the aggregated numbers directly in SQL (MySQL Workbench) against the Power BI table output, which confirmed the underlying data was correct and isolated the fault to the data model. Fixed by manually setting the SKU relationship to active in Model view.

**Blank vs. zero in DAX.** A `Products Below Threshold` measure — built with `COUNTROWS(FILTER(...))` to count how many products had fewer than 15 days of supply remaining — returned a blank card instead of a number. After isolating the issue with progressively simpler test measures, the fix was switching to a `SUMX` + `IF` pattern, which evaluates each product individually and sums 1s and 0s rather than relying on a `FILTER`/`COUNTROWS` combination that can silently return blank instead of a true zero. The correct result turned out to be a legitimate **0** — every product was adequately stocked on the most recent date — a good reminder that a blank result and a zero result mean very different things, and are worth confirming rather than assuming.

## Tech stack

- **Python** (pandas, numpy) — synthetic data generation
- **MySQL** — data verification and validation queries
- **Power BI** — data modeling (star schema), DAX measures, dashboard design
- **Power Query** — data cleaning within Power BI

## Project structure

```
SellerLens-FBA-Analytics/
│
├── Amazon FBA Sales Analysis.pbix     # Main Power BI dashboard file
├── Problem_Statement.docx             # Project problem statement
├── data_dictionary.xlsx               # Full schema documentation
├── dashboard_snapshot.png             # Dashboard preview image
│
├── data/
│   ├── dim_products.csv
│   ├── fact_sales.csv
│   ├── fact_ads.csv
│   └── fact_inventory.csv
│
└── assets/
    ├── amazon_logo.png
    └── color_palette.docx
```

## Credits

This project was built by Saptarshi Mallik as part of an ongoing data analytics portfolio, with the synthetic dataset, Python data-generation scripts, and step-by-step project guidance provided by Claude (Anthropic).
