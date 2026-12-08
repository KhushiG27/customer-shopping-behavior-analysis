# Customer Shopping Behavior Analysis

An analysis of 3,900 retail transactions to understand what drives customer spending, how loyalty segments behave, and where the business can improve revenue and retention.

## What This Project Is About
I wanted to explore a real retail problem — specifically: who are the most valuable customers, what do they buy, and are the current loyalty and discount strategies actually working? The findings surprised me in a few places.

## Tools Used
| Tool | What I Used It For |
|---|---|
| Python (Google Colab) | Data cleaning, EDA, visualization |
| Pandas | Data manipulation |
| Matplotlib & Seaborn | Charts and plots |
| SQLite | Business questions via SQL queries |
| Power BI | Interactive dashboard (3 pages: Overview, Customer Segments, Product Performance)|

## Dataset
- **Source:** [Customer Shopping Behavior Dataset (Kaggle)](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset)
- **Size:** 3,900 rows, 18 columns
- **Key fields:** Age, Gender, Item Purchased, Category, Purchase Amount, Season, Review Rating, Subscription Status, Payment Method, Frequency of Purchases, Previous Purchases

## What I Did

### Data Cleaning
- Standardized column names and text values
- Created boolean flags for Yes/No columns
- Built age groups and loyalty tiers based on purchase history for segmentation

### Exploratory Data Analysis
- Customer demographics — gender split and age distribution
- Purchase amount distribution and average spend by age group
- Revenue by category and top 10 purchased items
- Seasonal revenue patterns and category heatmap
- Subscription and discount impact on spending
- Loyalty tier distribution and average spend

### SQL Analysis
I wrote 10 SQL queries to answer specific business questions:
1. Which categories generate the most revenue?
2. Do subscribers spend more than non-subscribers?
3. Which states are the top 5 by total revenue?
4. What shipping method do high-value customers prefer?
5. What percentage of customers used promo codes by subscription status?
6. Which season has the highest average review rating?
7. What is the preferred payment method per purchase frequency?
8. Which high-volume items have low ratings (quality risk)?
9. How do loyalty tiers differ in discount and promo usage?
10. What share of revenue comes from the top 20% of customers?

## Key Findings
- Clothing generates $104,264 in revenue — 44% of total — but has mixed review ratings worth investigating
- Subscribers and non-subscribers spend almost the same ($59.49 vs $59.87) — the loyalty program isn't driving higher spend
- Subscriber vs non-subscriber avg spend is nearly identical ($59.49 vs $59.87) — the loyalty program isn't driving higher spend, suggesting the subscription model needs rethinking
- Revenue is nearly identical across all 4 seasons — no peak period, so marketing spend can be distributed evenly
- The top 20% of customers account for 31% of total revenue — a mild concentration worth monitoring

## Dashboard
Built an interactive Power BI dashboard with 3 pages:

- **Overview** — Total revenue ($233K), total customers (3.9K), avg order value ($59.76), revenue by category and seasonal revenue breakdown
- **Customer Segments** — Avg spend by subscription status, loyalty tier distribution, promo code usage by subscription
- **Product Performance** — Top items by revenue, avg review rating by category, revenue by season

## How to Run
1. Open [Google Colab](https://colab.research.google.com)
2. Upload `customer_shopping_analysis.ipynb`
3. Run all cells in order (Runtime → Run all)
4. Dataset loads directly from GitHub — no additional setup needed

## Author
**Khushi Gupta** — Aspiring Data Analyst
[GitHub](https://github.com/KhushiG27)
