# Campus Placement Analysis Dashboard

A Power BI project analyzing campus placement packages and department-wise placement performance across academic years (`2023`–`2024`).

## Dashboard Preview

![Campus Placement Analysis Dashboard](screenshots/dashboard-overview.png)

## Visual Breakdown & Insights

1. **Sum of Average Package (LPA) by Department** *(Top-Left Column Chart)*
   - Compares average compensation packages across five departments: **CSE**, **IT**, **ECE**, **MECH**, and **CIVIL**.
   - **CSE** leads in average package, followed closely by **IT** and **ECE**, while **MECH** and **CIVIL** have lower average package totals.

2. **Sum of Average Package (LPA) by Year** *(Top-Right Line Chart)*
   - Tracks year-over-year growth in total average packages from **2023** (just below `25.5` LPA) to **2024** (`26.5` LPA), indicating an upward trend in placement compensation.

3. **Placement Metrics Breakdown** *(Bottom-Left Donut Chart)*
   - Displays the relative share of **Sum of Highest Package (LPA)**, **Sum of Average Package (LPA)**, **Sum of Students Placed**, and **Sum of Year** (where `Sum of Year` accounts for `20K (95.59%)` and `Sum of Highest Package (LPA)` is `0.09K (0.43%)`).

4. **Sum of Highest Package (LPA) by Department** *(Bottom-Right Bar Chart)*
   - Ranks each department by its highest package (in LPA):
     - **CSE**: `23.00` LPA
     - **IT**: `21.20` LPA
     - **ECE**: `20.30` LPA
     - **MECH**: `14.00` LPA
     - **CIVIL**: `12.70` LPA

## Project Structure

```text
campus-placement-analysis-dashboard/
├── powerbi/          # Power BI report files (.pbix)
├── data/             # Source datasets (CSV / Excel)
├── screenshots/      # Dashboard preview images
├── docs/             # Data dictionary, DAX measures, and notes
├── .gitignore
└── README.md
```

## Getting Started

1. Clone this repository or download `powerbi/project 1.pbix`.
2. Open `powerbi/project 1.pbix` in **Power BI Desktop**.
3. If prompted for data source paths, point them to your dataset files inside `data/`.
