# Brazilian Marketplace Intelligence

**End-to-end e-commerce analytics on the Olist marketplace dataset: Python → PostgreSQL → SQL → Power BI.**

I analysed 112,650 order items across nine relational tables to answer five business questions: how the marketplace sells, who buys again, which categories carry revenue, where deliveries fail, and what late delivery does to customer satisfaction.

![Executive Overview](dashboard/screenshots/executive_overview.png)

## Headline Findings

| Area | Finding |
|---|---|
| **Revenue** | R$13.59M item-price revenue across 112,650 order items; average order value of R$137.75 |
| **Repeat purchasing** | Only **3.05%** of customers with item-linked orders bought more than once |
| **Delivery** | **8.11%** of delivered orders arrived late; the Northeast's late rate (**14.33%**) is about twice the South's (**7.05%**) |
| **Satisfaction** | Late orders averaged a review score of **2.57** versus **4.29** for on-time or early orders |

## Business Questions

1. How are sales, revenue and average order value trending?
2. How often do customers come back and buy again?
3. Which product categories drive revenue, and how concentrated is it?
4. How reliable is delivery, and how does it differ by region?
5. How do delivery delays relate to customer review scores?

## Findings and Recommended Actions

The recommendations below are hypotheses that follow from the data. They would need testing before anyone acts on them, and the review-score link is an association, not proven causation.

| # | Finding | What it suggests |
|---|---|---|
| 1 | Only 3.05% of customers bought again, so the marketplace is overwhelmingly one-time buyers | Test post-purchase re-engagement (follow-up offers, timing of review and repeat-purchase prompts) and track repeat-purchase rate as a KPI |
| 2 | Northeast late-delivery rate is 14.33% vs 7.05% in the South | Review seller-to-customer routes and carrier performance for the Northeast, and set more realistic delivery estimates there |
| 3 | Late orders score about 1.7 points lower on reviews (2.57 vs 4.29) | Treat delivery time as a satisfaction lever, for example with proactive updates on orders at risk of being late |
| 4 | The top five categories make up 39.74% of category revenue | Protect supply and service quality in leading categories, and check whether mid-tier categories have room to grow |
| 5 | Freight (R$2.25M) is roughly 16.6% of item-price revenue (R$13.59M) | Look at freight-to-revenue by category (shown on the dashboard) to find categories where shipping cost may suppress demand |

## Dashboard

A four-page Power BI dashboard summarises the analysis. The screenshots below show each page, and the `.pbix` file is in [`dashboard/`](dashboard/). Opening it requires Power BI Desktop.

### 1. Executive Overview
Revenue, orders, average order value, freight, and monthly sales trends.

![Executive Overview](dashboard/screenshots/executive_overview.png)

### 2. Sales & Customer Analytics
Sales patterns, order frequency, and repeat-customer activity.

![Sales & Customer Analytics](dashboard/screenshots/sales_customer_analytics.png)

### 3. Product & Category Performance
Category revenue, sales contribution, pricing, and freight-to-revenue ratios.

![Product & Category Performance](dashboard/screenshots/product_category_performance.png)

### 4. Delivery & Customer Experience
Late-delivery patterns, regional differences, and how delays relate to review scores.

![Delivery & Customer Experience](dashboard/screenshots/delivery_customer_experience.png)

## Metric Definitions

<!-- VERIFY these definitions against your SQL before publishing. -->

| Metric | Definition |
|---|---|
| Item-price revenue | Sum of item prices across order items, excluding freight |
| Average order value (AOV) | Item-price revenue divided by number of orders |
| Repeat customer | A customer with item-linked orders who placed more than one order |
| Late delivery | A delivered order whose delivery date was after its estimated delivery date |
| Category revenue share | A category's item-price revenue as a share of total category revenue |

## Tech Stack

| Tool | Purpose |
|---|---|
| Python (Pandas, NumPy) | Dataset auditing, cleaning and loading |
| Matplotlib & Seaborn | Exploratory visualisation in the audit notebook |
| PostgreSQL | Relational storage and analytical querying |
| SQL | Business analysis: joins, CTEs, aggregations, window functions |
| Power BI | Dashboard and reporting layer |

## Workflow

1. **Acquire** the raw Olist dataset from Kaggle.
2. **Audit** dimensions, data types, missing values, duplicates, and key relationships.
3. **Clean** and validate the tables, including checking for invalid timestamp sequences.
4. **Load** the cleaned tables into PostgreSQL.
5. **Analyse** with SQL across sales, customers, products, delivery, geography, sellers, and reviews.
6. **Visualise** the results in Power BI.
7. **Interpret** the results into findings and recommended actions (see above).

## SQL Analysis

Nine scripts in [`sql/`](sql/) cover the schema and the analysis, using aggregations, joins, common table expressions (CTEs), window functions, date calculations, and conditional logic.

