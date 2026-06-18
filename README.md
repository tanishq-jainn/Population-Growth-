# Population Growth and Migration Analysis System

## Overview

This project is developed as part of my Vocational Training Assignment A. It simulates population growth and migration using Python while performing statistical analysis, forecasting, data visualization, and report generation.

The system models population changes over time using mathematical formulas and provides insights through charts, CSV files, and Excel reports.

---

## Objectives

- Simulate population growth over multiple years.
- Analyze the impact of migration on population.
- Forecast future population trends.
- Compare population growth across different cities.
- Perform statistical analysis on population data.
- Generate reports in CSV and Excel formats.
- Visualize results using different charts.

---

## Features

- Population simulation for 50 years
- Year-wise population report
- Population milestone detection
- Mathematical model verification
- Long-term forecasting (50, 100, 200, and 500 years)
- Population doubling analysis
- Comparison of three cities with different growth rates
- Population decline simulation
- Monte Carlo (Random) population simulation
- Statistical analysis using NumPy
- Line Chart
- Bar Chart
- Pie Chart
- City comparison graph
- Excel report generation
- CSV file export
- Population query system

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Statistics Module
- Random Module
- OpenPyXL (via Pandas ExcelWriter)

---

## Project Structure

```
Population-Growth-System/
│
├── population_growth.py
├── population_data.csv
├── growth_analysis.csv
├── milestone_report.csv
├── population_report.xlsx
├── population_growth.png
├── yearly_growth.png
├── growth_vs_migration.png
├── city_comparison.png
├── README.md
```

---

## Mathematical Model

The population is calculated using the following equation:

```
Population = Population × (1 + Growth Rate − Migration Rate)
```

For this project,

```
Growth Rate = 8%
Migration Loss = 2%

Net Growth = 6%

Population = Population × 1.06
```

---

## Outputs Generated

The program generates the following outputs:

### CSV Files

- population_data.csv
- growth_analysis.csv
- milestone_report.csv

### Excel Report

- population_report.xlsx

### Charts

- Population Growth Line Chart
- Yearly Growth Bar Chart
- Growth vs Migration Pie Chart
- City Comparison Graph

---

## Learning Outcomes

Through this project, I learned how to:

- Simulate mathematical models using Python
- Work with loops and conditional statements
- Store and analyze data using Pandas
- Perform statistical analysis using NumPy
- Generate CSV and Excel reports
- Create data visualizations using Matplotlib
- Apply Monte Carlo simulation concepts

---

## Future Improvements

- Interactive graphical user interface
- Streamlit dashboard
- User-defined growth and migration rates
- Database integration
- Predictive analysis using Machine Learning

---

## Author

**Tanishq Jain**

B.Tech Computer Science and Engineering (Artificial Intelligence)

Shri Shankaracharya Institute of Professional Management and Technology (SSIPMT), Raipur

---
