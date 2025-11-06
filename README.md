# 🧠 Purchase Prediction using Gaussian Naive Bayes

This project applies **Gaussian Naive Bayes (GNB)** classification to predict whether a user will make a purchase based on their **Gender, Age, and Estimated Salary** using the dataset `purchase_logistic.csv`.

---

## 📊 Project Overview

The aim of this project is to demonstrate how **feature selection** and **data preprocessing** impact the performance of a machine learning model.  
We compare model accuracy **with and without Gender** as a feature to highlight the role of demographic data in predictions.

---

## ⚙️ Technologies Used

- Python 🐍  
- pandas  
- numpy  
- matplotlib  
- scikit-learn  

---

## 🧾 Steps Involved

1. **Data Loading** – Loaded the dataset `purchase_logistic.csv`.  
2. **Label Encoding** – Converted categorical column `Gender` to numeric values.  
3. **Feature Scaling** – Standardized the data using `StandardScaler`.  
4. **Model Training** – Used `GaussianNB` classifier from `sklearn.naive_bayes`.  
5. **Model Evaluation** – Displayed **Confusion Matrix** and **Classification Report**.  
6. **Performance Comparison** – Compared accuracy with and without Gender.

---

## 📈 Results

| Configuration | Accuracy | Observation |
|----------------|-----------|--------------|
| Without Gender | ~88% | Model based only on Age and Salary |
| With Gender | ~91% | Accuracy improved when Gender was included |

> ✅ The inclusion of Gender improved model accuracy by ~3%.

---

## 🧩 Confusion Matrix Plot

**Title:** *Confusion Matrix for Gaussian Naive Bayes (with Gender)*  
This visualization shows how well the model predicted purchase decisions.

---

## 🧠 Key Learnings

- Importance of **data preprocessing** (label encoding and scaling).  
- Effect of adding categorical features on model performance.  
- Visualization and interpretation of classification metrics.

---

## 💻 How to Run

1. Clone this repository:
   ```bash
   Install dependencies:
https://github.com/meet-2621/Purchase-Prediction-Using-Gaussian-Naive-Bayes
2. pip install pandas numpy matplotlib scikit-learn


3. Run the Python script:
python purchase_prediction_nb.py


View results in the console and confusion matrix plot.
📬 Author
Manmeet Kaur
🎓 MCA| Aspiring Data Analyst & Developer
🔗 LinkedIn:
https://www.linkedin.com/in/manmeet-kaur-245a372ba/
💻 GitHub:
https://github.com/meet-2621
🏷️ Tags:
#MachineLearning #Python #NaiveBayes #DataScience #AI #MLProject #BCA #Classification
