# Olist E-Commerce Analytics | End-to-End Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20%2F%20TMDL-F2C811?style=flat&logo=powerbi&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Data%20Source-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-blue?style=flat)
![Data Modeling](https://img.shields.io/badge/Architecture-Star%20Schema-2E8B57?style=flat)

An end-to-end Business Intelligence solution analyzing **99K+ orders** and **R$15.84M** in revenue across the **Brazilian E-Commerce Public Dataset by Olist (2016–2018)**. Built with **SQL Server**, **Power Query**, a normalized **Star Schema**, and custom **DAX** measures, and version-controlled using the modern **Power BI Project (PBIP / TMDL)** format.

> **Quick Preview:** Don't have Power BI Desktop installed? View the full 5-page dashboard directly in [`olist_project.pdf`](./olist_project.pdf).

---

## Executive Summary & Key Business Insights

| Metric | Value | Business Context |
| :--- | :---: | :--- |
| **Total Revenue** | **R$15.84M** | R$15,843,553.24 across 99K total orders |
| **YoY Revenue Growth (Jan–Aug '18)** | **+139.4%** | Like-for-like comparison (R$8.64M vs. R$3.61M in Jan–Aug '17) |
| **Average Order Value (AOV)** | **R$160.58** | Driven by high-ticket categories & installment financing |
| **Delivery Rate** | **97.0%** | 96,478 delivered orders with a 12.50-day average transit time |
| **Late Delivery Rate** | **6.8%** | Major driver of negative customer ratings |
| **Repeat Customer Rate** | **3.1%** | ~3K repeat buyers out of 96.1K unique customers |
| **Credit Card Payment Share** | **78.3%** | Avg. 2.85 installments; higher ticket orders rely on 8–10x plans |

### Key Analytical Takeaways
* **Delivery Punctuality Drives Customer Satisfaction:** Average review score drops sharply from **4.3** for *On-Time* deliveries to **2.3** for *Late* deliveries and **1.8** for *Not Delivered* orders—confirming logistics reliability as the #1 lever for retention and brand perception.
* **Severe Geographic Concentration & Logistics Bottlenecks:** **São Paulo (SP)** dominates both demand (**40,501** delivered orders, **8.70** avg. delivery days, **4.5%** late rate) and supply (**1,849** sellers—~60% of the marketplace—generating **R$10.24M** or **64.6%** of total revenue). In contrast, major markets like **Rio de Janeiro (RJ)** suffer a **12.1%** late delivery rate (15.24 avg. days, 3.87 review score), and cities like **Salvador** and **Porto Alegre** experience the slowest transit times among 1K+ order cities.
* **High-Volume vs. High-Ticket Category Dynamics:** While *Health & Beauty*, *Watches & Gifts*, and *Bed Bath Table* lead total revenue, decoupling AOV analysis from revenue rank surfaces high-value, lower-volume segments—led by *Computers* (**>R$1,250 AOV**), *Small Appliances*, and *Agro Industry & Commerce*.
* **Retention Opportunity:** With **96.1K** unique customers and only a **3.1%** repeat purchase rate, Olist operates predominantly as a single-purchase acquisition engine with significant untapped LTV potential.
* **Installment-Driven Purchasing Behavior:** **78.34%** of payment volume (**R$12.5M**) flows through Credit Cards, followed by Boleto (**17.92%**, **R$2.9M**) and Vouchers (**2.37%**, **R$0.4M**). Average payment value rises substantially at higher installment counts (peaking at 8–10 installments).

---

## Dashboard Pages Overview

The report consists of **5 interactive pages** designed with a consistent color palette, unified Brazilian Real (`R$`) formatting, and cross-filtering tooltips:

1. **Overview & Sales**
   * High-level executive KPIs (Total Revenue, Total Orders, Avg Review Score, Repeat Customer Rate) with a dynamic date range slicer (`9/4/2016` – `10/17/2018`).
   * Monthly Revenue Trend and **Top 10 Categories by Revenue**.
2. **Logistics & Customer Experience**
   * Operational KPIs: Delivered Orders (`96K`), Avg Delivery Days (`12.50`), Late Delivery Rate (`6.8%`), Avg Freight Value (`R$19.99`), and Freight-to-Price Ratio (`16.6%`).
   * Review score impact by delivery status (*On Time* vs. *Late* vs. *Not Delivered*), state-level logistics performance table, and **Slowest Major Cities (1K+ Delivered Orders)**.
3. **Payments & Growth**
   * Financial & growth KPIs: AOV (`R$160.58`), Revenue YTD (`R$8.64M`), Like-for-Like YoY Growth (`139.4%`), Avg Payment Installment (`2.85`), and Credit Card Share (`78.3%`).
   * Payment method breakdown (Donut), Orders & Avg Payment Value by Installments (Combo Chart), and a year-over-year **Sales by Time** matrix.
4. **Customers & Product Performance**
   * Customer KPIs: Total Customers (`96.1K`), Repeat Customers (`3K`), Repeat Rate (`3.1%`), and Delivery Rate (`97.0%`).
   * **Month-over-Month (MoM) Revenue Growth** (highlighting the Nov 2017 Black Friday surge), **Top 10 Categories by AOV**, and **Top 10 States by Total Revenue** (with hover tooltips for customer count and repeat rate).
5. **Sellers & Product Deep Dive**
   * Marketplace supply KPIs: Total Sellers (`3.1K` / `3,095`), Total Products (`33K`), Avg Revenue per Seller (`R$5.12K`), and Avg Product Price (`R$120.65`).
   * **Product Volume & Average Price by Category** (Top 10 by product count, highlighting *Watches & Gifts* as the highest-priced top-volume category) and **Seller Performance by Location** (state-to-city drill-down).

<!--
## Dashboard Preview

> Add your exported PNG screenshots into an `images/` folder and uncomment this section to display them directly on GitHub:

| Page 1: Overview & Sales | Page 2: Logistics & Customer Experience |
| :---: | :---: |
| ![Overview & Sales](./images/page1_overview.png) | ![Logistics & CX](./images/page2_logistics.png) |

| Page 3: Payments & Growth | Page 4: Customers & Product Performance |
| :---: | :---: |
| ![Payments & Growth](./images/page3_payments.png) | ![Customers & Products](./images/page4_customers.png) |

| Page 5: Sellers & Product Deep Dive | Star Schema Data Model |
| :---: | :---: |
| ![Sellers & Products](./images/page5_sellers.png) | ![Data Model](./images/data_model.png) |
-->

---

## Data Architecture & Engineering Highlights

### 1. Tech Stack
* **Database:** Microsoft SQL Server (raw relational tables ingestion & storage)
* **ETL / Transformation:** Power Query (M)
* **Data Modeling & Analytics:** Power BI Desktop, DAX, Star Schema
* **Version Control:** Power BI Project (`.pbip`) + TMDL (Tabular Model Definition Language) + Git / GitHub

### 2. Star Schema Design
The semantic model separates transactional facts from descriptive dimensions and centralizes all calculations in a dedicated measure table:
* **Fact Tables:** `Fact_Orders`, `Fact_OrderItems`, `Fact_Payments`, `Fact_Reviews`
* **Dimension Tables:** `Dim_Date`, `Dim_Products`, `Dim_Customers`, `Dim_Sellers`
* **Measure Table:** `_Measures`

### 3. Analytical & Data Quality Challenges Solved
* **Accurate Like-for-Like YoY Growth (`139.4%`):** Because the Olist dataset ends in August 2018 (with only minimal residual records afterward), a naive annual comparison against full-year 2017 (`R$7.14M`) severely understates growth. Custom DAX Time Intelligence aligns `Revenue YTD` (`R$8.64M`) against the exact prior-year comparable window (`R$3.61M`, Jan–Aug 2017).
* **True AOV Granularity & High-Ticket Discovery:** Resolved filter-context distortion in Average Order Value (`R$160.58`) and decoupled the *Top 10 Categories by AOV* visual from revenue-rank filtering so high-value, lower-volume categories (e.g., *Computers*) are properly surfaced rather than masked by high-volume leaders.
* **Data Hygiene & Visual Precision:** Eliminated `(Blank)` category artifacts, removed noisy partial-month cliffs from trend comparisons, standardized currency formatting (`R$`) across all visuals, and implemented PBIP `.gitignore` rules to keep cache/local settings out of version control.

---

## Repository Structure

```text
Olist_Project/
├── olist_project_pbip.pbip           # Power BI Project entry file
├── olist_project_pbip.Report/        # Report layout, pages & visual definitions (JSON)
├── olist_project_pbip.SemanticModel/ # Semantic model, relationships & DAX measures (TMDL)
├── olist_project.pdf                 # Full 5-page exported dashboard PDF
├── .gitignore                        # Excludes Power BI cache & local settings
└── README.md                         # Project documentation
```

---

## How to Use

1. **View Immediately (No Setup Required):** Open [`olist_project.pdf`](./olist_project.pdf) directly in GitHub to review all 5 pages of the dashboard.
2. **Explore in Power BI Desktop:**
   * Clone this repository:
     ```bash
     git clone [https://github.com/sinabsr/Olist_Project.git](https://github.com/sinabsr/Olist_Project.git)
     ```
   * Open `olist_project_pbip.pbip` using **Power BI Desktop** (ensure *Power BI Project (.pbip) save option* and *TMDL* preview features are enabled if using an older version).
   * *Note on Data Refresh:* The semantic model connects to a local **SQL Server** instance hosting the Olist dataset. To inspect the model, DAX measures (`.tmdl` files inside `olist_project_pbip.SemanticModel/`), and visuals, no refresh is needed; to run a live refresh, point the data source parameter to your local SQL Server database containing the [Olist Kaggle Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

---

## Author

**Sina Basiri**  
Industrial Engineering Student @ K. N. Toosi University of Technology (KNTU) | Data & BI Analyst  
* **GitHub:** [@sinabsr](https://github.com/sinabsr)
* **LinkedIn:** www.linkedin.com/in/sina-basiri
