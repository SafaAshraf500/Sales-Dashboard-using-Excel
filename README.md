# Sales Dashboard Project (Excel)

##  Overview

This project presents an interactive **Sales Dashboard built using Microsoft Excel**, based on a structured **data warehouse model (Star Schema)**.

The goal of this project is to analyze sales performance, identify trends, and provide business insights using data visualization.

---

## Data Model

The project follows a **Star Schema** structure:

### 🔹 Fact Table

* **Fact_Orders**

  * SalesOrderID
  * CustomerID
  * ProductID
  * TerritoryID
  * ShipMethodID
  * SubTotal, TaxAmt, Freight, TotalDue
  * OrderQty, UnitPrice, LineTotal
  * Date_Key

### 🔹 Dimension Tables

* **Dim_Date** → Date, Year, Month, Quarter
* **Dim_Products** → Product, Category, SubCategory, Color
* **Dim_Territories** → Territory
* **Dim_ShipMethod** → Shipping Methods

---

## 📊 Dashboard Features

The dashboard includes:

*  **Total Sales per Month**
*  **Sales per Category**
*  **Number of Orders per Category**
*  **Total Sales per Territory**
*  **Number of Customers per Territory**
*  **Top 5 Products by Sales**

---

##  KPIs

*  Total Sales: **$2,926,970,124**
*  Total Orders: **31,465**
*  Total Customers: **19,119**
*  Total Quantity: **274,914**
*  Subtotal: **$2,596,470,457**
*  Tax: **$251,809,269**
*  Freight: **$78,690,398**

---

## Interactivity

The dashboard includes slicers for:

* Date
* Shipping Method
* Product Color
* Subcategory

This allows dynamic filtering and better data exploration.

---

##  Tools & Technologies

* Microsoft Excel
* Pivot Tables
* Pivot Charts
* Data Modeling
* Power Query

---

##  Key Insights

* Sales show a **steady growth trend across months**
* **Bikes category** contributes the highest revenue
* Certain territories dominate in both **sales and customer count**
* A small number of products generate a large portion of revenue (Top 5)

---

## 📁 Project Structure

```
📦 Sales-Dashboard-Excel
 ┣  Dashboard.xlsx
 ┣  README.md
 ┗  Screenshots
```

---

##  How to Use

1. Download the Excel file
2. Open in Microsoft Excel
3. Use slicers to explore data
4. Analyze KPIs and charts

---

##  Author

**Safa Afifi**

* Passionate about Data Analysis & AI
* Skilled in Excel, Python, and Data Visualization

---

##  Feedback

If you like this project, feel free to the repo and share your feedback!
