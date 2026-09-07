# **Bank Customer Churn Prediction**

## **About**

This project focuses on using **machine learning to predict bank customer churn:** whether a customer is likely to leave the bank or not?

The project uses a bank customer dataset and applies different classification algorithms to predict customer churn ([https://www.kaggle.com/datasets/gauravtopre/bank-customer-churn-dataset](https://www.kaggle.com/datasets/gauravtopre/bank-customer-churn-dataset)). Several machine learning models are trained and compared to determine which one provides the most reliable results.

The project was completed using **Python and Google Colab** as part of Machine Learning coursework.

## **Project Workflow**

The project follows the main steps involved in building a basic machine learning classification system:

1. Importing and preparing the dataset  
2. Separating input features and the target variable  
3. Encoding categorical data  
4. Splitting the data into training and testing sets  
5. Scaling selected numerical features  
6. Training multiple machine learning models  
7. Comparing model accuracy  
8. Evaluating the selected model  
9. Performing 5-fold cross-validation  
10. Comparing cross-validation results  
11. Generating an ROC curve and calculating AUC

## **Machine Learning Models**

Four classification algorithms were tested:

* **Decision Tree**  
* **Random Forest**  
* **K-Nearest Neighbors (KNN)**  
* **Naive Bayes**

The models were trained using the prepared training data and evaluated using the test data.

Among the four models, **Random Forest achieved the highest test accuracy at approximately 86.6%**. It also produced the most consistent results during 5-fold cross-validation.

## **Data Preprocessing**

Before training the models, the project performs several preprocessing steps.

### **Categorical Data Encoding**

The `gender` column is converted into numerical values using **LabelEncoder**.

The `country` column is converted into dummy variables using **one-hot encoding**.

### **Train-Test Split**

The dataset is divided into:

* **70% training data**  
* **30% testing data**

Stratified splitting is used so that the distribution of the target classes is maintained between the training and testing sets.

### **Feature Scaling**

Selected numerical features are standardized using **StandardScaler**.

The scaled features include:

* Credit score  
* Age  
* Tenure  
* Balance  
* Number of products  
* Estimated salary

Scaling is particularly useful for models such as KNN, where differences in feature magnitudes can affect the results.

## **Model Evaluation**

The project does not rely only on accuracy. Several evaluation techniques are included:

* Test-set accuracy  
* Confusion matrix  
* Classification report  
* Prediction probability distributions  
* 5-fold cross-validation  
* ROC curve  
* AUC score

The Random Forest model achieved an **AUC of approximately 0.867**.

## **Model Comparison**

| Model | Test Accuracy | Mean Cross-Validation Accuracy |
| :---: | :---: | :---: |
| Decision Tree | 79.77% | 79.15% |
| Random Forest | **86.63%** | **86.59%** |
| KNN | 84.47% | 76.60% |
| Naive Bayes | 82.60% | 78.47% |

Based on the results, **Random Forest was selected as the final model** because it provided the highest and most consistent performance.

## **Tools & Technologies Used**

* **Python**  
* **Pandas** \- loading and working with the dataset  
* **NumPy** \- numerical operations  
* **Matplotlib** \- creating visualizations  
* **Seaborn** \- visualizing the confusion matrix  
* **Scikit-learn** \- data preprocessing, machine learning models, and evaluation  
* **Google Colab** \- developing and running the notebook  
* **Google Drive** \- storing and accessing the dataset

## **Key Concepts Demonstrated**

* Supervised Machine Learning  
* Binary Classification  
* Data Preprocessing  
* Categorical Encoding  
* Feature Scaling  
* Train-Test Split  
* Decision Trees  
* Random Forest  
* K-Nearest Neighbors  
* Naive Bayes  
* Model Comparison  
* Cross-Validation  
* Confusion Matrix  
* Classification Report  
* ROC Curve  
* AUC

## **Result**

The project demonstrates how different machine learning classification algorithms can be applied to the same dataset and compared using multiple evaluation methods.

**Random Forest was selected as the final model**, achieving approximately **86.6% test accuracy** and demonstrating the strongest and most stable overall performance among the tested models.

