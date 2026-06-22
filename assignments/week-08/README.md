# **Week 08 – CareBridge Patient Feedback Classification Using NLP (Naive Bayes)**

## **Task Overview**
This assignment applies Natural Language Processing (NLP) and supervised machine learning techniques to classify patient feedback into predefined service categories. The objective is to automatically organise patient comments into meaningful groups to support faster issue resolution and improve operational decision-making within a healthcare clinic environment.

The notebook includes:
* Understanding the business problem
* Loading and inspecting the dataset
* Data cleaning and preprocessing
* Text transformation using Bag-of-Words
* Feature extraction
* Model training using Naive Bayes classifier
* Model evaluation using accuracy, confusion matrix, and classification report
* Cross-validation for model validation
* Business interpretation of results
* Limitations and responsible AI considerations

## **Business Problem**
CareBridge Clinic receives a large volume of patient feedback through multiple channels such as email surveys, patient portals, phone transcripts, and front desk notes. Manually sorting this feedback into categories is time-consuming and inefficient.

The goal of this project is to build a machine learning model that can automatically classify patient feedback into service-related categories such as Billing_Insurance, Staff_Service, Appointment_Scheduling, Online_Portal, Facility, and Wait_Time. This will help the clinic quickly identify recurring issues and improve service delivery.

## **Dataset**
### **Dataset Name**
CareBridge Patient Feedback Dataset

### **Description**
The dataset contains structured records of patient feedback collected from different clinic locations and service channels. Each record includes demographic and visit-related information as well as a written feedback comment.

### **Text Column Used**
* PatientFeedback

### **Target Variable**
* FeedbackCategory

## **Preprocessing Steps**
The following text preprocessing steps were applied to prepare the data for modelling:
* Conversion to lowercase
* Removal of punctuation
* Removal of stop words
* Tokenisation
* Lemmatization
* Text cleaning using regular expressions

After preprocessing, the text was transformed into numerical features using the Bag-of-Words (CountVectorizer) approach.

## **Model Used**
A Multinomial Naive Bayes classifier was used for this task.

This model was selected because it performs well on text classification problems and works effectively with word frequency-based features.

## **Clustering / Classification Method**
The dataset was split into training and test sets, and a Naive Bayes model was trained on the Bag-of-Words representation of the patient feedback.

Model performance was further validated using 5-fold cross-validation to ensure stability of results across different data splits.

## **Main Results**
The model achieved the following results:
* **Accuracy:** 100% on test data
* **Cross-validation scores:** [1.0, 1.0, 1.0, 1.0, 1.0]
* **Mean CV Accuracy:** 1.0
* **Confusion Matrix:** Perfect classification across all categories

All feedback entries were correctly classified into their respective service categories.

## **Business Insight**
The analysis shows that patient feedback naturally groups into clear operational categories such as appointment scheduling, billing issues, online portal challenges, staff interactions, and facility concerns.

This indicates that most patient concerns are service delivery-related rather than clinical, highlighting key operational areas where improvements can significantly enhance patient experience and satisfaction.

## **Business Recommendation**
CareBridge Clinic should use automated feedback classification to improve operational efficiency and service quality.

Key recommendations include:
* Route billing-related complaints directly to the finance team for faster resolution
* Monitor appointment scheduling issues to reduce booking delays and system mismatches
* Improve online portal usability based on recurring digital access complaints
* Use staff service feedback to support training and performance improvement
* Track facility-related issues to improve physical environment quality

Automating feedback classification can help the clinic respond faster to patient concerns and improve overall service delivery.

## **Files in This Repository**
* `week08_notebook.ipynb` – NLP classification analysis notebook
* `Patient_Feedback_Dataset.csv` (or original dataset file) – Dataset used for analysis
* `README.md` – Project overview and findings

## **Tools and Libraries Used**
* pandas
* numpy
* scikit-learn
* nltk
* matplotlib

## **Responsible AI Reflection**
One limitation of this analysis is that the dataset is relatively small and highly structured, which may lead to overly optimistic model performance. The perfect classification accuracy suggests that the model may have learned strong keyword patterns that may not generalise well to more complex real-world data.

In real healthcare environments, patient feedback is often more diverse, ambiguous, and noisy. This means the model may not perform at the same level when exposed to larger or less structured datasets.

There is also a risk of over-reliance on automated classification systems without human validation. Misclassification in real-world deployment could lead to feedback being routed to the wrong department.

Therefore, this model should be used as a decision-support tool rather than a replacement for human judgment.



