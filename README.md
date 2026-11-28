# Brazilian Marketplace Intelligence

**End-to-end e-commerce analytics on the Olist marketplace dataset: Python → PostgreSQL → SQL → Power BI.**

I analysed 112,650 order items across nine relational tables to answer five business questions: how the marketplace performs, whether customers come back, which product categories drive revenue, where delivery falls short, and how late delivery relates to customer satisfaction.

![Executive Overview](dashboard/screenshots/executive_overview.png)

## Headline Findings

| Area | Finding |
|---|---|
| **Revenue** | R$13.59M item-price revenue across 112,650 order items; average order value (AOV) of R$137.75 |
| **Repeat purchasing** | Only **3.05%** of customers with item-linked orders made more than one purchase |
| **Category concentration** | The top five product categories contributed **39.74%** of category revenue |
| **Delivery** | **8.11%** of delivered orders arrived late; the Northeast's late-delivery rate (**14.33%**) was about twice the South's (**7.05%**) |
| **Customer satisfaction** | Late orders averaged a review score of **2.57**, compared with **4.29** for on-time or early orders |
| **Freight** | R$2.25M in freight value, about **16.6%** of item-price revenue |

## Business Questions

1. How are sales, revenue, and average order value performing over time?
2. How often do customers return and buy again?
3. Which product categories contribute most to revenue, and how concentrated is it?
4. How reliable are deliveries, and how does performance vary by region?
5. How are delivery delays associated with customer review scores?

## Findings and Recommended Actions

These recommendations are hypotheses that follow from the analysis. They would need testing before anyone acts on them. The link between delivery performance and review scores is an association, not proof of causation.

| # | Finding | Potential action |
|---|---|---|
| 1 | Only 3.05% of customers with item-linked orders bought more than once | Test post-purchase engagement, such as follow-up offers and repeat-purchase prompts, and track repeat-purchase rate as a KPI |
| 2 | Northeast late-delivery rate is 14.33% vs 7.05% in the South | Investigate seller-to-customer routes and carrier performance in the Northeast, and review whether delivery estimates should vary by region |
| 3 | Late orders score about 1.7 points lower on reviews than on-time or early orders | Explore proactive communication for orders at risk of delay, and monitor whether better delivery experiences go with better reviews |
| 4 | The top five categories account for 39.74% of category revenue | Watch inventory and service quality in leading categories, and look for growth in others |
| 5 | Freight is about 16.6% of item-price revenue | Compare freight-to-revenue ratios across categories to find where shipping is a large share of item revenue, and check the implications for pricing and demand |

## Power BI Dashboard

A four-page Power BI dashboard presents the findings. The screenshots below preview each page, and the report file is in [`dashboard/`](dashboard/). Opening the `.pbix` requires Power BI Desktop.

### 1. Executive Overview
Revenue, order volume, average order value, freight value, and monthly sales trends.

![Executive Overview](dashboard/screenshots/executive_overview.png)

### 2. Sales & Customer Analytics
Sales patterns, purchase frequency, customer activity, and repeat purchasing.

![Sales & Customer Analytics](dashboard/screenshots/sales_customer_analytics.png)

### 3. Product & Category Performance
Category revenue, revenue contribution, pricing, and freight-to-revenue ratios.

![Product & Category Performance](dashboard/screenshots/product_category_performance.png)

### 4. Delivery & Customer Experience
Late-delivery patterns, regional differences, and the relationship between delays and review scores.

![Delivery & Customer Experience](dashboard/screenshots/delivery_customer_experience.png)

## Metric Definitions

<!-- VERIFY every definition below against your SQL before publishing. -->

| Metric | Definition |
|---|---|
| Item-price revenue | Sum of item prices across order items, excluding freight |
| Average order value (AOV) | Item-price revenue divided by the number of distinct orders containing order items |
| Repeat customer | A customer with item-linked orders who placed more than one distinct order |
| Repeat-customer share | Repeat customers divided by all customers with item-linked orders |
| Late delivery | A delivered order whose actual delivery date was later than its estimated delivery date |
| Late-delivery rate | Late delivered orders divided by all delivered orders |
| Category revenue share | A category's item-price revenue divided by total item-price revenue across categories |
| Freight-to-revenue ratio | Freight value divided by item-price revenue |

## Technology Stack

| Technology | Purpose |
|---|---|
| **Python** | Dataset auditing, cleaning, validation, and loading |
| **Pandas & NumPy** | Data manipulation and numerical operations |
| **Matplotlib & Seaborn** | Exploratory visualisation in the audit notebook |
| **Jupyter Notebook** | Dataset audit and preparation workflow |
| **PostgreSQL** | Relational data storage |
| **Psycopg** | Python-to-PostgreSQL connection (`src/db_connection.py`) |
| **SQL** | Analysis using joins, CTEs, aggregations, window functions, and date calculations |
| **Power BI** | Dashboard and reporting layer |

## Project Workflow

1. **Acquire:** obtained the Olist dataset from Kaggle.
2. **Audit:** examined table dimensions, data types, missing values, duplicates, and key relationships.
3. **Prepare:** cleaned and validated the tables, including checks for invalid timestamp sequences.
4. **Load:** loaded the prepared tables into PostgreSQL with Python.
5. **Analyse:** used SQL across sales, customers, products, delivery, geography, sellers, and reviews.
6. **Visualise:** built a four-page Power BI dashboard.
7. **Interpret:** turned the results into findings and potential business actions.

## SQL Analysis

Nine scripts in [`sql/`](sql/) cover the schema and the analysis, using joins, aggregations, common table expressions (CTEs), window functions, conditional logic, and date calculations.

