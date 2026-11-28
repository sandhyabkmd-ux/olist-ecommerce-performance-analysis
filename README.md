# Understanding Olist's E-commerce Performance

## Project Overview

This project explores e-commerce performance using the Olist dataset. The objective is to understand sales trends, product performance, seller contribution and delivery efficiency through data analysis.

I completed the data preparation and exploratory analysis using Python, with the aim of translating raw data into meaningful business insights.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI (dashboard development)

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

## Key Findings

- Total product sales value analysed: **R$1.40 million**.
- Total order items analysed: **11,455**.
- Unique orders: **10,000**.
- Highest monthly product revenue: **November 2017 – R$107,490.09**.
- Top revenue-generating product category: **Watches and Gifts**.
- Highest-volume product category: **Bed, Bath and Table**.
- Average delivery time: **11.92 days**.
- Approximately **90.5%** of order-item records were classified as delivered earlier than the estimated date.

## Data Limitations

- The supplied files did not include a customer unique identifier, so repeat-purchase behaviour could not be reliably measured.
- Some orders had incomplete delivery dates.
- Negative product prices were retained and documented because their exact business meaning could not be confirmed.
- Delivery performance analysis excludes records where the required delivery dates were unavailable.

## Project Files

- `01_Data_Quality_Assessment.ipynb` – Python notebook containing the data preparation, quality assessment and exploratory analysis.
- `olist_final_analysis.csv` – Final analytical dataset (to be added).

## Next Steps

- Complete the Power BI dashboard.
- Present key business insights through interactive visualisations.
- Publish the completed project as a data analytics portfolio.

---

*This is an independent data analytics portfolio project.*
