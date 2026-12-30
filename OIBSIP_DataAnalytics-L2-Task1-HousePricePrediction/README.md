# 🏡 Predicting House Prices with Linear Regression

**Oasis Infobyte Internship (OIBSIP) | Data Analytics | Level 2 | Task 1**

A complete data analytics and machine learning project focused on house price prediction using Python, Pandas, and Scikit-learn.

---

## 🎯 1. Project Objective

The main objective of this project is to build and evaluate a Linear Regression model to predict house prices based on available property features.

This project demonstrates practical Data Science and Machine Learning skills, including:

- Data loading and inspection
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Feature selection and encoding
- Correlation analysis
- Model training and testing
- Model evaluation
- Data visualization
- Model interpretation

---

## 📊 2. Dataset Information

**Dataset Name:** Housing.csv  
**Dataset Location:** `data/Housing.csv`

**Dataset Overview:**
- Total Records: 545
- Total Columns: 13
- Target Variable: `price`
- Problem Type: Supervised Machine Learning
- Algorithm: Linear Regression

### Available Features

**Numerical Features:**
- `area`
- `bedrooms`
- `bathrooms`
- `stories`
- `parking`

**Categorical Features:**
- `mainroad`
- `guestroom`
- `basement`
- `hotwaterheating`
- `airconditioning`
- `prefarea`
- `furnishingstatus`

**Target Variable:**
- `price` – The house price to be predicted.

**Dataset Limitation:**

The provided dataset does not contain exact property location or house age columns. Therefore, the model uses only the available 12 predictor features.

---

## 🛠️ 3. Tech Stack & Tools

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Scikit-learn | Machine Learning |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Jupyter Notebook | Development Environment |
| Joblib | Model Saving |

---

## 📁 4. Project Structure

```text
 OIBSIP/
└── DataAnalytics-L2-Task1-HousePricePrediction/ 
    │
    ├── data/
    │   └── Housing.csv
    │
    ├── outputs/
    │   ├── test_set_predictions.csv
    │   ├── linear_regression_metrics.csv
    │   ├── model_comparison.csv
    │   ├── linear_regression_coefficients.csv
    │   └── house_price_linear_regression.joblib
    │
    ├── House_Price_Prediction_Linear_Regression.ipynb
    │
    ├── requirements.txt
    │
    └── README.md
```

---

## 🔍 5. Exploratory Data Analysis (EDA)

The dataset was explored to understand its structure, quality, and important characteristics.

**EDA Steps:**
- Loaded the Housing.csv dataset.
- Inspected dataset dimensions and column names.
- Checked missing values.
- Checked duplicate records.
- Examined data types.
- Generated descriptive statistics.
- Analyzed the distribution of house prices.
- Identified numerical and categorical features.

---

## 🧹 6. Data Cleaning & Preprocessing

Data preprocessing was performed to prepare the dataset for Machine Learning.

**Steps Performed:**
- Checked and handled missing values using train-fitted imputers.
- Removed exact duplicate rows.
- Separated input features (X) and target variable (y).
- Identified numerical and categorical columns.
- Applied One-Hot Encoding to categorical features.
- Prepared the dataset for model training.

---

## 📌 7. Feature Selection & Engineering

Feature selection was performed based on the available property attributes and their potential influence on residential house prices.

The target variable selected for prediction was **`price`**, while the following 12 features were used as input variables.

## Selected Features and Their Reasoning

**Numerical Features:**

- **Area:** Property size is an important factor that may directly influence the overall market value of a house.
- **Bedrooms:** The number of bedrooms indicates the property's accommodation capacity and may affect its market value.
- **Bathrooms:** The number of bathrooms reflects residential convenience and functionality, which may influence property pricing.
- **Stories:** The number of floors represents the property's structural layout and may contribute to its overall value.
- **Parking:** Parking availability adds convenience and functionality, potentially increasing the property's attractiveness and market value.
**Categorical Features:**

| Feature | Reason for Selection |
|---|---|
| Mainroad | Main road accessibility may influence property value. |
| Guestroom | Guestroom availability may add to the property's functionality. |
| Basement | Basement availability provides additional usable space. |
| Hotwaterheating | Hot water heating facilities may improve residential convenience. |
| Airconditioning | Air conditioning may contribute to property comfort and value. |
| Prefarea | Properties in preferred areas may have different market values. |
| Furnishingstatus | Furnishing condition may influence the overall property price. |

