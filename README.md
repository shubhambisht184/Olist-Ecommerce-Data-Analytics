
# Olist E-Commerce | Sales & Customer Behavior Analytics

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## 1. Project Overview

This end-to-end Data Analytics project analyzes the Brazilian Olist E-Commerce dataset to uncover business insights related to revenue growth, customer purchasing behavior, customer retention, product performance, payment patterns and delivery experience.

The project leverages Microsoft Excel, Python, PostgreSQL and Power BI to transform raw transactional data into meaningful business insights, interactive dashboards and actionable recommendations.

The primary objective is to identify opportunities for sustainable revenue growth, improved customer retention and enhanced operational efficiency.

---

## 2. Business Problem

Despite significant revenue growth, Olist faces challenges related to low repeat purchase rates, revenue concentration, shipping costs and delivery delays.

This project addresses the following business questions:

- What are the major drivers of revenue growth?
- Why do most customers purchase only once?
- Which product categories and regions contribute the most revenue?
- Which customer segments should be prioritized for retention?
- How are delivery delays associated with customer satisfaction?
- How do freight costs and voucher usage relate to order value?

---

## 3. Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Excel | Preliminary data inspection and exploration |
| Python | Data cleaning, preprocessing, EDA and statistical analysis |
| Pandas & NumPy | Data manipulation and transformation |
| Matplotlib & Seaborn | Data visualization |
| SciPy | Statistical analysis and hypothesis testing |
| PostgreSQL | Database management, SQL queries and analytical views |
| Power BI | Data modeling, DAX measures and interactive dashboards |
| Jupyter Notebook | Analysis and documentation |
| GitHub | Project documentation and version control |

---

## 4. Dataset Overview

The project uses the publicly available Brazilian E-Commerce dataset provided by Olist.

The dataset contains historical transactional information, including customer details, orders, products, sellers, payments, reviews and geographical information.

| Dataset | Records |
|---|---:|
| Customers | 99,441 |
| Orders | 99,441 |
| Order Items | 112,650 |
| Payments | 103,886 |
| Reviews | 99,224 |
| Products | 32,951 |
| Sellers | 3,095 |
| Geolocation | 1,000,163 |
| Product Category Translation | 71 |

**Dataset Source:**  
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## 5. End-to-End Project Workflow

```mermaid
flowchart TD
    A[Raw E-Commerce Datasets] --> B[Excel - Data Inspection]
    B --> C[Python - Data Cleaning and Validation]
    C --> D[PostgreSQL - Database Creation]
    D --> E[SQL - Business Analysis]
    E --> F[Python - EDA and Statistical Analysis]
    F --> G[Power BI - Data Modeling and DAX]
    G --> H[Interactive Dashboards]
    H --> I[Business Insights]
    I --> J[Strategic Recommendations]
```

---

## 6. Data Cleaning & Preprocessing

Data cleaning and validation were performed to improve data quality, consistency and reliability before analysis.

Key activities included:

- Inspecting dataset dimensions and data types.
- Identifying missing values and duplicate records.
- Standardizing column names and categorical values.
- Converting timestamp columns into appropriate datetime formats.
- Investigating missing delivery dates based on order status.
- Handling missing product category information.
- Investigating geographical inconsistencies and outliers.
- Validating relationships between interconnected datasets.
- Preserving meaningful missing values to avoid introducing misleading information.

---

## 7. PostgreSQL Database & SQL Analysis

PostgreSQL was used to organize relational datasets and support business analysis.

Key analytical activities included:

- Database and table creation.
- Joining multiple relational datasets.
- Creating reusable analytical views.
- Calculating business performance indicators.
- Monthly revenue and order trend analysis.
- Product category performance analysis.
- Regional revenue contribution.
- Payment and freight analysis.
- Customer retention analysis.
- RFM customer segmentation.

SQL techniques include joins, aggregations, subqueries, common table expressions, window functions and analytical views.

---

## 8. Exploratory Data Analysis

Python was used to explore business performance and identify meaningful patterns across multiple dimensions.

### Revenue & Growth Analysis

- Monthly revenue trends
- Monthly order volume
- Average order value
- Product category contribution
- Regional sales performance

### Customer Behavior Analysis

- Unique customer identification
- Repeat purchase behavior
- Revenue per customer
- Customer spending patterns
- Customer revenue concentration

### Operational Analysis

- Delivery performance
- Late delivery rates
- Customer review scores
- Freight-to-revenue ratio
- Payment and voucher usage

---

## 9. Key Performance Indicators

| Business Metric | Value |
|---|---:|
| Total Product Revenue | R$13.22M |
| Delivered Orders | 96,478 |
| Unique Customers | 93,358 |
| Average Order Value | R$137.04 |
| Revenue per Customer | R$141.62 |
| Repeat Purchase Rate | 3.00% |
| Freight as % of Revenue | 16.63% |
| Voucher Order Rate | 3.81% |
| Late Delivery Rate | 6.77% |
| Average Review Score | 4.16 / 5 |

Revenue and average order value are based on delivered product sales, excluding freight. Monetary values are expressed in Brazilian reais (BRL).

---

## 10. Power BI Dashboards

The project includes two interactive Power BI dashboard pages designed to communicate business performance and support data-driven decision-making.

### Dashboard 1 — Revenue & Growth Overview

![Revenue and Growth Dashboard](dashboards/Revenue_Growth.png)

**Key Features:**

- Total revenue and delivered orders
- Average order value
- Freight percentage of revenue
- Voucher order percentage
- Monthly revenue growth
- Monthly average order value trends
- State-wise revenue contribution
- Product category performance
- Interactive year, state and category filters

### Dashboard 2 — Customer & Delivery Experience

