# HR_Analytics
# 📊 HR Management Analytics & Interactive Power BI Dashboard

### Turning Employee Data into Meaningful Workforce Insights

## 📌 Project Overview

Human resource data helps organizations understand their workforce, monitor employee performance and identify patterns in employee retention. When this information is organized and analyzed, it can support better HR planning and decision-making.

This project focuses on **HR Management Analytics** using Microsoft Excel and Power BI. It uses an original employee dataset, a cleaned version of the data and an interactive Power BI report to explore workforce composition, employee attrition, engagement, satisfaction and performance.

The final report contains six pages: Workforce, Attrition, Engagement, Performance, Department Details and Insights. Together, these pages provide an overview of the workforce and allow users to explore important HR metrics in more detail.

## 🎯 Project Objectives

- Understand the overall workforce size and employee status.
- Analyze employee exits and attrition patterns.
- Compare workforce distribution across departments.
- Explore employee engagement and satisfaction scores.
- Review performance ratings across the workforce and departments.
- Examine hiring patterns by year and employee tenure.
- Use department-level drill-through for more focused analysis.
- Present key findings and practical recommendations through an interactive dashboard.

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Reviewing, cleaning and preparing the employee dataset |
| Microsoft Power BI | Data analysis, visualization and interactive dashboard development |
| Power Query | Data preparation and transformation within the reporting workflow |
| DAX | Creating calculated measures and workforce KPIs |

## 🔄 Project Workflow

### 1. Data Preprocessing – Microsoft Excel

The original file, `Messy_HR_Dataset_Detailed.csv`, contains **3,150 records and 39 columns**. The prepared workbook, `HR_Analytics_Cleaned.xlsx`, contains **3,000 employee records** in the `Cleaned_Data` sheet, along with a `Pivot Tables` sheet.

**Preprocessing changes reflected in the supplied files:**

- Removed 150 duplicate records; the cleaned dataset contains no duplicate rows.
- Removed the `Unnamed: 0` index column and the `TerminationDescription` column.
- Added calculated columns: `Age`, `Tenure_Years`, `Employee_Left` and `Start_Year`.
- Prepared date fields such as `StartDate`, `ExitDate`, `DOB`, `Survey Date` and `Training Date` for analysis.
- Retained employee, department, employment, performance, engagement, satisfaction and training information.
- Kept blank `ExitDate` values where no exit date is recorded.

The cleaned workbook is used as the data source for the Power BI report.

### 2. Data Analysis & Visualization – Power BI

The cleaned employee data was used to build a multi-page HR analytics dashboard.

**Dashboard development included:**

- Presenting workforce KPIs such as total employees, active employees and employees who left.
- Analyzing employee status and department-wise workforce distribution.
- Examining attrition rate, employee exits, termination information and tenure.
- Comparing engagement and satisfaction scores across departments and employee groups.
- Reviewing performance ratings and their relationship with employee status and attrition.
- Adding slicers and filters for interactive data exploration.
- Creating a department-level drill-through page for more detailed analysis.
- Adding an Insights page to summarize findings and recommendations.
- Using page navigation to make it easier to move between report sections.

## 📈 Dashboard Structure

The Power BI report contains six pages:

| Page | Dashboard Name | Main Analysis |
|---|---|---|
| 01 | Workforce | Employee headcount, employment status, department distribution and hiring year |
| 02 | Attrition | Attrition rate, employee exits, termination information, department and tenure |
| 03 | Engagement | Engagement and satisfaction scores across departments and employee groups |
| 04 | Performance | Performance ratings, employee distribution and attrition by performance |
| 05 | Department Details | Department-specific workforce, attrition, tenure and performance information |
| 06 | Insights | Main findings and recommendations for HR planning |

## 🎨 Dashboard Design & Layout

The report uses a consistent dark theme across its pages.

| Design Element | Specification |
|---|---|
| Dashboard Canvas | `1920 × 1080` |
| Background Colour | `#0F1C24` |
| Page Orientation | Landscape |
| Aspect Ratio | 16:9 |
| Design Theme | Dark, modern and professional |
| Navigation | Page navigation buttons |
| Interactive Elements | KPI cards, charts, slicers, filters and drill-through |
| Main Accent Colours | Teal, cyan and coral |

The same background and visual style are used throughout the report to keep the pages consistent and easy to navigate.

## 📊 Dashboard Pages

### 1. Workforce

- Total, active and employees-left KPIs.
- Employee distribution by department.
- Employee status breakdown.
- Hiring and workforce trends by start year.
- Department and employee-status filters.

### 2. Attrition

- Employees-left KPI and attrition rate gauge.
- Average tenure information.
- Employee exits by start year.
- Breakdown of voluntary exits and exits for cause.
- Attrition comparison across departments.
- Exit trends by tenure and department filtering.

### 3. Engagement

- Average engagement, satisfaction and age KPIs.
- Performance score compared with employee count.
- Average engagement by employee status.
- Engagement compared with tenure by department.
- Engagement and satisfaction comparison across departments.
- Department and employee-status filters.

### 4. Performance

- Total employee, average engagement and average satisfaction KPIs.
- Employee count by performance score.
- Attrition by performance score.
- Engagement and satisfaction across performance ratings.
- Performance score distribution by department.
- Department and employee-status filters.

### 5. Department Details

This page uses **DepartmentType** as a drill-through field, allowing users to open a focused view for a selected department.

- Total employees and employees-left KPIs.
- Department attrition rate and average engagement.
- Employee status breakdown.
- Exits by tenure.
- Employee count by start year.
- Engagement and satisfaction by performance score.
- Employee count by performance score.
- Back navigation to return to the main report.

