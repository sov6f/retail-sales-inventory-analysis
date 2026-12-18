# Retail Sales Data Analysis

## Project Overview

This project focuses on analyzing synthetic retail data from Indian retail stores, covering store details, sales, orders, products, inventory, discounts, and quantities sold.

WPS Spreadsheet was used to clean and prepare the raw data, followed by exploratory analysis using PivotTables. Apache Superset was used to build an interactive dashboard to visualize sales performance and business trends.

The goal of this project was to identify the best-selling products, analyze revenue performance, and explore sales patterns across stores, regions, and product categories.

## Business Questions

The analysis aims to answer the following business questions:

- What is the overall revenue and total sales volume?
- Which products are the most popular based on quantity sold?
- Which product categories generate the highest revenue?
- How does revenue change over time?
- Which regions contribute the most to total revenue?
- Which stores perform best in terms of revenue and quantity sold?

## Dataset

The project uses a synthetic dataset representing Indian retail store operations, covering sales transactions, products, store locations, and inventory.

The dataset includes order dates, product names and categories, quantities sold, selling prices, discounts, inventory levels, and store regions.

Files:

- `raw_retail_sales_inventory_dataset.xlsx` – Original dataset containing messy and inconsistent data.
- `cleaned_retail_sales_inventory_dataset.xlsx` – Cleaned dataset containing the prepared data, analysis sheet, and PivotTables.
- `analysis.csv` – Exported from the cleaned workbook's Analysis sheet and imported into Apache Superset as the dashboard data source.

## Data Cleaning

The raw dataset was cleaned and prepared using WPS Spreadsheet.

The cleaning process involved:
- Identifying and handling missing values.
- Correcting inconsistent data formats.
- Cleaning and standardizing product categories.
- Handling invalid and inconsistent values.
- Preparing the dataset for analysis.

A Cleaning Log sheet was maintained to document the cleaning process.

## Exploratory Data Analysis

Exploratory Data Analysis was performed using PivotTables in WPS Spreadsheet to examine sales performance and identify patterns in the dataset.

The analysis focused on:
- Monthly revenue trends
- Revenue performance across product categories
- Regional sales performance
- Store-level revenue and quantity sold
- Top 10 products by quantity sold

These analyses helped identify sales trends, high-performing regions and stores, and products with the highest demand.

## Dashboard

An interactive sales analytics dashboard was created using Apache Superset to visualize the findings from the data analysis.

### Key Performance Indicators (KPIs)
- Total Revenue
- Total Orders
- Total Units Sold

### Visualizations
- Monthly Revenue Trend
- Revenue by Category
- Revenue by Region
- Store Performance
- Top 10 Products by Quantity Sold

### Filters
- Year
- Region
- Category

The dashboard allows users to explore sales performance and compare results across different time periods, regions, product categories, and stores.

### Dashboard Preview

![Retail Sales Dashboard](dashboard/retail-sales-inventory-dashboard.jpg)

### Interactive Dashboard Configuration

The exported Superset dashboard configuration is available in the configuration/ folder for users who want to explore the dashboard interactively.

Setup:

1. Install and run Apache Superset.
2. Download configuration/retail-sales-inventory.zip.
3. Import the ZIP bundle into your Superset instance.
4. Configure the dataset or database connection if prompted.
5. Open the dashboard and explore the visualizations using the Year, Region, and Category filters.

>**Note:** Apache Superset must be installed and running locally to use the interactive dashboard. The exported configuration is not a publicly hosted dashboard.

## Key Insights

- The dataset recorded total revenue of approximately ₹3.87 crore across 6,157 orders.
- A total of 29,561 units were sold during the analysis period.
- The West region generated the highest revenue, contributing approximately ₹1.79 crore.
- Electronics was the highest-revenue category, generating approximately ₹1.35 crore.
- Store S01 recorded the highest revenue among stores, at approximately ₹51.3 lakh.
- Basmati Rice 5kg was the best-selling product by quantity, with approximately 2,660 units sold.

## Tools Used

- **WPS Spreadsheet** – Data cleaning, data preparation, PivotTables, and exploratory analysis.
- **Apache Superset** – Interactive dashboard creation, KPI visualization, and sales performance analysis.
- **Excel (.xlsx)** – Format used to store the raw and cleaned datasets.
- **CSV** – Exported the prepared Analysis sheet into CSV format for importing the dataset into Apache Superset.

## Project Structure

```
retail-sales-inventory-analysis/
├── configuration
│   └── retail-sales-inventory.zip
├── dashboard
│   └── retail-sales-inventory-dashboard.jpg
├── data
│   ├── cleaned_data
│   │   ├── analysis.csv
│   │   └── cleaned_retail_sales_inventory_dataset.xlsx
│   └── raw_data
│       └── raw_retail_sales_inventory_dataset.xlsx
└── README.md
```
