# Phase 4: Data Analysis and Data Modelling

## 1. Overview

This phase uses Microsoft Power BI and DAX (Data Analysis Expressions) to turn the prepared synthetic learner dataset into summary metrics and visual analysis.

The purpose is to practise building a simple analytical model and communicating patterns in learner registration data.

## 2. DAX Measures

Three initial measures were created:

- **Total Learners:** Counts distinct learner IDs.
- **Total Provinces:** Counts distinct provinces represented.
- **Total Learning Pathways:** Counts distinct learning pathways.

Expected results for the generated dataset:

| KPI | Result |
|---|---:|
| Total Learners | 1,000 |
| Total Provinces | 9 |
| Total Learning Pathways | 7 |

## 3. Data Model

A learning pathway dimension table, `DimLearningPathway`, was created and related to the learner data model. The relationship supports analysis by learning pathway using a separate reference table.

The model and visuals were checked to confirm that pathway categories are represented as expected.

## 4. Visualisations

### 4.1 Learner Distribution by Province

A clustered bar chart compares learner counts across the nine provinces.

**Initial finding:** Gauteng has the highest learner representation in the synthetic dataset.

### 4.2 Learner Distribution by Learning Pathway

A clustered bar chart compares learner counts across seven learning pathways.

**Initial finding:** Data Analytics has the highest learner representation.

### 4.3 Learner Distribution by Education Level

A clustered column chart compares learner counts across education levels.

**Initial findings:**
- Bachelor's Degree has the highest learner representation.
- Other / Not specified has the lowest learner representation.
- All six education-level categories are displayed with their learner counts.

## 5. Potential Business Applications

The patterns in this sample illustrate how learner registration data could help an organisation:

- Understand the geographic distribution of registered learners.
- Compare interest across learning pathways.
- Review the educational backgrounds represented in a programme.
- Identify categories that may warrant further investigation or outreach.

These are potential uses of the dashboard, not recommendations based on verified organisational data.

## 6. Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- Git and GitHub

## 7. Data Limitations

The dataset contains 1,000 synthetic learner records generated for learning and demonstration purposes. The results are illustrative and must not be interpreted as actual Ikamva Digital organisational statistics.

Registration profile data does not provide evidence of learner attendance, engagement, course completion or employment outcomes.
