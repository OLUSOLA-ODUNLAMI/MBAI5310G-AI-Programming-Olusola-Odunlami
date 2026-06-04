# Week 05 – StayEase Customer Segmentation Using K-Means Clustering

## Task Overview

This assignment applies unsupervised machine learning techniques to discover customer booking patterns and segment hotel customers into meaningful groups using K-Means clustering.

The project includes:

* Understanding the business problem
* Data loading and inspection
* Data cleaning and preprocessing
* Feature selection for clustering
* Feature scaling using StandardScaler
* Elbow Method for cluster selection
* K-Means clustering
* Cluster analysis and interpretation
* Data visualization
* Business recommendations
* Responsible AI reflection

## Business Problem

StayEase Boutique Hotels wants to better understand customer booking behaviour by identifying groups of customers with similar characteristics. Customer segmentation can help the business improve marketing campaigns, loyalty programs, customer retention strategies, pricing decisions, and personalised guest experiences. The goal is to discover meaningful customer segments that can support data-driven business decisions.

## Dataset

### Dataset Name

StayEase Hotel Booking Dataset

### Description

The dataset contains hotel reservation records that describe customer booking behaviour, trip characteristics, customer history, and revenue-related information.

### Features Used for Clustering

* Lead_Time_Days
* Weekend_Nights
* Weekday_Nights
* Adults
* Children
* Previous_Cancellations
* Repeated_Guest
* Special_Requests
* Average_Daily_Rate
* Loyalty_Points

## Clustering Method

The dataset was preprocessed and numerical features were scaled using StandardScaler.

K-Means clustering was applied to identify customer groups with similar booking behaviours. The Elbow Method was used to determine the optimal number of clusters, and a final K-Means model with **3 clusters** was selected.

## Main Results

Three customer segments were identified:

### Cluster 0 – High-Risk Loyalty Customers

* Highest number of previous cancellations
* High loyalty point balances
* Moderate room rates
* Mix of returning customers

### Cluster 1 – New or Occasional Guests

* Very low loyalty points
* Few previous cancellations
* Mostly non-repeated guests
* Moderate booking value

### Cluster 2 – Loyal Repeat Customers

* Highest loyalty point balances
* Repeated guests
* Low cancellation history
* Consistent booking behaviour

The largest segment was Cluster 2, followed by Cluster 1, while Cluster 0 represented a smaller group of customers with higher cancellation tendencies.

## Business Recommendation

StayEase should use these customer segments to develop targeted marketing and customer retention strategies:

* Reward loyal repeat customers with exclusive offers and loyalty benefits.
* Encourage occasional guests to join loyalty programs and increase engagement.
* Monitor high-risk customers with a history of cancellations and use reminder communications or flexible rebooking options.
* Develop personalised promotions based on customer segment characteristics.

Using customer segmentation can help StayEase improve customer satisfaction, increase retention, reduce cancellation-related losses, and support more effective marketing decisions.

## Files in This Repository

* `week05_notebook.ipynb` – Complete clustering analysis notebook
* `stayease_hotel_booking_cancellation_dataset.xlsx` – Dataset used for analysis
* `README.md` – Project overview and findings

## Tools and Libraries Used

* pandas
* numpy
* matplotlib
* scikit-learn

## Responsible AI Reflection

One limitation of this analysis is that K-Means clustering forces customers into groups even when real customer behaviour may overlap across segments. The dataset may also not capture all factors influencing customer behaviour.

Potential Responsible AI considerations include:

* Bias in historical customer data
* Overgeneralisation of customer groups
* Risk of unfair treatment if clusters are used without human review
* Need for managerial judgment when making marketing and customer service decisions

Customer segmentation should support business decision-making rather than replace human judgment.

