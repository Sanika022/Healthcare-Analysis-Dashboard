Hospital Resource Utilization & Patient Outcomes Analytics

## Project Overview
Hospitals generate large volumes of operational and clinical data, but transforming this data into actionable insights is a major challenge. Inefficient resource utilization, increasing emergency cases, and operational bottlenecks can negatively impact patient care and hospital performance.
This project focuses on building an **interactive analytics dashboard** to analyze patient flow, resource utilization, and patient outcomes, enabling hospital administrators to make **data-driven operational decisions**.

---

## Objectives
- Monitor patient admissions and discharges over time
- Analyze resource utilization across departments and branches
- Compare emergency vs scheduled cases
- Identify operational bottlenecks using rule-based alerts
- Track patient outcomes and key performance indicators (KPIs)
- Support decision-making without using Machine Learning

---

## Tools & Technologies
- **Power BI** – Data modeling, DAX measures, and interactive dashboards
- **Excel / CSV Dataset** – Healthcare transactional data
- **DAX (Data Analysis Expressions)** – KPI calculations 

---

## Dataset Description
The dataset contains hospital-level transactional data with key attributes such as:
- Patient ID
- Admission & Discharge Dates
- Department
- Branch
- Patient Type (Emergency / Scheduled)
- Readmission Flag
- Bed Count & Occupancy
- Treatment Cost
- Patient Outcome
The data is structured in a **column-wise transactional format**, and KPIs are derived dynamically using DAX measures.

---

## Dashboard Structure

### Page 1: Introduction
- Total Patients
- Emergency Percentage
- Average Length of Stay (ALOS)
- Bed Occupancy Rate
- Admission Trends

### Page 2: Trend Analysis
- Daily, Weekly, Monthly, and Quarterly admission trends
- Time-based analysis for demand forecasting

### Page 3: Department Comparison
- Patient volume by department and branch
- Emergency vs scheduled case comparison
- KPI comparison across departments

### Page 4: Resource Utilization , Alerts, Bottleneck Identification & Root Cause Flags
- Bed occupancy monitoring
- Rule-based capacity stress alerts
- Threshold-based indicators
- Length of stay bottleneck flags
- Emergency load flags
- Readmission risk flags
- Root cause categorization using business rules

---

## Key Performance Indicators (KPIs)
- Average Length of Stay (ALOS)
- Total Admissions
- Emergency Percentage
- Sum of bed occupied
- Total Patient
- Total Beds

---

##  Conclusion
This project demonstrates how **data analytics and visualization** can be used to improve hospital operations without relying on complex machine learning models. The dashboard provides actionable insights into patient flow, resource utilization, and operational bottlenecks, supporting better planning, efficiency, and patient care quality.

