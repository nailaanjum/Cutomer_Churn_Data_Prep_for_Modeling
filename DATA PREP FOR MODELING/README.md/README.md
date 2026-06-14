Music Streaming Customer Churn — Data Preparation for Predictive Modeling
Project Overview
Music streaming is one of the most competitive industries in the world, where retaining subscribers is far more valuable than acquiring new ones. This project works with three months of real customer and listening behavior data from a music streaming platform, with the long-term goal of enabling a supervised machine learning model that can flag at-risk subscribers before they cancel.
This project's scope: transforming raw, messy customer and listening data into a single, clean, modeling-ready dataset — the essential foundation that any churn prediction model depends on.
Business Problem
The client's vision is a predictive churn model that identifies subscribers likely to cancel, enabling proactive retention efforts. However, a model is only as reliable as the data it learns from. Before any modeling can begin, the raw data — spread across two separate files, full of missing values, inconsistent formatting, and unjoined listening history — needs to be cleaned, explored, and structured.
Project Workflow
1. Scope — Define the data preparation goal in support of a future supervised learning model.
2. Gather Data — Load customer data (maven_music_customers.csv) and listening history (maven_music_listening_history.xlsx) into Python.
3. Clean Data

Convert data types to appropriate numeric and datetime formats
Identify and resolve missing data, inconsistent text/typos, duplicate rows, and outliers
Engineer new columns: a Cancelled flag and a cleaned Email field

4. Exploratory Data Analysis (EDA)

Examine how membership length relates to cancellation
Compare discount status between cancelled and active customers
Join listening history with customer data to calculate session counts per customer
Identify the most popular genres across the listening history

5. Prepare for Modeling

Build a final DataFrame with one row per customer and six numeric, non-null columns: Customer ID, Cancelled status, Discount status, number of listening sessions, % Pop listening history, and % Podcast listening history
Visualize relationships between these features using a pair plot to identify which variables may be useful for predicting cancellation

Tools & Libraries
Python · pandas · NumPy · Matplotlib · seaborn
Project Status
This project is part of my Data Science in Python coursework (Maven Analytics). The deliverable here is the cleaned, modeling-ready dataset — a future phase will use this dataset to train and evaluate a supervised learning model for churn prediction.