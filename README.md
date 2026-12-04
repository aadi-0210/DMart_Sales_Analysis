# 📊 D-Mart Sales Analytics Dashboard (Excel)

An interactive Excel dashboard that analyses **15,345 retail orders (2023–2024)** to uncover sales, profit, category, city, region and payment trends.

\---

## 📌 Project Overview

This project turns raw retail transaction data into a clean, interactive KPI dashboard using **Pivot Tables, Pivot Charts, Slicers and Sparklines**. It helps answer questions like:

* How are sales and profit performing overall?
* Which categories, cities and regions drive the most revenue and profit?
* How did sales change month by month and year over year?
* How do customers prefer to pay?

\---

## 📁 Repository Structure

```
├── Dmart\\\_Dashboard.xlsx    # Main Excel workbook
├── dashboard\\\_preview.png   # Screenshot of the dashboard (add yours)
└── README.md
```

### Workbook Sheets

|Sheet|Description|
|-|-|
|**Dashboard**|Final interactive dashboard with charts, KPI cards and slicers|
|**KPI**|Key metrics: total sales, total profit, order count|
|**Pivots**|Pivot tables powering all dashboard visuals|
|**Data\_set**|Cleaned raw data (15,345 rows)|

\---

## 🗂️ Dataset Description

|Column|Description|
|-|-|
|`order\\\_id`|Unique order identifier|
|`Region`|North / South / East / West|
|`category`|Clothing, Electronics, Grocery, Home Care, Personal Care|
|`sales`|Sales amount|
|`discount`|Discount applied (fraction)|
|`quantity`|Units ordered|
|`order\\\_date` / `delivery\\\_date`|Order and delivery dates|
|`customer\\\_type`|Member / Regular / New|
|`payment\\\_mode`|Cash / Card / UPI|
|`profit`|Profit per order|
|`city`|Bangalore, Chennai, Delhi, Hyderabad, Mumbai, Pune|
|`Year`, `Month`|Derived from order date|
|`Net\\\_Rev`|Net revenue (sales after discount)|

\---

## 🎯 Key KPIs

|Metric|Value|
|-|-|
|**Total Sales**|₹39.26M (₹3.93 Cr)|
|**Total Profit**|₹6.87M (₹68.7 Lakh)|
|**Profit Margin**|\~17.5%|
|**Total Orders**|15,345|

\---

## 🔍 Key Insights

* Sales grew from **₹19.46M (2023)** to **₹19.81M (2024)**, roughly **+1.8% YoY**.
* **Electronics** is the top category by sales (₹8.02M), with the other categories close behind.
* **Chennai** leads city-wise sales (₹6.64M); all six cities fall within about 4% of each other.
* **North** region delivers the highest profit (₹1.77M).
* Payment modes are almost evenly split between **Cash, Card and UPI** (\~₹13.1M each).

\---

## 🛠️ Tools \& Techniques

* **Microsoft Excel**
* Data cleaning and preparation
* Calculated column (`Net\\\_Rev`)
* Pivot Tables and Pivot Charts
* Slicers for interactive filtering
* Sparklines for trend visualisation
* KPI dashboard design

\---

## 🚀 How to Use

1. Download `Dmart\\\_Dashboard.xlsx`.
2. Open it in **Microsoft Excel** (2016 or later recommended, for slicer support).
3. Go to the **Dashboard** sheet.
4. Use the slicers to filter by year, region, category or city.
5. Explore the **Pivots** sheet to see how each visual is built.

\---

## 📷 Dashboard Preview

> Add a screenshot of your dashboard here:
>
> `!\\\[Dashboard Preview](dashboard\\\_preview.png)`

\---

## 🔮 Future Improvements

* Add forecasting for monthly sales
* Customer segmentation analysis (Member / Regular / New)
* Delivery time analysis using order and delivery dates
* Rebuild the dashboard in Power BI or Tableau

\---

## 📝 Note

This project uses a practice dataset created for learning and portfolio purposes. It is not official D-Mart data.

⭐ If you found this helpful, consider giving the repo a star!

