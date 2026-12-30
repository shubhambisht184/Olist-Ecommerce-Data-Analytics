# Olist E-Commerce | Sales, Customer Retention & Delivery Analytics

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Project Overview

An end-to-end Data Analytics and Business Intelligence project based on the Brazilian Olist E-Commerce dataset.

This project analyzes approximately 100,000 orders to identify revenue growth opportunities, customer purchasing patterns, retention challenges, product performance, regional sales trends and delivery efficiency.

Using Microsoft Excel, Python, PostgreSQL and Power BI, raw transactional data is transformed into meaningful business insights, interactive dashboards and actionable strategic recommendations.

The primary objective is to support sustainable revenue growth, improve customer retention and enhance the overall customer experience.

---

## Executive Summary

| Key Performance Indicator | Result |
|---|---:|
| Total Product Revenue | R$13.22 Million |
| Delivered Orders | 96K |
| Unique Customers | 93K |
| Average Order Value | R$137.04 |
| Revenue per Customer | R$141.62 |
| Repeat Purchase Rate | 3.00% |
| Freight-to-Revenue Ratio | 16.63% |
| Voucher Order Rate | 3.81% |
| Late Delivery Rate | 6.77% |
| Average Review Score | 4.16 / 5 |

### Major Findings

- Monthly revenue grew nearly 9x during 2017 before stabilizing in 2018.
- Approximately 97% of customers purchased only once during the observed period.
- High-value one-time buyers contributed approximately 71% of total product revenue.
- The top three states generated approximately 63% of revenue.
- The top five product categories contributed approximately 40% of revenue.
- Customer satisfaction declined substantially as delivery delays increased.
- Freight represented 16.63% of total product revenue.

---

## Business Problem

Despite strong historical revenue growth, Olist faces several challenges related to customer retention, revenue concentration, freight costs and delivery reliability.

This project addresses the following business questions:

1. What are the major drivers of revenue growth?
2. Why is the repeat purchase rate so low?
3. Which product categories and regions generate the most revenue?
4. Which customer segments should be prioritized for retention?
5. How are delivery delays associated with customer satisfaction?
6. How do freight costs and voucher usage relate to order value?
7. What strategies could support sustainable business growth?

---

## Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Excel | Preliminary data inspection and exploration |
| Python | Data cleaning, preprocessing and exploratory data analysis |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical analysis |
| Matplotlib | Analytical visualizations |
| Seaborn | Statistical visualization |
| PostgreSQL | Relational database management and SQL analysis |
| Power BI | Data modeling, DAX and interactive dashboards |
| Jupyter Notebook | Python development and analytical documentation |
| GitHub | Version control and project documentation |

---

## Dataset Overview

The project uses the Brazilian E-Commerce Public Dataset provided by Olist.

The dataset contains historical information about orders, customers, products, sellers, payments, reviews, geographical locations and delivery performance.

| Dataset | Records |
|---|---:|
| Customers | 99,441 |
| Orders | 99,441 |
| Order Items | 112,650 |
| Order Payments | 103,886 |
| Order Reviews | 99,224 |
| Products | 32,951 |
| Sellers | 3,095 |
| Geolocation | 1,000,163 |
| Product Category Translation | 71 |

**Dataset Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**Main Analysis Period:** January 2017 – August 2018

**Industry:** E-Commerce and Retail

---

## End-to-End Project Workflow

```mermaid
flowchart TD
    A[Raw E-Commerce Datasets] --> B[Excel - Data Inspection]
    B --> C[Python - Data Cleaning]
    C --> D[Data Validation and Transformation]
    D --> E[PostgreSQL - Database Creation]
    E --> F[SQL - Business Analysis]
    F --> G[Python - Exploratory Data Analysis]
    G --> H[RFM Customer Segmentation]
    H --> I[Power BI - Data Modeling and DAX]
    I --> J[Interactive Dashboards]
    J --> K[Business Insights]
    K --> L[Strategic Recommendations]
```

---

## Project Methodology

### Phase 1 — Microsoft Excel

- Preliminary dataset inspection.
- Understanding dataset structures.
- Identifying potential data quality issues.
- Exploring basic business patterns.

