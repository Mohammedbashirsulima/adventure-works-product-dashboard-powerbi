# Adventure Works Product Sales Dashboard (Power BI)

**Which products and categories drive revenue, and where does profit disappear?**

A 2-page Power BI report on Adventure Works product sales, redesigned for clarity, accessibility and mobile. It started as a course exercise ("Optimizing a dashboard", Microsoft Power BI Data Analyst course) and I rebuilt the visuals to be portfolio-ready.

## Screenshots

| Product Overview | Category Profit |
|---|---|
| ![Product Overview](images/page1-product-overview.png) | ![Category Profit](images/page2-category-profit.png) |

**Mobile layouts**

| Product Overview | Category Profit |
|---|---|
| ![Mobile: Product Overview](images/mobile-product-overview.png) | ![Mobile: Category Profit](images/mobile-category-profit.png) |

## Key findings

| KPI | Value |
|---|---|
| Units sold | 6,560 |
| Revenue | $3.51M |
| Profit | $45.81K |
| Revenue growth | 20.73% |
| Profit margin | about 1.3% |

- Revenue is concentrated in **Bikes: about 83% of revenue**, yet the category shows a **loss of about $10K**, while **Components earned about $47K**.
- The **five best-selling products are all Mountain bikes**.
- The **top 10 products bring in about 28%** of revenue.
- Overall margin is thin (about 1.3%), so profit, not revenue, is the metric to watch.

## Pages

**1. Product Overview**
KPI cards (Units Sold, Revenue, Profit, Revenue Growth), units sold by product color, and the top 5 products by sales.

**2. Category Profit**
Top 10 products table, Total Sales by Category, Profit by Category (negative profit in red), and the top 10 subcategories by sales.

## What I improved on the exercise file

| Before | After |
|---|---|
| Five unrelated colors on one chart | One navy palette, with red only for negative profit |
| Donut with 9 slices and a legend that did not match the colors | Sorted bar chart |
| Dual-axis combo chart | Two simple charts: Total Sales and Profit by Category |
| Table and 30+ bar chart with scroll bars | Top N filters (top 10) |
| No navigation | Page navigator on both pages |
| Low-contrast card colors | Darker card colors for readable white text |
| No accessibility settings | Alt text on every visual, consistent titles, reading order |
| No mobile layout | Phone layouts for both pages |

## Data model

Tables: `Products`, `Sales`, `Region`, `Salesperson`.
Measures: `Revenue`, `Profit`, `Revenue YoY %`, `Profit Margin %`.

## Limitations

- The exercise also asks for publishing to the Power BI Service, creating a "Product Sales" dashboard and pinning tiles. I did not do those steps because they need a work or school Power BI Service account.
- The data is Adventure Works sample data from the course exercise.

## How to open

1. Download `Adventure-Works-Product-Dashboard.pbix`.
2. Open it in Power BI Desktop (free).
3. Use the page navigator at the bottom left.

## Repository contents

```
├── Adventure-Works-Product-Dashboard.pbix
├── README.md
└── images/
    ├── page1-product-overview.png
    ├── page2-category-profit.png
    ├── mobile-product-overview.png
    └── mobile-category-profit.png
```

## Tools

Power BI Desktop, DAX

## Author

**Mohamed Bashier**, entry-level Data Analyst
LinkedIn: https://www.linkedin.com/in/mohamedbashirh-dabi
