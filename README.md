# Bupa Healthcare: Patient Satisfaction & Service Quality Analysis

An end-to-end [Microsoft Power BI](https://www.microsoft.com/power-bi) project analysing 2025 patient satisfaction, waiting times, survey response rates, and complaint resolution across four anonymised healthcare tables.

---

## Background Story

I built this project as a hands-on portfolio case study to practice turning messy, multi-table healthcare service data into decisions an operations team can actually use. Using a simulated, anonymised 2025 Bupa Healthcare dataset across 15 structured daily tasks, I set out to answer three practical questions: where patients are waiting longest, what drives satisfaction or dissatisfaction, and where complaint resolution is lagging. Along the way, I cleaned and modeled the data in Power BI—handling null ratings, calendar alignment, and relationship design—before building a three-page report and publishing the deliverables to GitHub.

---

## Key Headline KPIs (2025 Baseline)

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Average Satisfaction** | **4.02 / 5.0** | Median **4.0** · **73.9%** satisfied (scores 4–5) |
| **Survey Response Rate** | **65.0%** | **975** completed of **1,500** total surveys |
| **Total Complaints** | **81** | **5.4%** complaint rate across **1,500** interactions |
| **Resolution Status** | **62 Resolved · 19 Pending** | **14** In Progress (**17.3%**) · **5** Open (**6.2%**) |
| **Average Wait Time** | **40.4 mins** | Median **34.0 mins** · Max **166 mins** |

---

### Data Model (Power BI)
![Power BI Data Model](Bupa_Daily_Tasks_Submissions_v2/07_Week1_Mon_Data_Modeling_and_Relationship_Design/Screenshot%202026-12-24%20181700.png)

The model centers on `ServiceInteractions` as the core fact table, linked one-to-many (`1:*`) to `Calendar Dim` (`Date` → `InteractionDate`) and `Patients` (`PatientID`, hidden from report view), with `SurveyResponses` and `Complaints` connected downstream on `InteractionID` to track satisfaction scores, survey completion, and resolution status.


## Dashboard Preview

### Page 1 — 2025 Executive Overview
![2025 Executive Overview](Bupa_Daily_Tasks_Submissions_v2/13_Week2_Fri_Power_BI_Development/Screenshot%202026-12-24%20012825.png)

### Page 2 — 2025 Service Drivers & Diagnostics
![2025 Service Drivers and Diagnostics](Bupa_Daily_Tasks_Submissions_v2/13_Week2_Fri_Power_BI_Development/Screenshot%202026-12-24%20012851.png)

### Page 3 — 2025 Complaints & Action Tracker
![2025 Complaints and Action Tracker](Bupa_Daily_Tasks_Submissions_v2/13_Week2_Fri_Power_BI_Development/Screenshot%202026-12-24%20012922.png)

---

## Core Insights (Associations Only)

* **Waiting time > 60 minutes drives the sharpest drop:** Satisfaction falls from **4.33** (16–30 min) to **3.35** (60+ min), while complaint rates rise to **7.6%** (overall Spearman correlation **−0.29**). Access (**+0.30**) and communication (**+0.29**) show moderate positive associations.
* **Non-response bias in long waits:** Survey participation drops from **72–75%** (0–30 min waits) to **43%** (60+ min waits), suggesting long-wait dissatisfaction may be understated.
* **Complaint backlogs:** **Billing or Claims** leads volume (**20** complaints, **5** unresolved), while **Care Coordination** has the weakest resolution rate (**6 of 15** unresolved).
* **Data integrity decisions:** All blank ratings were retained as `null` (never replaced with `0`), long-wait outliers were kept, and the Calendar table extends through **March 2026** to capture late survey (Jan 2026) and complaint (Feb 2026) dates.

---

## Daily Task Submissions Index

### Week 1
1. [01 — Wed: Project Orientation and Team Setup](Bupa_Daily_Tasks_Submissions_v2/01_Week1_Wed_Project_Orientation_and_Team_Setup/submission.md)
2. [02 — Wed: Exploratory Data Analysis (EDA)](Bupa_Daily_Tasks_Submissions_v2/02_Week1_Wed_Exploratory_Data_Analysis/submission.md)
3. [03 — Thu: Business Problem Definition](Bupa_Daily_Tasks_Submissions_v2/03_Week1_Thu_Business_Problem_Definition/submission.md)
4. [04 — Fri: Data Understanding and Inspection](Bupa_Daily_Tasks_Submissions_v2/04_Week1_Fri_Data_Understanding_and_Inspection/submission.md)
5. [05 — Mon: Data Quality Assessment](Bupa_Daily_Tasks_Submissions_v2/05_Week1_Mon_Data_Quality_Assessment/submission.md)
6. [06 — Mon: Data Cleaning and Transformation](Bupa_Daily_Tasks_Submissions_v2/06_Week1_Mon_Data_Cleaning_and_Transformation/submission.md)
7. [07 — Mon: Data Modeling and Relationship Design](Bupa_Daily_Tasks_Submissions_v2/07_Week1_Mon_Data_Modeling_and_Relationship_Design/submission.md)

### Week 2
8. [08 — Tue: KPI Definition and Calculation Planning](Bupa_Daily_Tasks_Submissions_v2/08_Week2_Tue_KPI_Definition_and_Calculation_Planning/submission.md)
9. [09 — Thu: Satisfaction and Service Category Analysis](Bupa_Daily_Tasks_Submissions_v2/09_Week2_Thu_Satisfaction_and_Service_Category_Analysis/submission.md)
10. [10 — Fri: Waiting Time and Service Experience Analysis](Bupa_Daily_Tasks_Submissions_v2/10_Week2_Fri_Waiting_Time_and_Service_Experience_Analysis/submission.md)
11. [11 — Fri: Complaint and Survey Response Analysis](Bupa_Daily_Tasks_Submissions_v2/11_Week2_Fri_Complaint_and_Survey_Response_Analysis/submission.md)
12. [12 — Fri: Power BI Dashboard Planning and Design](Bupa_Daily_Tasks_Submissions_v2/12_Week2_Fri_Power_BI_Dashboard_Planning_and_Design/submission.md)
13. [13 — Fri: Power BI Development](Bupa_Daily_Tasks_Submissions_v2/13_Week2_Fri_Power_BI_Development/submission.md)
14. [14 — Fri: Insights, Recommendations, and Final Reporting](Bupa_Daily_Tasks_Submissions_v2/14_Week2_Fri_Insights_Recommendations_and_Final_Reporting/submission.md)
15. [15 — Fri: Final Presentation and Project Submission](Bupa_Daily_Tasks_Submissions_v2/15_Week2_Fri_Final_Presentation_and_Project_Submission/submission.md)

---

## Disclaimer
This project uses a simulated, anonymised practice dataset (January–December 2025 interactions) and does not represent real Bupa internal data or clinical outcomes. All findings represent **associations, not causation**.
