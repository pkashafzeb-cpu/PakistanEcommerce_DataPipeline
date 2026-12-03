# Data Cleaning and Preprocessing Report

## 1. Overview

This report documents the data cleaning and preprocessing performed on Pakistan's Largest E-Commerce Dataset.

- **Original dataset:** `Pakistan Largest Ecommerce Dataset.csv`
- **Original dimensions:** 1,048,575 rows × 26 columns
- **Cleaned dataset:** `outputs/processed/pakistan_ecommerce_cleaned.csv`
- **Cleaned dimensions:** 584,524 rows × 21 columns
- **Cleaning tools:** Python, Pandas and Power Query

## 2. Removal of Empty Rows and Columns

The original dataset contained 464,051 completely empty rows.

The following preprocessing actions were performed:

- Removed completely empty rows.
- Removed five entirely empty columns: `Unnamed: 21`, `Unnamed: 22`, `Unnamed: 23`, `Unnamed: 24` and `Unnamed: 25`.
- Retained meaningful records for further analysis.

## 3. Missing-Value Handling

Missing values were inspected using Pandas and Power Query.

Important observations included:

- `sales_commission_code` contained a substantial number of missing values, including literal `\N` entries.
- `category_name_1` contained missing values and literal `\N` entries.
- A small number of missing values appeared in other fields, including `status`, `sku`, `Customer Since` and `Customer ID`.

Missing values were not treated as duplicate records. They were reviewed according to their relevance to the analysis rather than indiscriminately deleting all rows containing nulls.

## 4. Data-Type Corrections

Data types were reviewed and corrected to support accurate analysis.

Examples of important corrections:

| Column | Data type / treatment |
|---|---|
| `increment_id` | Text identifier |
| `item_id` | Text identifier |
| `Customer ID` | Text identifier |
| `created_at` | Date/Time |
| `Working Date` | Date |
| `Customer Since` | Date |
| `Year` | Whole Number |
| `price` | Decimal Number |
| `grand_total` | Decimal Number |
| `qty_ordered` | Whole Number |

Identifier columns were treated as identifiers rather than numerical measurements.

The `item_id` column was kept as text because some values contained non-numeric characters.

## 5. Duplicate-Record Validation

Duplicate checks were performed to distinguish repeated empty rows from actual duplicate records.

- The original dataset contained many repeated completely empty rows.
- After excluding completely empty rows, the initial inspection found no exact duplicate records.
- Repeated `increment_id` values were not automatically removed because one order can contain multiple product-item records.

The item-level records were preserved for product and category analysis.

## 6. Data Preparation and Output

After cleaning and validation, the processed dataset was saved as:

`outputs/processed/pakistan_ecommerce_cleaned.csv`

The cleaned dataset was subsequently used for:

- Exploratory data analysis
- Business analysis
- SQL operations
- Machine-learning preparation
- Power BI dashboard development

## 7. Final Data Quality Check

The cleaned data was reviewed in Power Query. The final review showed no remaining data-type conversion errors in the checked columns.

Missing values were retained where appropriate instead of being automatically replaced with arbitrary values.

## 8. Limitations

- The dataset covers July 2016 to August 2018 and is historical.
- Missing values may still exist in some columns.
- Repeated order identifiers are expected because the dataset contains item-level records.
- Historical order statuses should not automatically be interpreted as verified delivery or payment outcomes.

## 9. Cleaning Checkpoint

- [x] Original dataset inspected.
- [x] Completely empty rows identified and removed.
- [x] Entirely empty columns removed.
- [x] Missing values reviewed.
- [x] Data types corrected.
- [x] Duplicate records checked.
- [x] Cleaned dataset saved.
- [x] Data prepared for analysis and visualization.

**Status:** Data cleaning and preprocessing completed for the project workflow.