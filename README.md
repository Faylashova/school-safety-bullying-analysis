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

## Recommendations
1. **Standardized Reporting Protocol:** Establish a one-page workflow outlining reporting channels, intake personnel, receipt confirmation, initial assessment, protective measures, communication, monitoring, closure criteria, escalation, estimated response times, and exceptions for urgent situations.
2. **Secure Case Logging & Monitoring System:** Use case IDs rather than student names on monitoring dashboards with role-based access control; store identities and sensitive records in a separate, restricted system.
3. **Homeroom Teacher Capacity Building:** Train homeroom teachers—the primary reporting point (91.67%)—on non-judgmental listening, factual documentation, initial response, confidentiality, avoiding victim-blaming, risk identification, and escalation procedures.
4. **Clear Alternative Reporting Channels:** Promote access to school counselors (Guru BK), school leadership, and monitored written channels for situations involving a homeroom teacher or when families are uncomfortable reporting in person.
5. **Regular Review of Open & Recurring Cases:** Prioritize reviewing 52 reports perceived as unresolved and 35 in progress against source records, while monitoring 87 cases (41.04%) that improved but occasionally recur and 11 ongoing cases (5.19%) through scheduled check-ins.
6. **Tiered Psychological Support:** Provide private initial check-ins through counselors or homeroom teachers alongside referral pathways to external professionals (20 respondents / 9.43% strongly need support; 51 / 24.06% may need consideration).
7. **Prevention & Safe School Culture Program:** Integrate age-appropriate education on empathy, boundaries, assertive communication, conflict resolution, active bystander support, and digital safety without forcing students to share personal experiences publicly.
8. **School–Parent Partnership:** Conduct regular briefings on bullying vs. conflict, reporting channels, confidentiality safeguards, follow-up processes, and aggregate system updates without disclosing identifiable case details.
9. **Risk Hotspot & Context Mapping:** Analyze aggregate location, timing, grade, and contextual data to inform supervision, student support, spatial layout, and routine adjustments.
10. **Periodic Evaluation Surveys:** Repeat comparable surveys over time to track changes in reporting-pathway awareness, perceived safety, and satisfaction with follow-up.
11. **Safe & Ethical Data Triangulation:** Triangulate findings with school case records, safe and voluntary structured interviews, and age-appropriate student perception surveys while prioritizing child safety, appropriate consent, confidentiality, and the principle of doing no harm.

## Limitations
- **Parent-reported perspective:** Data reflect parents' perceptions and may differ from students' direct experiences or school case records. This descriptive survey cannot establish causes, severity, recurrence patterns, or verification status for individual incidents.
- **Separation of "unsure / early indication" responses:** Respondents indicating uncertainty or early signs (80 responses) are not equivalent to confirmed reports (132 responses) and are kept separate in reporting and interpretation.
- **Multiple-selection questions:** Items covering forms of bullying, locations, and parties allegedly involved allowed more than one response; totals may exceed 100% and categories are not mutually exclusive.
- **Cross-sectional, descriptive design:** Data capture a single point in time and cannot demonstrate causality, measure intervention effectiveness, or track longitudinal trends.