### 6. Insights & Recommendations

The final page summarizes the main workforce findings and presents recommendations.

**Key findings displayed on the dashboard:**

- Overall attrition is **12.9%**, representing 387 out of 3,000 employees.
- **83% of exits (321 employees)** are shown as voluntary; **17% (66 employees)** are shown as terminated for cause.
- Production accounts for approximately **67%** of the workforce. Production and IT/IS together account for approximately 82%.
- Hiring decreased by approximately **46%** from 2022 to 2023, from 620 to 335 employees.
- Approximately **82% of employees are active**.
- The dataset includes **69 employees with a future start date**. This is equivalent to approximately 18% of the 387 recorded exits; it is a comparison of counts, not confirmation that these future starters will replace those who left.
- The page also highlights the need to review attrition by performance rating and performance differences across departments.

**Recommendations included in the report:**

1. **Tackle voluntary exits first:** Conduct exit and stay interviews and review pay, career growth and management.
2. **Focus on Production:** Pay attention to retention in the department that makes up the largest share of the workforce.
3. **Rebuild hiring:** Plan recruitment to address employee exits and workforce requirements.
4. **Review for-cause exits:** Check whether better hiring or onboarding could help prevent avoidable exits.
5. **Track an attrition target:** Set a target, such as below 10%, and monitor it using the Attrition page.
6. **Retain high performers:** Consider career paths, recognition and pay reviews for highly rated employees.
7. **Link training to performance:** Provide targeted training and review the results for employees who need performance support.

## 💡 Key Insights

The dashboard helps HR teams explore:

- The balance between active employees, future starts, leave of absence and terminated employees.
- Which departments account for the largest share of the workforce.
- How employee exits vary by department, tenure and performance rating.
- The share of voluntary exits compared with exits for cause.
- How engagement and satisfaction scores differ across departments and employee groups.
- How performance ratings are distributed across departments.
- How hiring levels have changed over the years.

The figures above are taken from the supplied cleaned workbook and the Insights page in the Power BI report. They describe the records and dashboard calculations in this project; they do not, by themselves, establish the reasons behind employee behaviour.

## 🚀 Recommendations

Based on the analysis presented in the dashboard, HR teams can consider the following actions:

1. **Understand voluntary exits:** Use exit and stay interviews to identify recurring concerns around pay, career development and management.
2. **Prioritize large departments:** Review retention in Production because changes in this department can have a noticeable effect on the overall workforce.
3. **Review recruitment needs:** Compare hiring with employee exits and plan recruitment according to workforce requirements.
4. **Study performance and attrition together:** Identify whether particular performance groups or departments need additional attention.
5. **Improve employee development:** Provide suitable training and monitor whether it supports employee performance.
6. **Monitor HR indicators regularly:** Track attrition, engagement, satisfaction and hiring trends over time.

## 🔮 Future Enhancements

The project could be extended with additional analysis:

- **Attrition Prediction:** Apply machine learning to estimate employee attrition risk using suitable workforce data.
- **Trend Forecasting:** Forecast future hiring and attrition patterns using historical records.
- **Training Effectiveness:** Compare training participation and outcomes with later performance and engagement measures.
- **Deeper Retention Analysis:** Explore employee feedback and other relevant factors to better understand reasons for leaving.
- **Automated Refresh:** Set up a controlled data-refresh process so the dashboard can be updated when new HR records become available.
- **Expanded Drill-Through:** Add further detailed views for employee type, pay zone or other HR categories where appropriate.

## ⚠️ Project Limitations

- The analysis is based on the 3,000 records in the supplied cleaned workbook.
- The original dataset contains 3,150 records, including 150 duplicate rows that are not present in the cleaned workbook.
- Some `ExitDate` values are blank; these are retained in the cleaned workbook.
- The dashboard reflects the fields and records available in the dataset. It does not include direct employee interview responses or explanations for every exit.
- The dashboard's recommendations are suggested actions based on the displayed patterns; they are not proof of the causes of attrition.
- The report is based on the supplied dataset and is not presented as a live HR monitoring system.

## 📚 Key Skills Gained

This project demonstrates practical experience in:

- Reviewing and cleaning employee data using Microsoft Excel.
- Identifying and removing duplicate records.
- Working with date fields and calculated columns.
- Preparing data for analysis and reporting.
- Creating workforce KPIs and analytical measures.
- Building interactive reports in Power BI.
- Using charts, slicers, page navigation and drill-through.
- Analyzing workforce, attrition, engagement and performance patterns.
- Communicating findings through insights and recommendations.

## 🏁 Conclusion

This HR Management Analytics project shows how employee data can be prepared and transformed into an interactive report that supports workforce analysis.

By combining Microsoft Excel and Power BI, the project brings together information about employee numbers, departments, attrition, engagement, satisfaction and performance. The six-page dashboard allows users to explore these areas, review department-level details and understand the main findings.

The Insights page connects the analysis with practical recommendations that HR teams can consider when reviewing employee retention, recruitment and development.

**The goal is to turn employee data into clear workforce insights that support better HR decisions.**

---

### 🧰 Skills Demonstrated

`Data Cleaning` · `Data Preprocessing` · `Microsoft Excel` · `Power BI` · `Power Query` · `DAX` · `HR Analytics` · `Attrition Analysis` · `Workforce Analysis` · `Data Visualization` · `KPI Development` · `Business Intelligence`

### 📂 Project Category

**Data Analytics | Business Intelligence | Human Resource Analytics**
