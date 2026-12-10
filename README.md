# 🛍️ Customer Purchase Analysis: Power BI Dashboard

An analysis of **3,900 retail transactions ($233K in revenue)** that evaluates customer behavior and the effect of discount and subscription programs, presented in an interactive **Power BI** dashboard.



## 📌 Business Questions
1. Who are the highest-value customers?
2. Do discounts and subscriptions increase spending?
3. Which products and seasons drive the most revenue?
4. Which customer segments are being missed?

## 📊 Dataset
- **Source:** WRITE_SOURCE_HERE (e.g., Kaggle link)
- **Size:** 3,900 transactions · XX columns
- **Key fields:** age, gender, category, purchase amount, season, discount, subscription status...

## 🔎 Key Insights
- 💰 Total revenue: **$233K**
- 🏷️ **Discounts and subscriptions did not increase** average spending
- 👩 **Female customers generate 32% of revenue** but were **excluded from both** the discount and subscription programs
- 📅 WRITE_A_SEASONAL_INSIGHT_HERE
- 📦 WRITE_A_PRODUCT_INSIGHT_HERE

## ✅ Recommendations
- Extend loyalty and discount programs to female customers
- Adjust inventory based on seasonal demand patterns
- Run targeted seasonal marketing campaigns

## 🗄️ SQL Analysis
SQL queries on an HR database using `GROUP BY`, `HAVING`, and aggregations. See the [`sql/`](sql/) folder.

```sql
-- Example
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 5000;
```
<!-- Replace with one of your real queries -->

## 🛠️ Tools
Power BI · DAX · Power Query · SQL · Excel

## 📁 Files
```
├── Customer_Analysis.pbix   # Power BI file
├── data/                    # dataset
├── sql/                     # SQL queries
├── images/                  # dashboard screenshots
└── README.md
```
