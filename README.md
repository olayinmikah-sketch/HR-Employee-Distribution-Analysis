# HR Employee Distribution Analysis (MySQL + Power BI)

An end-to-end HR analytics project that cleans raw workforce records in **MySQL**, answers 11 core workforce and retention questions via SQL, and presents an interactive two-page executive dashboard in **Power BI**.

---

## Project Objectives

- Standardize inconsistent date formats and handle missing or invalid values in raw HR records.
- Derive employee age and filter out invalid records (`age < 18`) and non-active or future-dated terminations where appropriate.
- Analyze workforce demographics, geographic footprint, work mode (Headquarters vs. Remote), department composition, tenure, and turnover rates.
- Visualize key HR metrics in an interactive Power BI report (`HR_Employee_Distribution_Report.pbix`).

---

## Tech Stack

| Layer | Tools & Techniques |
| --- | --- |
| **Database & Cleaning** | MySQL (`CASE`, `REGEXP`, `STR_TO_DATE`, `DATE_FORMAT`, `ALTER TABLE`, `TIMESTAMPDIFF`, `DATEDIFF`) |
| **Exploratory Analysis** | SQL aggregations, subqueries, conditional `SUM(CASE WHEN ...)`, cohort bucketing |
| **BI & Visualization** | Power BI Desktop (`HR_Employee_Distribution_Report.pbix`) |

---

## Data Cleaning Process (MySQL)

All cleaning and transformation steps are documented in [`sql/hr_data_cleaning_and_analysis.sql`](sql/hr_data_cleaning_and_analysis.sql):

1. **Initial Schema Inspection & Update Mode**
   - Inspected the `hr` table (`SELECT * FROM hr; DESCRIBE hr;`) and disabled safe-update restrictions (`SET sql_safe_updates = 0;`) for bulk standardization.
2. **Standardizing `birthdate` & `hire_date`**
   - Handled mixed string formats (`YYYY-MM-DD`, `MM/DD/YYYY`, and `MM-DD-YYYY`) using `CASE` + `REGEXP` + `STR_TO_DATE` + `DATE_FORMAT`, converting non-matching entries to `NULL`.
   - Altered both `birthdate` and `hire_date` columns from text to native `DATE` types.
3. **Cleaning `termdate`**
   - Parsed UTC timestamp strings (`%Y-%m-%d %H:%i:%s UTC`) into `DATE` values via `STR_TO_DATE` and `DATE()`.
   - Converted empty/whitespace strings (`TRIM(termdate) = ''`) to `NULL` before modifying the column type to `DATE`.
4. **Feature Engineering & Age Validation**
   - Added an integer `age` column computed with `TIMESTAMPDIFF(YEAR, birthdate, CURDATE())`.
   - Audited minimum/maximum ages and identified records with `age < 18`, ensuring all downstream analytical queries filter for `age >= 18`.

---

## SQL Analytical Questions & Power BI Mapping

| # | Business Question | Power BI Model Table | Filter Scope |
| --- | --- | --- | --- |
| 1 | Gender breakdown of active employees | `GENDER SQL` | `age >= 18 AND termdate IS NULL` |
| 2 | Race/ethnicity distribution | `RACE SQL` | `age >= 18 AND termdate IS NULL` |
| 3 | Age distribution & age group by gender (`18-24` to `65+`) | `AGE_GROUP SQL`, `AGE_GROUP GENDER SQL` | `age >= 18 AND termdate IS NULL` |
| 4 | Headquarters vs. Remote headcount | `LOCATION SQL` | `age >= 18 AND termdate IS NULL` |
| 5 | Average retention length of terminated employees | `AVG_LENGHT_EMP` | `termdate <= CURDATE() AND termdate IS NOT NULL AND age >= 18` |
| 6 | Gender distribution across departments | `GENDER DEPARTMENT` | `age >= 18 AND termdate IS NULL` |
| 7 | Job title distribution across the company | — *(SQL analysis)* | `age >= 18 AND termdate IS NULL` |
| 8 | Department turnover / termination rates | `TURNOVER RATE` | `age >= 18` |
| 9 | Employee distribution by state | `STATE` | `age >= 18 AND termdate IS NULL` |
| 10 | Yearly net headcount change (`2000–2020`) | `EMPLOYEE COUNT PER YEAR` | `age >= 18` |
| 11 | Average tenure per department | — *(SQL analysis)* | `termdate <= CURDATE() AND termdate IS NOT NULL AND age >= 18` |

---

## Power BI Dashboard Structure

The report [`HR_Employee_Distribution_Report.pbix`](HR_Employee_Distribution_Report.pbix) is organized into two 1920x1080 pages:

### Page 1 — Employee Distribution Report
- **Average Retention Length** *(KPI Card)*: Displays average length of employment (`AVG_LENGHT_EMP`).
- **Gender Distribution** *(Column Chart)*: Headcount by gender (`GENDER SQL`).
- **Headquarters vs Remote** *(Donut Chart)*: Workforce split by work location (`LOCATION SQL`).
- **Change in Employee Number (2000–2020)** *(Line Chart)*: Yearly `net_change_percent` trend (`EMPLOYEE COUNT PER YEAR`).
- **Employee By State** *(Map Visual)*: Geographic distribution across states (`STATE`).
- **Race Distribution** *(Clustered Column Chart)*: Workforce diversity breakdown (`RACE SQL`).

### Page 2 — Department, Age & Turnover Breakdown
- **Gender Slicer** *(Dropdown Filter)*: Filters visuals interactively by `gender` (`GENDER DEPARTMENT`).
- **Gender Distribution by Department** *(Clustered Column Chart)*: Department headcount view (`GENDER DEPARTMENT`).
- **Department Termination Rate** *(Table)*: Lists each `department` alongside its `termination_rate` (`TURNOVER RATE`).
- **Age Distribution By Gender** *(Clustered Column Chart)*: Compares `Female`, `Male`, and `Non-Conforming` counts across age brackets (`AGE_GROUP GENDER SQL`).
- **Age Group Distribution** *(Clustered Column Chart)*: Overall headcount by age group (`AGE_GROUP SQL`).

---

## Repository Structure

```text
.
├── HR_Employee_Distribution_Report.pbix   # Power BI Desktop report file
├── sql/
│   └── hr_data_cleaning_and_analysis.sql  # MySQL cleaning & 11 analytical queries
└── README.md                              # Project documentation
```

---

## How to Explore Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/olayinmikah-sketch/HR-Employee-Distribution-Analysis.git
   ```
2. Review [`sql/hr_data_cleaning_and_analysis.sql`](sql/hr_data_cleaning_and_analysis.sql) in MySQL Workbench (or any MySQL client) against your `project.hr` dataset.
3. Open [`HR_Employee_Distribution_Report.pbix`](HR_Employee_Distribution_Report.pbix) in **Power BI Desktop** to interact with all visuals and slicers.