### Phase 2 — Python: Data Cleaning & Validation

- Imported and inspected all nine datasets.
- Identified missing values and duplicate records.
- Examined data types and dataset dimensions.
- Standardized column names and categorical values.
- Converted timestamp columns into datetime format.
- Investigated missing delivery dates based on order status.
- Investigated missing product categories and dimensions.
- Examined geographical inconsistencies and outliers.
- Validated relationships between multiple datasets.
- Preserved meaningful missing values to avoid introducing misleading information.

### Phase 3 — PostgreSQL: Database & Business Analysis

- Organized relational datasets.
- Created database tables and analytical views.
- Joined multiple datasets for business analysis.
- Calculated key performance indicators.
- Analyzed monthly revenue and order trends.
- Evaluated product and regional performance.
- Analyzed customer retention and purchasing behavior.
- Developed RFM customer segmentation.
- Prepared analytical data for visualization.

### Phase 4 — Python: Exploratory Data Analysis

- Monthly revenue trend analysis.
- Average order value analysis.
- Month-over-month growth analysis.
- Product category performance.
- Regional sales and freight analysis.
- Customer purchasing behavior.
- RFM customer segmentation.
- Delivery performance and customer satisfaction.

### Phase 5 — Power BI: Business Intelligence

- Connected analytical data to Power BI.
- Developed a relational data model.
- Created DAX measures and business KPIs.
- Designed interactive visualizations.
- Implemented year, state and category filters.
- Developed two business intelligence dashboard pages.

---

## Power BI Dashboards

Two interactive dashboards were developed to communicate business performance, customer behavior and operational efficiency.

### Dashboard 1 — Revenue & Growth Overview

![Revenue and Growth Dashboard](./Screenshot%202026-12-30%20201735.png)

#### Dashboard Features

- Total product revenue.
- Total delivered orders.
- Average order value.
- Freight percentage of revenue.
- Voucher order percentage.
- Monthly revenue trends.
- Average order value trends.
- State-wise revenue contribution.
- Product category performance.
- Interactive year, state and category filters.

#### Business Insights

- Total product revenue reached R$13.22 million.
- Monthly revenue grew nearly ninefold during 2017.
- Revenue growth stabilized during 2018.
- Average order value remained relatively stable.
- São Paulo, Rio de Janeiro and Minas Gerais contributed approximately 63% of revenue.
- The top five product categories generated approximately 40% of revenue.

---

### Dashboard 2 — Customer & Delivery Experience

![Customer and Delivery Experience Dashboard](./Screenshot%202026-12-30%20201820.png)

#### Dashboard Features

- Total unique customers.
- Repeat purchase rate.
- Revenue per customer.
- Late delivery rate.
- Average customer review score.
- RFM customer segmentation.
- Customer review scores by delivery delay.
- State-wise operational performance.
- Interactive filtering.

#### Business Insights

- Approximately 93,000 unique customers.
- Only 3% of customers made repeat purchases.
- High-value one-time buyers generated approximately 71% of revenue.
- The late delivery rate was 6.77%.
- The average customer review score was 4.16 out of 5.
- Longer delivery delays were associated with significantly lower customer ratings.

---

## Exploratory Data Analysis & Business Insights

### 1. Monthly Revenue Growth Analysis

![Monthly Revenue Growth](./Screenshot%202026-12-30%20201941.png)

#### Key Findings

- Monthly revenue increased from approximately R$112K in January 2017 to R$988K in November 2017.
- Revenue grew nearly ninefold during this period.
- Monthly revenue remained between approximately R$839K and R$978K during 2018.
- The strongest monthly revenue was observed in November 2017.

#### Business Recommendation

Focus on customer retention, repeat purchases and larger order values to support sustainable revenue growth.

---

### 2. Average Order Value & Month-over-Month Growth

![Average Order Value and Monthly Growth](./Screenshot%202026-12-30%20202004.png)

#### Key Findings

- Average order value remained between approximately R$124 and R$149.
- Overall average order value was R$137.04.
- Monthly revenue growth closely followed changes in order volume.
- Revenue growth was primarily driven by more orders rather than larger baskets.
- Freight represented approximately 16.63% of product revenue.

