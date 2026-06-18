# 📊 ElectroHub Sales Intelligence Dashboard — Power BI

A comprehensive, interactive **Sales Analytics Dashboard** built in Power BI for **ElectroHub**, a multi-category retail business. This project transforms raw sales data into actionable business insights across products, customers, cities, time periods, and promotional strategies.

---

## 🗂️ Project Overview

ElectroHub operates across **8 product categories**:

| Category | Category |
|---|---|
| 🖥️ Electronics | 👟 Footwear |
| 👕 Clothing | 🏠 Home Appliances |
| 💍 Accessories | 🍳 Kitchenware |
| 👜 Bags | 💄 Personal Care |

This dashboard enables business stakeholders to monitor sales performance, identify top/bottom-performing products, analyze discount effectiveness, and compare performance across custom time windows.

---

## ✅ Business Requirements Fulfilled

### 1. 🏆 Top / Bottom 5 Products
- Ranked by **Sales**, **Profit**, and **Quantity Sold**
- Dynamic toggle to switch between Top 5 and Bottom 5 views
- Helps identify star performers and underperforming SKUs

### 2. 📈 Sales Trends Over Time
- Time-series analysis at **Daily**, **Monthly**, **Quarterly**, and **Annual** granularity
- Drill-down hierarchy on the time axis for flexible exploration

### 3. 🔗 Sales vs. Profit Relationship
- Scatter / correlation visual showing the relationship between Sales and Profit
- Identify high-revenue but low-margin products at a glance

### 4. ⚖️ Period-over-Period Comparison
- User-selectable **two date ranges** for side-by-side comparison
- Compares **Sales**, **Profit**, and **Quantity Sold** between any two periods
- Ideal for YoY, MoM, or custom campaign comparisons

### 5. 🏷️ Discount Category Analysis
- Average discount offered across each **Promotion/Discount Category**
- Reveals which discount tiers drive volume vs. erode margin

### 6. 🧾 Total Orders KPI
- Summary card showing the **Total Number of Orders**
- Provides a quick pulse on transaction volume

### 7. 🔍 Order-Level Detail Table
- Granular view of **Sales, Profit, Discount, Net Sales**, and all remaining fields per order
- Fully filterable using **visual slicers** for:
  - 📦 Product
  - 📅 Date
  - 👤 Customer ID
  - 🎟️ Promotion Categories

### 8. 🗺️ Sales by City
- Geographic breakdown of sales performance across cities
- Map or bar visual to compare regional contributions

---

## 📐 Dashboard Pages / Report Structure

| Page | Description |
|---|---|
| **Overview** | High-level KPIs — Total Sales, Profit, Orders, Avg Discount |
| **Product Performance** | Top/Bottom 5 products by Sales / Profit / Quantity |
| **Trends** | Time-series sales and profit trends with drill-down |
| **Sales vs Profit** | Correlation analysis visual |
| **Period Comparison** | Custom date range comparator |
| **Order Details** | Filterable transaction-level table |
| **Geographic View** | Sales by city |

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Report development
- **Power Query (M Language)** — Data transformation and cleaning
- **DAX (Data Analysis Expressions)** — Calculated measures and KPIs
- **Data Source** — *(e.g., Excel / CSV / SQL Server — update as applicable)*

---

## 📁 Repository Structure

```
electrohub-powerbi/
│
├── ElectroHub_Sales_Dashboard.pbix   # Main Power BI report file
├── data/
│   └── electrohub_sales_data.xlsx    # Source data (if shareable)
├── screenshots/
│   ├── overview.png
│   ├── product_performance.png
│   ├── trends.png
│   └── ...
└── README.md
```

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/electrohub-powerbi.git
   cd electrohub-powerbi
   ```

2. **Open the report**
   - Make sure **Power BI Desktop** is installed ([Download here](https://powerbi.microsoft.com/desktop/))
   - Open `ElectroHub_Sales_Dashboard.pbix`

3. **Connect to data** *(if needed)*
   - If the data source path has changed, go to **Home → Transform Data → Data Source Settings** and update the path to point to your local `data/` folder

4. **Explore the dashboard**
   - Use slicers and filters on each page to interact with the visuals

---

## 📸 Screenshots

> *(Add screenshots of your dashboard pages here)*

| Overview | Product Performance |
|---|---|
| ![Overview](screenshots/overview.png) | ![Products](screenshots/product_performance.png) |

---

## 💡 Key DAX Measures Used

```dax
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Net Sales = [Total Sales] - SUM(Orders[Discount Amount])

Total Orders = COUNTROWS(Orders)

Avg Discount % = AVERAGE(Orders[Discount %])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

---

## 👤 Author

**Anika**
- 📧 *anika1605singhal@gmail.com*
- 🔗 [LinkedIn]([https://linkedin.com/in/your-profile](https://www.linkedin.com/in/anikasinghal16/))
- 💻 [GitHub]([https://github.com/your-username](https://github.com/anika1604))

---

## 📄 License

This project is for portfolio and educational purposes.
