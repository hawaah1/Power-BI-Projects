
# Healthcare Operations Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-806B5A?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Analytics-B49A80?style=flat-square)
![Dataset](https://img.shields.io/badge/Dataset-5%2C000%20Records-4A382E?style=flat-square)

## Project Overview

This project presents an interactive healthcare operations dashboard developed using Power BI to analyze patient utilization, admission patterns, departmental performance, length of stay, and healthcare billing.

The dashboard demonstrates how business intelligence tools can support healthcare operational monitoring, resource allocation, and data-driven decision-making.

---

## Dashboard Preview

![Healthcare Operations Dashboard](./Dashboard-Preview.png)

---

## Project Objectives

- Monitor patient admissions and utilization trends.
- Evaluate patient volume across hospital departments.
- Analyze emergency, elective, and urgent admissions.
- Assess average length of stay across departments.
- Examine billing amounts by insurance provider.
- Develop interactive visualizations for healthcare performance monitoring.

---

## Dataset Overview

The project uses a synthetic healthcare dataset containing 5,000 patient records.

| Variable | Description |
|---|---|
| Patient ID | Unique patient identifier |
| Admission Date | Date of hospital admission |
| Discharge Date | Date of hospital discharge |
| Department | Hospital department |
| Admission Type | Emergency, elective, or urgent |
| Insurance Provider | Patient insurance category |
| Billing Amount | Amount billed for healthcare services |
| Age | Patient age |

The dataset is synthetic and does not contain real patient information.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and visualization |
| Power Query | Data preparation and transformation |
| DAX | Calculated columns and KPI measures |
| CSV | Data source |
| JSON | Custom dashboard theme |

---

## Data Preparation

- Reviewed dataset structure and column data types.
- Formatted admission and discharge dates.
- Configured numerical and categorical variables.
- Created a calculated length of stay column.
- Organized admission dates for chronological trend analysis.
- Developed DAX measures for performance indicators.

---

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Patients | 5,000 |
| Average Length of Stay | 4.5 days |
| Total Billing | $14.33 million |
| Average Billing | $2,866.55 |
| Emergency Admissions | 1,919 |
| Emergency Admission Rate | 38.4% |

---

## DAX Calculations

### Length of Stay

```dax
Length of Stay =
DATEDIFF(
    'Healthcare'[Admission Date],
    'Healthcare'[Discharge Date],
    DAY
)
```

### Total Patients

```dax
Total Patients =
DISTINCTCOUNT('Healthcare'[Patient ID])
```

### Average Length of Stay

```dax
Average Length of Stay =
AVERAGE('Healthcare'[Length of Stay])
```

### Total Billing

```dax
Total Billing =
SUM('Healthcare'[Billing Amount])
```

### Average Billing

```dax
Average Billing =
AVERAGE('Healthcare'[Billing Amount])
```

### Emergency Admissions

```dax
Emergency Admissions =
CALCULATE(
    [Total Patients],
    KEEPFILTERS(
        'Healthcare'[Admission Type] = "Emergency"
    )
)
```

### Emergency Admission Rate

```dax
Emergency Admission Rate =
DIVIDE(
    [Emergency Admissions],
    [Total Patients],
    0
)
```

---

## Dashboard Features

- Six key performance indicator cards
- Monthly patient admissions line chart
- Department-level patient volume bar chart
- Admission type distribution donut chart
- Insurance billing comparison column chart
- Average length of stay by department bar chart

### Interactive Filters

- Department
- Admission Type
- Insurance Provider

These filters allow users to explore healthcare performance across different patient and operational categories.

---

## Key Findings

### Patient Utilization

- The dashboard represents 5,000 synthetic patient records.
- General Medicine recorded the highest patient volume.
- December recorded the highest monthly patient admission volume.
- Patient volume was relatively balanced across departments.

### Admission Patterns

- Emergency admissions accounted for 38.38% of patient records.
- Elective admissions accounted for 35.04%.
- Urgent admissions accounted for 26.58%.
- Emergency admissions represented the largest admission category.

### Financial Performance

- Total healthcare billing reached approximately $14.33 million.
- The average billing amount was $2,866.55.
- Private insurance recorded the highest total billing amount.
- Billing amounts were relatively balanced across insurance categories.

### Operational Performance

- The overall average length of stay was 4.5 days.
- Average length of stay was relatively consistent across departments.
- Oncology recorded the lowest average length of stay in the displayed results.

---

## Potential Operational Applications

- Monitor emergency admission demand to inform staffing and resource planning.
- Evaluate seasonal admission trends to support capacity planning.
- Compare departmental length of stay to identify opportunities for further investigation.
- Monitor billing patterns across insurance providers.
- Extend the dashboard to include readmissions, patient outcomes, and quality indicators.

---

## Dashboard Design

The dashboard uses a minimalist brown and beige color palette to create a clean, consistent, and professional visual experience.

| Color | Hex Code |
|---|---|
| Espresso | #4A382E |
| Mocha | #806B5A |
| Taupe | #B49A80 |
| Beige | #E9DFD2 |
| Cream | #F0E8DE |
| White | #FFFFFF |

---

## Project Files

| File | Description |
|---|---|
| Healthcare-Operations-Dashboard.pbix | Interactive Power BI report |
| Dashboard-Preview.png | Dashboard screenshot |
| Healthcare-Operations-Synthetic.csv | Synthetic healthcare dataset |
| Brown-Minimalist-Theme.json | Custom Power BI theme |

---

## How to Use

1. Download the Power BI report file.
2. Open the file using Power BI Desktop.
3. Use the interactive slicers to explore the dashboard.
4. Review the KPIs and visualizations across different categories.

---

## Limitations

- The dataset is synthetic and does not represent an actual healthcare organization.
- Billing amounts represent billed charges rather than collected revenue.
- Findings are descriptive and do not establish causal relationships.
- Additional clinical and operational variables would be required for real-world decision-making.

---

## Conclusion

This project demonstrates the application of Power BI, DAX, healthcare analytics, and data visualization to transform healthcare data into accessible operational insights.

The dashboard highlights the potential of business intelligence to support healthcare performance monitoring and informed decision-making.

---

*Developed as part of a healthcare analytics and health informatics portfolio.*

