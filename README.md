# Understanding Olist's E-commerce Performance

## Project Overview

This project explores e-commerce performance using the Olist dataset. The objective is to understand sales trends, product performance, seller contribution and delivery efficiency, and to translate the analysis into practical business insights.

The project combines data preparation and exploratory analysis in Python with a four-page report developed in Power BI.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI

## Project Workflow

### 1. Data Loading and Quality Assessment

- Loaded and inspected the orders, order items and products datasets.
- Examined data types, missing values and duplicate records.
- Identified inconsistencies and potential data-quality issues.

### 2. Data Cleaning and Preparation

- Removed exact duplicate records.
- Corrected an inconsistent freight value.
- Converted date columns into appropriate datetime formats.
- Handled missing product categories.
- Retained and documented unusual values rather than making unsupported assumptions.

### 3. Data Integration and Transformation

- Merged the three datasets using appropriate identifiers.
- Created calculated fields for purchase month, delivery time and delivery performance.
- Prepared the final analytical dataset for further analysis.

### 4. Exploratory Data Analysis

Analysed the data to understand:

- Monthly sales and order trends.
- Product category revenue and sales volume.
- Seller performance.
- Average delivery time and delivery status.
- Order status distribution.
- Pricing patterns and unusual transactions.

### 5. Power BI Reporting

Developed a four-page Power BI report to present the main findings:

- **Sales Overview:** key performance indicators and monthly product revenue trend.
- **Product Analysis:** product category revenue, item volumes and average product price.
- **Seller Performance:** seller contribution by revenue and item volume.
- **Delivery Analysis:** average delivery time, delivery status distribution, monthly delivery time and category-level delivery performance.

## Key Findings

- Total product sales value analysed: **R$1.40 million** (product price value; not profit).
- Total order items analysed: **11,455**.
- Unique orders: **10,000**.
- Highest monthly product revenue: **November 2017 – R$107,490.09**.
- Top revenue-generating product category: **Watches and Gifts**.
- Highest-volume product category: **Bed, Bath and Table**.
- Average delivery time: **11.92 days**.
- At order level, **9,789 of 10,000 orders (97.89%)** had a delivered status.
- In the delivery-date comparison, approximately **90.5% of order-item records** were classified as delivered earlier than the estimated date.

## Data Limitations

- The supplied files did not include a customer unique identifier, so repeat-purchase behaviour could not be reliably measured.
- Some orders had incomplete delivery dates, so delivery performance could not be compared for every record.
- Negative product prices were retained and documented because their exact business meaning could not be confirmed.
- Delivery status is calculated at order-item level, while the order-status summary is calculated at unique order level. These measures therefore use different record counts.
- The available data shows delivery outcomes but does not explain the causes of late deliveries.

## Project Files

- `01_Data_Quality_Assessment.ipynb` – Python notebook containing the data preparation, quality assessment and exploratory analysis.
- `olist_final_analysis.csv` – Final analytical dataset (to be added to the repository).

## Further Portfolio Updates

- Add the final analytical CSV and selected Power BI report screenshots or an exported PDF to the repository.
- Include a short presentation of the business insights and recommendations.

---

*This is an independent data analytics portfolio project.*
