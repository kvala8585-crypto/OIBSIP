# 🛍️ EDA on Retail Sales Data

**Oasis Infobyte (OIBSIP) | Data Analytics | Level 1 – Task 1**

## 🎯 Project Objective

To perform Exploratory Data Analysis (EDA) on retail sales data to identify sales trends, customer purchasing behaviour, product performance, and actionable business insights using Python.

## 📊 Dataset Information

- **Dataset:** Superstore_Management_System.csv
- **Records:** 1,000 Rows
- **Columns:** 25
- **Format:** CSV
- **Original Data:** `data/raw/`
- **Cleaned Data:** `data/cleaned/`

**Data Limitation:** The dataset does not contain customer age and gender columns. Therefore, demographic analysis could not be performed. Customer Segment Analysis was conducted using the available data. No artificial demographic values were added.

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📁 Project Structure

OIBSIP-DataAnalytics-Level1-Task1-EDARetailSales/
│
├── data/
│   ├── raw/
│   │   └── Superstore_Management_System.csv
│   └── cleaned/
│       └── Superstore_Management_System.csv
│
├── outputs/charts8/and csv12 file
├── EDA_on_Retail_Sales_Data.ipynb
├── requirements.txt
└── README.md
```
## 🔍 Data Inspection & Cleaning

1.The following data quality checks and cleaning operations were performed:

2.Dataset inspection (rows, columns, data types and missing values).

3.Missing value analysis with percentage calculations.

4.Duplicate record identification and exact duplicate removal.

5.Whitespace standardization in text columns.

6.Date conversion and validation.

7.Numeric data type conversion.

8.Missing and invalid value reporting.

9.Before-and-after data quality reporting.

10.IQR-based outlier detection and review.

11.Data Cleaning Decisions:

12.Exact duplicate records were removed.

13.Text values were standardized by trimming extra whitespace.

14.Date and numeric columns were converted where available.

15.Invalid conversions were reported as missing values.

16.Missing values were not automatically imputed or deleted.

17.Potential outliers were reviewed using the IQR method and were not automatically removed.



## 📊 Analysis & Feature Checklist

1. **Dataset Inspection:** Shape, columns, data types and missing values.
2. **Descriptive Statistics:** Mean, Median, Mode and Standard Deviation.
3. **Data Quality Analysis:** Before-and-after cleaning reports.
4. **Time Series Analysis:** Monthly and Quarterly Sales Trends.
5. **Customer Analysis:** Customer Segment Analysis.
6. **Product Analysis:** Top 10 Best-Selling Products.
7. **Category Analysis:** Revenue by Product Category.
8. **Correlation Analysis:** Numerical Correlation Heatmap.
9. **Regional Analysis:** Profit by Region.
10. **Delivery Analysis:** Delivery Status Analysis.
11. **Outlier Analysis:** IQR Method.
12. **Business Insights:** Actionable Business Recommendations.

📈 Visualizations

1.The project generates visualizations including:

2.Monthly Sales Trend

3.Quarterly Sales Trend

4.Customer Segment Sales

5.Top 10 Best-Selling Products

6.Revenue by Product Category

7.Correlation Heatmap

8.Profit by Region

9.Delivery Status Analysis

Customer Age Distribution and Gender Breakdown are generated conditionally if the corresponding columns exist in the dataset.

All generated charts are saved in outputs/charts/.

## 💡 Key Business Recommendations

Based on the actual analysis and findings:

1. **Inventory Optimization:** Monitor best-selling products and maintain appropriate stock levels.
2. **Sales Strategy:** Focus on profitable product categories and evaluate discount strategies.
3. **Customer Retention:** Develop targeted loyalty and cross-selling campaigns for strong-performing   customer segments.
4. **Regional Profitability:** Investigate lower-performing regions and improve product mix and cost management.
5. **Delivery Improvement:** Monitor pending, returned, and cancelled orders to improve operational efficiency.


📂 Generated Reports

1.The project generates CSV reports containing:

2.Data Quality Before Cleaning

3.Data Quality After Cleaning

4.Numeric Descriptive Statistics

5.Monthly Sales Trend

6.Quarterly Sales Trend

7.Customer Segment Sales

8.Top 10 Best-Selling Products

9.Revenue by Category

10.Correlation Matrix

11.Regional Profit

12.Delivery Status Summary

13.IQR Outlier Review

All generated CSV reports are saved in the outputs/ directory.

## 🚀 How to Run

```bash
# Clone Repository
git 

# Navigate to Project
cd OIBSIP/DataAnalytics-Level1-Task1-EDARetailSales

# Create Virtual Environment
python -m venv .venv

# Activate Environment (Windows)
.venv\Scripts\activate

# Install Dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

## 🎓 Key Learning Outcomes

1.Exploratory Data Analysis (EDA)

2.Data Inspection and Data Cleaning

3.Missing Value and Duplicate Handling

4.Statistical Analysis

5.Time Series Analysis

6.Customer and Product Analysis

7.Data Visualization

8.Outlier Detection using IQR

9.Business Insights and Recommendations

## 👩‍💻 Internship Details

- **Organization:** Oasis Infobyte (OIBSIP)
- **Track:** Data Analytics
- **Level:** Level 1
- **Task:** Task 1 – EDA on Retail Sales Data
- **Developer:** Kavi Vala
- **Status:** Completed

---

**Acknowledgement:** Thanks to Oasis Infobyte for providing this opportunity to gain practical experience in Data Analytics.

**Kavi Vala**  
*Data Analytics Intern | Python | Pandas | EDA | Data Visualization*