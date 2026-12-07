# Students' Social Media Use and Wellbeing

## Overview
Python analysis and a three-page Power BI report on 705 student records.

## Business problem
Where should a student wellbeing team focus support, and how far can this data be trusted?

## Objectives
Describe usage, compare segments, measure associations with sleep, mental health and academic effect, and state limits.

## Dataset
705 rows, 13 columns, one per student. Source and download steps: [data/README.md](data/README.md).

## Tools
Python (pandas, NumPy, Matplotlib, Seaborn, SciPy), Jupyter, Power BI.
Plotly is not used: static charts render directly on GitHub.

## Data cleaning
No missing values or duplicate IDs. Text is trimmed, ranges and categories are checked, 3 IQR outliers in usage hours are plausible and kept. Usage band, short-sleep and academic-effect flags are derived in the notebook.

## EDA methodology
Descriptive statistics, distributions, segment tables, Pearson and Spearman correlations, Mann-Whitney, Kruskal-Wallis and chi-square tests. No time series (no dates).

## Key insights
- Average use is 4.92 hours a day; 64.3% report an academic effect.
- Addiction score vs usage r=0.83, sleep r=-0.76, mental health score r=-0.95.
- Above 6 hours of use, average sleep is 5.67 hours (8.04 at 4 hours or less).
- High school students score highest (8.04), based on only 27 students.

## Dashboard
Previews are Python renderings of the layout, not Power BI screenshots.

![Overview](images/dashboard_preview.png)
![Platforms](images/dashboard_preview_2.png)
![Drivers](images/dashboard_preview_3.png)

What changed from the original:
- Platform charts use averages instead of sums, which mostly reflected group size.
- The repeated scatter page is replaced with usage, sleep, conflict and academic-effect views.
- Funnel and most pie charts are replaced with bars; background images are removed.
- Filters are synced across pages and page navigation is added.

The single-table data model is unchanged. Optional measures: [dashboard/measures.dax](dashboard/measures.dax).

## Recommendations (to test, not proven)
- Look at usage, sleep and wellbeing together in voluntary check-ins.
- Pilot a screen and sleep habits programme for 6+ hour users, with a comparison group.
- Collect more high school data and use a documented sampling method.

## How to run
```
pip install -r requirements.txt
jupyter notebook notebooks/data_analysis.ipynb
```
Add the CSV to `data/` first. To refresh the dashboard, change the source path in Power BI under Transform data > Data source settings.

## Structure
```
notebooks/  data_analysis.ipynb
dashboard/  dashboard.pbix, measures.dax
data/       README.md
images/     dashboard previews
README.md, requirements.txt
```

## Limitations
- Cross-sectional and self-reported: no causal conclusions.
- Sampling is undocumented and uneven (79 of 110 countries have one student).
- Academic effect is almost fully separated by addiction score (0% at 5 or below, 100% at 7 or above), which suggests derived or synthetic data.
- Score definitions are not documented.

## Future improvements
Verified data source, validated addiction scale, repeated measurements over time.
