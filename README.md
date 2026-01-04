# Customer Shopping Behavior Analysis

## Project Overview
This project analyzes customer shopping behavior using transactional retail data to identify spending patterns, customer segments, product preferences, and loyalty trends. The objective is to generate actionable insights that can help improve customer engagement, optimize marketing strategies, and support business decision-making.

The analysis combines Python for data preparation, SQL for structured business analysis, and Power BI for interactive visualization.

---

## Dataset Overview
- Records: 3,900 customer transactions  
- Columns: 18  

### Key Data Attributes
- **Customer Demographics:** Age, Gender, Location, Subscription Status  
- **Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color  
- **Shopping Behavior:** Discounts, Promo Codes, Previous Purchases, Purchase Frequency, Review Ratings, Shipping Type  

### Data Quality Notes
- 37 missing values in the `review_rating` column
- Inconsistent column naming fixed during preprocessing
- Redundant feature (`promo_code_used`) removed after validation

---

## Tools & Technologies
- **Python:** pandas, numpy, SQLAlchemy  
- **SQL:** MySQL  
- **Visualization:** Power BI  
- **Version Control:** Git & GitHub  

---

## Data Preparation (Python)
- Loaded and explored the dataset using pandas  
- Handled missing review ratings using median imputation by product category  
- Standardized column names to snake_case  
- Engineered new features:
  - `age_group` based on customer age bins  
  - `purchase_frequency_days` from purchase history  
- Connected Python to MySQL and loaded the cleaned dataset for SQL analysis  

---

## Data Analysis (SQL)
Business-focused queries were written in MySQL to answer key questions, including:
- Revenue contribution by gender  
- High-spending customers who used discounts  
- Top 5 products by average review rating  
- Average purchase comparison between Standard and Express shipping  
- Subscriber vs. non-subscriber spending behavior  
- Products most dependent on discounts  
- Customer segmentation (New, Returning, Loyal)  
- Relationship between repeat purchases and subscriptions  
- Revenue contribution by age group  

---

## Visualization (Power BI)
An interactive dashboard was created to highlight:
- Revenue and purchase trends  
- Customer segmentation insights  
- Product performance and ratings  
- Impact of shipping type and discounts  

The dashboard is designed to help stakeholders quickly identify patterns and make data-driven decisions.

---

## Key Business Insights
- Subscribers contribute higher average spend and long-term value  
- Loyal and repeat customers are strong candidates for targeted rewards  
- Some products rely heavily on discounts, impacting margins  
- Express shipping users show higher average purchase values  
- Specific age groups contribute disproportionately to total revenue  

---

## Business Recommendations
- Strengthen subscription offerings with exclusive benefits  
- Implement loyalty programs to convert repeat buyers into loyal customers  
- Re-evaluate discount strategies for margin-heavy products  
- Promote top-rated and best-selling products more aggressively  
- Use targeted marketing based on age group and shipping preference  

---

## Repository Structure
├── python/jupyter_file
│ └── data_cleaning_and_preparation.ipynb
├── sql/
│ └── sql_queries.sql
├── power_bi/
│ └── customer_behaviour_dashboard.pbix
├── final_presentation/
│ └── Unlocking-Customer-Insights.docx
└── README.md



---

## Author
Arpit  
(Data Analyst | Python | SQL | Power BI)

