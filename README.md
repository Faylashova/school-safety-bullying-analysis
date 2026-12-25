# Parent Survey: School Safety & Bullying Analysis

> **Note:** To comply with confidentiality/NDA guidelines, this dashboard uses anonymized/synthetic data while preserving the original data structure, analytical logic, and design developed during my internship.

## Interactive Dashboard
Click the preview below to explore all 4 interactive dashboard tabs on Tableau Public:

[![Dashboard Preview](dashboard1.png)](https://public.tableau.com/views/ParentSurveySchoolSafetyBullyingAnalysis/Dashboard1)

## Project Overview
An interactive 4-part Tableau dashboard analyzing **564 parent survey responses** regarding school safety, bullying incidents, case handling, and reporting readiness.

## Dashboard Tabs
1. **Overview** *(Dashboard 1)* – Respondent profile, safety perception, and bullying status.
2. **Incident Details** *(Dashboard 2)* – Locations, perpetrators, and incident patterns.
3. **Impact & Handling** *(Dashboard 3)* – Case resolution status, student impact, and involved parties.
4. **Readiness & Parent Voices** *(Dashboard 4)* – Awareness of reporting flow, preferred reporting channels, and suggestions.

## Additional Previews
| Incident Details | Impact & Handling | Readiness |
| :---: | :---: | :---: |
| ![Dashboard 2](dashboard2.png) | ![Dashboard 3](dashboard3.png) | ![Dashboard 4](dashboard4.png) |

## Tools & Data Preparation
* **Tools:** Tableau Public, Excel/Google Sheets
* **Techniques:** Data pivoting (for multi-select responses), category grouping (for inconsistent free-text entries), `COUNTD()` respondent tracking, and interactive dashboard filter actions.

## Key Insights & Recommendations

### Key Insights
* **Bullying Prevalence:** Out of **564 respondents**, **132 (23.40%)** reported experiencing bullying, **80 (14.18%)** were unsure or saw early warning signs, and **352 (62.41%)** reported no bullying incidents.
* **Heavy Reliance on Homeroom Teachers:** **517 respondents (91.67%)** prefer reporting issues to their homeroom teacher (*Wali Kelas*), far ahead of the school counselor/*Guru BK* (**21/3.72%**) and school principal (**7/1.24%**).
* **Gap in Reporting Follow-Up Clarity:** Although **95 respondents (16.84%)** clearly understand the reporting flow and contacts, the vast majority (**447/79.26%**) know the initial point of contact but remain unclear about the follow-up process, and **22 (3.90%)** do not know where to report at all.
* **Resolution Patterns:** Among handled cases, **74 (34.91%)** were resolved by school management/teachers/counselors, while **67 (31.60%)** were resolved independently by the students. Another **25 (11.79%)** involved parent–school collaboration, **24 (11.32%)** were handled independently by parents, and **22 (10.38%)** had no party handling them yet.

### Recommendations
1. **Standardize and Socialize the Follow-Up Protocol:** Because nearly 80% of respondents are unsure what happens after reporting, the school should publish a clear, step-by-step escalation flow (timeline, person in charge, and expected follow-up) via parent orientations and official channels.
2. **Equip Homeroom Teachers & Diversify Reporting Channels:** Since over 90% of parents go directly to homeroom teachers, provide them with structured anti-bullying response training while strengthening the visibility and accessibility of *Guru BK* and dedicated complaint-handling officers.
3. **Close Unresolved Case Gaps:** Conduct regular check-ins for cases lacking active intervention (10.38%) and offer supportive guidance so students do not have to resolve bullying issues entirely on their own (31.60%).