| Script | Analysis |
|---|---|
| `01_create_tables.sql` | Relational schema for the nine dataset tables |
| `02_sales_analysis.sql` | Revenue, average order value, freight, monthly sales, and growth trends |
| `03_customer_analysis.sql` | Purchase frequency, repeat purchases, and customer activity |
| `04_product_analysis.sql` | Category performance, revenue contribution, pricing, and product trends |
| `05_delivery_analysis.sql` | Delivery times, late deliveries, delay severity, and operational performance |
| `06_geographic_analysis.sql` | Geographic coverage, regional performance, and estimated seller-to-customer distances |
| `07_seller_analysis.sql` | Seller performance and delivery-related patterns |
| `08_review_analysis.sql` | Review scores and their relationship with delivery performance |
| `09_product_review_analysis.sql` | Category-level customer satisfaction and review patterns |

## Dataset

This project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle: anonymised transactions from a Brazilian online marketplace, covering 2016–2018.

| Table | Description |
|---|---|
| Customers | Customer identifiers and location details |
| Orders | Order status and purchase/delivery timestamps |
| Order Items | Products purchased, sellers, item prices, and freight values |
| Products | Product attributes and categories |
| Sellers | Seller identifiers and location details |
| Payments | Payment methods, installments, and values |
| Reviews | Review scores and written feedback |
| Geolocation | ZIP-code-level coordinates |
| Category Translation | Portuguese-to-English category mapping |

The original raw files are not included. The nine prepared CSV files used to load the database are in `data/processed/`.

**Licence and attribution:** The original dataset was released by Olist under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The files in `data/processed/` are my cleaned and transformed versions of that data (audited, cleaned, and prepared for database loading) and are shared under the same licence. They may be used for non-commercial purposes only, with attribution to Olist and indication of changes.

## Repository Structure

```text
brazilian-marketplace-intelligence/
│
├── dashboard/
│   ├── Brazilian_Marketplace_Intelligence.pbix
│   └── screenshots/
│       ├── executive_overview.png
│       ├── sales_customer_analytics.png
│       ├── product_category_performance.png
│       └── delivery_customer_experience.png
│
├── data/
│   ├── raw/                      # original Olist files (not tracked)
│   └── processed/                # nine prepared CSVs used for loading
│
├── notebooks/
│   └── 01_dataset_audit.ipynb    # audit and preparation workflow
│
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_sales_analysis.sql
│   ├── 03_customer_analysis.sql
│   ├── 04_product_analysis.sql
│   ├── 05_delivery_analysis.sql
│   ├── 06_geographic_analysis.sql
│   ├── 07_seller_analysis.sql
│   ├── 08_review_analysis.sql
│   └── 09_product_review_analysis.sql
│
├── src/
│   ├── __init__.py
│   ├── db_connection.py          # PostgreSQL connection (Psycopg)
│   └── load_data.py              # loads prepared CSVs into PostgreSQL
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Reproducing the Project

**Prerequisites:** Python 3, PostgreSQL, Git, and Power BI Desktop (only to open the dashboard).

### 1. Clone the repository

```bash
git clone https://github.com/SomanMasood/brazilian-marketplace-intelligence.git
cd brazilian-marketplace-intelligence
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create the PostgreSQL database

```sql
CREATE DATABASE marketplace_intel;
```

### 5. Configure database credentials

Copy `.env.example` to `.env` in the project root and update it for your local PostgreSQL setup:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=marketplace_intel
DB_USER=postgres
DB_PASSWORD=your_local_password
```

Never commit your `.env` file or share your credentials.

### 6. Create the tables

```bash
psql -h 127.0.0.1 -U postgres -d marketplace_intel -f sql/01_create_tables.sql
```

You can also run `sql/01_create_tables.sql` from any PostgreSQL client.

### 7. Load the prepared data

From the project root:

```bash
python -m src.load_data
```

Run this once on empty tables. To reload, clear the tables first so rows aren't duplicated.

### 8. Run the SQL analysis

Run scripts `02` to `09` in `sql/` using `psql` or any PostgreSQL client.

### 9. Open the dashboard

Open `dashboard/Brazilian_Marketplace_Intelligence.pbix` in Power BI Desktop.

### Reproducing the data preparation (optional)

Download the original files from Kaggle, place them in `data/raw/`, and run `notebooks/01_dataset_audit.ipynb`.

## Limitations

- **Historical data:** the dataset covers 2016–2018 and may not reflect current e-commerce behaviour.
- **Incomplete final month:** September 2018 is incomplete, so its lower figures are not a real decline in activity.
- **Revenue is not profit:** item-price revenue excludes operating costs and is not net revenue.
- **Freight interpretation:** freight value is the amount recorded on order items. It is not the marketplace's actual shipping cost or profit impact.
- **Estimated distances:** seller-to-customer distances use ZIP-code coordinates and straight-line calculations, not road distances.
- **Association, not causation:** the link between late delivery and lower review scores is observational. Product quality and customer expectations may also affect reviews.
- **Repeat purchasing:** the 3.05% share is measured among customers with item-linked orders over a limited observation window, so it says little about long-term retention.

## Future Improvements

- **Predictive analytics:** models for delivery delays and repeat-purchase likelihood.
- **Customer segmentation:** groups based on buying behaviour and order activity.
- **Review analysis:** NLP on review text for sentiment and topic analysis.
- **Demand forecasting:** time-series models for sales and order demand.
- **Dashboard deployment:** a published dashboard link, so findings can be explored without Power BI Desktop.

## Author

**Soman Masood**: Data Analytics · SQL · Python · Power BI

[LinkedIn](https://www.linkedin.com/in/soman-masood-11634130b/) · [GitHub](https://github.com/SomanMasood)

## Acknowledgements

Data: [Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) via Kaggle, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
