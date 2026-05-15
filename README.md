# Data Science Internship - Task 1: Data Cleaning & Preprocessing

## Problem Statement

The objective of this project is to clean and prepare raw data for subsequent analysis. Real-world datasets often contain inconsistencies, missing values, duplicates, and incorrect data types that can hinder the quality of data analysis. This task focuses on systematically addressing these data quality issues to create a reliable foundation for further data science work.

**Key Challenges Addressed:**
- Missing values in critical columns
- Duplicate records that skew analysis
- Incorrect data types affecting computations
- Inconsistent column naming conventions

---

## Dataset Details

**Dataset Name:** Titanic Dataset

**Source:** Titanic-Dataset.csv

**Overview:**
The Titanic dataset is a well-known dataset containing information about passengers aboard the RMS Titanic. The dataset includes demographic information and survival outcomes for each passenger.

**Original Dataset Structure:**
- **Total Rows:** 891 passengers
- **Total Columns:** 12 features
- **Original Features:** PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked

**Data Quality Issues Identified:**
- **Missing Values:** 
  - Age: 177 missing values
  - Cabin: 687 missing values
  - Embarked: 2 missing values
- **Duplicates:** None detected
- **Data Type Mismatches:** Age stored as float instead of integer; Sex stored as object instead of string

---

## Approach

### Step 1: Handling Missing Values
- **Analysis:** Identified columns with significant missing data using `isnull().sum()`
- **Decision:** Removed columns with high missing value percentages (Cabin: 77%, Embarked: 0.2%)
  - *Rationale:* Cabin had too many missing values to be useful; Embarked had minimal missing data but low relevance
- **Action:** Dropped "Cabin" and "Embarked" columns from the dataset
- **Result:** Reduced missing values significantly while preserving informative features

### Step 2: Removing Duplicates
- **Detection:** Used `duplicated()` method to identify duplicate rows
- **Finding:** No duplicate records were found in the dataset
- **Action:** Proceeded without removing any records

### Step 3: Converting Data Types
- **Age Column:** Converted from float64 to int64 for consistency
  - Missing Age values were handled in Step 1; remaining values were converted to integers
- **Sex Column:** Ensured proper string type (object) for categorical analysis
- **Verification:** Confirmed data types using `.info()` method

### Step 4: Renaming Columns
- **Analysis:** Reviewed all column names for consistency and clarity
- **Finding:** Existing column names were clear and followed standard naming conventions
- **Action:** No column renaming was necessary; retained original names for clarity and traceability

### Tools and Libraries Used:
- **Pandas:** For data manipulation and cleaning
- **Python 3.x:** Programming language

---

## Results

### Dataset Transformation Summary:
| Metric | Before | After |
|--------|--------|-------|
| Total Columns | 12 | 10 |
| Total Rows | 891 | 891 |
| Missing Values | 866 | 177 (only Age) |
| Duplicate Records | 0 | 0 |
| Data Type Issues | Yes | No |

### Final Dataset Characteristics:
- **Dimensions:** 891 rows × 10 columns
- **Columns Retained:** PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare
- **Data Quality:** 
  - Removed high-missing-value columns (Cabin, Embarked)
  - Corrected data types for Age and Sex
  - No duplicate records present
  - Ready for exploratory data analysis (EDA) and machine learning workflows

### Output:
- **Final Cleaned Dataset:** `final_cleaned_titanic_dataset.csv`
- The cleaned dataset has been saved without the index column for optimal compatibility with downstream analysis tools

### Key Improvements:
✓ Eliminated problematic missing values  
✓ Ensured correct data types for all columns  
✓ Verified data integrity (no duplicates)  
✓ Created production-ready dataset for analysis and modeling  

---

## How to Use

1. **Load the Original Dataset:**
   ```python
   import pandas as pd
   data_set = pd.read_csv("Titanic-Dataset.csv")
   ```

2. **Execute the Cleaning Pipeline:**
   Run the Jupyter Notebook `Task 1.ipynb` to reproduce all cleaning steps

3. **Access the Cleaned Dataset:**
   ```python
   cleaned_data = pd.read_csv("final_cleaned_titanic_dataset.csv")
   ```

---

## Files Included

- `Task 1.ipynb` - Complete Jupyter Notebook with all data cleaning steps and explanations
- `Titanic-Dataset.csv` - Original raw dataset
- `final_cleaned_titanic_dataset.csv` - Cleaned and preprocessed dataset (output)
- `README.md` - This file

---

## Author & Program

**Program:** Synent Technologies Data Science Internship Program  
**Task:** Data Cleaning & Preprocessing (Task 1)

---

*Last Updated: May 15, 2026*
