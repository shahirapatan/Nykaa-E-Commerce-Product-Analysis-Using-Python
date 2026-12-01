# Nykaa-E-Commerce-Product-Analysis-Using-Python
# Nykaa E-Commerce Product Analysis Using Python

Exploratory data analysis of **623 Nykaa product records**, covering pricing, customer ratings, review activity, brand performance and category mix.

---

## Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Visualizations](#visualizations)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)

---

## Overview

E-commerce catalogues hold a lot of signal about how customers respond to price, brand and category. This project cleans a Nykaa product dataset and analyses it with Python to answer one question:

> **How do price, rating, reviews and brand interact across Nykaa's product catalogue?**

## Objectives

- Analyse product distribution across categories
- Study the distribution of product prices and customer ratings
- Identify brands with the highest customer review volume
- Compare average price and rating across categories
- Examine relationships between price, rating and review count
- Present findings through clear visualizations

## Dataset

| Property | Detail |
|---|---|
| Source | GitHub, Nykaa EDA repository (a point-in-time CSV snapshot) |
| File | `Nykaa_Product_Review.csv` |
| Raw records / columns | 625 / 18 |
| Cleaned records / columns | 623 / 33 (original columns plus engineered `Cleaned_*` and category columns) |
| Unique product IDs | 573 (some IDs repeat with different product details and were kept) |
| Key fields | Product Name, Product Brand, Product Category, Product Price, Product Rating, Product Reviews Count |

## Project Structure

```
.
├── 01_Data_Collection/
├── 02_Dataset/
│   ├── Nykaa_Product_Review.csv        # raw data
│   └── Nykaa_Cleaned_Dataset.csv       # cleaned output
├── 03_Notebooks/
│   └── Nykaa_E-commerce_product_Analysis.ipynb
├── 04_Visualizations/                  # saved charts (PNG) and summary tables (CSV)
├── 05_Report/
└── README.md
```

## Methodology

**1. Data inspection:** checked shape, column names, data types, missing values and duplicates.

**2. Cleaning and preprocessing**

1. Recovered 15 misplaced category paths that had landed in the brand column
2. Grouped top-level categories into broader segments: Beauty & Personal Care, Mom & Baby, Healthcare, Men's Products, Appliances and Needs Review
3. Filled missing text fields (tags, contents, URL) with `Not Available` and missing categories with `Unknown`
4. Converted price, rating and review count to numeric types
5. Set 8 invalid decimal review counts to missing, since review counts must be whole numbers
6. Removed 2 exact duplicate rows, keeping repeated IDs whose product details differed
7. Flagged outliers with the IQR method (59 price and 95 review-count outliers) and **kept them**, as they reflect genuine premium or popular products
8. Left missing ratings and review counts blank rather than imputing artificial values

**3. Exploratory analysis:** distributions, category and brand aggregations, box and violin plots, and a correlation heatmap.

## Key Findings

| Metric | Result |
|---|---|
| Largest category | Beauty & Personal Care, 445 products (71.4%) |
| Average price | ₹1,016.84 (median ₹447, max ₹9,500) |
| Price distribution | Right-skewed: premium products pull the mean to about 2.3x the median |
| Average rating | 4.25 / 5 (median 4.3, middle 50% between 4.1 and 4.5) |
| Most reviewed brands | Nykaa Naturals (32,885), Biotique (30,726), Lakme (18,376) |
| Highest rated of the top 10 reviewed brands | Nivea (4.46) |
| Price vs Rating correlation | +0.146 (very weak) |
| Price vs Reviews correlation | −0.138 (very weak) |
| Rating vs Reviews correlation | +0.032 (almost none) |

**Takeaway:** price alone does not explain customer satisfaction or review volume. Brand popularity and product quality may matter more.

**Category comparison (rated products only)**

| Category | Products | Avg price (₹) | Avg rating |
|---|---:|---:|---:|
| Beauty & Personal Care | 445 | 927.77 | 4.23 |
| Needs Review | 112 | 1,166.45 | 4.27 |
| Mom & Baby | 25 | 1,494.72 | 4.19 |
| Healthcare | 21 | 1,053.37 | 4.51 |
| Men's Products | 18 | 1,371.67 | 4.53 |
| Appliances | 2 | 3,800.00 | no ratings |

> Healthcare, Mom & Baby and Men's Products have small rated samples (10, 7 and 16 products), so their rankings are directional rather than conclusive.

## Visualizations

The notebook saves these charts to `04_Visualizations/`:

- Category distribution (bar and pie)
- Price distribution and category-wise price boxplot
- Rating distribution, boxplot and violin plot
- Average price and average rating by category
- Top 10 brands by rating and by total reviews
- Price vs rating and price vs reviews scatter plots
- Correlation heatmap

## Limitations

- Uneven category distribution, dominated by Beauty & Personal Care
- Some ratings and review counts are missing
- No discount or availability fields in the source data
- 112 products still need category review
- The data is a snapshot and may not match current Nykaa listings

## Future Work

- Collect more records for under-represented categories from an authorised source
- Add discount and availability information
- Improve category classification to shrink the Needs Review group
- Run sentiment analysis on customer review text
- Refresh the dataset periodically using permitted methods

## Getting Started

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd <repository-folder>
```

**2. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Open the notebook**

```bash
jupyter notebook 03_Notebooks/Nykaa_E-commerce_product_Analysis.ipynb
```

> **Note:** the notebook currently reads and writes files using absolute Windows paths (for example `C:\Users\...\02_Dataset\`). Update these to relative paths such as `02_Dataset/Nykaa_Product_Review.csv` before running on your machine.

## Tech Stack

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · Regular Expressions

## Acknowledgements

Dataset sourced from the public Nykaa EDA repository on GitHub. This project is for educational and analytical purposes and is not affiliated with Nykaa.
