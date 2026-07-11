# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. The objective is to build a classification model that can accurately distinguish between genuine and fraudulent transactions while handling the highly imbalanced nature of the dataset.

The project covers the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, feature scaling, model training, and performance evaluation.

---

## 📂 Dataset

* **Training Dataset:** `fraudTrain.csv`
* **Testing Dataset:** `fraudTest.csv`

The datasets contain transaction details such as transaction amount, merchant information, customer demographics, location, transaction time, and the target variable **`is_fraud`**.

* **Training Records:** 1,296,675
* **Testing Records:** 555,719
* **Target Variable:** `is_fraud`

---

## 🚀 Project Workflow

* Data Collection
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Feature Engineering
* Label Encoding
* Feature Scaling
* Model Training
* Model Evaluation
* Performance Comparison

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

* Data distribution analysis
* Fraud vs Non-Fraud transaction analysis
* Correlation Heatmap
* Boxplots
* Countplots
* Pairplots
* Barplots

---

## 🤖 Machine Learning Models

The following classification models were trained and evaluated:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Gaussian Naive Bayes

---

## 📈 Evaluation Metrics

The models were evaluated using:

* Accuracy Score
* F1 Score
* Classification Report
* Confusion Matrix

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📁 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── fraudTrain.csv
├── fraudTest.csv
├── Credit_Card_Fraud_Detection.ipynb
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run all cells sequentially.

---

## 📌 Results

The trained models were compared based on their classification performance. Random Forest demonstrated the strongest overall performance for this fraud detection task by achieving high accuracy while effectively identifying fraudulent transactions.

---

## 🔮 Future Improvements

* Apply SMOTE for handling class imbalance.
* Perform Hyperparameter Tuning.
* Train advanced ensemble models such as XGBoost and LightGBM.
* Build a Deep Learning model using TensorFlow/Keras.
* Deploy the model as a web application using Streamlit or Flask.

---

## 👨‍💻 Author

**Bunty Saini**

If you found this project useful, feel free to ⭐ this repository and share your feedback.
