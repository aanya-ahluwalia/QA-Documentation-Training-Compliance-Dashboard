# QA Documentation & Training Compliance Dashboard

## Project Overview
This project simulates a **Quality Assurance (QA) compliance tracking system** commonly used in regulated industries such as pharmaceutical and biotechnology organizations.

The dashboard focuses on **SOP documentation control** and **employee training compliance**, enabling QA teams to monitor audit readiness, identify compliance gaps, and prioritize follow-up actions.

Dummy data was created in Excel to resemble realistic QA records, and an interactive dashboard was developed using Power BI.

---

## Objectives
- Track SOP lifecycle status (Active and Obsolete)
- Monitor employee training completion and compliance
- Identify pending and overdue trainings
- Visualize department-wise compliance trends
- Demonstrate QA-relevant documentation and compliance monitoring skills

---

## Tools & Technologies
- **Microsoft Excel** – Dummy data creation and structuring  
- **Microsoft Power BI** – Data modeling, relationships, KPI cards, and dashboards  

---

## Dataset Structure

### SOP Master Data
- SOP_ID  
- SOP_Title  
- Department  
- SOP_Status (Active / Obsolete)  
- Effective_Date  

### Training Records
- Employee_ID  
- SOP_ID  
- Department  
- Training_Status (Completed / Pending / Overdue)  
- Training_Date  

A **one-to-many relationship** is established between SOPs and training records using `SOP_ID`.

---

## Dashboard Features

### KPI Cards
- Total SOPs  
- Active SOPs  
- Obsolete SOPs  
- Total Trainings  
- Overdue Trainings  

### Visual Analysis
- SOP distribution by department  
- Training status by department  
- Timeline of completed trainings 


---

## Key Insights
- Training compliance varies across departments, indicating different levels of QA risk.
- Presence of overdue trainings highlights potential audit and compliance concerns.
- SOP documentation is largely controlled with clearly identified obsolete records.
- The dashboard supports proactive QA monitoring rather than reactive issue handling.

---

## Learning Outcomes
- Understanding of SOP lifecycle management in QA environments
- Practical exposure to training compliance tracking
- Hands-on experience with Power BI relationships and visual-level filtering
- Ability to convert raw data into QA-relevant insights

---

## Disclaimer
This project uses **dummy data created solely for academic and learning purposes** and does not represent real organizational data.

---

## Relevance to QA Roles
This project demonstrates:
- Familiarity with QA terminology and workflows  
- Awareness of documentation control and training compliance  
- Ability to build audit-style dashboards  
- Strong analytical and reporting skills relevant to QA internships  


