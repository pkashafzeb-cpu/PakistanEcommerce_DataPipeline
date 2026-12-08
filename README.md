# Pakistan E-Commerce Data Analytics & Business Intelligence Platform

An end-to-end data analytics and machine learning project exploring Pakistan's historical e-commerce transactions using Python, SQL, Machine Learning and Power BI.

## 1. Project Overview

This project analyzes Pakistan's Largest E-Commerce Dataset to investigate historical order activity, customer transactions, cancellations, product categories and recorded sales values.

The project combines data engineering, exploratory data analysis, business analytics, machine learning and interactive business intelligence reporting.

### Project Components

- **Data Inspection & Cleaning:** Understanding the dataset, handling missing values, correcting data types and validating records.
- **Exploratory Data Analysis:** Identifying patterns and distributions using Python.
- **Business Analytics:** Investigating order performance, cancellations, payment methods, sales trends, product categories and financial data quality.
- **SQL Analysis:** Querying the cleaned dataset using SQLite.
- **Machine Learning:** Training and evaluating classification models for complete versus canceled order status.
- **Power BI:** Developing an interactive dashboard for business performance analysis.

## 2. Dataset

**Dataset:** Pakistan's Largest E-Commerce Dataset

**Source:** [Kaggle – Pakistan's Largest E-Commerce Dataset](https://www.kaggle.com/datasets/zusmani/pakistans-largest-ecommerce-dataset/code)

| Dataset Information | Value |
|---|---:|
| Original rows | 1,048,575 |
| Original columns | 26 |
| Cleaned records | 584,524 |
| Cleaned columns | 21 |
| Unique orders | 408,782 |
| Dataset period | July 2016 – August 2018 |

The original dataset is retained separately from the cleaned dataset.

For binary classification, records with `complete` and `canceled` statuses were selected, resulting in 434,934 records.

**Dataset limitation:** This is historical data and should not be interpreted as representing current Pakistani e-commerce market conditions.

## 3. Project Structure

```text
Pakistan_Ecommerceproj/
│
├── docs/
│   ├── schema.md
│   ├── data_cleaning.md
│   ├── analysisbusiness.md
│   └── machine_learning.md
│
├── models/
│   └── decision_tree_pipeline.joblib
│
├── notebooks/
│   ├── 01inspection.ipynb
│   ├── 02cleaning.ipynb
│   ├── 03dataanalysis.ipynb
│   ├── 05_business_analytics.ipynb
│   └── Part B04_ml_pipeline.ipynb
│
├── outputs/
│   ├── processed/
│   │   └── pakistan_ecommerce_cleaned.csv
│   └── missing_values_report.csv
│
├── power_bi/
│   └── PakistanEcommerce_BusinessIntelligence_Dashboard.pbix
│
├── Pakistan Largest Ecommerce Dataset.csv
├── .gitignore
├── requirements.txt
└── README.md
```

**Note:** The original and processed datasets are excluded from Git. Users must obtain the original dataset from its source and regenerate the cleaned dataset by running the cleaning notebook.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |
| SQLite | Database queries |
| Scikit-learn | Machine learning |
| Joblib | Model persistence |
| Jupyter Notebook | Interactive analysis |
| Power BI | Interactive business intelligence |
| DAX | Measures and calculations |
| Power Query | Data transformation |

## 5. Data Inspection and Cleaning

The initial inspection identified:

- 464,051 completely empty rows.
- Five entirely empty columns.
- Missing values and literal missing-value markers.
- Incorrect or unsuitable data types.
- Identifier columns requiring text treatment.
- Potential data-quality issues.

### Cleaning operations

1. Removed completely empty rows and columns.
2. Reviewed missing values and missing-value markers.
3. Corrected data types.
4. Converted date-related fields.
5. Validated duplicate records.
6. Preserved questionable values where their meaning could not be established.

The cleaned dataset was saved at:

`outputs/processed/pakistan_ecommerce_cleaned.csv`

## 6. Exploratory Data Analysis

The exploratory analysis investigates:

- Numerical summary statistics.
- Categorical distributions.
- Product category distribution.
- Order status distribution.
- Product price distribution.

Visualizations include:

- Top 10 Product Categories.
- Top 10 Order Statuses.
- Cumulative Distribution of Product Prices.

## 7. Business Analytics

The `05_business_analytics.ipynb` notebook performs deeper business-oriented analysis using the cleaned item-level dataset.

### Analysis dimensions

- Order status and cancellations.
- Payment methods.
- Monthly order trends.
- Product categories.
- Completed-order values.
- Average order value.
- Discounts.
- Financial data-quality validation.

### Key findings

- Approximately 408,782 unique orders were identified.
- Completed orders: 169,502.
- Canceled orders: 148,656.
- Cancellation rate: approximately 36.37%.
- November 2017 recorded 57,244 orders.
- Completed-order recorded value: approximately 946.87 million.

### Product category findings

The highest estimated gross item values for completed orders included:

| Category | Approximate Gross Item Value |
|---|---:|
| Mobiles & Tablets | 516 million |
| Appliances | 185 million |
| Entertainment | 176 million |
| Women's Fashion | 42 million |
| Computing | 36.8 million |

Gross item value is calculated using `price × qty_ordered`.

These values are not verified net revenue.

### Financial data-quality investigation

The analysis identified inconsistencies between item-level values, order-level totals and discount fields.

Consequently, the project does not claim to calculate verified net revenue or profit.

## 8. SQL Analysis

SQLite was used to query the cleaned dataset.

The analysis includes:

- Top five product categories.
- Order status distribution.
- Top ten payment methods.
- Monthly recorded transaction totals.
- Top ten products by ordered quantity.

## 9. Machine Learning – Order Status Classification

### 9.1 Prediction Objective

The machine-learning component investigates whether a transaction can be classified as completed or canceled.

- Problem type: Binary Classification.
- Target variable: `status`.
- Classes: `complete` and `canceled`.
- Records: 434,934.

### 9.2 Train-Test Split

A grouped 80:20 train-test split was used with `increment_id` to prevent records belonging to the same order from appearing in both datasets.

| Dataset | Records |
|---|---:|
| Training | 347,439 |
| Testing | 87,495 |

### 9.3 Algorithms Evaluated

1. Logistic Regression
2. Decision Tree
3. Random Forest

Three-fold StratifiedGroupKFold cross-validation was used for model comparison.

### 9.4 Cross-Validation Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7903 | 0.7503 | 0.8200 | 0.7836 | 0.8710 |
| Decision Tree | 0.8039 | 0.7791 | 0.8050 | 0.7916 | 0.8939 |
| Random Forest | 0.7810 | 0.7465 | 0.7979 | 0.7713 | 0.8633 |

The Decision Tree was selected based on its cross-validation performance.

### 9.5 Final Test Results

| Metric | Result |
|---|---:|
| Accuracy | 80.29% |
| ROC-AUC | 89.65% |
| Canceled F1-score | 79% |
| Complete F1-score | 82% |

### 9.6 Model Saving

The selected Decision Tree pipeline was saved using Joblib:

`models/decision_tree_pipeline.joblib`

A prediction script was also developed to load the saved pipeline and generate predictions.

**Important limitation:** This is an experimental classification model based on historical transactions. Its predictions should not be treated as guaranteed future outcomes.

## 10. Interactive Power BI Dashboard

An interactive Power BI report was developed to present the business findings in a visual and accessible format.

<text weight="semibold">Dashboard Page 1 – Business Overview</text>

- Total Orders.
- Completed Orders.
- Canceled Orders.
- Completed Order Value.
- Average Order Value.
- Cancellation Rate.
- Monthly Order Trend.
- Order Status Distribution.
- Orders by Payment Method.
- Item Value by Product Category.
- Completed Orders by Product Category.

<text weight="semibold">Dashboard Page 2 – Order & Cancellation Analysis</text>

- Order Status Breakdown.
- Monthly Canceled Orders Trend.
- Canceled Orders by Payment Method.
- Cancellation Rate by Payment Method.
- Interactive order-status, date and payment filters.

<text weight="semibold">Dashboard Page 3 – Sales & Category Analysis</text>

- Completed Item Value by Product Category.
- Monthly Completed Order Value Trend.
- Quantity Sold by Product Category.
- Top 10 Product Categories by Item Value.
- Interactive date, category and payment filters.

### Dashboard Features

- KPI cards.
- Interactive slicers.
- Date-based filtering.
- Product category analysis.
- Payment-method comparisons.
- DAX measures.
- Power Query transformations.
- Order-level and item-level data modeling.

### Dashboard Preview

#### Business Overview
![Business Overview](business_overview.png)

#### Order & Cancellation Analysis
![Order Analysis](order_cancellation_analysis.png)

#### Sales & Category Analysis
![Sales Analysis](sales_category_analysis.png)

**Dashboard file:**

`power_bi/PakistanEcommerce_BusinessIntelligence_Dashboard.pbix`

Monetary values are displayed without assuming a currency because the dataset's currency unit has not been independently verified.

## 11. Documentation

Additional technical documentation is available in the `docs/` folder.

| File | Description |
|---|---|
| `schema.md` | Initial dataset inspection and schema |
| `data_cleaning.md` | Cleaning and preprocessing methodology |
| `analysisbusiness.md` | Business analysis and findings |
| `machine_learning.md` | Model development and evaluation |

## 12. How to Run the Project

### Install dependencies

```bash
pip install -r requirements.txt
```

### Dataset preparation

1. Obtain the original CSV dataset from Kaggle.
2. Place it in the project root using the expected filename.
3. Open the notebooks in Jupyter Notebook or VS Code.

### Recommended execution order

1. `01inspection.ipynb`
2. `02cleaning.ipynb`
3. `03dataanalysis.ipynb`
4. `05_business_analytics.ipynb`
5. `Part B04_ml_pipeline.ipynb`

Run the notebooks from top to bottom.

The cleaning notebook generates the processed dataset used by subsequent analysis and modeling workflows.

### Power BI

Open:

`power_bi/Pakistan_Ecommerce_Business_Intelligence_Dashboard.pbix`

If opening the file on another computer, update the data-source paths in Power BI to point to the locally available dataset.

## 13. Limitations and Considerations

1. The dataset covers July 2016 to August 2018.
2. Historical results do not represent current market conditions.
3. Currency is not independently verified.
4. Recorded order value is not equivalent to net revenue or profit.
5. Discount calculations contain data-quality inconsistencies.
6. Some order statuses require additional business definitions.
7. Multiple item-level records can belong to the same order.
8. Model performance may change on newer transaction data.
9. Observed associations do not establish causation.

## 14. Conclusion

This project demonstrates an end-to-end workflow for analyzing historical Pakistani e-commerce transactions.

It combines Python-based data processing, exploratory analysis, business analytics, SQL queries, machine-learning classification and an interactive Power BI dashboard.

The result is a unified analytics project that demonstrates data preparation, analytical problem-solving, predictive modeling and business intelligence reporting.

The project also emphasizes data quality, transparent assumptions and the limitations of historical business data.