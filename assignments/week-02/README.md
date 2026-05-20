# Week 02 – Banking Product Adoption Prediction

## Task Overview
This assignment builds an end-to-end machine learning pipeline to predict whether a customer will adopt a new banking product using customer demographic information, banking activity, and engagement behaviour.

The project includes:
- Data loading and inspection
- Description of the business problem
- Identification and definition of the features and target variable
- Data cleaning
- Handling missing values
- Handling duplicate rows
- Handling categorical and numerical varaiables
- Data preprocessing
- Train/test split
- Applying preprocessing
- Training a simple baseline model (Logistic Regression model) 
- Model evaluation

---

## Files in This Folder
- week02_notebook.ipynb: Main Jupyter Notebook containing the complete machine learning pipeline
- outputs/: model outputs
- data_description.md: Description of the dataset and variables used

---

## Dataset or Input Source

### Dataset Name
Banking Product Adoption Dataset

### Description
The dataset contains customer demographic information, banking activity, and engagement behaviour used to predict whether a customer adopted a new banking product.

### Features Used
- Age
- Employment_Status
- Annual_Income
- Account_Balance
- Credit_Score
- Number_of_Products
- Online_Transactions
- Branch_Visits
- Mobile_App_User
- Marketing_Email_Opened
- Financial_Advisor_Contact
- Customer_Segment

### Target Variable
- Adopted_New_Product

---

## Methods Used
- Pandas and NumPy for data analysis
- Data inspection and exploration
- Missing value handling
- Duplicate row removal
- Data cleaning and preprocessing
- StandardScaler
- OneHotEncoder
- ColumnTransformer
- Train/Test Split
- Logistic Regression
- Accuracy evaluation
- Classification report
- Confusion matrix

---

## Key Results
- Successfully cleaned and preprocessed the dataset
- Removed duplicate rows and handled missing values
- Converted categorical variables for machine learning preprocessing
- Built a Logistic Regression baseline model
- Achieved approximately 81.43% model accuracy on the test dataset

---

## Responsible AI Reflection
One limitation of this model is that Logistic Regression may not capture highly complex relationships in the dataset. The dataset is also relatively small, which may affect prediction performance and generalization.

Potential Responsible AI concerns include:
- Possible bias in customer demographic data
- Privacy concerns involving customer financial information
- Need for human review before using predictions in real banking decisions
- Model interpretability limitations in business environments

---

## How to Run or Review
Open the .ipynb notebook directly in GitHub for review, or run the notebook in Jupyter Notebook or Google Colab after installing the required Python libraries such as:
- pandas
- numpy
- matplotlib
- scikit-learn
