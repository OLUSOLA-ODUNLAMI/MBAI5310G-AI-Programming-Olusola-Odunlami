# Dataset Description

## Dataset Name

BranchEdge Coffee Profit Risk Dataset

## Description

This dataset contains operational, financial, customer, staffing, and location-related information from BranchEdge Coffee franchise branches. The dataset is used to predict whether a branch is at risk of missing its monthly profit target.

## Features

- City_Tier
- Location_Type
- Store_Format
- Monthly_Foot_Traffic
- Average_Order_Value
- Monthly_Marketing_Spend
- Discount_Rate_Pct
- Labor_Cost_Ratio_Pct
- Rent_Cost_Ratio_Pct
- Food_Waste_Pct
- Online_Rating
- Competitor_Count_1km
- Delivery_Order_Share_Pct
- Staff_Turnover_Pct
- Manager_Experience_Years
- Loyalty_Member_Share_Pct
- Avg_Wait_Time_Min
- Local_Event_Days

## Excluded Column

- Branch_ID
  (Used only as a branch identifier and not included in model training.)

## Target Variable

### Profit_Risk

- 0 = Not currently at risk
- 1 = At risk of missing the monthly profit target

## Notes

The dataset was cleaned before model training by:

- Removing duplicate rows
- Handling missing values
- Filling numerical missing values using the median
- Filling categorical missing values using the mode
- Encoding categorical variables using OneHotEncoder
- Splitting the dataset into training and testing sets

The processed dataset was then used to train and evaluate a Decision Tree classification model using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Feature importance analysis

