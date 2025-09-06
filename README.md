# Advanced Matplotlib Visualization Project

## Project Overview
This project demonstrates advanced data visualization techniques using **Matplotlib** and **Plotly** in Python. It focuses on analyzing student performance across multiple majors with the following features:

- Interactive scatter plots showing study hours vs exam scores.
- Highlighting the **top 5 students** in each major.
- Marker sizes representing **stress levels** of students.
- Regression lines with 95% confidence intervals.
- Mean lines to compare individual performance with the average.
- Dynamic filtering for majors using dropdowns (Plotly version).
- Automated **Word report generation** with insights and figures.

---

## Dataset
The dataset used in this project includes:

| Column | Description |
|--------|-------------|
| `Student_ID` | Unique ID of each student |
| `Major` | Student's major (Engineering, Biology, Arts, Computer Science) |
| `Study_Hours_Per_Week` | Weekly study hours of the student |
| `Exam_Score` | Exam score out of 100 |
| `Stress_Level` | Stress level rating (1-10) |

*Example dataset is generated randomly for demonstration purposes.*

---

## Features
1. **Scatter Plot Visualization**
   - Each student is a point colored by major.
   - Top 5 students per major highlighted in gold.
   - Marker size indicates stress level.
   - Regression line shows the trend.
   - Mean lines for study hours and exam scores.

2. **Interactive Plotly Visualization**
   - Dropdown menu to filter by major.
   - Hover tooltips show detailed student info.
   - Dynamic highlighting of top 5 students per major.
   
3. **Automated Word Report**
   - Includes all plots and figures.
   - Provides insights for each graph.
   - Easy to share and interpret.
   
---

## Installation

1. Clone this repository:

```bash
git clone https://github.com/bhayanimahek/advanced-matplotlib-visualization.git
cd advanced-matplotlib-visualization
