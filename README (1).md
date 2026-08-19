# Employee Attrition Analysis & Retention Intelligence Dashboard

An end-to-end HR analytics project combining **SQL**, **Statistics (Python)**, **Excel**, and **Power BI** to move beyond simple attrition reporting — identifying *why* employees leave, *what* it costs the organization, and *who* is likely to leave next.

---

## 📌 Problem Statement

XYZ Corporation operates across multiple business units and has been experiencing a steady employee attrition rate of approximately 13%, with losses concentrated disproportionately among employees in their first year of tenure and those working overtime. Despite collecting detailed employee data — demographics, compensation, performance ratings, engagement scores, and exit records — this data remains fragmented across systems and is never analyzed together to answer three critical business questions:

1. **Why** are employees leaving — which factors (overtime, low satisfaction, stagnant promotions, poor manager relationships) statistically drive attrition, versus which are just noise?
2. **What** is it costing the organization — attrition is tracked as a headcount number, but never translated into the actual financial cost of recruitment, training, and lost productivity?
3. **Who** is likely to leave next — HR only has visibility into employees *after* they resign, with no system to flag currently active, at-risk employees before they leave?

This project builds an end-to-end **Employee Attrition Analysis & Retention Intelligence system** to answer all three.

---

## 🎯 Objectives

- Consolidate and clean fragmented HR data from 3 regional sources using SQL
- Apply statistical tests (chi-square, correlation, logistic regression) to confirm which factors *significantly* drive attrition, rather than relying on visual assumption
- Quantify the financial cost of attrition using an Excel-based replacement-cost model, including a what-if retention scenario
- Build a forward-looking risk score for currently active employees (Low / Medium / High risk tiers) — not just a historical report of who already left
- Deliver an interactive, multi-page Power BI dashboard covering executive overview, cost/diagnostic analysis, and predictive risk with manager-accountability views

---

## 🛠️ Tools & Technologies

| Tool | Role |
|---|---|
| **SQL (MySQL)** | Data consolidation, cleaning, and merging of 3 regional datasets (~35,000 rows) into a single master table; 8 analytical views built for department, tenure, manager, and cost-based aggregation |
| **Python** (pandas, scipy, statsmodels) | Statistical analysis — chi-square tests of independence, point-biserial correlation, and logistic regression to identify and quantify significant attrition drivers |
| **Microsoft Excel** | Data quality auditing (duplicate detection, null-pattern validation, range checks) and financial cost modeling |
| **Power BI** | Interactive multi-page dashboard with custom DAX measures, cross-filtering, slicers, and a mix of visual types (bar, donut, treemap, line, funnel, gauge, table) |

---

## 📊 Dataset

Three regional employee datasets (~35,000 total records, 42 columns each), covering demographics, employment details, compensation, performance, engagement, satisfaction, and attrition outcomes.

| File | Rows | Description |
|---|---|---|
| `Employee_Attrition_Dataset_CLEANED.csv` | 15,000 | Region A |
| `Employee_Attrition_Dataset_2_CLEANED.csv` | 10,000 | Region B |
| `Employee_Attrition_Dataset_3_CLEANED.csv` | 10,000 | Region C |

> **Note:** These datasets are synthetically generated to match the structure and statistical patterns of the well-known IBM HR Analytics Employee Attrition dataset, scaled up and extended with additional fields (manager hierarchy, cost modeling fields, attrition risk scores, exit reasons) needed for this project's SQL, financial modeling, and predictive-scoring components. Realistic correlations (e.g., overtime → higher attrition, low tenure → higher attrition) were deliberately built in so that statistical tests return genuine, explainable signal.

### Key columns
`EmployeeID`, `Department`, `JobRole`, `Attrition`, `AttritionReason`, `AttritionType`, `TenureYears`, `TenureBand`, `OverTime`, `JobSatisfaction`, `WorkLifeBalance`, `EngagementScore`, `MonthlySalary`, `EstimatedReplacementCost`, `AttritionRiskScore`, `RiskTier`, `ManagerID`, `ManagerAttritionRatePercent`

---

## 🗂️ Repository Structure

