# 📊 Business Intelligence – Sales Analysis (Northwind)

> 🧠 BI project to design and deploy a complete decision‑support solution for sales analysis using **SQL Server**, **SSIS (ETL)**, **SSAS (OLAP cubes)** and **SSRS (reports & dashboards)**.
> The work focuses on building a data warehouse, OLAP cubes and interactive reports to analyze product sales, discounts and customer behavior.

---

## 📘 Table of Contents

-  Project Overview
- Objectives
- Features
- Example Business Questions Answered
- Technologies Used
- How to run / deploy 
- Project Architecture
- ETL (SSIS) — Data warehouse design
- OLAP Cubes (SSAS)
- Reports & Dashboards (SSRS)
- Contact

---

## 📌 Project Overview

This BI project focuses on analyzing sales performance using the **Northwind** dataset.
It covers the **full data pipeline** from extraction to decision-making visualization:

* ✅ Data extraction and transformation from operational data
* ✅ Data warehouse design using a **Star Schema**
* ✅ OLAP Cubes for multi-dimensional analysis
* ✅ MDX queries for advanced insights
* ✅ Interactive dashboards and KPIs for business decisions

This solution helps businesses explore product performance, customer behavior, and sales trends across multiple dimensions (Time, Geography, Products…).

---

## 🎯 Objectives

* Understand and analyze the operational sales database (**Northwind**).
* Model a **data warehouse** aligned with marketing analytics needs.
* Build **ETL workflows** using **SSIS** to populate the warehouse.
* Design and deploy **OLAP cubes** with **SSAS** for multidimensional analysis.
* Develop **SSRS dashboards and reports** to support strategic decision-making.

---

## 🧩 Features

| Feature                 | Description                                               |
| ----------------------- | --------------------------------------------------------- |
| 📦 Data Warehouse       | Star schema with Fact + Dimension tables                  |
| 🔄 ETL Process          | Automated extraction from operational database using SSIS |
| 🧮 OLAP Cubes           | Measures for sales amount, discounts, and quantities      |
| 🧠 Advanced Queries     | MDX queries for detailed sales analytics                  |
| 📈 Reports & Dashboards | KPI visualization in SSRS                                 |
| 🌍 Market Insights      | Geographic, product, and customer segmentation            |

---

## 📊 Example Business Questions Answered

- ✔ Which products generate the **highest revenue** in each country?
- ✔ What is the **sales evolution per year** and per region?
- ✔ Which customers receive the **largest discounts**?
- ✔ Which suppliers provide the **best-performing products**?

---

## 🛠️ Technologies Used

| Category                | Tools                                  |
| ----------------------- | -------------------------------------- |
| Database                | Microsoft SQL Server                   |
| ETL                     | SSIS – SQL Server Integration Services |
| OLAP                    | SSAS – SQL Server Analysis Services    |
| Reporting               | SSRS – SQL Server Reporting Services   |
| Query Languages         | SQL, MDX                               |
| Development Environment | Visual Studio                          |

---

## ▶️ How to run / deploy

Prerequisites:
- SQL Server (with SSIS, SSAS and SSRS components installed)  
- Visual Studio with SSDT (for SSIS/SSAS/SSRS projects)  
- Northwind source data (SQL files)

Steps:
1. Restore or import source Northwind data into SQL Server.  
2. Open SSIS project, configure connection managers, run ETL to populate DW tables.  
3. Open SSAS project, deploy data source views, dimensions and deploy the cube to SSAS instance.  
4. Process the cube (full processing).  
5. Open SSRS project, configure data sources to DW or cube, deploy reports to SSRS.  
6. Browse reports via SSRS web portal.

---

## 📂 Project Architecture

```
Operational DB (Northwind)
        │
        ▼
    SSIS ETL
        │
        ▼
 Data Warehouse (Star Schema)
        │
        ▼
   SSAS OLAP Cubes
        │
        ▼
    SSRS Dashboards
```

## 🛠️ ETL (SSIS) — Data warehouse design

- Create SSIS project to extract orders, order details, products, customers and suppliers.  
- Clean and conform dimensions (addresses, country → continent mapping, date keys).  
- Load dimension tables first, then the fact table with FK references to dimensions.

---

## 🔎 OLAP Cubes (SSAS)

- Build cube with measures: Sales Amount, Quantity, Discount, Order Count, Avg Unit Price.  
- Add hierarchies: Date (Year → Month → Day), Geography (Continent → Country → City), Product (Category → Product).  
- Define calculated members for percentages, year‑over‑year growth, and discount rates.

Example MDX queries:

1) Display all discounts applied per customer and per product:
```sql
SELECT 
  [Measures].[Discount] ON COLUMNS,  
  { [Client].[Company Name].[Company Name] 
    * [Produit].[Product Name].[Product Name] } ON ROWS
FROM [Northwind Cube];
```

2) Display discounts granted to customers by product and product category:
```sql
SELECT 
  [Measures].[Discount] ON 0,
  { [Client].[Company Name].[Company Name] 
    * [Produit].[Product Name].[Product Name] 
    * [Produit].[Category Name].[Category Name] } ON ROWS
FROM [Northwind Cube];
```

3) Calculate the total number of orders per country:
```sql
SELECT 
  [Measures].[Ventes Remise Nombre] ON COLUMNS,
  [Client].[Country].[Country] ON ROWS
FROM [Northwind Cube];
```

4) Find the U.S. state where the company made the highest sales:
```sql
SELECT 
  [Measures].[Ventes Remise Nombre] ON COLUMNS,
  TOPCOUNT( 
    [Client].[Region].[Region], 
    1, 
    [Measures].[Ventes Remise Nombre] 
  ) ON ROWS
FROM [Northwind Cube]
WHERE [Client].[Country].&[United States];
```

---

## 📊 Reports & Dashboards (SSRS)

Create SSRS reports to visualize:
- Sales quantity and amount by Continent / Country / City  
- Top products by country and year  
- Sales evolution by country across years (line charts)  
- Discounts given by product and client (heatmaps / tables)  
- KPIs: Total Sales, Avg Order Value, Discount Rate, Top Customers

---

## 📬 Contact

* **Author:** Abdessamad Chahbi
* **GitHub:** [https://github.com/abdessamad-chahbi](https://github.com/abdessamad-chahbi)
* **Project Link:** [https://github.com/abdessamad-chahbi/bi-sales-analysis](https://github.com/abdessamad-chahbi/bi-sales-analysis)

---
