# Customer Segmentation using RFM Analysis

## 📌 Project Overview

This project performs Customer Segmentation using RFM (Recency, Frequency, Monetary) Analysis on an E-Commerce dataset. The objective is to identify valuable customer groups and provide business strategies for targeted marketing.

## 📊 Dataset Used

Online Retail II Dataset  
Source: Kaggle  
Contains transaction-level data including:
- Invoice Number
- Customer ID
- Invoice Date
- Quantity
- Unit Price
- Country

## 🛠 Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib

## 🔎 Project Steps

1. Loaded and explored dataset.
2. Cleaned data:
   - Removed null Customer IDs.
   - Removed cancelled invoices.
3. Converted Invoice Date to datetime format.
4. Created Total Amount column (Quantity × Unit Price).
5. Calculated RFM metrics:
   - Recency (Days since last purchase)
   - Frequency (Number of transactions)
   - Monetary (Total spending)
6. Applied quantile-based scoring to assign R, F, M scores.
7. Created combined RFM Score.
8. Segmented customers into groups such as:
   - Champions
   - Loyal Customers
   - At Risk
   - Potential Loyalists
   - Lost Customers
9. Visualized segment distribution using bar chart.
10. Exported final segmentation results to CSV file.

## 📈 Key Insights

- A small percentage of customers generate a large portion of revenue.
- Loyal and Champion customers should be prioritized for retention.
- At Risk customers require re-engagement strategies.
- Segmentation helps in personalized marketing and better ROI.

## 💼 Business Impact

RFM segmentation helps businesses:
- Improve customer retention
- Increase revenue
- Optimize marketing campaigns
- Enhance customer lifetime value
- Reduce churn rate

## 📂 Project Files

- task15_rfm.ipynb → Complete notebook implementation
- rfm_segments.csv → Final customer segmentation output
- segment_actions.txt → Business action plan per segment
- README.md → Project documentation

## 🎯 Conclusion

RFM Analysis is a powerful customer segmentation technique widely used in marketing analytics. This project demonstrates how data-driven insights can improve business targeting and decision-making.

-----------------------------------------------------

Developed as part of Data Analyst Internship – Task 15
