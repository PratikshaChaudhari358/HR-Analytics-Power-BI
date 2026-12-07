# HR-Analytics-Power-BI
"Interactive Power BI HR Analytics Dashboard analyzing employee attrition, demographics, and retention drivers."

Business Problem Solved:

High employee turnover disrupts productivity, increases recruitment and onboarding costs, and erodes institutional knowledge. This interactive Power BI dashboard empowers HR leaders and department managers to move from reactive hiring to proactive retention by pinpointing exactly who is leaving (by age, gender, tenure, and salary slab) and why (job satisfaction levels across specific roles and departments).

Tech Stack:-

Power BI Desktop

Power Query (M)

DAX (Data Analysis Expressions)

Excel / CSV (HR_Analytics-4.csv): 

🏗️ Data Architecture & Modeling :-

The data model follows a Flat/Single-Table Star-Ready Architecture built upon the primary HR_Analytics dataset. Using Power Query, raw attributes were standardized and enriched with categorical dimensions (AgeGroup, SalarySlab) to enable fast, multi-dimensional slicing without complex many-to-many relationships.

📐 Key DAX Formulas Used :-

Total Employees = COUNT(HR_Analytics[EmpID])

Attrition Count = CALCULATE(COUNT(HR_Analytics[EmpID]), HR_Analytics[Attrition] = "Yes")

Attrition Rate % = DIVIDE([Attrition Count], [Total Employees]

Active Employees = [Total Employees] - [Attrition Count]

<img width="1541" height="861" alt="Screenshot 2026-12-06 163545" src="https://github.com/user-attachments/assets/6ca9068b-2709-4b77-9aba-0631385887fd" />


<img width="1532" height="858" alt="Screenshot 2026-12-06 163606" src="https://github.com/user-attachments/assets/89c7c0fa-a9db-43f7-87b6-f01333690d6a" />


<img width="1532" height="856" alt="Screenshot 2026-12-06 163626" src="https://github.com/user-attachments/assets/1ce36770-af02-4739-a8ae-eeb9bd2ba57c" />


<img width="1536" height="852" alt="Screenshot 2026-12-06 163646" src="https://github.com/user-attachments/assets/fd0bced8-4c80-402a-95cc-28fe73082663" />


📊 Dashboard Preview :-

The report features dynamic top-level KPI cards, interactive navigation slicers (Department and AgeGroup), and granular breakdown visuals for salary, tenure, gender, and job satisfaction.

💡 Business Insights & Recommendations :-

Based on the current dashboard metrics (specifically analyzing the Human Resources department slice with 39 total employees and a 23.1% attrition rate), management should consider the following actions:

Address Low Job Satisfaction Early: In the Attrition By Job Roles & Satisfaction matrix, the highest concentration of exits occurs at Job Satisfaction Level 1 (3 exits out of 9). HR should conduct stay-interviews and pulse surveys for employees scoring 1 or 2 to resolve workplace friction before resignation.

Target Early-Career & Mid-Level Retention: Attrition spikes among employees with 1 to 6 years of experience and within the 6–10 LPA salary slab (3 exits), alongside a 33.3% turnover rate in the 3–6 LPA and 10+ LPA brackets. Management should review compensation benchmarking and establish clearer career progression paths for mid-tenure staff.

Focus on Core Workforce Demographics: The 26–35 and 36–45 age brackets make up the majority of the workforce (24 of 39 employees). Retention initiatives—such as flexible work policies, skill upskilling, and leadership mentorship—should be tailored to these key demographics.

Monitor Gender-Specific Turnover Drivers: Female employees account for 55.56% (5 of 9) of attrition in this segment compared to 44.44% (4 of 9) for male employees. HR should review workload distribution, promotion 
