# Customer Churn Analysis – Power BI Dashboard

## Project Overview
This project analyses customer churn for a simulated subscription-based fitness business using a Peloton-style business scenario.

The objective is to understand customer churn patterns, identify factors associated with cancellations, analyse customer engagement and recommend strategies to improve customer retention.

## Business Problem
The business wants to understand:
- What percentage of customers cancel their subscriptions?
- Which subscription types and acquisition channels have higher churn?
- How does customer engagement differ between active and churned customers?
- What actions can help improve customer retention?

## Tools & Technologies
- Python
- Pandas
- Jupyter Notebook
- Power BI
- DAX

## Dataset
- 4,200 customer subscription records
- 30,525 cleaned monthly usage records
- Subscription details, customer demographics, acquisition channels, device information, cancellation reasons and usage activity.

## Key Findings

1. **Overall Churn:** 42.1% of customers (1,768 out of 4,200) churned.
2. **Subscription Type:** Monthly subscribers had a 51.18% churn rate, compared with 26.38% for annual subscribers.
3. **Acquisition Channel:** Promotional customers had the highest churn rate (50.79%), while referral customers had the lowest (33.81%).
4. **Customer Engagement:** Churned customers averaged 2.9 workouts per recorded month, compared with 4.9 among active customers.
5. **Active Minutes:** Churned customers averaged 87 active minutes per recorded month, compared with 145 for active customers.
6. **Cancellation Reasons:** Among customers who provided a cancellation reason, 41.13% selected not using the service enough.

## Business Recommendations

- Introduce early engagement programmes for new subscribers.
- Encourage monthly subscribers to explore longer-term plans.
- Review promotional acquisition campaigns and customer quality.
- Improve the Android customer experience.
- Use personalised workout reminders and class-booking incentives.
- Strengthen proactive customer support.

## Power BI Dashboard

The dashboard contains two pages:

**Page 1 – Executive Overview**
- Total Customers
- Active Customers
- Churned Customers
- Churn Rate
- Churn analysis by subscription type, acquisition channel, device and age group.

**Page 2 – Customer Engagement & Usage Analysis**
- Total Workouts
- Total Active Minutes
- Total Classes Booked
- Total Support Tickets
- Engagement comparisons by churn status.
- Key customer engagement insights.

## Project Structure

```text
Customer-Churn-Analysis/
│
├── customer_churn_final.csv
├── customer_churn_analysis.ipynb
├── Customer_Churn_Analysis.pbix
├── page1_executive_overview.png
├── page2_customer_engagement.png
└── README.md
```
## Project Files

- [Python Analysis Notebook](customer_churn_analysis.ipynb)
- [Power BI Dashboard](Customer_Churn_Analysis.pbix)
- [Cleaned Dataset](customer_churn_final.csv)
- [Executive Overview Screenshot](page1_executive_overview.png)
- [Customer Engagement Screenshot](page2_customer_engagement.png)
  
## Limitations
- The dataset represents a simulated business scenario, not official Peloton customer data.
- Findings describe associations and do not establish causation.
- Usage comparisons are based on recorded monthly observations, which may differ in length across customers.
- The observation cutoff used for tenure analysis is assumed to be December 31, 2025.

## Conclusion
This project demonstrates practical skills in data cleaning, exploratory data analysis, customer behaviour analysis, DAX measures and interactive Power BI dashboard development.
## Power BI Dashboard

## Power BI Dashboard

### Page 1 – Executive Overview
![Executive Overview](page1_executive_overview.png)

### Page 2 – Customer Engagement & Usage Analysis
![Customer Engagement Analysis](page2_customer_engagement.png)
