
# Fashion Sales Dashboard PowerBI

A Power BI project for exploring fashion sales performance, product categories, revenue patterns, and customer buying trends. The report is intended to help fashion stores, boutiques, and online clothing sellers identify which fashion products are selling best and where sales can be improved.

Business problem

Fashion businesses need a clear view of sales performance and the factors that affect it: product category, price, quantity, and time. This dashboard brings those indicators together to help stakeholders ask:

- How do sales vary by fashion category like T-Shirts, Dresses, Jeans, Shirts?
- Which fashion products are giving highest revenue?
- How do sales differ across months / seasons / festivals?
- Where should shops focus offers and stock?

The report is descriptive: it summarizes the supplied dataset and does not claim that any particular product causes sales success.

Repository structure

.
├── http://README.md
├── Fashion Sales http://Dashboard.pbix
├── http://dashboard.png
└── fashion_sales_data.csv
![Fashion Sales Dashboard](dashboard.png.png)

![Dashboard](dashboard.png)

| File | Description |
| :--- | :--- |
| Fashion Sales Dashboard.pbix | Power BI report file |
| dashboard.png | Dashboard screenshot |
| fashion_sales_data.csv | Dataset used |

The dataset is modeled as a single sales-level table; there are no table relationships to maintain.

Technical architecture and workflow

CSV
  ↓
Power BI Desktop / Power Query (extract, transform)
  ↓
Single fashion sales-level model table
  ↓
DAX aggregations and report visuals
  ↓
Fashion sales overview dashboard

1. **Extract:** Load `fashion_sales_data.csv` into Power BI.
2. **Transform:** In Power Query, review column types, ensure price and quantity are numeric, inspect blanks, and confirm order ID is unique.
3. **Model:** Create DAX measures for total sales, quantity and average price.
4. **Visualize:** Build KPI cards, bar charts, donut charts and filters for fashion category and time.

DAX measures

The PBIX contains the report visuals. These measures reproduce the key dashboard metrics; create them in Power BI if they are not already present. They assume the table is named `Sales` and that `price` contains product price.

Total Sales = SUM ( Sales[price] )

Total Quantity = SUM ( Sales[quantity] )

Average Price = AVERAGE ( Sales[price] )

Total Orders = DISTINCTCOUNT ( Sales[order_id] )

Key analytical findings

Calculated from the checked-in CSV:

- **Total Sales:** Sum of Price is **21K** in the dashboard.
- **Category:** Few fashion categories are driving most of the revenue, other categories are contributing very low share.
- **Product:** Top-selling fashion products have much higher sales than slow-moving products.
- **Trend:** Fashion sales are not equal in all periods - seasonal / festival variation is clearly visible.
- **Price:** Higher price does not always mean higher total sales - quantity also matters in fashion.

How to view

1. Download `Fashion Sales Dashboard.pbix`
2. Open in Power BI Desktop
3. Click Refresh to see data

Future enhancements

- Add month-wise and year-wise fashion sales trend with comparison to previous period.
- Create a top 10 fashion products and bottom 10 products view for stock planning.
- Add customer-wise / size-wise / colour-wise analysis if data is available.
- Add scheduled weekly or monthly sales reports, with email notifications where the organization's Power BI licensing and service setup allow.
- Add data-quality checks and documented measures to support trend analysis and maintainability.

Author

**Bontha Poojitha** — Data Analytics Trainee, Anudip Foundation

