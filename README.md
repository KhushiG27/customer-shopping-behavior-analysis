# 🛍️ Customer Shopping Behavior Analysis

An end-to-end data analysis project exploring customer purchasing patterns, loyalty segments, and business recommendations using Python and SQL.

---

## 📌 Project Overview

This project analyzes 3,900 retail customer transactions to answer real business questions around revenue, customer segmentation, product quality, and engagement. The goal is to translate raw data into actionable insights a business can use.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (Google Colab) | Data cleaning, EDA, visualization |
| Pandas | Data manipulation |
| Matplotlib & Seaborn | Charts and plots |
| SQLite | SQL-based business analysis |

---

## 📂 Project Structure

customer-shopping-behavior-analysis/ │ ├── customer_shopping_analysis.ipynb # Main notebook (cleaning + EDA + SQL) └── README.md # Project documentation

---

## 📊 Dataset

- **Source:** Customer Shopping Behavior Dataset
- **Size:** 3,900 rows × 18 columns
- **Key fields:** Age, Gender, Item Purchased, Category, Purchase Amount, Season, Review Rating, Subscription Status, Payment Method, Frequency of Purchases, Previous Purchases

---

## 🔍 Analysis Breakdown

### 1. Data Cleaning
- Standardized column names and text values
- Created boolean flags for Yes/No columns
- Built age groups and loyalty tiers for segmentation

### 2. Exploratory Data Analysis
- Customer demographics (gender split, age distribution)
- Purchase amount distribution and average spend by age group
- Revenue by category and top 10 purchased items
- Seasonal revenue patterns and category heatmap
- Subscription and discount impact on spending
- Loyalty tier distribution and average spend

### 3. SQL Analysis (10 Business Questions)
1. Which categories generate the most revenue?
2. Do subscribers spend more than non-subscribers per category?
3. Which states are the top 5 by total revenue?
4. What shipping method do high-value customers prefer?
5. What percentage of customers used promo codes by subscription status?
6. Which season has the highest average review rating?
7. What is the preferred payment method per purchase frequency?
8. Which high-volume items have low ratings (quality risk)?
9. How do loyalty tiers differ in discount and promo usage?
10. What share of revenue comes from the top 20% of customers?

---

## 💡 Key Findings

| # | Finding | Recommendation |
|---|---------|----------------|
| 1 | Clothing dominates revenue but has mixed review ratings | Review low-rated clothing items for quality issues |
| 2 | Subscribers spend more on average than non-subscribers | Invest in converting non-subscribers with a loyalty program |
| 3 | Promo codes are used more by subscribers | Redirect discount budget toward non-subscribers to drive conversion |
| 4 | Revenue is consistent across all 4 seasons | Marketing budget can be distributed evenly year-round |
| 5 | Some high-volume items have ratings below 3.5 | Flag these for supplier review before they hurt retention |
| 6 | Champion tier customers (41+ purchases) exist in good numbers | Create exclusive perks for this tier to reduce churn |

---

## ▶️ How to Run

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `customer_shopping_analysis.ipynb`
3. Run all cells in order (`Runtime → Run all`)
4. No additional setup needed — dataset loads directly from GitHub

---

## 👤 Author

**Khushi Gupta**
Aspiring Data Analyst
[GitHub](https://github.com/KhushiG27)
