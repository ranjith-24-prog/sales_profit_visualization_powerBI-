# Sales–Profit Visualization using Power BI (U.S. Superstore)

An interactive Power BI dashboard built on a multi-year U.S. superstore sales dataset (2016–2019) to analyze **profitability, customer segments, product categories, and regional trends**. The report is designed for fast exploratory analysis using slicers, drilldowns, and KPI summaries.

**Portfolio write-up:** https://ranjith-mahesh-en.carrd.co/#powerbi  
**Dataset source:** Kaggle (U.S. Superstore-style sales dataset)

![Dashboard Screenshot](assets/dashboard-screenshot.jpeg)

## Why this project
Retail datasets are multi-dimensional (time, geography, category, customer type), and insights are often hidden without clear visual slicing.

This project focuses on:
- Revealing sales and profit patterns across regions, segments, and categories.
- Making profitability trends easy to interpret over time.
- Enabling interactive, self-serve analysis for business decision-making.

## Questions this dashboard answers
- Which regions and states drive the most profit (and where are losses concentrated)?
- How does profitability vary across customer segments (Consumer / Corporate / Home Office)?
- Which product categories and sub-categories consistently perform well vs. underperform?
- What are the year/quarter trends in sales and profit from 2016 to 2019?

## What’s inside the dashboard
- Profit distribution by **region**
- Profit by **customer segment** and **product category**
- Profit by **product sub-category** (bar ranking)
- Profit trends over **years/quarters** (time series)
- Detailed table views for transactional inspection
- KPI cards summarizing overall sales, profit, and quantity
- Slicers (e.g., by state) for dynamic filtering and drill-down exploration

## Dataset overview
- ~9,994 records covering sales from **2016 to 2019**
- Currency: USD
- Key fields include:
  - Order date, ship mode
  - Region/state geography (U.S., grouped into regions)
  - Customer segment
  - Category and sub-category
  - Sales, profit, quantity

## How to use this project
1. Download the `.pbix` file from this repository.
2. Open it using **Power BI Desktop** (free from Microsoft).
3. Interact with slicers and visuals to explore profitability and sales performance.
4. If you don’t have Power BI Desktop, refer to the screenshot(s) above for a preview of the dashboard.

## Repo contents
- `.pbix` report file (Power BI dashboard)
- Excel dataset used for the report

## Tech stack
- Power BI Desktop (data modeling + DAX measures + interactive visuals)
- Excel dataset (source data)
- Data visualization & dashboard design (filters, drilldowns, KPI cards)

## Notes / limitations
- Full interactivity requires Power BI Desktop to open the `.pbix`.
- Insights reflect the provided dataset’s structure and time range (2016–2019).
