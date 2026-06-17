# HR Analytics Dashboard

An end-to-end HR Analytics project that analyzes employee attrition using **SQL Server**, **Power BI**, and **CSV data**. The goal is to help organizations understand workforce trends and reduce employee turnover by identifying key attrition drivers.

---

## Dashboard Preview

![HR Analytics Dashboard](HR Analytics Dashboard.jpg)

---

## Project Overview

This project performs data cleaning and analysis on HR employee data using SQL, followed by building an interactive Power BI dashboard to visualize attrition patterns across multiple dimensions.

---

## Tech Stack

| Tool                 | Purpose                                |
| -------------------- | -------------------------------------- |
| Microsoft SQL Server | Data cleaning & view creation          |
| Power BI Desktop     | Interactive dashboard & visualizations |
| CSV (HR Data.csv)    | Raw data source                        |

---

## Project Structure

```
HR_Analytics_Dash/
├── HR Analytics Dashboard.jpg   # Dashboard screenshot
├── HR Analytics dashboard.pbix  # Power BI report file
├── HR Analytics dashboard.pdf   # Exported PDF report
├── HR Data.csv                  # Raw HR dataset
└── HR_Analytics.sql             # SQL data cleaning & views
```

---

## SQL Data Cleaning Steps

1. Added `attrition_value` column — converts `Yes/No` to `1/0` for numeric aggregation
2. Dropped unused column `YearsWithCurrManager`
3. Removed duplicate rows using `ROW_NUMBER()` and `DISTINCT` logic
4. Fixed inconsistent values in `BusinessTravel` column (`TravelRarely` → `Travel_Rarely`)

---

## SQL Views Created

| View         | Description                        |
| ------------ | ---------------------------------- |
| `AttVSAge`   | Attrition rate by Age Group        |
| `AttVSDep`   | Attrition rate by Department       |
| `AttVSEdu`   | Attrition rate by Education Field  |
| `AttVSJob`   | Attrition rate by Job Role         |
| `AttVSSal`   | Attrition rate by Salary Slab      |
| `AttVSYrs`   | Attrition rate by Years at Company |
| `AttVSOverT` | Attrition rate by Overtime         |
| `AttVSGen`   | Attrition rate by Gender           |

---

## Dashboard Highlights

The Power BI dashboard provides the following insights:

- **Overall Attrition Rate** — Total employees vs attrited employees with KPI cards
- **Attrition by Age Group** — Which age brackets have highest turnover
- **Attrition by Department** — HR, R&D, and Sales comparison
- **Attrition by Education Field** — Life Sciences, Medical, Marketing, etc.
- **Attrition by Job Role** — Role-wise attrition breakdown
- **Attrition by Salary Slab** — Low to high salary bands
- **Attrition by Years at Company** — Tenure-based trends
- **Attrition by Gender** — Male vs Female comparison
- **Attrition by Overtime** — Impact of overtime on employee retention

---

## How to Run

### SQL (Data Cleaning & Views)

1. Import `HR Data.csv` into SQL Server as table `dbo.HR_Analytics`
2. Run `HR_Analytics.sql` to clean data and create views

### Power BI

1. Open `HR Analytics dashboard.pbix` in Power BI Desktop
2. Update the data source connection to your SQL Server if needed
3. Refresh the data and explore the dashboard

---

## Key Insights

- Employees in the **18–25 age group** show the highest attrition percentage
- **Sales** department has notably higher attrition than other departments
- Employees earning in the **lowest salary slab** are more likely to leave
- **Overtime workers** have a significantly higher attrition rate
- Employees with **1–2 years** at the company are most at risk of leaving

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
