# School Results Dashboard (Power BI)

**How a school can spot the class that needs intervention in 30 seconds.**

![Overview page](images/case_study_page-1.png)

## The Problem
Results for **218 students** across **9 classes**, **3 assessments** and **5 subjects** were scattered across separate Excel files. School leadership needed fast answers to three questions:
1. Which classes and subjects are weakest?
2. Which students need follow-up?
3. Is absence the cause of low performance?

## What I Did
- **Data cleaning (Power Query):** standardized names and types, calculated attendance per student, and linked every student to a fixed ID. I found only 151 unique names for 218 students, so names could not be used as keys.
- **Data model (Star Schema):** a scores fact table linked to student, subject and assessment dimensions.
- **8 DAX measures:** average score, mastery rate, improvement, class rank, students needing follow-up, gap from school average and more. Every measure matched the source data 100%.
- **A 4-page report:** Overview, Classes & Subjects, Students Needing Follow-up, Recommendations.

## Key Findings
| Finding | Number |
|---|---|
| Class 2C needs urgent intervention: weak in every subject, improved only 1.6 points (vs. 4.9 in 1A) | **62.4%** mastery (school: 83%) |
| Math is the weakest subject school-wide, across several classes | **70.4** average |
| Absence is not the cause: follow-up students attend 93.5% vs. 93.2% for the rest | correlation **0.06** |

![Classes and subjects page](images/case_study_page-2.png)

## Recommendations
1. **2C:** a 4-week remedial plan across all subjects, re-measured at the next assessment.
2. **Math:** a math teachers' meeting to review the weakest units and set one school-wide support plan.
3. **Follow-up students:** academic support for the 31 students on the list instead of attendance follow-up.

## Files
- `P1_School_Results.pbix`: the Power BI report
- `P1_Case_Study_EN.pdf`: 2-page case study (English)
- `P1_Case_Study.pdf`: 2-page case study (Arabic)
- `practice_students.csv`, `practice_school_assessments.csv`: the synthetic data

## Tools
Power BI · Power Query · DAX · Star Schema

> **Data:** synthetic data for a fictional school, for demonstration only. Mastery = share of scores of 60 or above. Follow-up students = average below 60.

---
**Ammar Yasser**, Data Analyst · Excel & Power BI
