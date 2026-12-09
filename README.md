🛍️ Customer Purchase Analysis: Excel · SQL · Python · Power BI

An end-to-end data analytics project on 3,900 retail transactions ($233,081 in revenue). It evaluates customer behavior and tests whether the company's discount and subscription programs actually increase spending. Tools used: Excel, SQL, Python (Pandas), and an interactive Power BI dashboard.

Power BI Dashboard

📌 Business Problem

The company relies on promo codes and subscriptions to encourage spending, but it is not clear these programs work.

Questions:

Do customers who used a discount, or who have a subscription, spend more?
Who generates the revenue, and who is excluded from the programs?
Which segments drive revenue, and where is the opportunity?
📊 Dataset
3,900 rows × 19 columns: demographics, product, category, season, rating, payment method, discount, subscription, and purchase history
No missing values or duplicate rows
🔎 Key Insights
#	Insight
1	🏷️ Discounts don't raise spending. The average purchase is $59.28 with a discount vs. $60.13 without
2	🔁 Subscriptions don't raise spending. The average is $59.49 for subscribers vs. $59.87 for non-subscribers
3	👩 Female customers generate 32% of revenue ($75K) but received 0 discounts and hold 0 subscriptions
4	👕 Clothing leads revenue with $104,264 (44.5% of purchases), followed by Accessories with $74,200
5	🍂 Seasonality: Footwear in Fall has the highest average purchase ($63.71). Outerwear in Spring has the lowest ($54.63)


✅ Recommendations
Review the discount program. It lowers margins without raising spending
Extend loyalty and subscription offers to female customers, an untapped third of revenue
Plan inventory around Clothing and Accessories, and time Footwear promotions for Fall

🧰 What I Did with Each Tool
Tool	Work
Excel	COUNTIF / AVERAGEIF functions, Pivot Tables (category revenue, season × category), charts
SQL	Queries on an HR database: filtering, GROUP BY, HAVING, aggregations (COUNT, AVG, MIN, MAX)
Python	Data loading, data quality checks, descriptive statistics, and EDA with Pandas
Power BI	Interactive dashboard with KPIs and slicers

📁 Files
File	Description
Customer_Purchase_Analysis.ipynb	Python EDA notebook
Customer_Purchase_Dashboard.pbix	Power BI dashboard
Final_Project_dataset.xlsx	Dataset + Excel analysis
Customer_Purchase_Analysis_Report.pdf	Full written report

🛠️ Tools

Excel · SQL · Python (Pandas, NumPy) · Power BI · Google Colab
