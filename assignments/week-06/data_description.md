# Dataset Description
## Dataset Name
Restaurant Customer Revisit Dataset

## Purpose
The dataset is used to predict whether a restaurant customer is likely to revisit the restaurant based on customer demographics, visit history, spending behaviour, service experience, and engagement patterns. The goal is to support customer retention strategies, improve customer satisfaction, and assist business decision-making through predictive analytics.

## Features
* Age_Group
* Gender
* Region
* Membership_Status
* Visits_Last_3_Months
* Days_Since_Last_Visit
* Average_Spend
* Wait_Time_Minutes
* Customer_Rating
* Service_Experience
* Loyalty_Program_Status
* Customer_Engagement_Metrics
* Other customer behaviour and demographic variables

### Target Variable
* Will_Revisit
  * 1 = Customer likely to revisit
  * 0 = Customer unlikely to revisit

## Machine Learning Problem
**Supervised Learning (Binary Classification)**
The objective is to classify customers into two groups based on their likelihood of revisiting the restaurant.

## Classification Method
**Decision Tree Classifier**
The model learns decision rules from historical customer data to predict future revisit behaviour.

## Notes
The dataset required several preprocessing steps, including:
* Handling missing values
* Removing irrelevant identifier columns
* Encoding categorical variables using one-hot encoding
* Splitting data into training and testing sets
* Evaluating model performance using accuracy, precision, recall, and F1-score
* Performing cross-validation to assess model stability
* Analysing feature importance
* Applying SHAP and LIME for model explainability
* Conducting fairness analysis across demographic groups

The final Decision Tree model was used to predict customer revisit behaviour and identify the factors that most influence customer retention.

