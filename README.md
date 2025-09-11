# 🗄️ DataAnalytics‑SQL

Relational Database & Dashboard project: building a SQL Server database, using primary & foreign keys; connecting with Power BI; transforming data; and building a sales dashboard.

---

## 🎯 Objective

To design a relational database in SQL Server, establish strong schema relationships, clean & transform the data, then connect the database to Power BI to build a dashboard that visualizes sales metrics for decision‑making.

---

## 📦 Dataset

- **Files included**:  
  - `DATASET_CSV.zip` – raw sales data in CSV format 
  - Power BI report file: `sales_dashboard_SQL_FinalProject.pbix`  
  - Dashboard screenshot: `Final Sales DASHBOARD ‑ USING SQL DATABASE.png`   
- **Key Columns / Attributes** (example):  
  - Order ID  
  - Product / Product Category  
  - Sales Amount  
  - Quantity  
  - Order Date  
  - Region / Customer Location  
  - Profit / Margin  
  - Discount  

---

## 📋 KPIs & Metrics

- Total Sales  
- Total Profit  
- Profit Margin %  
- Sales Growth Over Time (Monthly / Quarterly)  
- Performance by Region / Location  
- Top Products by Revenue  
- Impact of Discount on Profit  
- Sales Volume vs Value  

---

## 🔧 Process & Methodology

1. Created schema in SQL Server: defined tables, primary keys, foreign keys.  
2. Imported raw CSV data into staging tables.  
3. Performed data cleaning / normalization (removed duplicates, fixed data types, handled missing values).  
4. Transformed data (aggregations, calculated fields) via SQL.  
5. Connected Power BI to SQL database.  
6. Used Power Query Editor in Power BI for further transformations.  
7. Built visualizations in Power BI: charts, slicers, filters, dashboards.  
8. Created final dashboard layout, tested interactivity, refined visuals.  

---

## 📊 Dashboard Preview

<img width="1915" height="961" alt="Final Sales DASHBOARD - USING SQL DATABASE" src="https://github.com/user-attachments/assets/7fdb64e6-34d9-4763-a0bf-9c2fc5ba19a5" />

---

## 🔍 Key Insights / Findings

- 🟢 **Strong Regions**: Certain regions dominate revenue, contributing a majority share of overall sales.  
- 🔴 **Profit vs Discount**: Heavy discounting in certain product categories significantly reduced profit margins.  
- 🟡 **Top Product Categories**: A small number of product categories account for most of the revenue — revenue is not evenly distributed.  
- 🔵 **Time Trends**: Sales increase in particular months / quarters, showing clear seasonality.  
- 🔺 **Data Quality Issues**: Some missing values or inconsistent entries required cleaning before analysis.  
- 🟣 **Database Efficiency**: Use of primary and foreign keys enabled more accurate joins and reduced duplication & error in dashboard calculations.  

---

## ✅ Final Conclusions & Recommendations

- ✅ Target marketing and resource allocation to high-performing regions to maximize return.  
- ⚠️ Revisit discount strategies: limit deep discounts for low margin products; perhaps offer promotions differently.  
- 📈 Prioritize top product categories for inventory and promotional effort, while reconsidering or phasing out underperforming ones.  
- 📅 Prepare for seasonal peaks by analyzing past trends — ensure sufficient stock and staff for high demand periods.  
- 🛠 Maintain data hygiene: standardize data entry, enforce constraints in database schema to avoid nulls or inconsistent data.  
- 🔍 Use dashboard metrics regularly to monitor evolving trends, and update database / dashboards when schema or data sources change.  

---

## 🧰 Tools & Technologies Used

- SQL Server for relational database design & queries  
- Power Query Editor (in Power BI) for ETL / data transformation  
- Power BI Desktop for dashboard creation & visualization  
- CSV data ingestion  

---

## 🧑‍💻 Author

**Prasanna1007**  
🔗 [GitHub Profile](https://github.com/Prasanna1007)

---

> ⭐ If this project helped you learn or inspired you, please star or fork it!  