#### Business Recommendation

Introduce product bundles, cross-selling strategies and carefully tested free-shipping thresholds to encourage larger purchases.

---

### 3. Product Category Performance

![Product Category Performance](./Screenshot%202026-12-30%20202153.png)

#### Top Revenue-Generating Categories

| Product Category | Revenue | Revenue Share |
|---|---:|---:|
| Health & Beauty | R$1.23M | 9.3% |
| Watches & Gifts | R$1.17M | 8.8% |
| Bed, Bath & Table | R$1.02M | 7.7% |
| Sports & Leisure | R$0.95M | 7.2% |
| Computers & Accessories | R$0.89M | 6.7% |

#### Key Findings

- The top five categories contributed approximately 40% of revenue.
- The top ten categories contributed approximately 62% of revenue.
- Health and Beauty was the highest revenue-generating category.
- Revenue concentration creates dependence on a limited number of product categories.

#### Business Recommendation

Prioritize high-performing categories while improving fulfillment quality and diversifying revenue sources.

---

### 4. Regional Sales & Freight Analysis

![Regional Sales and Freight Analysis](./Screenshot%202026-12-30%20202224.png)

#### Key Regional Performance

| State | Revenue Share | Average Freight |
|---|---:|---:|
| São Paulo (SP) | 38.3% | R$17 |
| Rio de Janeiro (RJ) | 13.3% | R$24 |
| Minas Gerais (MG) | 11.7% | R$23 |
| Rio Grande do Sul (RS) | 5.5% | R$25 |
| Paraná (PR) | 5.0% | R$23 |
| Santa Catarina (SC) | 3.8% | R$25 |
| Bahia (BA) | 3.7% | R$30 |

#### Key Findings

- São Paulo, Rio de Janeiro and Minas Gerais generated approximately 63% of total product revenue.
- São Paulo was the largest revenue-generating market.
- Freight costs varied significantly across states.
- Bahia had considerably higher average freight than São Paulo.

#### Business Recommendation

Optimize regional logistics, improve carrier performance and explore opportunities to expand into less concentrated markets.

---

### 5. RFM Customer Segmentation

![RFM Customer Segmentation](./Screenshot%202026-12-30%20202300.png)

RFM analysis was used to understand customer purchasing behavior and identify valuable customer segments.

RFM stands for:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How often a customer made purchases.
- **Monetary:** How much a customer spent.

#### Customer Segmentation Results

| Customer Segment | Customer Share | Revenue Share |
|---|---:|---:|
| Dormant High-Spenders | 22.2% | 41.9% |
| High-Value Recent Buyers | 15.6% | 29.3% |
| Hibernating / Lost Customers | 36.0% | 14.2% |
| Recent One-Time Buyers | 23.2% | 9.1% |
| At-Risk Repeat Customers | 1.7% | 3.0% |
| Champions / Loyal Repeat | 1.3% | 2.5% |

#### Key Findings

- Approximately 97% of customers purchased only once during the observed period.
- Repeat customers represented approximately 3% of the customer base.
- Repeat buyers contributed approximately 5.5% of revenue.
- Dormant high-spenders and recent high-value buyers generated approximately 71% of product revenue.

#### Customer Retention Strategy

| Customer Segment | Recommended Strategy |
|---|---|
| Dormant High-Spenders | Personalized win-back campaigns |
| High-Value Recent Buyers | Second-purchase incentives |
| Hibernating Customers | Low-cost reactivation campaigns |
| Recent One-Time Buyers | Personalized product recommendations |
| At-Risk Repeat Customers | Retention and engagement campaigns |
| Champions / Loyal Repeat | Loyalty benefits and priority service |

---

### 6. Delivery Performance & Customer Satisfaction

![Delivery Performance and Customer Satisfaction](./Screenshot%202026-12-30%20202326.png)

#### Average Review Score by Delivery Performance

