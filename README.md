# excel-sales-orders-dashboard
# Sales & Orders Interactive Dashboard (Excel)

An end-to-end interactive business intelligence dashboard built in **Microsoft Excel** to analyze a 50-order retail dataset (`Jan`–`Nov 2026`). The dashboard tracks revenue, profit, regional performance, monthly trends, and order fulfillment status—with dynamic cross-filtering across all visuals and KPI cards.

---

## 📊 Dashboard Preview

### 1. Unfiltered Overview (All 50 Orders)
![Dashboard Unfiltered Overview](./dashboard_overview.png)
*Shows the full dataset across all regions, statuses, and months (`₹150,186` revenue, `₹63,216` profit, `42.09%` profit margin, `50` orders, `100.00%` total sales share).*

### 2. Interactive Filtered View (`Region: West` | `Status: Completed`)
![Dashboard Filtered View](./dashboard_filtered_west.png)
*Demonstrates dynamic cross-filtering via Slicers: KPI cards, Pivot Tables, and all three PivotCharts update in real time (`₹27,777` revenue, `₹11,537` profit, `41.53%` profit margin, `9` orders, `18.50%` of total sales).*

---

## 🎯 Project Objective
Transform a raw 50-row Orders dataset into a clean, presentation-ready Excel dashboard that enables stakeholders to:
* Monitor top-line KPIs (**Revenue**, **Profit**, **Profit Margin**, **Total Orders**, and **Total Sales %**) dynamically.
* Identify peak and low-performing months and regions.
* Track order fulfillment health (**Completed**, **Pending**, and **Cancelled** ratios) to flag revenue-recovery opportunities.

---

## 🛠️ Tools & Techniques Used
* **Data Preparation:** Data cleaning, formatting, and structuring as a dynamic Excel Table (`OrdersTable`).
* **Analysis & Modeling:** Multiple Pivot Tables (**Monthly Trend**, **Regional Breakdown**, **Status Summary**) and an unconnected denominator table/reference for dynamic **Total Sales %**.
* **Visualization:** PivotCharts (Line Chart, Clustered Column Chart, Pie Chart), custom **Key Insights** callout, and formatted dashboard layout (Gridlines, Headings, and Formula Bar hidden).
* **Interactivity & Formulas:** Slicers (`Region`, `Order_Status`) & Timeline (`Order_Month`) linked via **Report Connections**, dynamic helper cells, `GETPIVOTDATA` / direct cell references, and formula-linked KPI card shapes.

---

## 🔍 Key Insights
1. **Top Region:** **West** leads overall performance, generating **₹50,660** in revenue (**33.73%** of total sales) and **₹21,240** in profit from **15** orders.
2. **Peak vs. Slowest Month:** **May** recorded the highest sales (**₹21,485**), while **November** was the slowest (**₹6,497**), showing a **fluctuating trend** across the period.
3. **Order Fulfillment:** **56%** of orders (**28** out of 50) are **Completed**, with **30%** **Pending** and **14%** **Cancelled**.
4. **Actionable Next Step:** Prioritize inventory and marketing focus in **West**, and investigate why **30%** of orders remain **Pending** to accelerate fulfillment and recover delayed revenue.

---

## 🚀 How to Use
1. Download and open **`Sales_Orders_Interactive_Dashboard_Excel.xlsx`** in Microsoft Excel.
2. Navigate to the **`Dashboard`** tab.
3. Use the **Order_Month** Timeline, **Region** Slicer, and **Order_Status** Slicer on the left panel to filter all KPI cards, Pivot Tables, and charts simultaneously.
4. Click the **Clear Filter** icon (top-right corner of each slicer) to reset back to the full 50-order view.

---

## 📁 Repository Structure
```text
├── Sales_Orders_Interactive_Dashboard_Excel.xlsx   # Final interactive workbook
├── dashboard_overview.png                          # Unfiltered dashboard view
├── dashboard_filtered_west.png                     # Filtered view (West + Completed)
└── README.md                                       # Project documentation
