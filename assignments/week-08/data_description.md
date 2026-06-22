## **Dataset Description**
### **Dataset Name**
CareBridge Patient Feedback Dataset

### **Purpose**
The dataset is used to analyse and automatically classify patient feedback into predefined service categories. The goal is to support efficient handling of patient complaints and experiences by routing feedback to the appropriate department. This helps improve response time, service quality, and overall patient satisfaction.

### **Features**
* FeedbackID
* VisitDate
* Channel
* City
* VisitType
* PatientType
* PatientFeedback *(main text feature)*
* FeedbackCategory *(target variable)*
* ServiceScore

### **Text and Target Variables**
* **Input Feature (X):** PatientFeedback
* **Target Variable (y):** FeedbackCategory

### **Machine Learning Problem**
Supervised Learning (Text Classification using NLP)

### **Model Type**
Multinomial Naive Bayes Classifier

### **Text Processing and Feature Engineering**
The dataset required several preprocessing steps before modelling, including:
* Converting text to lowercase
* Removing punctuation and special characters
* Removing stop words
* Tokenisation of text
* Lemmatization of words
* Cleaning using regular expressions
* Transforming text into numerical features using Bag-of-Words (CountVectorizer)
  
### **Notes**
The dataset required careful text preprocessing to prepare it for machine learning. Additional steps included:
* Handling inconsistent text formatting (e.g., uppercase feedback entries)
* Removing noise such as hashtags and clinic-specific identifiers (e.g., “#CareBridge”)
* Converting categorical text into structured numerical features for modelling
* Splitting data into training and test sets
* Applying cross-validation to validate model stability

The dataset is relatively small and structured, which may lead to strong model performance that may not fully reflect real-world variability in patient feedback.


* or align Week 6–7 data descriptions to match this exactly for consistency across your repo