| Delivery Performance | Average Review Score |
|---|---:|
| Early Delivery — More Than 7 Days | 4.32 |
| On Time / Up to 7 Days Early | 4.20 |
| 1–3 Days Late | 3.77 |
| 4–7 Days Late | 2.32 |
| 8–14 Days Late | 1.75 |
| More Than 14 Days Late | 1.71 |

#### Key Findings

- Customer satisfaction was highest for early and on-time deliveries.
- Review scores declined as delivery delays increased.
- Orders delivered more than 14 days late received an average review score of approximately 1.71.
- Delivery reliability is an important factor associated with customer experience.

#### Business Recommendation

Improve estimated delivery dates, monitor carrier performance, notify customers about expected delays and introduce proactive service recovery processes.

The table above follows the Python visualization. The Power BI dashboard uses different delivery-group results, which require reconciliation before direct comparison.

---

## Key Business Insights

| Business Area | Finding |
|---|---|
| Revenue Growth | Revenue grew nearly 9x during 2017 before stabilizing in 2018 |
| Customer Retention | Approximately 97% of customers purchased only once |
| Customer Value | High-value one-time buyers generated approximately 71% of revenue |
| Regional Concentration | Three states generated approximately 63% of revenue |
| Product Concentration | Five product categories generated approximately 40% of revenue |
| Average Order Value | Basket size remained relatively stable |
| Freight | Freight represented 16.63% of product revenue |
| Delivery Performance | Longer delays were associated with lower customer ratings |
| Customer Satisfaction | Overall average review score was 4.16 out of 5 |

---

## Strategic Business Recommendations

### 1. Improve Customer Retention

- Introduce personalized second-purchase campaigns.
- Target recent high-value customers.
- Develop win-back campaigns for dormant high-spenders.
- Test loyalty rewards for repeat customers.

### 2. Improve Delivery Reliability

- Improve estimated delivery dates.
- Monitor seller and carrier performance.
- Proactively communicate expected delivery delays.
- Prioritize regions with high late delivery rates.

### 3. Increase Average Order Value

- Introduce product bundles.
- Implement cross-selling and upselling strategies.
- Test minimum order values for free shipping.
- Recommend complementary products.

### 4. Optimize Freight Costs

- Review regional shipping costs.
- Evaluate carrier performance.
- Explore shipment consolidation.
- Test regional shipping incentives.

### 5. Improve Voucher Strategy

- Test minimum basket requirements.
- Introduce targeted second-purchase incentives.
- Measure incremental revenue from voucher campaigns.
- Evaluate promotion effectiveness using control groups.

### 6. Reduce Revenue Concentration

- Expand into underrepresented regions.
- Diversify product category performance.
- Improve fulfillment quality in low-rated categories.
- Monitor regional and category-level business performance.

---

## Proposed Business Targets

| KPI | Current Performance | Proposed Target |
|---|---:|---:|
| Repeat Purchase Rate | 3.00% | 5.00% |
| Average Order Value | R$137.04 | R$150.00 |
| Late Delivery Rate | 6.77% | Below 5% |
| Freight-to-Revenue Ratio | 16.63% | Below 15% |
| Average Review Score | 4.16 | 4.30 |

These targets are proposed business objectives, not achieved results or guaranteed forecasts.

---

## KPI Definitions

| KPI | Calculation |
|---|---|
| Total Revenue | Sum of delivered product prices |
| Total Orders | Distinct count of delivered order IDs |
| Unique Customers | Distinct count of customer unique IDs |
| Average Order Value | Product Revenue / Delivered Orders |
| Revenue per Customer | Product Revenue / Unique Customers |
| Repeat Purchase Rate | Repeat Customers / Unique Customers × 100 |
| Freight Percentage | Total Freight / Product Revenue × 100 |
| Voucher Order Rate | Orders Using Vouchers / Eligible Orders × 100 |
| Late Delivery Rate | Late Delivered Orders / Eligible Delivered Orders × 100 |
| Average Review Score | Average of eligible customer review scores |

Revenue and average order value exclude freight. Monetary values are expressed in Brazilian reais (BRL). Original visualization screenshots use the dollar symbol as a display format.

---

## Repository Structure