| Script | What it covers |
|---|---|
| `01_create_tables.sql` | Relational schema for the nine tables |
| `02_sales_analysis.sql` | Revenue, average order value, freight, monthly sales and growth trends |
| `03_customer_analysis.sql` | Purchase frequency, repeat purchases, and customer activity |
| `04_product_analysis.sql` | Category performance, revenue contribution, pricing, and product trends |
| `05_delivery_analysis.sql` | Delivery times, late deliveries, delay severity, and operational performance |
| `06_geographic_analysis.sql` | Geographic coverage, regional performance, and estimated seller-to-customer distances |
| `07_seller_analysis.sql` | Seller performance and delivery-related patterns |
| `08_review_analysis.sql` | Review scores and their relationship with delivery performance |
| `09_product_review_analysis.sql` | Category-level satisfaction and review patterns |

## Dataset

This project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle: anonymised commercial transactions from a Brazilian online marketplace, 2016–2018.

| Table | Description |
|---|---|
| Customers | Customer identifiers and location details |
| Orders | Order status and purchase/delivery timestamps |
| Order Items | Products purchased, sellers, prices, and freight |
| Products | Product attributes and categories |
| Sellers | Seller identifiers and location details |
| Payments | Payment methods, installments, and values |
| Reviews | Review scores and written feedback |
| Geolocation | ZIP-code-level coordinates |
| Category Translation | Portuguese-to-English category mapping |

The raw files are not included because of their size. The nine cleaned CSVs needed to load the database are in `data/processed/`. Please check the dataset's licence terms on Kaggle before reusing the data.

## Repository Structure

```text
brazilian-marketplace-intelligence/
├── dashboard/
│   ├── Brazilian_Marketplace_Intelligence.pbix
│   └── screenshots/              # one image per dashboard page
├── data/
│   ├── raw/                      # original Olist files (not tracked; download from Kaggle)
│   └── processed/                # nine cleaned CSVs used for loading
├── notebooks/
│   └── 01_dataset_audit.ipynb    # audit and cleaning workflow
├── sql/                          # 01_create_tables.sql … 09_product_review_analysis.sql
├── src/
│   ├── db_connection.py          # PostgreSQL connection helper
│   └── load_data.py              # loads processed CSVs into PostgreSQL
├── .env.example                  # database configuration template
├── requirements.txt
└── README.md
```

## Reproduce It

**Prerequisites:** Python 3, a local PostgreSQL server, and Power BI Desktop (only to open the dashboard).

```bash
# 1. Clone and enter the project
git clone https://github.com/SomanMasood/brazilian-marketplace-intelligence.git
cd brazilian-marketplace-intelligence

# 2. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # Windows (PowerShell)
# source .venv/bin/activate         # Linux / macOS

# 3. Install dependencies
pip install -r requirements.txt
```

**4. Create the database** named `marketplace_intel` in PostgreSQL.

**5. Configure credentials.** Copy `.env.example` to `.env` and update it:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=marketplace_intel
DB_USER=postgres
DB_PASSWORD=your_local_password
```

**6. Create the tables** by running `sql/01_create_tables.sql` in PostgreSQL or a database client.

**7. Load the data** from the project root:

```bash
python -m src.load_data
```

**8. Run the analysis** scripts `02` to `09` in `sql/`, then open the `.pbix` file in `dashboard/`.

To reproduce the cleaning step, download the original files from Kaggle into `data/raw/` and run `notebooks/01_dataset_audit.ipynb`.

## Limitations

- **Historical data:** the dataset covers 2016–2018 and may not reflect current e-commerce behaviour.
- **Incomplete final month:** September 2018 is incomplete, so its low figures are not a real decline.
- **Revenue is not profit:** item-price revenue ignores operating costs.
- **Estimated distances:** seller-to-customer distances use ZIP-code coordinates and straight-line calculations, not road distances.
- **Association, not causation:** the link between late delivery and low review scores is observational. Other factors, such as product quality, may also affect scores.
- **Repeat purchasing is measured on a narrow base:** the 3.05% figure covers customers with item-linked orders only, and it describes repeat buying, not long-term retention.

## Future Improvements

- Predictive models for delivery delays and repeat-purchase likelihood.
- NLP on review text for deeper sentiment analysis.
- Customer segmentation to identify distinct buying behaviours.
- Time-series forecasting of sales and order demand.
- A published dashboard link so findings can be explored without Power BI Desktop.

## Author

**Soman Masood**, Data Analytics · SQL · Python · Power BI

[LinkedIn](https://www.linkedin.com/in/soman-masood-11634130b/) · [GitHub](https://github.com/SomanMasood) · ms.somanmasood@gmail.com

## Acknowledgements

Data: [Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) via Kaggle.
