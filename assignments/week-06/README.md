# Week 06 – Restaurant Customer Revisit Prediction Using Decision Tree Classification

## Task Overview
The notebook applies supervised machine learning techniques to predict whether a restaurant customer is likely to revisit based on customer demographics, visit history, spending behaviour, service experience, and engagement patterns.

The notebook includes:
* Understanding the business problem
* Data loading and inspection
* Data cleaning and preprocessing
* Feature engineering and encoding
* Train/test data splitting
* Decision Tree model development
* Model evaluation using multiple metrics
* Cross-validation
* Overfitting and underfitting analysis
* Feature importance analysis
* Explainable AI using SHAP and LIME
* Fairness and bias assessment
* Business interpretation of results
  
## Business Problem
Customer retention is critical for restaurant profitability because returning customers often generate more revenue and require lower marketing costs than acquiring new customers.

The goal of this analysis is to develop a machine learning model that can predict whether a customer is likely to revisit the restaurant. These predictions can help management identify customers at risk of not returning and support targeted retention strategies, loyalty programs, and personalized marketing campaigns.

## Dataset
### Dataset Name
Restaurant Customer Revisit Dataset

### Description
The dataset contains restaurant customer information including demographics, visit behaviour, spending patterns, service experience, loyalty membership information, and customer satisfaction indicators.

The target variable is:
* **will_revisit**
  * 1 = Customer is likely to revisit
  * 0 = Customer is unlikely to revisit

## Features Used
Examples of features included in the analysis:
* Age Group
* Gender
* Region
* Membership Status
* Visits in Last 3 Months
* Days Since Last Visit
* Average Spend
* Wait Time Minutes
* Customer Rating
* Service Experience Indicators
* Loyalty and Engagement Variables

## Machine Learning Method
### Data Preprocessing
The dataset was prepared using several preprocessing steps:
* Missing value treatment
* Removal of identifier columns
* Encoding categorical variables using one-hot encoding
* Train-test split
* Separation of fairness-related variables for bias analysis

### Model Used
A **Decision Tree Classifier** was used to predict whether a customer will revisit the restaurant.

Additional analysis included:
* Cross-validation
* Feature importance analysis
* Overfitting and underfitting assessment
* SHAP explainability
* LIME local explanations
* Fairness and bias evaluation

## Main Results
### Model Performance
The Decision Tree model achieved:
* Accuracy: **81.94%**
* Precision: **82.35%**
* Recall: **58.33%**
* F1-Score: **68.29%**
The model correctly classified most customers and demonstrated reasonable predictive performance on unseen data.

### Cross-Validation Results
Five-fold cross-validation produced an average accuracy of approximately **76%**, indicating that the model performs consistently across different data splits while showing some variation depending on the sample used.

### Feature Importance
The most influential features included:
1. **Days Since Last Visit**
2. **Visits in Last 3 Months**
3. **Wait Time Minutes**

These variables had the strongest impact on customer revisit predictions.

## Business Insights
The analysis suggests that customer revisit behaviour is strongly influenced by recent engagement with the restaurant.

Customers who visited recently and visited more frequently within the last three months were significantly more likely to return. Service-related factors, particularly waiting time, also played an important role in retention outcomes.

These findings indicate that improving customer experience and maintaining regular customer engagement can increase the likelihood of repeat visits.

## Business Recommendations
Restaurant management can use these findings to:
* Identify customers at risk of not returning
* Develop targeted customer retention campaigns
* Improve service efficiency and reduce waiting times
* Reward frequent customers through loyalty programs
* Encourage inactive customers to return through personalized offers
* Monitor customer engagement trends over time

Using predictive analytics can help the restaurant make more informed decisions about customer retention and marketing investments.

## Explainable AI and Fairness Analysis
The project incorporated Explainable AI techniques including:
* SHAP (SHapley Additive Explanations)
* LIME (Local Interpretable Model-Agnostic Explanations)

These methods were used to understand why the model made specific predictions and to improve transparency.

Fairness analysis was conducted across:
* Gender
* Age Group
* Region

Results showed some differences in prediction accuracy across groups, highlighting the importance of monitoring potential bias before deploying predictive models in real-world business environments.

## Files in This Repository
* `week06_notebook.ipynb` – Complete machine learning analysis notebook
* `restaurant_customer_revisit_dataset.csv` – Dataset used for analysis
* `README.md` – Project overview and findings
* `data_description.md` – Dataset description and preprocessing summary

## Tools and Libraries Used
* pandas
* numpy
* matplotlib
* scikit-learn
* SHAP
* LIME

## Responsible AI Reflection
One limitation of this analysis is that customer behaviour can change over time due to factors that are not captured in the dataset, such as promotions, competition, economic conditions, or personal preferences. As a result, model predictions should be viewed as supportive insights rather than definitive outcomes.

Potential Responsible AI considerations include:
* Bias across demographic groups
* Unequal model performance across customer segments
* Limited representation of real-world customer behaviour
* Risk of over-relying on automated predictions

Predictive models should support managerial decision-making and customer relationship strategies rather than replace human judgment.

