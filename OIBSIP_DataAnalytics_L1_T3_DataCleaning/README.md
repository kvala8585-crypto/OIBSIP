# Data Cleaning and Preprocessing – SHEIN Electronics Dataset

**Oasis Infobyte (OIBSIP) | Data Analytics | Level 1 – Task 3**

## 1. Project Objective
The objective of this project is to inspect a deliberately imperfect e-commerce product dataset, identify data-quality issues, and transform it into a consistent, analysis-ready dataset using Python, pandas, and NumPy. Each major cleaning decision is documented and justified.

## 2. Dataset Overview
- **Source file:** `data/raw/us_shein_electronics_raw.csv`
- **Records:** 4,394 rows
- **Original columns:** 9
- **Domain:** SHEIN US electronics product listings
- **Key fields:** product title, product URL, ranking information, price, discount, selling proposition, and color count.

The source contains inconsistent or partially duplicated product-title fields, sparse ranking and product-detail fields, price and discount values stored as text, and missing values in several columns.

## 3. Tools and Technologies
- Python
- pandas
- NumPy
- Jupyter Notebook

## 4. Project Structure
```
OIBSIP/
└── DataAnalytics-L1-T3-DataCleaning/
    ├── data/
    │   ├── raw/
    │   │   └── us_shein_electronics_raw.csv
    │   └── processed/
    │       └── us_shein_electronics_cleaned.csv
    ├── outputs/
    │   ├── before_after_summary.csv
    │   └── initial_null_report.csv
    ├── Data_Cleaning_SHEIN_Electronics.ipynb
    ├── README.md
    ├── requirements.txt
    └── .gitignore
```

## 5. Data Quality Assessment
The initial inspection checks:
- Missing values in every column.
- Exact duplicate records.
- Data types and values stored as text.
- Numeric ranges and potential anomalies in price and color count.
- Completeness of product titles and URLs.

The original dataset has **4,394 rows and 9 columns**. The notebook generates a detailed column-level quality report and saves it in the `outputs/` directory.

## 6. Cleaning Decisions and Justification

### 1 Product title and URL
Two product-title columns are present. The primary title field is sparse, so the secondary title field is used as a fallback. Rows without a usable product title are excluded because a product listing cannot be reliably identified without one. The primary URL field is retained.

### 2 Missing values
- **Product title:** Filled from the alternate title column; rows still missing a title are removed.
- **Product URL:** Available URLs are retained; missing URLs remain blank because the source does not provide replacement links, and URLs are never invented.
- **Ranking fields:** Missing values are labelled `Not ranked` or `Not specified`, because absence of a ranking is not a numeric value to impute.
- **Selling proposition:** Missing text is labelled `Not stated`; this avoids inventing sales information.
- **Color count:** Missing values are imputed with the median, a robust central value for a numeric count. A `color_count_was_missing` flag preserves which values were imputed.
- **Discount:** Missing values remain missing because a blank discount does not prove that the product had a 0% discount.
- **Price:** Currency symbols are removed and values are converted to numeric. Rows with missing or non-positive prices are excluded from price-based analysis.

### 6.3 Duplicate removal
Exact duplicate rows are identified and removed. The notebook records the number removed rather than assuming duplicates are meaningful separate listings.

### 6.4 Standardisation and data type correction
- Column names are converted to consistent snake_case names.
- Text fields are trimmed.
- Price is converted to a numeric USD value.
- Discount is converted to a numeric percentage magnitude.
- Ranking number is extracted from text such as `#10 Best Sellers`.
- A numeric minimum recent-sales value is extracted where available.
- Color count is stored as a nullable integer.
- Missing categorical descriptions are given explicit, non-misleading labels.

### 6.5 Outlier detection
The IQR method is applied to `price_usd` and `color_count`. Potential outliers are flagged in separate Boolean columns. They are **retained**, not automatically deleted or capped, because unusually expensive products or products with many color options may be legitimate listings. The flags allow analysts to review them separately.

## 7. Before vs. After Summary
The notebook creates a before-and-after summary covering row count, duplicate count, missing-cell count, and column count. See `outputs/before_after_summary.csv` for the generated result.

## 8. Output
The cleaned dataset is saved to:

`data/processed/us_shein_electronics_cleaned.csv`

Additional reports are saved in `outputs/`.

## 9. How to Run
1. Open a terminal in this project folder.
2. Create and activate a virtual environment (optional but recommended):
   ```bash
   python -m venv .venv
   ```
   Windows PowerShell:
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```

## 10. Key Learning Outcomes
- Performing structured data-quality assessment.
- Selecting missing-value strategies based on field meaning.
- Removing exact duplicate records.
- Standardising text and converting data types.
- Detecting and documenting numeric outliers with IQR.
- Producing a reproducible, analysis-ready CSV and before/after reports.

## 11. Internship Details
**Organization:** Oasis Infobyte  
**Program:** OIBSIP Internship  
**Domain:** Data Analytics  
**Level:** Level 1  
**Task:** Task 3 – Cleaning Data

---
*This project was completed as part of the Oasis Infobyte Data Analytics Internship.*
