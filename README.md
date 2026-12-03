# 🏥 Hospital Patient Records Analysis | Power BI

## 📌 Project Overview

The **Hospital Patient Records Analysis** project is an interactive Power BI dashboard developed to analyze hospital patient records, medical encounters, procedures, and healthcare financial performance.

This project uses the Hospital Patient Records dataset from Maven Analytics, based on synthetic healthcare data generated using Synthea.

The main objective is to transform raw healthcare data into meaningful insights through data cleaning, data transformation, data modeling, DAX calculations, and interactive visualizations.

## 🎯 Project Objectives

- Analyze patient demographics, age groups, and gender distribution.
- Identify active and deceased patients.
- Analyze hospital encounters and encounter types.
- Understand encounter reasons and average encounter duration.
- Analyze medical procedures and their associated costs.
- Evaluate total claim costs and payer coverage.
- Explore monthly and yearly trends.
- Create interactive dashboards for healthcare data analysis.

## 📂 Dataset Description

The project uses six CSV files from the Hospital Patient Records dataset.

| CSV File | Description |
|---|---|
| `patients.csv` | Patient demographic and personal information |
| `encounters.csv` | Hospital visits, encounter types, dates, and costs |
| `procedures.csv` | Medical procedures and their associated costs |
| `payers.csv` | Healthcare insurance payer information |
| `organizations.csv` | Healthcare organization details |
| `data_dictionary.csv` | Descriptions of dataset fields |

### Dataset Records

| Table | Records |
|---|---:|
| Encounters | 27,891 |
| Patients | 974 |
| Procedures | 47,701 |
| Payers | 10 |
| Organizations | 1 |
| Data Dictionary | 65 field descriptions |

**Note:** The dataset contains synthetic healthcare records and does not represent actual patient medical records.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualization.
- **Power Query Editor** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Calculated columns and measures.
- **Data Modeling** – Relationships between multiple tables.
- **CSV Files** – Source data.

## 🔄 Project Workflow

1. **Data Import:** Imported all six CSV files into Power BI.
2. **Data Understanding:** Reviewed the dataset structure and data dictionary.
3. **Data Cleaning:** Checked duplicates, missing values, data types, invalid values, and data consistency.
4. **Data Transformation:** Created additional columns and prepared the data for analysis using Power Query and DAX.
5. **Data Modeling:** Established relationships between patients, encounters, procedures, payers, organizations, and the Calendar table.
6. **DAX Calculations:** Created measures for patient counts, encounters, procedures, costs, payer coverage, and time-based analysis.
7. **Dashboard Development:** Designed multiple report pages with KPI cards, charts, tables, and slicers.
8. **Interactivity:** Implemented tooltips, drill-through, page navigation, and bookmarks where configured.

## 📊 Dashboard Pages

### 1. Home Page
- Introduces the Hospital Patient Records Analysis project.
- Provides a short description of the report.
- Includes page navigation to explore different dashboard sections.

### 2. Hospital Overview
- Total Patients
- Total Encounters
- Total Procedures
- Total Claim Cost
- Average Claim Cost
- Total Payer Coverage
- Average Encounter Duration
- Average Patient Age
- Active and Deceased Patient Analysis
- Monthly Encounter Trend
- Patient Age Group Distribution
- Encounter by Payer
- Monthly Claim Cost Trend

### 3. Patient Analysis
- Total Patients
- Total Active Patients
- Average Patient Age
- Minimum Patient Age
- Maximum Patient Age
- Patient Count by Birth Year
- Active vs Deceased Patients
- Gender Distribution
- Patient Quick Details

### 4. Encounter Analysis
- Total Encounters
- Average Encounter Duration
- Encounters per Patient
- Encounter Type Distribution
- Encounter Reason Analysis
- Average Encounter Duration by Encounter Type
- Payer Coverage vs Hospital Cost

### 5. Financial Analysis
- Total Claim Cost
- Total Payer Coverage
- Insurance Coverage Percentage
- Payer Financial Summary
- Claim Cost by Payer
- Procedure Cost by Procedure
- Claim Cost vs Payer Coverage

### 6. Patient Detail
- Patient ID
- First Name and Last Name
- Gender
- Birthdate
- Age at First Encounter
- City
- Patient Status
- Insurance Coverage Percentage
- Total Encounters
- Total Claim Cost
- Total Payer Coverage

## 📐 Key DAX Measures

The following DAX measures were created for the analysis:

| Measure | Purpose |
|---|---|
| Total Patients | Counts total patient records |
| Total Encounters | Counts total hospital encounters |
| Total Procedures | Counts medical procedure records |
| Total Claim Cost | Calculates total claim cost |
| Total Payer Coverage | Calculates total payer coverage |
| Average Claim Cost | Calculates average claim cost per encounter |
| Average Encounter Duration | Calculates average encounter duration in hours |
| Unique Patients | Counts distinct patients with encounters |
| Encounters per Patient | Calculates average encounters per unique patient |
| Total Procedure Cost | Calculates total procedure cost |
| Insurance Coverage Percentage | Calculates payer coverage as a percentage of total claim cost |
| Deceased Patient Percentage | Calculates the percentage of deceased patients |
| Active Patient Percentage | Calculates the percentage of active patients |

Time intelligence calculations were also created to analyze monthly and yearly changes in claim costs, encounters, and procedures.

## 🔗 Data Model

The Power BI data model includes the following relationships:

- Patients → Encounters
- Organizations → Encounters
- Payers → Encounters
- DateTable → Encounters
- Encounters → Procedures

A separate Calendar table was created to support chronological and time-based analysis.

## ⚡ Interactive Features

- **Slicers:** Filter report data by Year and Gender.
- **Drill-through:** Navigate from patient summary information to individual patient details.
- **Tooltips:** Display additional information when hovering over visuals.
- **Page Navigation:** Move between report pages.
- **Bookmarks:** Support saved report views and navigation where configured.
- **Data Labels:** Display values directly on suitable charts.
- **Chronological Sorting:** Arrange monthly trends in the correct Year-Month order.

## 📈 Key Analysis Areas

The project provides insights into:

- Patient demographics and population distribution.
- Active and deceased patient records.
- Hospital encounter patterns and classifications.
- Medical procedure activity and costs.
- Healthcare claim costs and payer coverage.
- Monthly and yearly changes in healthcare activity.
- Patient-level encounter and financial information.

## 📷 Dashboard Screenshots

Screenshots of the Power BI report will be added here.

## 📁 Project Files

The repository can include:

- Power BI report (`.pbix`)
- Project documentation
- Dashboard screenshots
- Dataset files, where permitted by the dataset's usage terms

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Data modeling and relationship management.
- Writing DAX measures and calculated columns.
- Creating interactive Power BI dashboards.
- Performing patient, encounter, procedure, and financial analysis.
- Implementing drill-through, tooltips, and report navigation.

## 👩‍💻 Author

**Project:** Hospital Patient Records Analysis  
**Tool:** Microsoft Power BI  
**Domain:** Healthcare Data Analytics

---

*This project was developed for learning and portfolio purposes using synthetic healthcare data.*
