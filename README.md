<<<<<<< HEAD
# TechCorp – Project & Task Insight Dashboard

A Power BI portfolio project exploring project delivery, task execution, employee allocation, performance reviews, budgets, and milestones using a multi-table TechCorp practice dataset.

## Dashboard

**Power BI file:** `PowerBI/Task_insight.pbix`  
The PBIX file will be added after the report model is refreshed against the anonymized dataset.

**Report pages**
- Home
- Tasks Insight

## Dataset

The workbook contains these tables:

| Table | Rows | Purpose |
|---|---:|---|
| Employees | 30 | Employee attributes and employment status |
| Projects | 15 | Project status, schedule, budget and cost |
| Project_Assignments | 78 | Employee-to-project assignments and allocation |
| Tasks | 189 | Task status, priority, dates and effort |
| Performance_Reviews | 60 | Performance and goal-achievement metrics |
| Milestones | 65 | Planned/actual milestone dates and status |
| Sheet1 | 15 | Status lookup values |
| README | — | Dataset notes |

The public workbook in `Dataset/` is a privacy-conscious copy. Direct employee identifiers (names, email addresses, phone numbers and photo references) and free-text review comments have been excluded. Before publishing the PBIX, refresh it using this anonymized workbook and verify that no original personal information remains in the model.

## DAX measure library

The measure library is organized into six areas:

1. Employee measures – headcount, active/inactive employees, attrition, salary and tenure.
2. Project measures – project counts, completion, delays, budgets, actual costs and duration.
3. Task measures – task counts, completion, pending/overdue tasks, priority, effort and on-time delivery.
4. Project assignment and utilization – projects per employee, allocation, highly allocated employees, active assignments and task load.
5. Performance review measures – performance scores, goal achievement, promotion recommendations and salary increase.
6. Milestone measures – total, delayed and achieved milestones and achievement rate.

The supplied DAX file also includes a `SUMMARIZECOLUMNS` validation query.

## Data model

The report uses the six business tables listed above. Add a model-relationship diagram or screenshot here after verifying the final relationships in Power BI Desktop. No Calendar table is documented because one was not used in this report.

## Tools

- Microsoft Power BI Desktop
- Power Query (if used in the report's preparation workflow)
- DAX
- Excel

## Repository contents

```text
TechCorp-PowerBI-Dashboard/
├── Dataset/
│   └── TechCorp_Dataset_Anonymized.xlsx
├── PowerBI/
│   └── Task_insight.pbix             # Add after anonymized refresh
├── DAX/
│   └── TechCorp_Master_Measures.dax
├── Documentation/
│   ├── Data_Model.md
│   └── Business_Insights.md
├── Screenshots/
│   ├── Home.png
│   └── Tasks_Insight.png
└── README.md
```

## How to view

- Open the `.pbix` file in Power BI Desktop to interact with the report.
- View the screenshots in `Screenshots/` for a quick preview.
- Review the DAX measure definitions in `DAX/`.

## Data and interpretation notes

This is a practice/portfolio dataset. Findings should be interpreted as analysis of the supplied dataset, not as verified results from a real organization. Confirm KPI definitions, relationships, and filter behavior in the final PBIX before treating displayed values as validated business outcomes.
=======
# TechCorp-PowerBI-Dashboard
Interactive Power BI dashboard for project management, task tracking, employee utilization and performance analytics.
>>>>>>> 63a7c1462fe316267d011380c829ecf30254dd1f
