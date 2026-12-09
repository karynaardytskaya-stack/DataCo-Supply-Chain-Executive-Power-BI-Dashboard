# DataCo Supply Chain Analytics — Power BI Dashboard

An end-to-end, 3-page Power BI report analyzing financial performance, global logistics delays, and fraud risk across **66K orders** (**$33.05M** net revenue) for a sports-goods retailer.

**Tools:** Power BI Desktop, Power Query (M), DAX, Star Schema modeling

**Dataset:** [DataCo Smart Supply Chain for Big Data Analysis (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)

---

## Business Questions Answered
* How is the business performing financially (revenue, profit, margin, top categories and products)?
* Where and why do deliveries fail to meet the SLA?
* Who are the customers, and where is the fraud risk concentrated?

---

## Dashboard Pages & Key Insights

### 1. Executive Summary
![Executive Summary](images/page1_executive_summary.png)
* **$33.05M** net revenue, **$3.97M** profit (~12% margin), **66K** orders, **54.82%** late delivery rate.
* *Fishing* ($6.2M) and *Cleats* ($4.0M) lead category revenue; top SKUs maintain a consistent ~11–12.4% profit margin.
* Monthly revenue reached **$1.03M** (+3.07% MoM), while monthly orders and late orders declined.

### 2. Logistics & Geography
![Logistics & Geography](images/page2_logistics_geography.png)
* Major SLA gap in **Second Class** (3.99 actual vs. 2.00 scheduled days) and **First Class** (2.00 vs. 1.00). Standard Class meets its schedule (4.00 vs. 4.00).
* *Europe* (19K orders) and *Pacific Asia* (18K orders) generate the highest volume, while *Central Africa* (57.55%) and *East Africa* (56.77%) have the highest late-delivery rates.
* A **Shipping Mode** slicer filters the entire page.

### 3. Customers & Fraud Risk
![Customers & Fraud Risk](images/page3_customers_risk.png)
* **21K** unique customers, AOV **$502.74**, led by the *Consumer* segment (51.9%).
* **100% of Suspected Fraud orders (~1K)** were paid via **`TRANSFER`** (`0` fraud cases across *Debit*, *Payment*, and *Cash*).
* **Recommendation:** adding 2FA verification for `TRANSFER` payments would reduce fraud exposure without slowing other channels.

---

## Data Model
![Data Model](images/data_model.png)

* **Fact table `Orders`:** order metrics, shipping durations, delivery and order status, payment type.
* **Dimensions (`Geography`, `Date`, `Customers`, `Products`):** split from the raw flat file in Power Query; one-to-many, single-direction relationships.
* **Date role-playing:** active relationship on order date, inactive relationship on shipping date.
* **`Measure Table`:** all DAX measures in one place.
* **`SLA Improvement Target`:** What-If parameter for scenario analysis.

---

## Key DAX Measures

### Core KPIs
```dax
Total Net Revenue =
SUM ( 'Orders'[Order Item Total] )

Total Profit =
SUM ( 'Orders'[Order Profit Per Order] )

Profit Margin % =
DIVIDE ( [Total Profit], [Total Net Revenue], 0 )

Total Orders =
DISTINCTCOUNT ( 'Orders'[Order Id] )

Average Order Value =
DIVIDE ( [Total Net Revenue], [Total Orders], 0 )

Unique Customers =
DISTINCTCOUNT ( 'Customers'[Customer Id] )
```

### Logistics
```dax
Late Orders =
CALCULATE ( [Total Orders], 'Orders'[Late_delivery_risk] = 1 )

Late Delivery Rate % =
DIVIDE ( [Late Orders], [Total Orders], 0 )

Avg Shipping Days (Real) =
AVERAGE ( 'Orders'[Days for shipping (real)] )

Avg Shipping Days (Scheduled) =
AVERAGE ( 'Orders'[Days for shipment (scheduled)] )

Avg Shipping Delay (Days) =
AVERAGEX (
    'Orders',
    'Orders'[Days for shipping (real)] - 'Orders'[Days for shipment (scheduled)]
)
```

### Fraud
```dax
Fraud Orders =
CALCULATE ( [Total Orders], 'Orders'[Order Status] = "SUSPECTED_FRAUD" )
```

### Time Intelligence
```dax
Previous Month Revenue =
CALCULATE ( [Total Net Revenue], PREVIOUSMONTH ( 'Date'[order date (DateOrders)] ) )

Previous Month Orders =
CALCULATE ( [Total Orders], PREVIOUSMONTH ( 'Date'[order date (DateOrders)] ) )

Previous Month Late Orders =
CALCULATE ( [Late Orders], PREVIOUSMONTH ( 'Date'[order date (DateOrders)] ) )

MoM Revenue % =
DIVIDE ( [Total Net Revenue] - [Previous Month Revenue], [Previous Month Revenue], 0 )
```

> The model also contains additional helper measures (e.g. `90-day Rolling Profit`, `% of All Orders`, `Average Revenue per Customer`, `Average Retail Price`). The full set is available in the `.pbix` file.

---

## Features
* Custom navigation sidebar with page buttons
* Cross-filtering rules (*Edit interactions*) and conditional formatting
* KPI cards with month-over-month comparison
* Shipping Mode slicer with button navigation

## Repository Structure
```
├── DataCo_Supply_Chain_Dashboard.pbix   # Interactive Power BI report
├── DataCo_Supply_Chain_Report.pdf       # Static PDF export of all 3 pages
├── README.md
└── images/
    ├── data_model.png
    ├── page1_executive_summary.png
    ├── page2_logistics_geography.png
    └── page3_customers_risk.png
```

