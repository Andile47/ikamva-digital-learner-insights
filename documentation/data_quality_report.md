# Data Quality Assessment – Learner Dataset

## 1. Overview

A preliminary data quality assessment was conducted on the synthetic Ikamva Digital learner dataset using Microsoft Power BI's Power Query Editor.

The purpose was to evaluate the completeness, uniqueness and reliability of the dataset before proceeding with data transformation and analysis.

## 2. Dataset Summary

- Total learner records: 1,000
- Total columns: 7
- Tool used: Power BI – Power Query Editor
- Dataset source: Synthetic Excel workbook

## 3. Data Quality Checks

| Quality Check | Result | Status |
|---|---|---|
| Distinct Learner IDs | 1,000 | Passed |
| Unique Learner IDs | 1,000 | Passed |
| Duplicate Learner IDs | 0 | Passed |
| Missing values | 0 reported | Passed |
| Data errors | 0 reported | Passed |

## 4. Data Type Validation

The following data types were inspected:

| Column | Expected Data Type |
|---|---|
| Learner_ID | Text |
| Registration_Date | Date |
| Province | Text |
| Age_Band | Text |
| Education_Level | Text |
| Institution_Type | Text |
| Learning_Pathway | Text |

## 5. Tools and Techniques

Microsoft Power BI – Power Query Editor was used to:
- Inspect column data types.
- Enable column quality and distribution profiling.
- Examine distinct and unique learner ID counts.
- Investigate missing values and errors.

## 6. Findings

The preliminary assessment indicated that all 1,000 learner IDs were unique.

No missing values or data errors were reported during the inspection.

No duplicate removal was necessary based on the learner ID assessment.

## 7. Conclusion

The initial synthetic learner dataset passed the reported preliminary data quality checks.

The dataset is ready for the next stage of preparation, including final validation, transformation and loading into the Power BI data model.

**Note:** These findings relate exclusively to the synthetic demonstration dataset and do not represent actual Ikamva Digital learner records.
