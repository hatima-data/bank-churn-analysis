# Bank Customer Churn Analysis (Microsoft Fabric + Power BI)

Analysis of why bank customers leave, using Microsoft Fabric (Copy job, Lakehouse), SQL, PySpark, Excel and a Power BI dashboard.

![Dashboard](images/dashboard.png)

## Data

Bank_churn.csv: 10,000 bank customers (country, gender, age, credit score, balance, number of products, active member). The Exited column shows whether the customer left the bank.

## What I did

- Loaded the CSV file into a Lakehouse table with a Fabric Copy job (10,000 rows read and written)
- Cleaned the data and fixed data types in a PySpark notebook
- Wrote SQL queries to calculate churn by country, gender, age group, activity and number of products
- Created summary tables for reporting
- Built a Power BI dashboard on top of the Lakehouse data
- Checked the main churn numbers with Excel pivot tables (they match the SQL and Power BI results)

## Key Findings

- Overall churn is 20.37%: 2,037 of 10,000 customers left.
- Germany has about twice the churn of France and Spain (32.4% vs 16.2% and 16.7%).
- Women leave more often than men (25.1% vs 16.5%).
- Inactive members churn more than active ones (26.9% vs 14.3%).
- Inactive women have the highest churn (32.1%), active men the lowest (11.2%).
- Customers aged 50-59 have the highest churn (56%).
- Customers with 2 products are the most stable (7.6% churn). Customers with 1 product churn at 27.7%, and these 5,084 customers make up 69% of all churned customers (1,409 of 2,037).
- Customers with 3 or 4 products churn almost always (82.7% and 100%), but these groups are small (266 and 60 customers).

These are relationships in the data, not proof of cause.

## Data loading

![Copy job](images/pipeline.png)

<details>
<summary>Excel pivot tables</summary>

Churn by country

![Pivot country](images/pivot_country.png)

Churn by gender and activity

![Pivot gender and activity](images/pivot_gender_activity.png)

Churn by number of products

![Pivot products](images/pivot_products.png)

</details>

## Files

- Bank_churn.csv: data
- bank-churn.ipynb: PySpark notebook
- Bank-churn.sql: SQL queries
- bank-churn.xlsx: Excel pivot tables
- bank-churn-dashboard.pbix: Power BI dashboard
- images/: screenshots

## Tools

Microsoft Fabric (Copy job, Lakehouse), PySpark, SQL, Excel (Pivot Table), Power BI

## Author

Hatima Muratova | Junior Data Analyst, open to remote work
[LinkedIn](https://linkedin.com/in/hatima-muratova-ba5399408) | [GitHub](https://github.com/hatima-data)
