# DataCo Supply Chain Performance Dashboard

An interactive Power BI dashboard built with Power Query and DAX to analyze sales, delivery performance, and profitability for. DataCo Global, using the DataCo Smart Supply Chain dataset.

The project goes beyond describing the numbers. It diagnoses why deliveries are late and where orders lose money, and it compares 2016 with 2017 to see what changed.

![Welcome Page](images/welcome.png)

## Table of Contents

1. [Business Problem](#1-business-problem)
2. [Business Questions](#2-business-questions)
3. [Dataset and Source](#3-dataset-and-source)
4. [Data Cleaning and Validation](#4-data-cleaning-and-validation)
5. [Data Model](#5-data-model)
6. [Metric Definitions](#6-metric-definitions)
7. [Dashboard Overview](#7-dashboard-overview)
8. [Key Results](#8-key-results)
9. [Key Insights](#9-key-insights)
10. [Business Recommendations](#10-business-recommendations)
11. [Limitations](#11-limitations)
12. [Tools Used](#12-tools-used)
13. [Repository Contents](#13-repository-contents)

## 1. Business Problem

DataCo Global sells sports, fitness, and consumer products to customers across many markets. As order volume grows, the business needs a clear view of how sales, deliveries, and profitability are performing.

This analysis focuses on three things: where sales come from, how often orders arrive late and what drives those delays, and where the business loses money on orders.

The objective is to give a consolidated overview of supply chain performance and to point to concrete opportunities for improving delivery reliability and profitability.

## 2. Business Questions

- What are total sales, profit, and profit margin, and how did 2017 compare with 2016?
- Which customer segments, markets, and product categories generate the most sales?
- How often do orders arrive late?
- Is late delivery a regional problem or a shipping-mode problem?
- How does the actual shipping time compare with the scheduled shipping time?
- How many orders lose money, and which categories and products are involved?
- Does discounting explain the losses?

## 3. Dataset and Source

The dataset is the DataCo Smart Supply Chain for Big Data Analysis dataset, available on Kaggle and Mendeley Data. It contains order-level records of sales, shipping, customers, and products.

| File | Description | Used in project |
|---|---|---|
| DataCoSupplyChainDataset.csv | Main dataset, one row per order item (about 180K rows, 50+ columns) | Yes |
| DescriptionDataCoSupplyChain.csv | Description of the columns | Reference only |
| tokenized_access_logs.csv | Website clickstream logs | No |

**Period used in the dashboard:** orders placed from January 1, 2015 to December 31, 2017. The dataset also contains orders from January 2018, which were excluded because the year is incomplete.

Please check the license on the dataset's source page before reusing it. This project is for portfolio and learning purposes.

## 4. Data Cleaning and Validation

The data was reviewed in Power Query using column quality and column profile before building the model.

| Check | Result |
|---|---|
| File encoding | Loaded with Western European (1252) encoding to keep Spanish characters correct |
| Table naming | Main table named Orders |
| Grain | Each row is an order item, not an order. Order Id repeats, so orders are counted with a distinct count |
| Personal information | Customer name, email, password, and street columns removed (not needed for analysis) |
| Unused columns | Product description, product image, the duplicate Benefit per order column, and Order Zipcode (mostly empty) removed |
| Dates | Order date and Shipping date are both kept and converted to Date (time removed). Order date drives the calendar relationship |
| Zip code | Customer Zipcode stored as text, not as a number |
| Country names | EE. UU. replaced with USA in Customer Country |
| Time range | Rows with an order date in 2018 filtered out because the year is incomplete. Orders placed in late 2017 are kept even if they shipped in 2018 |
| Data types | Reviewed and corrected where needed |

Applied steps in Power Query: Promoted Headers, Changed Type, Removed Columns, Renamed Columns, Removed Columns1, Changed Type with Locale, Replaced Value, Renamed Columns1, Removed Columns2, and Filtered Rows.

**Validation checks run in DAX:**

- There are no blank order dates, and the last order date is December 31, 2017.
- Sales for 2015, 2016, and 2017 add up exactly to the overall Total Sales (36,380,511), so no sales fall outside the calendar.
- Sales, profit, and margin match across all report pages for the same filters.

![Power Query Applied Steps](images/power-query-steps.png)

## 5. Data Model

The model is intentionally simple: one fact table, one date table, and one table that holds the measures.

| Table | Role |
|---|---|
| Orders | Single flat table with order items, products, customers, shipping, and profit columns |
| Calendar | Date table created with DAX from the first to the last year of order dates, marked as the date table, with Year, Quarter, Month, Month Number, and Year-Month |
| Measure | Dedicated table that stores all DAX measures (no relationships) |

| From (one side) | To (many side) | Key |
|---|---|---|
| Calendar | Orders | Date → Order date |

The relationship is one-to-many with a single filter direction. The Month column is sorted by Month Number.

Three calculated columns support the diagnostic pages:

- **Delay Days** = Days for shipping (real) − Days for shipment (scheduled)
- **Delay Bucket** = Early, On time, Late 1 day, or Late 2+ days, based on Delay Days
- **Discount Band** = Under 5%, 5–10%, 10–15%, 15–20%, or 20%+, based on Order Item Discount Rate

![Data Model](images/data-model.png)

## 6. Metric Definitions

| Metric | Definition |
|---|---|
| Total Sales | Sum of Sales |
| Total Profit | Sum of Order Profit Per Order |
| Profit Margin % | Total Profit ÷ Total Sales |
| Orders | Distinct count of Order Id |
| Avg Order Value | Total Sales ÷ Orders |
| Quantity Sold | Sum of Order Item Quantity |
| Late Delivery % | Share of orders with at least one order line flagged Late_delivery_risk = 1 |
| Avg Real Days | Average of Days for shipping (real) |
| Avg Scheduled Days | Average of Days for shipment (scheduled) |
| Delay Gap | Avg Real Days − Avg Scheduled Days (positive means slower than promised) |
| Loss Orders % | Share of orders whose total profit is negative |
| Loss Amount | Total of negative profits on order lines, shown as a positive amount |
| Avg Discount % | Simple average of Order Item Discount Rate (not weighted by sales) |
| Sales PY, Sales YoY %, Sales YTD | Prior-year sales, year-over-year change, and year-to-date sales, based on the Calendar table |

The dataset has no cost or stock-level columns, so cost analysis and inventory turnover cannot be calculated.

## 7. Dashboard Overview

The report has a landing page, three analysis pages, and one hidden drill-through page. Navigation buttons on every page let users move between pages.

### Welcome Page
A landing page with navigation buttons to Overview, Delivery, and Products & Profit.

### Page 1 – Overview
- **KPIs:** Total Sales, Total Profit, Profit Margin %, Orders, Avg Order Value, and year-over-year change when a single year is selected.
- **Charts:** sales by customer segment, monthly sales and profit, sales by market, and a map of sales by order country.
- **Slicers:** Market, Year, Department Name.

![Overview Page](images/overview.png)

### Page 2 – Delivery
- **KPIs:** Late Delivery %, Avg Real Days, Avg Scheduled Days, Delay Gap.
- **Charts:** a matrix of Late Delivery % by order region and shipping mode, actual vs. scheduled days by shipping mode, and a 100% stacked bar showing how orders split into delay buckets for each shipping mode.
- **Slicers:** Market, Year, Shipping Mode.

![Delivery Page](images/delivery.png)

### Page 3 – Products & Profit
- **KPIs:** Total Profit, Profit Margin %, Loss Orders %, Avg Discount %.
- **Charts:** loss amount by category, a product table (quantity, sales, profit, margin) sorted to show the least profitable products first, a category matrix with average discount, margin, and loss share, and a combined chart of Loss Orders % and Profit Margin % by discount band.
- **Slicers:** Year, Market, Department Name, Category Name.

![Products and Profit Page](images/products-profit.png)

### Drill-through – Category Diagnosis
A hidden page opened by right-clicking a category and choosing Drill through. It shows the selected category's margin, loss share, and average discount, the loss share by discount band, and its products sorted from least to most profitable. It answers the question: why does this category lose money?

![Category Diagnosis Page](images/category-diagnosis.png)

## 8. Key Results

### Overall (2015 – 2017)

| KPI | Result |
|---|---|
| Total Sales | 36.38M |
| Total Profit | 3.93M |
| Profit Margin | 10.79% |
| Orders | 63.4K |
| Avg Order Value | 573.65 |
| Quantity Sold | 381.7K |
| Late Delivery % | 54.77% |
| Avg Real Days | 3.5 |
| Avg Scheduled Days | 2.9 |
| Delay Gap | 0.6 days |
| Loss Orders % | 21.23% |
| Avg Discount % | 10.17% |

### By Year

| Year | Total Sales | Total Profit | Profit Margin | Orders | Avg Order Value |
|---|---|---|---|---|---|
| 2015 | 12.34M | 1.32M | 10.69% | 20,904 | 590.36 |
| 2016 | 12.30M | 1.31M | 10.65% | 20,859 | 589.86 |
| 2017 | 11.74M | 1.30M | 11.06% | 21,656 | 541.92 |

### Late Delivery by Shipping Mode

| Shipping mode | Late Delivery % | Avg real days | Avg scheduled days |
|---|---|---|---|
| First Class | 95.18% | 2.0 | 1.0 |
| Second Class | 76.67% | 4.0 | 2.0 |
| Same Day | 46.29% | 0.5 | 0.0 |
| Standard Class | 38.08% | 4.0 | 4.0 |

### How Far Off Is the Delivery Promise? (share of order lines)

| Shipping mode | Early | On time | Late 1 day | Late 2+ days |
|---|---|---|---|---|
| First Class | 0% | 0% | 100.00% | 0% |
| Second Class | 0% | 20.15% | 19.83% | 60.02% |
| Same Day | 0% | 51.54% | 48.46% | 0% |
| Standard Class | 40.19% | 19.99% | 19.78% | 20.04% |

### Sales by Customer Segment

| Segment | Total Sales | Share |
|---|---|---|
| Consumer | 18.89M | 51.93% |
| Corporate | 11.04M | 30.35% |
| Home Office | 6.45M | 17.72% |

### Discount Band vs. Margin and Loss Share

| Discount band | Profit Margin % | Loss Orders % |
|---|---|---|
| Under 5% | 11.56% | 19.73% |
| 5–10% | 11.55% | 19.03% |
| 10–15% | 10.59% | 19.66% |
| 15–20% | 9.96% | 19.72% |
| 20%+ | 8.93% | 19.52% |

### Loss Amount by Category (top 10)

| Category | Loss Amount |
|---|---|
| Fishing | 728.6K |
| Cleats | 452.6K |
| Camping & Hiking | 443.1K |
| Cardio Equipment | 402.6K |
| Water Sports | 334.6K |
| Women's Apparel | 323.8K |
| Men's Footwear | 309.3K |
| Indoor/Outdoor Games | 298.6K |
| Shop By Sport | 144.3K |
| Computers | 75.0K |

### Margin and Loss Share by Category (examples from the category matrix)

| Category | Avg Discount % | Profit Margin % | Loss Orders % |
|---|---|---|---|
| Sporting Goods | 10.10% | 17.66% | 10.34% |
| Golf Bags & Carts | 9.34% | 17.46% | 9.84% |
| Soccer | 9.61% | 14.74% | 17.65% |
| Basketball | 9.90% | 6.81% | 17.19% |
| DVDs | 10.12% | 6.25% | 23.81% |
| Health and Beauty | 10.02% | 8.32% | 24.69% |

### Products with Negative Total Profit

| Product | Quantity Sold | Total Sales | Total Profit |
|---|---|---|---|
| SOLE E35 Elliptical | 15 | 29,999.85 | -965.12 |
| Bushnell Pro X7 Jolt Slope Rangefinder | 11 | 6,599.89 | -255.95 |
| SOLE E25 Elliptical | 10 | 9,999.90 | -169.56 |

## 9. Key Insights

**More than half of the orders are late.** About 54.8% of orders are flagged as late. This is the largest operational issue in the data.

**Late delivery is a shipping-mode problem, not a region problem.** First Class is late about 95% of the time and Second Class about 77%, while Standard Class is late about 38%. In the region matrix, First Class stays above 91% in every region shown and Standard Class stays between roughly 31% and 43%. Region totals shown range from about 49.5% (Canada) to about 57.6% (Central Africa), so the region does not separate good deliveries from bad ones.

**The faster shipping modes miss their promise in a consistent way.** Every First Class order line takes exactly one day longer than promised (2 days against 1). Second Class is promised in 2 days and takes 4 on average, and 60% of its lines are late by two days or more. Standard Class averages the same real and scheduled days (4 and 4) but is spread evenly: about 40% arrive early, 20% on time, and 40% late. Resetting the First Class and Second Class promises would remove most of the lateness without changing operations.

**Sales are concentrated.** Consumers contribute about half of sales (51.93%). Europe and LATAM together account for roughly 58% of sales over the period.

**About 1 in 5 orders loses money.** 21.23% of orders have a negative total profit. The loss share varies a lot by category in the matrix, from about 10% (Sporting Goods, Golf Bags & Carts) to about 24–25% (DVDs, Health and Beauty).

**Categories with higher margins tend to have lower loss shares.** Sporting Goods (17.66% margin) and Golf Bags & Carts (17.46%) have loss shares near 10%, while DVDs (6.25%) and Health and Beauty (8.32%) are near 24%. This is an observation from the matrix, not proof of cause.

**Discounting lowers margin but does not change how many orders lose money.** From the lowest to the highest discount band, margin falls from 11.56% to 8.93%, while the share of loss-making orders stays between 19.0% and 19.7%. Average discount is also similar across the categories shown (about 9.3% to 10.1%), so it does not explain the differences between categories.

**Loss amounts follow sales volume.** Fishing, Cleats, and Camping & Hiking have the largest loss amounts, which are also among the largest categories. The loss share, not the loss amount, is what separates weak categories from strong ones.

**2017 sold less per order, not fewer orders.** Compared with 2016, 2017 sales fell 4.6% and orders rose 3.8%, so average order value dropped 8.1% (589.86 to 541.92). Profit fell only 0.9%, and margin rose from 10.65% to 11.06%. Sales in 2016 were almost flat against 2015 (-0.3%).

**Only a few products have negative total profit.** Two SOLE ellipticals and a Bushnell rangefinder are the only products with a negative total profit shown, each with fewer than 20 units sold.

## 10. Business Recommendations

1. **Reset the promised delivery times for First Class and Second Class.** The real time is about double the scheduled time for both. A realistic promise would cut late deliveries without any operational change.
2. **Review the carriers and processes behind First Class and Second Class** if the current promise must stay, to find why these modes miss it so consistently.
3. **Do not treat late delivery as a regional problem.** Regions behave similarly, so regional fixes are unlikely to help. Focus on shipping mode.
4. **Track late delivery by shipping mode as a standing KPI.** The overall rate hides large differences between modes.
5. **Investigate loss-making orders.** About 21% of orders lose money. The dataset has no cost columns, so the cause has to be found in cost, price, and shipping data outside this dataset.
6. **Review pricing and costs in categories with high loss shares and low margins,** such as Health and Beauty, DVDs, and Basketball.
7. **Review the few products with negative total profit,** such as the SOLE ellipticals and the Bushnell rangefinder, and decide whether to reprice or drop them.
8. **Treat discounts as a margin decision, not a loss decision.** Deep discounts cost about 2.6 margin points compared with the lowest band but do not change the share of losing orders, so set discount limits against a margin target.
9. **Look into the drop in average order value in 2017,** since order count grew while value per order fell.
10. **Add cost and stock-level data** to extend the analysis to profitability drivers, inventory turnover, and stockouts.

These recommendations are starting points for further analysis, not definitive business decisions.

## 11. Limitations

- **Unusually regular patterns.** Some results look too neat for operational data, for example every First Class line is exactly one day late. Market coverage also changes by year: LATAM has no sales in 2016 and USCA has none in 2015. The dataset may be partly generated, so findings describe this dataset and may not hold for a real business.
- **Market comparisons across years are not reliable.** Because markets appear and disappear between years, year-over-year change by market reflects data coverage, not performance. Year-over-year analysis is done on totals.
- **Two ways of measuring "late".** Late Delivery % uses the dataset's Late_delivery_risk flag. The delay-bucket chart compares real and scheduled days. They are close but not identical (for example, 95.18% of First Class orders are flagged late, while all First Class lines take longer than scheduled).
- **Loss Orders % is not additive across groups.** It is calculated per order. When it is split by a line-level attribute such as discount band or category, each order is evaluated only on the lines in that group, so group values can all sit below the overall value (all five discount bands are under the overall 21.23%).
- **Avg Discount % is a simple average** and is not weighted by sales.
- **No cost or stock data.** The causes of losses and inventory metrics cannot be analyzed.
- **Incomplete 2018.** Orders placed in 2018 are excluded.

## 12. Tools Used

- **Power BI Desktop:** report design, interactivity, navigation, drill-through, and visuals.
- **Power Query:** data cleaning, type conversion, and filtering.
- **DAX:** business measures, KPIs, calculated columns, and the calendar table.
- **Data Modeling:** one fact table, one date table, and a dedicated measures table.
- **Conditional Formatting:** color scales in the matrices.

## 13. Repository Contents

| File or Folder | Description |
|---|---|
| Power BI project files | The report and semantic model (data model, measures, and dashboard pages) |
| images/ | Dashboard screenshots, Power Query steps, and data model |
| README.md | Project documentation, methodology, results, and recommendations |

The raw dataset is not included in this repository because of its size. Download it from Kaggle or Mendeley Data and update the data source path in Power Query if you want to refresh the report.

GitHub does not display Power BI interactivity, so the screenshots in this README provide a visual preview of the analysis.

**Data Source:** DataCo Smart Supply Chain for Big Data Analysis, Kaggle and Mendeley Data.

## About the Author

**Ahmed Noby** | Aspiring Data Analyst

Interested in turning raw data into meaningful insights through data analysis, visualization, and business reporting.

Skills demonstrated in this project:

- Power BI: data modeling, interactive dashboards, navigation, drill-through, and conditional formatting
- Power Query: data cleaning and transformation
- DAX: measures, calculated columns, and time intelligence
- Data validation
- Data visualization and business reporting

### Live Power BI Dashboard

[Open the interactive Power BI Dashboard](YOUR_DASHBOARD_LINK)
