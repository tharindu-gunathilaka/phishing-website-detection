# phishing-website-detection
Mini Data Science Project - Phishing Website Detection
# Phishing Website Detection Using Machine Learning

## 1. Introduction

Phishing is a common cybersecurity threat in which attackers create fraudulent websites to deceive users into revealing sensitive information. These websites may imitate legitimate websites to steal login credentials and other personal information.

This project explores the use of Machine Learning techniques to identify phishing and legitimate websites by analyzing website-related features.

## 2. Research Question

**Can machine learning identify phishing websites based on website-related features?**

## 3. Project Objectives

- Analyze features related to phishing websites.
- Understand and clean the dataset.
- Perform Exploratory Data Analysis (EDA).
- Develop a Random Forest classification model.
- Evaluate model performance using classification metrics.
- Visualize and interpret the experimental results.

## 4. Dataset

**Dataset Name:** Phishing Websites

**Source:** UCI Machine Learning Repository

**Dataset URL:** https://archive.ics.uci.edu/dataset/327/phishing+websites

**DOI:** https://doi.org/10.24432/C51W2X

The original dataset contains:

- 11,055 records
- 30 input features
- 1 target variable (`Result`)

The target variable represents the website classification.

## 5. Technologies and Libraries

The following technologies and Python libraries were used:

- Python
- Google Colab
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Machine Learning and model evaluation

## 6. Methodology

The project followed these steps:

1. **Data Acquisition:** Obtaining the phishing websites dataset from the UCI Machine Learning Repository.
2. **Data Understanding:** Examining the dataset structure, features, data types, and statistical information.
3. **Data Cleaning:** Checking missing values and duplicate records.
4. **Exploratory Data Analysis (EDA):** Analyzing data distributions and feature relationships.
5. **Data Preprocessing:** Separating input features and the target variable.
6. **Data Splitting:** Dividing the dataset into 80% training data and 20% testing data.
7. **Model Training:** Training a Random Forest classification model.
8. **Model Evaluation:** Evaluating predictions using accuracy, precision, recall, F1-score, and a confusion matrix.

## 7. Machine Learning Model

### Random Forest Classifier

Random Forest is a supervised Machine Learning algorithm that combines multiple decision trees to make classification predictions.

In this project, the Random Forest Classifier was used to classify websites based on their input features.

**Model Configuration:**

- Algorithm: Random Forest Classifier
- Number of Estimators: 100
- Random State: 42
- Training Data: 80%
- Testing Data: 20%

## 8. Results and Analysis

### 8.1 Classification Report

The model was evaluated using 1,170 testing records.

The following results were obtained:

| Evaluation Metric | Class -1 | Class 1 |
|---|---:|---:|
| Precision | 0.95 | 0.94 |
| Recall | 0.94 | 0.94 |
| F1-score | 0.94 | 0.94 |
| Support | 604 | 566 |

**Overall Model Accuracy: 94.19%**

Additional evaluation results:

- Macro Average F1-score: 0.94
- Weighted Average F1-score: 0.94

### 8.2 Confusion Matrix

The confusion matrix was used to compare actual website classifications with the model's predictions.

| Actual / Predicted | Class -1 | Class 1 |
|---|---:|---:|
| Class -1 | 568 | 36 |
| Class 1 | 32 | 534 |

**Interpretation:**

- 568 Class -1 records were correctly classified.
- 534 Class 1 records were correctly classified.
- 36 Class -1 records were incorrectly classified as Class 1.
- 32 Class 1 records were incorrectly classified as Class -1.

The model correctly classified 1,102 out of 1,170 testing records.

### 8.3 Feature Importance

Feature importance analysis was performed using the Random Forest model to identify the features that contributed most to its classification predictions.

The top 10 important features were visualized using a bar chart in the Google Colab notebook.

### 8.4 Overall Results

The Random Forest model achieved approximately 94.19% accuracy on the testing dataset.

The precision, recall, and F1-score values were approximately 0.94 for both classes. These results indicate that the model performed well on the selected testing data.

However, the results do not guarantee the same performance on all new or real-time websites.

## 9. Conclusion

This project explored the application of Machine Learning for phishing website detection using website-related features.

A Random Forest classification model was developed and evaluated using a testing dataset. The model achieved approximately 94.19% accuracy, demonstrating its ability to classify the selected website records.

The project provided practical experience in data acquisition, data cleaning, exploratory data analysis, Machine Learning model development, and performance evaluation.

Machine Learning can support phishing detection, but further testing with new and real-world website data is necessary to evaluate its generalization ability.

## 10. References

1. Mohammad, R. M., Thabtah, F., & McCluskey, L. (2012). *An assessment of features related to phishing websites using an automated technique.*

2. UCI Machine Learning Repository. *Phishing Websites Dataset.* https://doi.org/10.24432/C51W2X

3. Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.

## 11. Project Notebook

The complete Python implementation, data analysis, visualizations, model training, and evaluation are available in the following notebook:

**Notebook:** `Phishing_Website_Detection.ipynb`

