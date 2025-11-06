# 🍽️ Zomato Feature Engineering Mini Project

### 📘 Subject: Data Science  
### 🧑‍🎓 Submitted By: Ankita Bais, Payal Parihar, Suhana Khan  
### 🏫 College: Lachoo Memorial College of Science and Technology  
### 👩‍🏫 Guided By: Dr. Seema Loonker  
### 📅 Submission Date: 8th November 2025  

---

## 📖 Project Overview
This mini project focuses on **Feature Engineering** using the **Zomato restaurant dataset** from Kaggle.  
The goal is to clean, transform, and prepare the dataset for analysis and machine learning tasks.  
It demonstrates how proper preprocessing enhances data quality and model performance.

---

## 🧩 Key Steps in Feature Engineering

### 1️⃣ Data Cleaning  
- Removed duplicates and missing values  
- Handled invalid entries (e.g., “NEW” or “-” in ratings)  
- Converted data types to suitable formats  

### 2️⃣ Data Integration  
- Merged related features (e.g., city and restaurant info)  
- Ensured consistency across the dataset  

### 3️⃣ Data Transformation  
- Encoded categorical data (e.g., Yes/No → 1/0)  
- Scaled numerical columns for balance  
- Created new feature `cost_per_person`  

### 4️⃣ Data Reduction  
- Dropped irrelevant features (`url`, `address`)  
- Applied **PCA (Principal Component Analysis)** to remove redundancy  

---

## 📊 Visualizations
- Rating Distribution Histogram  
- Cost vs Rating Scatterplot  
- Online Order vs Rating Boxplot  

---

## 🧠 Results
- Cleaned and structured dataset saved as `zomato_cleaned.csv`  
- Improved data quality for future ML applications  
- Observed that high-cost restaurants generally have better ratings  

---

## 📁 Folder Structure
```
Zomato_Feature_Engineering_Project/
│
├── Data/
│   ├── zomato.csv
│   └── zomato_cleaned.csv
│
├── Notebooks/
│   └── zomato.ipynb
│
├── Report/
│   └── Zomato_Feature_Engineering_Report_Final.pdf
│
└── README.md
```

---

## 🏁 Conclusion
This project highlights how **Feature Engineering** improves data quality and helps in meaningful insights.  
The final dataset is ready for visualization and predictive modeling.
