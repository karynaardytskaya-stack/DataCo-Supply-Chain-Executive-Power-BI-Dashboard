## DataCo Supply Chain — Executive Power BI Dashboard

An end-to-end 3-page business intelligence report analyzing financial performance, global logistics bottlenecks, and customer fraud risk across **66,000+ orders** ($33.05M net revenue).

---
## Dashboard Pages & Key Insights

### 1. Executive Summary
![Executive Summary](page1_executive_summary.png)
* Tracks **$33.05M** in Net Revenue, **$3.97M** in Profit, **66K** Total Orders, and an overall **54.82%** Late Delivery Rate.
* *Fishing* ($6.2M) and *Cleats* ($4.0M) lead revenue generation, while top-selling SKUs maintain a consistent ~11–12.4% profit margin.
* Highlights monthly revenue growth (+3.07% MoM to $1.03M) alongside order volume and late-delivery trends.

### 2. Logistics & Geography
![Logistics & Geography](page2_logistics_geography.png)
* Reveals a major SLA gap in **Second Class** (3.99 actual vs. 2.00 scheduled days) and **First Class** (2.00 actual vs. 1.00 scheduled days), driving the 54.82% overall late delivery rate.
* *Europe* (19K orders) and *Pacific Asia* (18K orders) generate the highest volume, while *Central Africa* (57.55%) and *East Africa* (56.77%) experience the highest delay rates.

### 3. Customers & Sales Channels (Fraud Risk Analysis)
![Customers & Sales Channels](page3_customers_risk.png)
* **21K** unique customers with an Average Order Value (AOV) of **$502.74**, led by the *Consumer* segment (51.9%).
* **100% of Suspected Fraud orders (~1K)** occur exclusively through **`TRANSFER`** payments (`0` fraud cases across *Debit*, *Payment*, and *Cash*). Introducing 2FA verification on `TRANSFER` transactions directly mitigates fraud exposure without slowing down other payment channels.

---

## Data Model 
![Data Model](images:data_model.png)
* **Fact Table (`Orders`):** Stores order metrics, shipping durations, delivery statuses, and payment types.
* **Dimension Tables (`Geography`, `Date`, `Customers`, `Products`):** Normalized from the raw flat dataset via Power Query with single-direction (`1:*`) filtering relationships, including active/inactive date relationships for order and shipping dates.
* **Dedicated Measure Table & What-If Parameter:** Centralizes all DAX KPIs (`Total Net Revenue`, `Late Delivery Rate %`, `Total Late Orders`, `Fraud Orders`) alongside an `SLA Improvement Target` parameter.

---

## Technical Stack & Features
* **Tools:** Power BI Desktop / Power BI Service, Power Query (M), DAX.
* **UI/UX:** Custom navigation sidebar with hover states, cross-filtering rules (`Edit interactions`), and conditional formatting.

## Repository Structure
* `DataCo_Supply_Chain_Dashboard.pbix` — Interactive Power BI report with embedded dataset.
* `DataCo_Supply_Chain_Report.pdf` — Static PDF export of all 3 dashboard pages.
* `images/` — High-resolution screenshots of report pages and the Star Schema data model.
