# GlowNest - Supply-chain-Performance

An Excel-based project to understand inventory problems, identify products that need replenishment, and compare supplier and shipping route performance.

## The Problem

GlowNest faces two inventory challenges:

- Best-selling products frequently run out of stock.
- Slow-moving products continue to pile up in the warehouse.

The goal of this project is to use supply chain data to identify where these problems occur and help make better inventory and replenishment decisions.

## Project Overview

I built an Excel tracker using a Supply Chain Analysis dataset from Kaggle. It combines inventory calculations, supplier comparisons, route analysis, and an interactive dashboard.

### Dashboard

The dashboard includes:

**KPI Cards**
- Total Products
- Products Needing Reorder
- Best-Sellers
- Overstocked Products
- Average Lead Days

**Charts**
- Stock Health
- Products to Order by Supplier
- Supplier Lead Time Comparison
- Routes Running Short
- Product Types Running Short
- Supplier Performance Score

**Interactive Filters**
- Supplier
- Route
- Product Type

## Key Analysis

### 1. Inventory Monitoring
- Daily demand calculation
- Safety stock estimation
- Reorder point calculation
- Days of inventory cover
- Stock shortage identification
- Inventory status classification

### 2. Reorder Planning

The reorder point is calculated using:

`Reorder Point = (Daily Demand × Lead Time) + Safety Stock`

This helps identify products that may need replenishment before stock runs out.

### 3. Supplier Scorecard

Suppliers are compared using:
- Number of products
- Average lead time
- Products requiring reorder
- Defect rate
- Failure rate
- Performance score

A lower score indicates better supplier performance.

### 4. Route Analysis

The tracker compares routes based on product count, average shipping time, and the percentage of products requiring replenishment.

### 5. Scenario Analysis

A planning scenario is included to examine the effect of:
- Increased demand
- Additional supplier lead time

The example scenario uses a 20% demand increase and five additional lead days.

## Workbook Structure

| Sheet | Purpose |
|---|---|
| `Raw_Data` | Original dataset |
| `Clean_Data` | Cleaned dataset |
| `Analysis` | Inventory calculations and performance summaries |
| `Dashboard` | Interactive dashboard |

## Dataset

**Source:** Kaggle – Supply Chain Analysis

[View Dataset](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

## Tools Used

- Microsoft Excel

## How to Use

1. Download the Excel workbook from this repository.
2. Open it in Microsoft Excel or a compatible spreadsheet application.
3. Review the dashboard and use the dropdown filters to explore the data.
4. Check the Analysis sheet for detailed calculations.
5. Update the source data and follow the workbook's refresh SOP when working with new records.

## Project Deliverables

- Excel tracker with interactive dashboard
- Inventory and reorder point calculations
- Supplier performance scorecard
- Scenario analysis
- Workbook refresh instructions (SOP)

---
