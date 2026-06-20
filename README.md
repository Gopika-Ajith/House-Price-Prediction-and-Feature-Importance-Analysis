# House Price Prediction and Feature Importance Analysis

## Project Overview

This project uses machine learning techniques to predict house prices based on property characteristics and identify the key factors influencing property valuation.

## Dataset

* Source: Kaggle Housing Prices Dataset
* Records: 545
* Features: 13 (14 after encoding)
* Target Variable: Price

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

## Models Implemented

1. Linear Regression
2. Random Forest Regressor

## Model Performance

| Model                   | MAE       | RMSE      | R² Score |
| ----------------------- | --------- | --------- | -------- |
| Linear Regression       | 970,043   | 1,324,507 | 0.653    |
| Random Forest Regressor | 1,014,947 | 1,399,769 | 0.612    |

## Key Findings

* Area was the most influential feature (~47% importance).
* Bathrooms were the second most important factor.
* Air conditioning, parking, and stories also significantly impacted house prices.
* Linear Regression outperformed Random Forest on this dataset.

## Project Structure

* analysis.ipynb
* Housing.csv
* summary.docx
* Charts and visualizations

## Author

Gopika Ajith