```
├── data/
│   ├── Employee_Attrition_Dataset_CLEANED.csv       # Region A (15,000 rows)
│   ├── Employee_Attrition_Dataset_2_CLEANED.csv     # Region B (10,000 rows)
│   └── Employee_Attrition_Dataset_3_CLEANED.csv     # Region C (10,000 rows)
│
├── sql/
│   ├── combined_setup.sql          # Creates + loads all 3 staging tables (run this first)
│   ├── attrition_mysql_script.sql  # Merges staging tables → master `employees` table + 8 views
│   └── fix_staging_tables.sql      # Standalone staging-table schema (reference)
│
├── python/
│   ├── clean_all_datasets.py       # Data cleaning + quality audit script
│   ├── 01_build_sql_database.py    # SQLite-based alternative pipeline (no MySQL required)
│   └── 02_run_statistics.py        # Chi-square, correlation, logistic regression analysis
│
├── reports/
│   ├── Data_Quality_Report.txt         # Output of the cleaning/audit script
│   ├── statistical_findings.txt        # Full statistical test results
│   └── Attrition_Project_Report.docx   # Problem statement, objectives, dashboard structure
│
├── dashboard/
│   └── Employee_Attrition_Dashboard.pbix   # Power BI dashboard (add your file here)
│
└── README.md
```

---

## 🚀 How to Reproduce This Project

### 1. Set up the database (SQL)
```bash
mysql -u root -p
CREATE DATABASE attrition_project;
```
Then run, in order:
1. `sql/combined_setup.sql` — creates staging tables and loads all 3 CSVs
2. `sql/attrition_mysql_script.sql` — merges into the final `employees` table and builds analytical views

> Requires `local_infile` enabled on both the MySQL server and client connection. See script comments for details.

### 2. Run the statistical analysis (Python)
```bash
pip install pandas scipy statsmodels mysql-connector-python
python python/02_run_statistics.py
```
Outputs chi-square test results, correlation coefficients, and a full logistic regression summary to `statistical_findings.txt`.

### 3. Connect Power BI
- **Get Data → MySQL database** → Server: `localhost:3306` → Database: `attrition_project`
- Load the `employees` table
- Build DAX measures (see `dashboard/` for the finished `.pbix`, or refer to the measure definitions below)

### Core DAX Measures
```dax
Total Employees = COUNTROWS(employees)
Total Exits = CALCULATE(COUNTROWS(employees), employees[Attrition] = "Yes")
Attrition Rate % = DIVIDE([Total Exits], [Total Employees], 0)
Total Replacement Cost = SUM(employees[EstimatedReplacementCost])
Active High Risk Count = CALCULATE(COUNTROWS(employees), employees[Attrition] = "No", employees[RiskTier] = "High")
Manager Attrition Rate = CALCULATE([Attrition Rate %], ALLEXCEPT(employees, employees[ManagerID]))
```

---

## 📈 Key Statistical Findings

| Test | Result |
|---|---|
| OverTime vs Attrition | χ² = 660.26, **p < 0.001** (significant) — overtime workers are ~2.4x more likely to leave |
| TenureBand vs Attrition | χ² = 4266.75, **p < 0.001** (significant) — 33% of employees leave within their first year, dropping below 1% after 10 years |
| Department vs Attrition | p = 0.215 (**not significant**) |
| Logistic Regression | Each additional year of tenure reduces attrition odds by ~42% |

**Total estimated cost of attrition:** ~₹3,431.9M across all active exits in the dataset.

---

## 📋 Dashboard Structure

**Page 1 — Executive Overview**
KPI cards (Attrition Rate %, Total Employees, Total Replacement Cost, Active High Risk Count), Attrition Rate by Department & Tenure Band, Attrition by Overtime, Attrition Rate vs Target (gauge), interactive slicers.

**Page 2 — Cost & Diagnostic Analysis**
Replacement cost by department (treemap), cost by exit type (donut), attrition rate by job satisfaction (line chart), top attrition reasons (funnel chart), statistical findings panel.

**Page 3 — Risk & Manager Accountability**
High-risk active employee table, risk tier distribution, manager scorecard ranked by attrition rate, high-risk count by department.

---

## 🆚 What Makes This Different

Most publicly available attrition dashboards stop at descriptive visualization on a single static dataset. This project adds:

- **A financial layer** — attrition translated into actual replacement cost, not just headcount
- **A predictive layer** — currently active employees scored by risk, not just historical exits analyzed
- **A manager-accountability layer** — attrition rate rolled up per manager, a dimension most public HR datasets don't support
- **Statistical rigor** — every visual claim is backed by a chi-square test, correlation, or regression result, not just a chart that "looks" significant

---

## 📄 License
This project uses a synthetically generated dataset for educational/portfolio purposes.
