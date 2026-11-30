# HR Analytics Dashboard | Excel

An interactive HR Analytics Dashboard built in **Microsoft Excel** to analyze employee attrition, workforce distribution, salary patterns, job satisfaction, and employee trends.

The project uses PivotTables and dashboard visualizations to turn employee-level data into insights that can support better HR decisions.

## Project Overview

The analysis is based on an HR dataset containing **2,000 employee records** and explores three key questions:

- Who is leaving the organization?
- When are employees most likely to leave?
- Which workplace factors are associated with higher attrition?

## Project Objectives

- Measure overall employee attrition.
- Identify departments with higher attrition rates.
- Understand the relationship between tenure and attrition.
- Compare attrition among employees who work overtime and those who do not.
- Explore salary and job satisfaction patterns.
- Understand workforce distribution by location and gender.
- Review yearly hiring and exit trends.
- Present findings through an Excel dashboard.

## Tools & Technologies

- **Microsoft Excel**
- PivotTables and PivotCharts
- Excel formulas and calculated fields
- Dashboard design and data visualization
- Slicers / interactive filtering (where available in the workbook)

## Dataset

The `Dataset` worksheet contains 2,000 employee records.

Key fields include:

| Field | Description |
|---|---|
| Employee ID | Unique employee identifier |
| Gender | Employee gender |
| Age | Employee age |
| Department | Employee department |
| Job Role | Employee's job role |
| Hire Date | Date the employee joined |
| Exit Date | Employee exit date, where applicable |
| Attrition | Whether the employee left |
| Salary | Employee salary |
| Performance Rating | Performance rating |
| Job Satisfaction | Job satisfaction score |
| Years at Company | Employee tenure |
| Education | Education category |
| Marital Status | Marital status category |
| Overtime | Whether the employee works overtime |
| Location | Employee work location |
| Age Group | Employee age category |
| Tenure Band | Employee tenure category |
| Attrition Flag | Numeric attrition indicator |
| Salary Band | Employee salary category |

## Analysis Performed

The workbook includes a `Calculations` worksheet with 10 PivotTable analyses:

1. **Attrition by Department** — compares employee attrition across departments.
2. **Attrition by Tenure Band** — identifies how attrition varies with years at the company.
3. **Attrition by Overtime** — compares attrition for employees with and without overtime.
4. **Headcount by Location** — shows employee distribution across locations.
5. **Average Salary by Department** — compares average salary across departments.
6. **Job Satisfaction vs Attrition** — examines attrition across satisfaction ratings.
7. **Hires vs Exits by Year** — summarizes yearly employee counts and exits.
8. **Department × Gender** — examines workforce gender distribution by department.
9. **Department × Overtime** — compares overtime-related attrition across departments.
10. **Attrition by Salary Band** — compares attrition across salary categories.

## Key Findings

The following figures are taken from the workbook's PivotTable calculations.

| KPI | Result |
|---|---:|
| Total employees | 2,000 |
| Employees who left | 303 |
| Overall attrition rate | 15.15% |
| Average salary | ₹7,16,795 |
| Average job satisfaction | 2.856 / 4 |

### Important Insights

- **Department:** Finance has the highest attrition rate at approximately **21.6%**, followed by Human Resources at **20.0%**.
- **Tenure:** The 0–1 year tenure band has approximately **35.0% attrition**, making the first year an important period to investigate.
- **Overtime:** Employees working overtime have approximately **22.6% attrition**, compared with **12.3%** among employees not working overtime.
- **Job satisfaction:** Employees with satisfaction ratings of 1 and 2 have higher attrition rates than employees with a rating of 3.
- **Salary band:** The high-salary band has approximately **9.3% attrition**. The low-salary band contains only 48 employees, so its result should be interpreted cautiously.
- **Department and overtime:** Finance shows approximately **34.7% attrition among employees working overtime**, compared with **17.0%** among those not working overtime.

## Business Recommendations

Based on the patterns in this dataset:

1. Review onboarding and employee support during the first year.
2. Investigate workload and overtime practices, especially in Finance.
3. Review employee engagement and job satisfaction in departments with higher attrition.
4. Examine compensation, career development, and retention factors together rather than assuming salary alone explains attrition.
5. Monitor department-level attrition regularly to identify changes early.

These are areas for further investigation, not proof that any single factor causes employees to leave.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| `Dataset` | Employee-level source data |
| `Calculations` | PivotTable calculations and analysis summaries |
| `Overview` | Dashboard overview worksheet |
| `Factors` | Factors analysis worksheet |
| `summary` | Presentation notes and key findings |

## How to Use

1. Download or clone this repository.
2. Open `Hr Analysis Dashboard.xlsx` in Microsoft Excel.
3. Explore the dashboard and its available filters.
4. Review the `Calculations` worksheet for the PivotTable analysis.
5. Use the findings to understand employee attrition patterns.

> **Note:** The workbook's `Overview` and `Factors` sheets may depend on Excel dashboard elements and may not display identically in other spreadsheet applications. Open the workbook in Microsoft Excel for the intended experience.

## Project Outcome

This project demonstrates how Excel can be used for HR data analysis, PivotTable reporting, KPI tracking, and dashboard development. It converts employee data into understandable insights that can help HR teams investigate retention challenges and make more informed decisions.

---

**Project:** HR Analytics Dashboard  
**Tool:** Microsoft Excel  
**Dataset Size:** 2,000 employee records  
**Analysis:** Employee Attrition & Workforce Insights