```text
Olist-Ecommerce-Data-Analytics/
│
├── Analysis.ipynb
├── DataBase_Creations.ipynb
├── E_commerce_DB.sql
├── Excel_Analysis.xlsx
├── Revenue & Customer Behavior.pbix
├── Olist_Final_Report_With_Dashboards.pdf
│
├── data/
│   ├── olist_customers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   └── product_category_name_translation.csv
│
├── Screenshot 2026-12-30 201735.png
├── Screenshot 2026-12-30 201820.png
├── Screenshot 2026-12-30 201941.png
├── Screenshot 2026-12-30 202004.png
├── Screenshot 2026-12-30 202153.png
├── Screenshot 2026-12-30 202224.png
├── Screenshot 2026-12-30 202300.png
├── Screenshot 2026-12-30 202326.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Project Report

The complete project report includes:

- Executive summary.
- Business objectives.
- Data analysis methodology.
- Key performance indicators.
- Exploratory data analysis.
- Power BI dashboards.
- Customer segmentation.
- Business insights.
- Strategic recommendations.

[View Complete Project Report (PDF)](Olist_Final_Report_With_Dashboards.pdf)

---

## How to Run the Project

### Prerequisites

- Microsoft Excel
- Python
- Jupyter Notebook
- PostgreSQL
- pgAdmin
- Power BI Desktop

### Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy sqlalchemy psycopg2-binary jupyter
```

### Execution Steps

1. Clone or download the repository.
2. Download the original Olist dataset.
3. Inspect the datasets using Microsoft Excel.
4. Configure the PostgreSQL database.
5. Execute the database creation notebook.
6. Execute the SQL analysis script.
7. Run the Python analysis notebook.
8. Open the Power BI dashboard file.
9. Configure the PostgreSQL connection.
10. Refresh the dashboard and explore the results.

Database credentials should be configured locally and must not be committed to GitHub.

---

## Project Limitations

- The analysis is based on historical transactional data.
- Customers classified as one-time buyers may have purchased again outside the observation period.
- Customer acquisition costs and product costs are unavailable.
- Actual profit margins cannot be calculated from the available data.
- Historical revenue per customer is not equivalent to predicted customer lifetime value.
- Voucher usage does not necessarily represent a promotional discount.
- Observed relationships do not establish causation.
- Proposed business targets require further testing.
- Delivery-delay calculations should be standardized across Python and Power BI.

---

## Skills Demonstrated

### Technical Skills

- Microsoft Excel
- Python Programming
- Pandas and NumPy
- Data Cleaning
- Data Preprocessing
- Data Validation
- Exploratory Data Analysis
- PostgreSQL
- SQL Queries
- Common Table Expressions
- Window Functions
- Data Modeling
- Power BI
- DAX
- Dashboard Development
- Data Visualization

### Analytical & Business Skills

- Business Intelligence
- KPI Development
- Customer Segmentation
- RFM Analysis
- Customer Retention Analysis
- Revenue Analysis
- Trend Analysis
- Business Problem Solving
- Data Storytelling
- Strategic Recommendations

---

## Future Enhancements

- Customer cohort retention analysis.
- Predictive customer lifetime value modeling.
- Customer churn prediction.
- Sales forecasting.
- Delivery delay prediction.
- Automated data pipelines.
- Advanced profitability analysis when cost data becomes available.
- Automated dashboard refresh.

---

## Conclusion

This project demonstrates the complete Data Analytics lifecycle, from raw data inspection and cleaning to relational database management, exploratory data analysis, interactive dashboard development and strategic business recommendations.

The findings indicate that customer retention, delivery reliability, larger basket sizes and freight optimization represent important opportunities for sustainable e-commerce growth.

By combining Microsoft Excel, Python, PostgreSQL and Power BI, this project demonstrates how raw transactional data can be transformed into actionable business intelligence.

---

## Author

**Shubham Bisht**

B.Tech — Computer Science & Engineering (Data Science)

Aspiring Data Analyst

**Technical Skills:** Microsoft Excel | Python | SQL | PostgreSQL | Power BI | Data Analytics

[GitHub Profile](https://github.com/shubhambisht184)

---

If you find this project useful, consider giving this repository a star.