## Feature Engineering & Preprocessing

- Separated numerical and categorical input features.
- Handled missing values using appropriate imputation strategies.
- Applied **One-Hot Encoding** to convert categorical variables into numerical representations.
- Retained all 12 available input features for model training.
- Evaluated feature relationships through correlation analysis and model coefficient interpretation.


---

## 📈 8. Correlation Analysis

A correlation heatmap was created to understand relationships between numerical features and house prices.

**Analysis Includes:**
- Correlation heatmap.
- Price-correlation ranking.
- Identification of features with stronger positive or negative relationships with price.

---

## 🤖 9. Model Development – Linear Regression

A Linear Regression model was developed using Scikit-learn.

**Model Development Steps:**

1. Separated independent and dependent variables.
2. Split the dataset into training and testing sets.
3. Used an 80/20 train-test split.
4. Prepared numerical and categorical features.
5. Trained the Linear Regression model.
6. Generated predictions on test data.

**Algorithm:** Linear Regression

---

## 📊 10. Model Evaluation

The trained model was evaluated using standard regression performance metrics.

**Evaluation Metrics:**

- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Root Mean Squared Error (RMSE):** Measures prediction error in the same unit as house prices.
- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.
- **R² Score:** Measures how much variation in house prices is explained by the model.

Actual metric values are available in the generated output files.

---

## 📉 11. Data Visualization

The following visualizations were created to understand model performance:

- House Price Distribution Plot
- Correlation Heatmap
- Actual vs. Predicted Prices Scatter Plot
- Residual Plot
- Feature Coefficient Analysis

These visualizations help assess prediction accuracy and understand model behavior.

---

## 🧠 12. Coefficient Analysis

Linear Regression coefficients were analyzed to understand the impact of individual features on predicted house prices.

- Positive coefficients indicate a positive relationship with predicted price, holding other features constant.
- Negative coefficients indicate a negative relationship.
- Coefficient magnitude helps compare feature effects, with consideration for feature scales.

The coefficient results are saved in the outputs folder.

---

## ⭐ 13. Bonus Task – Ridge Regression Comparison

As an additional experiment, Ridge Regression was compared with the Linear Regression model.

**Comparison Includes:**
- Linear Regression
- Ridge Regression
- Performance metrics comparison
- Evaluation of regularization effects

The comparison results are saved in `model_comparison.csv`.

---

## 💾 14. Project Outputs

The notebook saves the following generated files in the `outputs/` directory:

| File Name | Description |
|---|---|
| `test_set_predictions.csv` | Actual and predicted house prices |
| `linear_regression_metrics.csv` | Model evaluation metrics |
| `model_comparison.csv` | Linear Regression vs. Ridge comparison |
| `linear_regression_coefficients.csv` | Feature coefficient results |
| `house_price_linear_regression.joblib` | Saved trained model |

---

## 🚀 15. How to Run the Project

**Step 1 – Clone the Repository**

```bash
git
```

**Step 2 – Open the Project Folder**

```bash
cd OIBSIP_DataAnalystics-L2-Task1-HousePricePrediction 

```
**Step 3 – Create a Virtual Environment (Recommended)**

```bash
python -m venv .venv
```

**Step 4 – Activate the Environment**

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

**Step 5 – Install Required Libraries**

```bash
pip install -r requirements.txt
```

**Step 6 – Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 7 – Open and Run the Notebook**

Open:

`House_Price_Prediction_Linear_Regression.ipynb`

---

## 📚 16. Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis.
- Data Cleaning and Preprocessing.
- Numerical and Categorical Feature Handling.
- One-Hot Encoding.
- Correlation Analysis.
- Train-Test Splitting.
- Linear Regression.
- Ridge Regression.
- Regression Evaluation Metrics.
- Model Interpretation.
- Saving Machine Learning Models.

---

## 👩‍💻 17. Internship Information

**Organization:** Oasis Infobyte  
**Domain:** Data analystic
**Task:** Task 1 – Predicting House Prices with Linear Regression  
**Project Status:** Completed

---

## 🙏 Acknowledgement

I would like to thank **Oasis Infobyte** for providing this learning opportunity and helping me gain practical experience in Data Science and Machine Learning.

**Developed by: Kavi Vala**

*Data Analystic Intern | Python | Machine Learning | Data Analytics*
