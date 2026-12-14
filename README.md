# 📊 Daily Coal Inventory Management Analysis

A Power BI project focused on analyzing daily coal inventory, stock
availability, stock adequacy, shortages, coal requirements, receipts,
consumption, and movement trends across power stations.

---

## 📌 Table of Contents

-   [📖 Project Overview](#-project-overview)
-   [🎯 Project Objectives](#-project-objectives)
-   [🧰 Tools and Technologies](#-tools-and-technologies)
-   [🗂️ Data Model Overview](#-data-model-overview)
-   [📊 Power BI Report Pages](#-power-bi-report-pages)
    -   [Page 1 -- Daily Coal Inventory
        Analysis](#page-1--daily-coal-inventory-analysis)
    -   [Page 2 -- Daily Coal Movement
        Analysis](#page-2--daily-coal-movement-analysis)
    -   [Page 3 -- Coal Stock Performance
        Analysis](#page-3--coal-stock-performance-analysis)
    -   [Page 4 -- Coal Movement Trend
        Analysis](#page-4--coal-movement-trend-analysis)
-   [💡 Visual-by-Visual Business
    Insights](#-visual-by-visual-business-insights)
-   [🔎 Interactive Analysis and
    Filters](#-interactive-analysis-and-filters)
-   [📈 Key Business Questions](#-key-business-questions)
-   [⚠️ Interpretation Notes and
    Limitations](#️-interpretation-notes-and-limitations)
-   [🚀 Recommendations for Further
    Improvement](#-recommendations-for-further-improvement)
-   [🧠 Key Learnings](#-key-learnings)
-   [📁 Repository Structure](#-repository-structure)
-   [📷 Project Screenshots](#-project-screenshots)
-   [🏁 Conclusion](#-conclusion)
-   [👤 Author](#-author)
-   [🙏 Acknowledgement](#-acknowledgement)

---

## 📖 Project Overview

The **Daily Coal Inventory Management Analysis** project is an
interactive Power BI reporting solution developed to analyse coal
inventory levels, stock adequacy, shortages, daily coal requirements,
receipts, consumption, and coal movement across power stations in India.

The project uses the Ministry of Power -- Daily Coal Stock dataset
sourced from the India Data Portal. Microsoft Excel and Power Query were
used for data review, cleaning, and transformation. Microsoft Power BI
was used for data modelling, DAX calculations, and dashboard
development.

The report consists of four pages, each providing a different
perspective on coal inventory and movement:

1.  Daily Coal Inventory Analysis
2.  Daily Coal Movement Analysis
3.  Coal Stock Performance Analysis
4.  Coal Movement Trend Analysis

**Dataset source:** [India Data Portal -- Ministry of Power: Daily Coal
Stock](https://indiadataportal.com/p/power/r/mop-coal_stock-pl-dl-aaa)

---

## 🎯 Project Objectives

- To monitor coal inventory levels across power stations by evaluating actual stock availability against normative stock requirements.
- To assess coal stock composition and distribution by analysing indigenous and imported coal stocks across states, sector s, utilities, and power stations.
- To evaluate coal supply and consumption performance by comparing daily coal requirements, receipts, and consumption across power stations.
- To identify inventory shortages and stock adequacy gaps to highlight power stations requiring attention in coal stock management.
- To analyse power station capacity and operational performance in relation to coal inventory availability and stock requirements.
- To examine historical coal movement patterns through monthly, quarterly, and yearly analysis of coal receipts and consumption.
- To enable data-driven decision-making through interactive Power BI dashboards that support inventory monitoring, performance evaluation, and operational analysis.

---

## 🧰 Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Initial data review, cleaning, calculations, and preparation. |
| Power Query | Data cleaning, transformation, and preparation. |
| Microsoft Power BI | Data modelling, dashboard development, and visualisation. |
| DAX (Data Analysis Expressions) | Measures, inventory calculations, and time-intelligence analysis. |

---

## 🗂️ Data Model Overview

The Power BI project uses two tables:

| Table | Description |
|---|---|
| `Coal_Inventory_Data` | Main table containing power-station details, coal inventory, daily requirements, receipts, consumption, and related operational fields. |
| `Calendar_Data` | Supporting date table containing date attributes such as year, quarter, month, and Year-Quarter for time-based analysis. |

The model supports consistent calculations, date-based analysis, and
interactive filtering across the four report pages. Calendar_Data has 
a specific **Many-to-One (*:1)** relationship with Coal_Inventory_Data 
in Model view

### Data Model View

![Data Model View – Power BI](Screenshots/PowerBI/Data_Model.png)

### Dataset Summary

| Attribute | Details |
|---|---:|
| Records in cleaned dataset | 314,389 |
| Columns | 20 |
| Distinct power stations | 206 |
| State labels | 17 |
| Power-station utilities | 33 |
| Plant categories | 4 |
| Power-station sectors | 4 |
| Transport modes | 11 |
| Timeline | 13 December 2021 – 18 November 2026 |

The Excel workbook includes the raw data, a working sheet for data
cleaning and transformation, and the final cleaned dataset.

---

## 📊 Power BI Report Pages

The Power BI report contains four report pages.

### Report 1 -- Daily Coal Inventory Analysis

**KPI Cards**

-   Power Stations
-   Station Utility
-   Total Actual Stock
-   Normative Stock
-   Indigenous Stock
-   Imported Stock

**Visuals Implemented**

| Visual Title | Visual Type | Purpose |
|---|---|---|
| Actual Stock vs Normative Stock | Gauge | Compares actual coal stock with the normative stock requirement. |
| Top 50 Coal Stock Availability Power Stations | Scatter chart | Compares stock quantity, stock days, and installed capacity by station, with station and plant-category context. |
| Power Station Distribution by State | Funnel chart | Displays the distribution of power stations across states. |
| Indigenous Coal Stock by Sector | Donut chart | Shows indigenous stock distribution across power-station sectors. |
| Imported Coal Stock by Power Station | Clustered bar chart | Ranks power stations by imported coal stock. |
| Coal Stock Distribution by Power Station Utility | Tree map | Compares actual coal stock across power-station utilities. |
---

### Report 2 -- Daily Coal Movement Analysis

**KPI Cards**

-   Daily Requirement
-   Daily Receipt
-   Daily Consumption
-   Net Stock Movement
-   Receipt Achievement %
-   Average Consumption

**Visuals Implemented**

| Visual Title | Visual Type | Purpose |
|---|---|---|
| Daily Coal Movement by State | Clustered column chart | Compares daily requirement, receipt, and consumption across states. |
| Coal Receipts by Sector | Pie chart | Shows the distribution of daily coal receipts across power-station sectors. |
| Coal Requirement by Plant Category | Donut chart | Shows the share of daily coal requirement by plant category. |
| Daily Coal Movement by Power Station | Table / matrix | Provides station-level daily requirement, receipt, consumption, and net stock movement. |
| Coal Consumption Ranking by Sector | Ribbon chart | Shows how power-station sector consumption rankings change across Year-Quarter periods. |
| Coal Receipts by Transport Mode | Bar chart | Compares coal movement across transport modes. |
---

### Report 3 -- Coal Stock Performance Analysis

**KPI Cards**

-   Power Stations
-   Station Utility
-   Stations Below Normative
-   Stock Shortage
-   Total Capacity (MW)
-   Stock Adequacy %

**Visuals Implemented**

| Visual Title | Visual Type | Purpose |
|---|---|---|
| Top 10 Stock Adequacy Power Stations | Clustered column chart | Compares actual stock, normative stock, and stock adequacy for selected power stations. |
| Top 10 Stock Shortage Power Stations | Bar chart | Highlights power stations with the largest coal stock shortages. |
| Installed Capacity by Power Station Utility | Treemap | Compares installed capacity across power-station utilities. |
| Power Station Utility Distribution by State | Map | Displays the distribution of power-station utilities across states. |
---

### Report 4 -- Coal Movement Trend Analysis

**KPI Cards**

-   Consumption YTD
-   Receipt YTD
-   Consumption PY
-   Receipt PY
-   MoM Receipt %
-   YoY Consumption %

**Visuals Implemented**

| Visual Title | Visual Type | Purpose |
|---|---|---|
| YTD Coal Receipt & Consumption Trend | Line and clustered column chart | Compares year-to-date coal receipts and consumption across years to analyse annual coal movement performance. |
| QTD Coal Receipt & Consumption Trend | Stacked area chart | Displays quarterly coal receipts and consumption trends to understand changes in coal movement across quarters. |
| MTD Coal Receipt & Consumption Trend | Line chart | Compares month-to-date coal receipts and consumption across months to monitor monthly coal movement patterns. |
| Month-over-Month Coal Receipt Growth | Line and clustered column chart | Compares monthly coal receipts with month-over-month receipt growth to identify changes in coal supply. |
---

## 💡 Visual-by-Visual Business Insights

The report visuals are designed to support the following types of
analysis:

-   **Stock adequacy:** Identify whether actual coal stock meets the
    normative stock requirement.
-   **Station-level availability:** Compare coal stock quantity, stock
    days, and installed capacity across power stations.
-   **Geographic distribution:** Examine how power stations and their
    utilities are distributed across states.
-   **Stock composition:** Understand the contribution of indigenous and
    imported coal to total stock.
-   **Coal movement:** Compare daily requirements, receipts, and
    consumption across states, sectors, plant categories, and transport
    modes.
-   **Shortage identification:** Highlight power stations with stock
    levels below normative requirements.
-   **Time-based trends:** Monitor MTD, QTD, YTD, MoM, and YoY coal
    movement patterns.

These are the analytical purposes of the visuals; specific findings and
numerical conclusions should be added after reviewing the relevant
dashboard filters and date selections.

---

## 🔎 Interactive Analysis and Filters

Slicers across the report pages support interactive analysis using
relevant fields, including:

-   Date
-   Year
-   Quarter
-   Month
-   State
-   Plant Category
-   Power Station Name
-   Power Station Sector
-   Power Station Utility
-   Transport Mode

---

## 📈 Key Business Questions

The dashboards help investigate questions such as:

1.  How many power stations are included in the analysis?
2.  How does actual coal stock compare with normative stock
    requirements?
3.  Which power stations have the lowest stock adequacy or highest stock
    shortages?
4.  How are indigenous and imported coal stocks distributed across
    sectors and stations?
5.  Which states have the highest number of power stations?
6.  How do daily coal requirements, receipts, and consumption vary
    across states and plant categories?
7.  Which transport modes contribute to coal receipts?
8.  How do coal receipts and consumption change month by month and
    quarter by quarter?
9.  How does current-year coal movement compare with the previous year?
10. Which power-station categories or sectors show changes in quarterly
    consumption rankings?

---

## ⚠️ Interpretation Notes and Limitations

-   Actual Total Stock and Normative Stock Required are inventory
    balances at a point in time. They should be analysed using a
    selected date or latest available snapshot rather than summed across
    all historical dates.
-   Daily Requirement, Daily Receipt, and Daily Consumption are flow
    measures and can be aggregated over a selected period.
-   Stock adequacy and shortage results depend on the selected date and
    filter context.
-   MTD, QTD, YTD, MoM, and YoY calculations depend on a correctly
    configured calendar table and its relationship with the main
    inventory table.
-   The dataset date coverage is 13 December 2021 to 18 November 2026.
    Analysis outside this period is not supported by the supplied
    dataset.
-   Missing-value treatment and derived values should be interpreted in
    the context of the data preparation rules applied to the source
    records.
-   Dashboard results may change when slicers or filter selections are
    changed.

---

## 🚀 Recommendations for Further Improvement

-   Add automated refresh and validation checks when an updated source
    dataset becomes available.
-   Develop alerts for power stations with critically low stock
    adequacy.
-   Add trend-based early-warning indicators for potential coal
    shortages.
-   Include more detailed station-level drill-through pages.
-   Add explanatory tooltips for key KPIs and DAX-based calculations.
-   Validate derived fields and stock movement calculations against
    additional operational records where available.

---

## 🧠 Key Learnings

-   Data cleaning and transformation using Microsoft Excel and Power
    Query.
-   Handling missing values and preparing analytical datasets.
-   Creating calculated fields for coal inventory and stock movement.
-   Organising Power BI tables and DAX measures.
-   Building interactive dashboards using KPI cards, charts, tables, and
    slicers.
-   Applying time-intelligence concepts such as MTD, QTD, YTD, MoM, and
    YoY.
-   Interpreting inventory balances separately from daily movement
    measures.
-   Presenting operational data through clear and structured reports.

---

## 📁 Repository Structure

``` text
📦 Daily_Coal_Inventory_Management_Analysis
 ┣ 📂 Analysis_Documentation
 ┃ ┗ 📄 Daily_Coal_Inventory_Management_Analysis_Report.pdf
 ┣ 📂 Cleaned_Dataset
 ┃ ┗ 📄 Daily_Coal_Inventory_Data_Cleaning_and_Transformation.xlsx
 ┣ 📂 PowerBI_Project
 ┃ ┗ 📄 PowerBI_Daily_Coal_Inventory_Management_Analysis.pbix
 ┣ 📂 Raw_Dataset
 ┃ ┗ 📄 Daily_Coal_Inventory_Raw_Dataset.xlsx
 ┣ 📂 Report_Images
 ┃ ┗ 📄 Report_1 - Daily_Coal_Inventory_Analysis.png
 ┃ ┗ 📄 Report_2 - Daily_Coal_Movement_Analysis.png
 ┃ ┗ 📄 Report_3 - Coal_Stock_Performance_Analysis.png
 ┃ ┗ 📄 Report_4 - Coal_Movement_Trend_Analysis.png
 ┣ 📂 Screenshots
 ┃ ┗	📂 Excel_Data_Cleaning
 ┃   ┗ 📄 Calculated_Actual_Opening_Stock_Column.png
 ┃   ┗ 📄 Cleaned_Actual_Stock_Days.png
 ┃   ┗ 📄 Cleaned_Daily_Requirement.png
 ┃   ┗ 📄 Cleaned_Normative_Stock_Days.png
 ┃   ┗ 📄 Cleaned_Power_Station_Capacity.png
 ┃   ┗ 📄 DataCleaning_in_PowerQuery.png
 ┃   ┗ 📄 Remove_StateCode_in_PowerQuery.png
 ┃ ┗	📂 PowerBI
 ┃   ┗ 📄 Cardinality.png
 ┃   ┗ 📄 Data_Model.png
 ┃   ┗ 📄 Manage_Relationships.png
 ┗ 📄 README.md
```

---

## 📷 Project Screenshots

### Report 1 -- Daily Coal Inventory Analysis

![Daily Coal Inventory Analysis](Report_Images/Report_1_Daily_Coal_Inventory_Analysis.png)

### Report 2 -- Daily Coal Movement Analysis

![Daily Coal Movement Analysis](Report_Images/Report_2_Daily_Coal_Movement_Analysis.png)

### Report 3 -- Coal Stock Performance Analysis

![Coal Stock Performance Analysis](Report_Images/Report_3_Coal_Stock_Performance_Analysis.png)

### Report 4 -- Coal Movement Trend Analysis

![Coal Movement Trend Analysis](Report_Images/Report_4_Coal_Movement_Trend_Analysis.png)

---

## 🏁 Conclusion

The **Daily Coal Inventory Management Analysis** project brings together
data preparation, data modelling, DAX calculations, and interactive
Power BI reporting to examine coal inventory and movement across power
stations. The four report pages provide views of inventory availability,
daily coal movement, stock performance, and time-based trends.

The project demonstrates how operational data can be transformed into
structured dashboards that support monitoring, comparison, and further
analysis of coal stock and movement.

---

## 👤 Author

**Manikandan S**

Aspiring Data Analyst | Advanced Excel | SQL | Power BI | Tableau | Python | Data Visualization & Business Insights

- 🔗 LinkedIn: https://www.linkedin.com/in/manikandan042/
- 💻 GitHub: https://github.com/ManikandanSuriyakumar
- 📧 Email: manisuriyakumar042@gmail.com

---

## 🙏 Acknowledgement

This project was developed as a hands-on learning exercise to demonstrate data cleaning, data preparation, transformation, data modeling, DAX calculations, and interactive dashboard development using Microsoft Power BI. The project focuses on analysing daily coal inventory, stock availability, coal receipts, consumption patterns, and stock performance across power stations.

The dataset used in this project was sourced from the India Data Portal.

⭐ If you found this project helpful, consider giving the repository a star!