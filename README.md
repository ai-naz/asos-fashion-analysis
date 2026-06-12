# ASOS Fashion Product Analysis

Exploratory data analysis of ASOS product listings to identify stockout patterns and lost revenue by brand.

## Overview

This project analyzes 18,000+ fashion product listings scraped from ASOS. The goal is to identify which brands and price segments suffer most from stockouts (out-of-stock sizes), and estimate the potential lost revenue.

## Dataset

- **Source**: ASOS product listings (`products_asos.csv`)
- **Size**: 18,378 rows
- **Features**: product URL, name, size availability, category, price, color, SKU, description, images

## Analysis

- Brand extraction from product descriptions
- Stockout rate calculation per product (out-of-stock sizes / total sizes)
- Lost revenue estimation (price × stockout count)
- Brand strategy analysis: price vs stockout rate vs lost revenue

## Key Finding

Brands with average price above £40 and stockout rate above 40% represent the highest missed revenue opportunity.

## Requirements
pandas
matplotlib
seaborn

## How to Run

1. Place `products_asos.csv` in the same folder as the notebook
2. Install dependencies: `pip install pandas matplotlib seaborn`
3. Run all cells in `asos_analysis.ipynb`
