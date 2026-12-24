# 📊 Executive Sales, Product & Regional Analytics Dashboard (Power BI)

An end-to-end, multi-page interactive **Microsoft Power BI** business intelligence dashboard built with a custom dark-mode UI to analyze sales revenue, product profitability, inventory levels, and regional growth.

---

## 🖥️ Dashboard Pages & Preview

### 1. Executive Sales Overview
Tracks overall business health with key KPIs (**Total Sales**, **Total Profit**, **Total Orders**, **Average Order Value**), monthly revenue trends, category-wise sales breakdown, top-performing products, and regional distribution.
![Sales Overview](1_Sales_Overview.png)

### 2. Product Performance & Inventory Analysis
Evaluates category-level revenue and profit margins, stock level distribution via Treemap, and a comprehensive **Product Performance Matrix** for granular SKU-level decision-making.
![Product Analytics](2_Product_Analytics.png)

### 3. Regional & Geographic Analysis
Highlights geographic sales concentration across cities and regions using interactive maps, top-performing cities, and Month-over-Month (MoM) regional growth rankings.
![Regional Analysis](3_Regional_Analysis.png)

---

## 🛠️ Technical Stack & Key Features

* **Data Cleaning & Transformation (Power Query):** Handled missing values, standardized data types, and structured raw sales records for reporting.
* **Data Modeling (Star Schema):** Built a relational model connecting the `Sales` fact table with a dedicated `DimDate` calendar table for accurate time-intelligence analysis.
* **Custom DAX Measures:**
  * `Total Sales` & `Total Profit`
  * `Total Orders` & `Average Order Value (AOV)`
  * `Profit Margin %`
  * `MoM Sales Growth %`
  * `Distinct City Count` & `Top Performing City`
* **Interactive UI/UX Design:**
  * Custom dark-navy glassmorphism layout (`1920x1080`).
  * Seamless multi-page left sidebar navigation using transparent action buttons.
  * Dynamic slicers (**Year**, **Region**, **Category**) and cross-filtering across visuals.

---

## 📂 Repository Contents

* `Sales_Analytics_Dashboard.pbix` — Complete Power BI Desktop report file with data model, DAX measures, and visuals.
* `1_Sales_Overview.png` — High-resolution screenshot of Page 1.
* `2_Product_Analytics.png` — High-resolution screenshot of Page 2.
* `3_Regional_Analysis.png` — High-resolution screenshot of Page 3.

---

## 🚀 How to Use This Project

1. Click on **`Sales_Analytics_Dashboard.pbix`** in this repository and click **Download raw file**.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the top slicers (**Year**, **Region**, **Category**) to filter data dynamically, and **`Ctrl + Click`** the left sidebar tabs to navigate between pages.
