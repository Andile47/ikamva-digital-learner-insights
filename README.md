# Ikamva Digital – Learner Insights & Analytics Dashboard

## Project Overview

This project is a Business Intelligence dashboard prototype being developed in Microsoft Power BI to explore learner demographics, geographic distribution, educational backgrounds and learning pathway preferences.

The project uses **1,000 synthetic learner records** created for learning and demonstration purposes. It does not use Ikamva Digital's actual learner database.

## Business Objective

The prototype demonstrates how learner registration data can be transformed into information that supports organisational planning. It explores:

- Learner distribution across South African provinces.
- Learner education levels and institution types.
- Representation across digital learning pathways.
- High-level learner profile indicators.

The intended audience is programme and learning stakeholders who may use these insights to understand the composition of a learner population and identify areas for further investigation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Excel | Dataset organisation and initial data quality checks |
| Power BI Desktop | Data modelling, measures and dashboard visualisation |
| Power Query | Data inspection and preparation |
| DAX | KPI and analytical measures |
| Git and GitHub | Version control and project documentation |

Python is a potential extension for additional analysis; it is not currently a core part of the Power BI prototype.

## Dataset

The synthetic dataset contains 1,000 fictional learner records with these profile fields:

- Learner ID
- Registration Date
- Province
- Age Band
- Education Level
- Institution Type
- Learning Pathway

Supporting documentation includes a data dictionary, data quality report and learning pathway reference information.

> **Data disclaimer:** All records are fictional. The dataset's fields and category options are provisional and have not been verified against Ikamva Digital's official learner registration form. Findings must not be interpreted as actual organisational statistics.

## Project Progress

### Phase 1: Project Setup — Completed

- Defined the project objective and scope.
- Selected Power BI Desktop as the primary BI tool.
- Created the project folder structure and project brief.

### Phase 2: Dataset Design and Generation — Completed

- Designed and generated 1,000 fictional learner records.
- Created a data dictionary and learning pathway reference sheet.
- Performed initial data quality checks, including duplicate ID checks.

### Phase 3: Data Cleaning and Preparation — Completed

- Imported the learner dataset into Power BI.
- Inspected the seven learner profile columns in Power Query.
- Used data profiling to review column quality and distribution.
- Confirmed 1,000 distinct and 1,000 unique learner IDs.
- Recorded no missing values or data errors in the initial quality review.

### Phase 4: Data Analysis and Data Modelling — Completed

- Created DAX measures for Total Learners, Total Provinces and Total Learning Pathways.
- Created KPI cards for the headline learner metrics.
- Built a clustered bar chart for learner distribution by province.
- Built a clustered bar chart for learner distribution by learning pathway.
- Built a clustered column chart for learner distribution by education level.
- Created a learning pathway dimension table and established its relationship with the learner data model.
- Checked that the education-level visual displays all six education-level categories and their learner counts.

**Initial findings from the synthetic dataset:**

- Gauteng has the highest learner representation by province.
- Data Analytics has the highest learner representation by learning pathway.
- Bachelor's Degree has the highest learner representation by education level.
- Other / Not specified has the lowest learner representation by education level.

These findings describe only the generated sample dataset.

### Phase 5: Dashboard Development — In Progress

Current work focuses on improving the report's layout, readability and presentation. The next development tasks are:

- Refine the dashboard canvas, spacing and visual alignment.
- Review KPI number formatting so values display clearly.
- Add appropriate slicers and test cross-filtering between visuals.
- Check chart titles, labels, legends and tooltips.
- Test the report for usability and consistency.

### Phase 6: Insights and Presentation — Upcoming

- Capture clear screenshots of the completed report pages.
- Document the final analytical findings and their limitations.
- Develop cautious, data-supported recommendations.
- Prepare the prototype for a stakeholder-style walkthrough.

## Repository Documentation

- [Data dictionary](documentation/data_dictionary.md)
- [Data quality report](documentation/data_quality_report.md)
- [Phase 4 analysis notes](documentation/phase4_analysis.md)
- [Synthetic source dataset](data/raw/Ikamva_Digital_Synthetic_Learner_Dataset_v0.1.xlsx)

## Project Limitations

- The dataset is synthetic and does not represent Ikamva Digital's actual learner population.
- The learner profile fields and category options are provisional.
- Registration profile data alone cannot establish learner engagement, attendance, course completion or outcomes.
- Any recommendations based on this prototype would need validation against approved, representative organisational data.

## Project Objective

The final deliverable is a documented Power BI dashboard prototype demonstrating practical skills in data preparation, data modelling, DAX, business intelligence and data visualisation.