![Customer and Delivery Dashboard](dashboards/Customer_Experience.png)

**Key Features:**

- Total unique customers
- Repeat purchase rate
- Revenue per customer
- Late delivery rate
- Average customer review score
- RFM customer segmentation
- Review scores by delivery delay
- State-wise operational performance
- Interactive filtering

---

## 11. RFM Customer Segmentation

RFM analysis was performed to understand customer purchasing behavior and identify high-value customer groups.

RFM stands for:

- **Recency:** How recently a customer purchased.
- **Frequency:** How often a customer purchased.
- **Monetary:** How much a customer spent.

| Customer Segment | Revenue Contribution |
|---|---:|
| Dormant High-Spenders | 42.0% |
| High-Value Recent Buyers | 29.3% |
| Hibernating / Lost Customers | 14.2% |
| Recent One-Time Buyers | 9.1% |
| At-Risk Repeat Customers | 3.0% |
| Champions / Loyal Customers | 2.5% |

The analysis identifies high-value one-time buyers as an important opportunity for customer retention and repeat revenue growth.

Percentages are rounded independently.

---

## 12. Key Business Insights

### Revenue Growth

Monthly revenue grew approximately ninefold during 2017 before stabilizing in 2018. Average order value remained relatively stable, indicating that growth was primarily driven by increasing order volume.

### Low Customer Retention

Approximately 97% of customers purchased only once during the observed period. The repeat purchase rate of 3% highlights a significant customer retention opportunity.

### Revenue Concentration

São Paulo, Rio de Janeiro and Minas Gerais contributed approximately 63% of product revenue, while the top five product categories generated approximately 40% of revenue.

### High-Value Customer Opportunity

Dormant high-spenders and recent high-value one-time buyers together contributed approximately 71% of product revenue, making them important targets for retention campaigns.

### Delivery & Customer Satisfaction

On-time or early deliveries received an average review score of 4.29, compared with 3.29 for orders delivered one to three days late.

This indicates a strong relationship between delivery reliability and customer satisfaction.

### Freight & Payment Economics

Freight represented 16.63% of product revenue. Regional shipping differences and voucher-related purchasing patterns highlight opportunities to improve order economics.

---

## 13. Business Recommendations

| Business Area | Recommended Action |
|---|---|
| Customer Retention | Introduce personalized second-purchase campaigns |
| High-Value Customers | Develop targeted win-back campaigns |
| Delivery Performance | Improve delivery estimates and carrier reliability |
| Revenue Growth | Encourage larger baskets through product bundles |
| Freight Optimization | Review regional shipping costs and carrier performance |
| Voucher Strategy | Test minimum order values and targeted incentives |
| Customer Satisfaction | Improve fulfillment quality in low-rated categories |

### Proposed Business Targets

| KPI | Current | Proposed Target |
|---|---:|---:|
| Repeat Purchase Rate | 3.00% | 5.00% |
| Average Order Value | R$137.04 | R$150 |
| Late Delivery Rate | 6.77% | Below 5% |
| Freight-to-Revenue Ratio | 16.63% | Below 15% |
| Average Review Score | 4.16 | 4.30 |

These targets are proposed business objectives, not achieved results or guaranteed forecasts.

---

## 14. Repository Structure

```text
Olist-Ecommerce-Data-Analytics/
│
├── data/
│   └── data.zip
│
├── excel/
│   └── Excel_Analysis.xlsx
│
├── python/
│   └── Analysis.ipynb
│
├── postgresql/
│   ├── DataBase_Creations.ipynb
│   └── E_commerce_DB.sql
│
├── power_bi/
│   └── Revenue & Customer Behavior.pbix
│
├── dashboards/
│   ├── Revenue_Growth.png
│   └── Customer_Experience.png
│
├── report/
│   └── Olist_Final_Report_With_Dashboards.pdf
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 15. Project Report

The complete project report contains detailed business analysis, visualizations, KPI explanations, customer segmentation, Power BI dashboards and strategic recommendations.

[View Complete Project Report](report/Olist_Final_Report_With_Dashboards.pdf)

---

## 16. How to Run the Project

1. Clone or download this repository.
2. Download the original Olist dataset.
3. Install the required Python libraries.
4. Configure your local PostgreSQL database.
5. Execute the database creation notebook and SQL scripts.
6. Run the Python analysis notebook.
7. Open the Power BI `.pbix` file.
8. Update the database connection settings and refresh the dashboard.

Database credentials must be configured locally and should never be committed to the repository.

---

## 17. Project Limitations

- The analysis is based on historical transactional data.
- Customers who purchased once during the observed period may have purchased again outside the dataset's time range.
- Customer acquisition costs, product costs and profit margins are not available.
- Voucher usage does not necessarily represent a discount or promotional expense.
- Observed relationships do not establish causation.
- Proposed business targets require further testing and validation.

---

## 18. Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis
- SQL & Relational Databases
- Data Modeling
- Statistical Analysis
- Customer Segmentation
- RFM Analysis
- Business Intelligence
- DAX Calculations
- KPI Development
- Dashboard Design
- Data Storytelling
- Business Problem Solving

---

## 19. Conclusion

This project demonstrates the complete Data Analytics lifecycle, from raw data inspection and cleaning to database management, statistical analysis, interactive dashboards and business recommendations.

The findings highlight customer retention, delivery reliability and freight optimization as important opportunities for sustainable e-commerce growth.

---

## Author

**Shubham Bisht**

B.Tech — Computer Science & Engineering (Data Science)

Aspiring Data Analyst | Excel | Python | SQL | PostgreSQL | Power BI

---

If you found this project useful, consider giving the repository a star.
