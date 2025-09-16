# Lagos Ride Price Analysis


## Table of Content
- [Project Overview](#project-overview)
- [Data Sources](#data-sources)
- [Findings and Recommendation](#findings-and-recommendation)
### Project Overview

### This analysis explored a dataset of Lagos ride services to understand various factors influencing ride prices and customer behavior, and to build a predictive model for ride price.

### Data Source: The primary dataset used for this analysis is the "lagos_ride_dataset.csv" file, containing information about a Lagos-based ride-sharing service called DriveOut.

### Tools

- Pandas - Data Collection, Preparation, Cleaning and Exploration Analysis
- matplotlib.pyplot and seaborne - for visualizaton
- feature Engineering - To enhance predictive power of the model
- Machine Learning - Categorical features were encoded using Label Encoding to prepare the data for modeling.
The data was split into training and testing sets.
Several regression models were trained and evaluated based on Mean Squared Error (MSE) and Root Mean Squared Error (RMSE): [Download here](https://python.org)
- Power bi - for more insight and visualization
  
### Data Cleaning/Preparation
1. Data loading and inspection
2. handling Outliers and inconsistencies


### Exploratory Data Analysis
EDA Involes expolring data to answer key questions, such as:
-Distributions and Patterns:
1. Driver Ratings: The distribution of driver ratings is concentrated towards the higher end (above 3.5), suggesting generally positive customer feedback.
2. Ride Price: The distribution of ride prices is skewed to the right, with most rides being relatively inexpensive and a smaller number of rides having significantly higher    prices. Outliers in ride price, distance, and estimated duration were observed and later handled by capping.
3. Ride Duration: The distribution of ride duration shows peaks at certain minute intervals (around 7, 10, and 13 minutes), suggesting common ride lengths.
3. Ride Counts by Time: The number of rides peaks during typical rush hour times (around 5 PM), and there are more rides on weekdays compared to weekends.
4. Ride Counts by Occupation: While there are slight variations, the number of rides is relatively evenly distributed across different customer occupations. The average number of rides per customer is low, indicating a large number of unique or infrequent riders.


### Data Analysis
Include some interesting code/features

```from sklearn.model_selection import train_test_split

x = df.drop(columns = ['ride_price_naira'])
y = df['ride_price_naira']

x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2)
# Split the data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(features, target, test_size=0.2, random_state=42)

print("Training features shape:", X_train.shape)
print("Testing features shape:", X_test.shape)
print("Training target shape:", y_train.shape)
print("Testing target shape:", y_test.shape).
```

### Result/Findings
Model Building and Evaluation:

- Categorical features were encoded using Label Encoding to prepare the data    for modeling.
- The data was split into training and testing sets.
- Several regression models were trained and evaluated based on Mean Squared Error (MSE) and Root Mean Squared Error (RMSE):
    - Linear Regression: RMSE: 2702.47
    - Decision Tree Regressor: RMSE: 1340.50
    - RandomForestRegressor: RMSE: 910.55
    - LGBMRegressor: RMSE: 883.18
    - Ridge: RMSE: 2702.47
    - XGBoost Regressor: RMSE: 947.85
    - CatBoost Regressor: RMSE: 881.23
    - Support Vector Regressor: RMSE: 5400.13
    - K-Nearest Neighbors Regressor: RMSE: 3338.59


### Best Performing Model:

Based on the evaluation metrics, the CatBoost Regressor model achieved the lowest RMSE (881.23) and MAE (386.04), indicating it performed the best in predicting ride prices among the models tested.


### Conclusion

The analysis successfully identified key factors influencing ride prices and built a predictive model using CatBoost Regressor. The model shows good performance.

### Link to full analysis on googlecolab
https://colab.research.google.com/drive/1D98BfuJm7AHKLcC8VF_uvfKvEgCOLj5i#
