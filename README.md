# Sales-Data-Analytics-PowerBI
# 📊 Sales Data Analytics – Power BI Dashboard

An interactive **Sales Data Analytics Dashboard** built using **Microsoft Power BI** to analyze sales performance, profit, quantity sold, products, promotions, customers, cities, and time-based sales trends.

The project uses multiple report pages and interactive filters to make business insights easier to explore.

---

## 🚀 Project Overview

This Power BI project provides a complete view of sales performance through interactive dashboards and detailed table analysis.

### Key areas covered

- Total Sales analysis
- Total Profit analysis
- Quantity Sold analysis
- Number of Orders
- Sales by City
- Sales Trends over Time
- Top 5 Products by Sales
- Bottom 5 Products by Sales
- Top 5 Products by Quantity
- Bottom 5 Products by Quantity
- Top 5 Products by Profit
- Bottom 5 Products by Profit
- Profit vs Net Sales analysis
- Average Discount by Promotion Category
- Date-based comparison
- Interactive slicers and filters
- Detailed table-level transaction analysis

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI**
- **Power Query**
- **DAX**
- **Data Modeling**
- **Interactive Visualizations**
- **Star Schema / Dimension-Fact Modeling**

---

## 📌 Dashboard Pages

### 1. Overview

The Overview page presents the main business KPIs and trends, including:

- Sales by City
- Number of Orders
- Average Discount by Promotion Category
- Profit vs Net Sales
- Sales Trends by Period

![Overview Dashboard](images/01-overview.png)

---

### 2. Top / Bottom 5 Analysis

This page identifies the best- and worst-performing products based on:

- Sales
- Quantity Sold
- Profit

![Top Bottom 5 Analysis](images/02-top-bottom-analysis.png)

---

### 3. Comparison – Sales / Profit / Quantity

This page compares two selected date ranges using:

- Total Sales
- Total Profit
- Total Quantity Sold

The comparison helps identify changes in performance between different periods.

![Sales Profit Quantity Comparison](images/03-comparison-sales-profit-quantity.png)

---

### 4. Edit Interactions

This page demonstrates interactive report behavior using separate date filters and visual interactions.

![Edit Interactions](images/04-edit-interactions.png)

---

### 5. Table Visual

A detailed table view provides transaction-level information such as:

- Customer ID
- Product ID
- Promotion ID
- Date
- Discount
- Net Sales
- Order ID
- Price per Unit
- Profit

![Table Visual](images/05-table-visual.png)

---

## 📈 Key Dashboard Highlights

From the dashboard:

| KPI | Value |
|---|---:|
| Number of Orders | **3.51K** |
| Total Sales | **122M** |
| Total Profit | **12.2M** |
| Total Quantity Sold | **7.1K** |

### Top Products by Sales

1. Apple iPhone 14
2. Apple MacBook Air
3. Sony Bravia 55" TV
4. Samsung Galaxy S21
5. HP Pavilion Laptop

### Top Products by Quantity

1. Apple iPhone 14
2. Raymond Suit
3. Fossil Smartwatch
4. Zara Casual Shirt
5. IFB Microwave Oven

---

## 🧩 Data Model

The report is organized around a fact table and supporting dimension tables.

### Main tables

- **Fact Table**
- **Dim Customers**
- **Dim Product**
- **Dim Promotion**
- **Date Table 1**
- **Date Table 2**
- **Measures Table**

This structure supports efficient filtering, calculations, and interactive reporting.

---

## 📊 Business Insights

The dashboard can be used to answer questions such as:

- Which products generate the highest sales?
- Which products generate the highest profit?
- Which products have the lowest sales and profit?
- Which cities contribute most to sales?
- How are sales changing over time?
- Which promotion categories have higher discounts?
- How does profit compare with net sales?
- How does performance change between two selected date ranges?
- Which products have the highest and lowest quantities sold?

---

## 🎯 Project Objectives

The main objectives of this project are to:

- Transform raw sales data into meaningful business insights.
- Build an interactive Power BI dashboard.
- Create DAX-based measures and calculations.
- Apply data modeling concepts.
- Analyze product, customer, promotion, geographic, and time-based performance.
- Present KPIs in a clear and business-friendly format.

---

## 💡 Skills Demonstrated

- Data Cleaning & Transformation
- Power Query
- DAX Measures
- Data Modeling
- KPI Development
- Interactive Dashboard Design
- Data Visualization
- Sales & Profit Analysis
- Business Intelligence
- Analytical Thinking

---

## 📁 Repository Structure

```text
Sales-Data-Analytics-PowerBI/
│
├── README.md
│
├── images/
│   ├── 01-overview.png
│   ├── 02-top-bottom-analysis.png
│   ├── 03-comparison-sales-profit-quantity.png
│   ├── 04-edit-interactions.png
│   └── 05-table-visual.png
│
└── Sales_Data_Analytics.pbix   # Add your Power BI file here
```

---

## ▶️ How to Use

1. Download or clone this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Refresh the data if required.
4. Use the slicers and filters to interact with the dashboard.
5. Explore the different report pages for detailed analysis.

> **Note:** Add your actual `.pbix` file to the repository and update its filename in the repository structure if needed.

---

## 👨‍💻 Author

**Avinash Gupta**

B.Tech – Computer Science & Engineering  
Interested in **Data Analytics, Power BI, SQL, Python, and Business Intelligence**.

---

## ⭐ If you find this project useful

Feel free to **star ⭐ the repository** and explore the dashboard.
