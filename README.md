# Sales Data Analytics & Interactive Dashboard 📊

![Excel Project](https://img.shields.io/badge/Microsoft_Excel-2016%2B%20%7C%20365-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Analytics-PivotTables%20%26%20Dashboards-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

A comprehensive Excel-based **Sales Analytics & Executive Dashboard** project designed to analyze retail and online sales transactions, track Key Performance Indicators (KPIs), evaluate sales representative performance, and uncover revenue trends across product categories and geographic regions.

---

## 📌 Project Architecture

The Excel workbook (`dashboard sales data project.xlsx`) is structured into three dedicated layers to ensure data integrity, scalable calculations, and high-impact visual reporting:

| Sheet Name | Type | Description |
| :--- | :--- | :--- |
| 📊 **`Dashboard`** | Executive Reporting | High-level interactive reporting interface featuring Pivot Tables, Pivot Charts, and visual summary cards for business decision-makers. |
| 🧮 **`calculations`** | Analytical Layer | Intermediate lookup formulas, aggregated calculation tables, and analytical modeling supporting dashboard elements. |
| 🗃️ **`sales_data`** | Data Source | Structured raw transactional dataset containing detailed order line items and customer parameters. |

---

## 📋 Data Dictionary (`sales_data`)

The core dataset contains transactional records captured across multiple attributes:

| Field Name | Data Type | Description | Sample Values |
| :--- | :--- | :--- | :--- |
| `Product_ID` | String / Code | Unique identifier for product SKU | `PROD-001` |
| `Sale_Date` | Date | Date when transaction occurred | `YYYY-MM-DD` |
| `Sales_Rep` | String | Name of assigned sales representative | `David`, `Eve`, `Bob`, `Alice` |
| `Region` | Categorical | Geographic sales region | `North`, `South`, `East`, `West` |
| `Sales_Amount` | Currency | Total transaction revenue | `$1,250.00` |
| `Quantity_Sold` | Integer | Units purchased in transaction | `5`, `12` |
| `Product_Category` | Categorical | Product group classification | `Electronics`, `Furniture`, `Clothing`, `Food` |
| `Unit_Cost` | Currency | Cost price per individual unit | `$45.00` |
| `Unit_Price` | Currency | Retail selling price per unit | `$75.00` |
| `Customer_Type` | Categorical | Customer classification | `New`, `Returning` |
| `Discount` | Percentage | Applied promotional discount | `0%`, `10%`, `15%` |
| `Payment_Method` | Categorical | Mode of payment | `Credit Card`, `Debit Card`, `Cash` |
| `Sales_Channel` | Categorical | Fulfillment channel | `Online`, `Retail` |

---

## 🔍 Key Features & Business Insights

- **Regional Sales Breakdown**: Analyzes sales distribution across `North`, `South`, `East`, and `West` territories to pinpoint top-performing markets.
- **Product Category Matrix**: Evaluates revenue generation across `Electronics`, `Furniture`, `Clothing`, and `Food` segments.
- **Omnichannel Performance**: Compares conversion and volume between `Online` store orders and `Retail` physical storefronts.
- **Sales Rep Performance Tracking**: Benchmarks individual sales reps (`David`, `Eve`, `Bob`, `Alice`) on total volume and unit sales.
- **Customer Cohort Insights**: Distinguishes sales dynamics between `New` and `Returning` customers to evaluate acquisition vs retention strategies.
- **12+ Pivot Caches & Tables**: Dynamic backend pivot caches powering instant interactive slice-and-dice data exploration.

---

## 🚀 How to Use

1. **Prerequisites**: Microsoft Excel 2016 or higher (or Microsoft 365).
2. **Clone the Repository**:
   ```bash
   git clone https://github.com/rexon-10/dashboard-sales-data-project.git
   ```
3. **Open the Workbook**: Launch `dashboard sales data project.xlsx`.
4. **Explore the Dashboard**:
   - Navigate to the `Dashboard` tab to view interactive visuals.
   - Use Slicers / Filters to segment data by Region, Category, or Channel.
   - Refresh Pivot Tables (`Ctrl + Alt + F5`) if modifying raw data in `sales_data`.

---

## 📁 Repository Structure

```text
dashboard-sales-data-project/
│
├── dashboard sales data project.xlsx   # Main Excel Workbook (Data, Models & Dashboard)
├── .gitignore                          # Excludes Office temporary files (~$*.xlsx)
└── README.md                           # Project Documentation
```

---

## 👤 Author & License

Developed as a Sales Analytics & Dashboard Project. Open for educational and business reference use.
