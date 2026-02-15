# 🛒 E-commerce Business Analysis & Logistics Optimization

## 📊 Project Overview
This Power BI project delivers a strategic analysis for an online retailer, focusing on three core pillars: Business Performance, Logistics Optimization, and Customer Purchase Behavior. The solution provides a multi-page interactive dashboard designed to support executive decision-making and operational efficiency.

## 📁 Dashboard Structure & Insights

### 1. Executive Summary 👔
* **Goal:** High-level overview for stakeholders to track overall business health.
* **Key Metrics:** Total Sales, Net Profit, YTD Growth, and Regional Performance.
* **Visuals:** Trend lines for seasonality and maps for geographical sales distribution.

### 2. Shipping Metrics & What-If Analysis 🚢
* **Goal:** Optimize logistics costs and simulate strategy changes.
* **Engineered Feature:** Developed a **What-If Analysis** model that allows managers to adjust shipping rates and volume parameters dynamically.
* **Impact:** Provided data-driven recommendations to reduce per-unit shipping costs by identifying the "sweet spot" in bulk shipping strategies.

### 3. Market Basket Analysis (MBA) 🧺
* **Goal:** Increase Average Order Value (AOV) through data-driven cross-selling.
* **Analysis:** Used DAX to identify product affinities (items frequently bought together).
* **Outcome:** Insights into which products should be bundled or recommended during the checkout process.

## 🛠️ Technical Implementation
* **Data Modeling:** Star Schema design with optimized relationships.
* **Power Query (M):** Cleaned and transformed raw transactional data, handled missing values, and unpivoted shipping logs.
* **DAX Highlights:**
    * Iterative functions (`SUMX`, `AVERAGEX`) for granular cost calculations.
    * Set functions (`CALCULATETABLE`, `INTERSECT`) for the Market Basket logic.
    * Dynamic Measures for the What-If simulation.

## 📸 Screenshots
| Executive Summary | Shipping & What-If | Market Basket |
| :--- | :--- | :--- |
| ![Summary](Screenshots/Executive Summary.png) | ![Shipping](Screenshots/Shipping Metrics.png) | ![MBA](Screenshots/Market Basket Analysis.png) |

## ⚙️ Setup Instructions
1.  **File:** Open `E-commerce_Analysis.pbix` in Power BI Desktop.
2.  **Data:** Transactional data is stored in the `/Datasets` folder.
3.  **Interaction:** Use the "Shipping Parameter" slider on the Shipping page to test different cost scenarios.

---
**Developed by:** [Youssef Ahmed](https://github.com/youssef-ahmed7373)