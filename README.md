# Price Prediction

# Car Selling Price Prediction using Machine Learning

## 📌 Project Overview

This project develops a **machine learning-based car price prediction system** to estimate the selling price of a used car based on various vehicle features.

The project uses the **CarDekho** dataset, which contains information about cars and their corresponding selling prices. The target variable for prediction is **Selling Price**, while features such as mileage, vehicle age, fuel type, seller type, maximum power, and transmission type are used as input variables.

The project follows an end-to-end machine learning workflow involving **data exploration, visualization, categorical data encoding, model training, performance comparison, and model persistence**.

---

## 🎯 Objectives

The primary objectives of this project are:

* Analyze the factors influencing car selling prices.
* Explore relationships between numerical and categorical features.
* Preprocess categorical data for machine learning.
* Train and compare multiple regression models.
* Evaluate models using multiple performance metrics.
* Identify the best-performing regression model.
* Store the trained models and their performance metrics for future predictions.

---

## 🗂️ Dataset

The project uses the **CarDekho** dataset containing information about different vehicles and their selling prices.

### Input Features

The prediction system considers vehicle attributes such as:

* Mileage
* Vehicle Age
* Fuel Type
* Seller Type
* Maximum Power
* Transmission Type
* Brand Name
* Car Name
* Kilometers Driven

### Target Variable

**Selling Price**

The machine learning models learn the relationship between the vehicle features and its selling price to generate predictions for new input values.

---

## 🔍 Approaches Used

### 1. Exploratory Data Analysis

**Exploratory Data Analysis (EDA)** is performed to understand the dataset and identify relationships between different features and the target variable.

Both **univariate** and **bivariate analysis** are performed on numerical and categorical data.

#### Univariate Analysis

Individual features are analyzed independently to understand their distributions and characteristics.

#### Bivariate Analysis

Relationships between two variables are explored to understand how different vehicle attributes relate to selling price.

---

## 📊 Data Visualization

Various visualizations are created to analyze the dataset and identify patterns.

The project uses graphs such as:

* Line plots
* Bar plots
* Histograms
* Other comparative visualizations

These visualizations are used to study relationships between selling price and features such as:

* Brand names
* Car names
* Mileage
* Kilometers driven
* Other vehicle attributes

This provides a visual understanding of how different characteristics influence the selling price.

---

## 🔄 Categorical Data Encoding

Machine learning models require numerical input, so categorical features need to be converted into numerical representations.

The project uses **`get_dummies()`** to perform categorical encoding.

This converts categorical values into numerical indicator variables, allowing the processed data to be used for analysis, visualization, and machine learning model training.

The encoded data can then be used to identify relationships between categorical vehicle characteristics and selling prices.

---

## 🤖 Machine Learning Models

Multiple regression algorithms are implemented to determine which model provides the best prediction performance.

The models used are:

### 1. Linear Regression

A basic regression approach that models the relationship between input features and the target selling price using a linear function.

### 2. Lasso Regression

Lasso regression introduces regularization to the linear regression model and can help reduce the influence of less important features.

### 3. Ridge Regression

Ridge regression applies regularization to reduce the effect of large model coefficients and improve model stability.

### 4. Support Vector Regression (SVR)

SVR applies Support Vector Machine principles to regression problems and attempts to model complex relationships between vehicle features and selling price.

### 5. Decision Tree Regressor

A decision tree learns a series of decision rules from the input features to predict the selling price.

### 6. Random Forest Regressor

Random Forest combines multiple decision trees to produce a more robust regression model and improve predictive performance.

### 7. Extra Trees Regressor

Extra Trees is an ensemble-based regression method that uses multiple randomized decision trees to generate predictions.

---

## 📏 Model Evaluation

The implemented models are compared using multiple evaluation metrics to determine which model performs best.

### R² Score

The **R² score** measures how well the model explains the variation in the target selling price.

### Mean Squared Error (MSE)

MSE measures the average squared difference between the actual and predicted selling prices.

### Mean Absolute Error (MAE)

MAE measures the average absolute difference between the actual and predicted values.

### Explained Variance Score

The explained variance score measures how effectively the model captures the variability present in the target values.

Using multiple metrics provides a broader comparison of the regression models rather than relying on a single performance measure.

---

## 🏆 Model Comparison Approach

The performance of all implemented regression models is evaluated using the selected metrics.

The models are compared based on their:

* **R² Score**
* **Mean Squared Error**
* **Mean Absolute Error**
* **Explained Variance Score**

The model that provides the most suitable overall performance can then be selected for making future selling-price predictions.

---

## 💾 Model Persistence

After developing the predictive models, a **Pickle (`.pkl`) file** is created to store the information required for future predictions.

The stored information includes:

* Trained model information
* Model names
* Corresponding metric values
* Other required predictive-model data

This allows the trained model information to be reused without having to repeat the complete training process.

---

## 🚗 Prediction Workflow

The complete prediction workflow can be summarized as:

**CarDekho Dataset**
↓
**Data Exploration**
↓
**Univariate & Bivariate Analysis**
↓
**Data Visualization**
↓
**Categorical Encoding using `get_dummies()`**
↓
**Feature & Target Selection**
↓
**Train Multiple Regression Models**
↓
**Evaluate using R², MSE, MAE & Explained Variance**
↓
**Compare Model Performance**
↓
**Store Model Information using Pickle**
↓
**User Provides Car Features**
↓
**Predict Selling Price**

---

## 🛠️ Models Summary

| Model                   | Type                          |
| ----------------------- | ----------------------------- |
| Linear Regression       | Linear Regression             |
| Lasso                   | Regularized Linear Regression |
| Ridge                   | Regularized Linear Regression |
| SVR                     | Support Vector Regression     |
| Decision Tree Regressor | Tree-Based Regression         |
| Random Forest Regressor | Ensemble Regression           |
| Extra Trees Regressor   | Ensemble Regression           |

---

## 📈 Results and Outputs

The project generates:

* Exploratory data visualizations
* Numerical and categorical feature analysis
* Model performance metrics
* Comparison of multiple regression models
* Saved model information in Pickle format
* Predicted selling prices for user-provided vehicle features

The evaluation metrics allow the implemented models to be compared and the most suitable model to be selected for the prediction task.

---

## 🔮 Conclusion

This project demonstrates an end-to-end **machine learning regression pipeline for used-car price prediction**. It combines exploratory data analysis, visualization, categorical feature encoding, multiple regression algorithms, performance evaluation, and model persistence.

By comparing **Linear Regression, Lasso, Ridge, SVR, Decision Tree, Random Forest, and Extra Trees Regressors** using multiple evaluation metrics, the project provides a systematic approach to selecting an appropriate model for predicting car selling prices.
