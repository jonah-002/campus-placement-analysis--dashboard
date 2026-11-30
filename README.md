<div align="center">

# 🎓 Campus Placement Analysis Dashboard

**Interactive Power BI Dashboard analyzing department-wise compensation packages, year-over-year trends, and campus placement metrics.**

<p>
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Years-2023%20--%202024-0078D4?style=for-the-badge" alt="Years 2023-2024" />
  <img src="https://img.shields.io/badge/Departments-5%20Branches-6B21A8?style=for-the-badge" alt="5 Departments" />
  <img src="https://img.shields.io/badge/Top%20Package-23.00%20LPA-EA580C?style=for-the-badge" alt="Top Package 23.00 LPA" />
</p>

</div>

---

## 🖼️ Dashboard Overview

<div align="center">
  <img src="screenshots/dashboard-overview.png" alt="Campus Placement Analysis Dashboard" width="100%" />
</div>

> [!IMPORTANT]
> **Executive Snapshot:** Across the 5 analyzed departments (**CSE, IT, ECE, MECH, CIVIL**), **CSE** leads in both average and highest package (`23.00 LPA`), while overall average package totals grew year-over-year from **2023** (just below `25.5 LPA`) to **2024** (`26.5 LPA`).

---

## 📊 Charts & Visuals Used

This dashboard uses **4 Power BI visuals** to present department comparisons, trend analysis, and metric proportions:

| # | Chart Type | Visual Title | Purpose |
| :-: | :--- | :--- | :--- |
| 1 | 🟦 **Clustered Column Chart** | *Sum of Average Package (LPA) by Department* | Compares average compensation packages across academic departments |
| 2 | 📈 **Line Chart** | *Sum of Average Package (LPA) by Year* | Tracks year-over-year package growth from `2023` to `2024` |
| 3 | 🍩 **Donut Chart** | *Sum of Highest Package, Average Package, Students Placed & Year* | Displays proportional share across four summed numeric fields |
| 4 | 🟧 **Clustered Bar Chart** | *Sum of Highest Package (LPA) by Department* | Ranks each department by its highest compensation package with exact data labels |

---

## 🔍 Detailed Visual Breakdown

### 1. 🟦 Clustered Column Chart — *Average Package by Department*
- Compares **Sum of Average Package (LPA)** across **CSE**, **IT**, **ECE**, **MECH**, and **CIVIL**.
- **CSE** achieves the highest average package, followed closely by **IT** and **ECE**, with **MECH** and **CIVIL** trailing slightly behind.

### 2. 📈 Line Chart — *Average Package Trend by Year*
- Plots **Sum of Average Package (LPA)** across **2023** and **2024**.
- Clearly highlights an upward trajectory from just under **25.5 LPA** in `2023` to **26.5 LPA** in `2024`.

### 3. 🍩 Donut Chart — *Placement Metrics Share*
- Visualizes the combined distribution of **Sum of Highest Package (LPA)**, **Sum of Average Package (LPA)**, **Sum of Students Placed**, and **Sum of Year**.
- **Sum of Year** accounts for **20K (95.59%)** of the summed total, while **Sum of Highest Package (LPA)** appears at **0.09K (0.43%)**.

### 4. 🟧 Clustered Bar Chart — *Highest Package by Department*
- Uses color-coded horizontal bars with data labels to spotlight peak placement offers per branch:

| Rank | Department | Highest Package (LPA) |
| :---: | :--- | :---: |
| 🥇 1 | **CSE** | `23.00 LPA` |
| 🥈 2 | **IT** | `21.20 LPA` |
| 🥉 3 | **ECE** | `20.30 LPA` |
| 4 | **MECH** | `14.00 LPA` |
| 5 | **CIVIL** | `12.70 LPA` |

> [!TIP]
> **Power BI Enhancement Idea:** If you want the Donut Chart to reflect placement distribution without `Sum of Year` dominating the scale (`95.59%`), consider replacing `Sum of Year` with a count/percentage of **Students Placed by Department** or using **Year** as a slicer/legend instead.

---

## 🛠️ Tools & Technologies

<p>
  <img src="https://img.shields.io/badge/Microsoft%20Power%20BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI Desktop" />
  <img src="https://img.shields.io/badge/Data%20Analytics-Visualization-0078D4?style=flat-square" alt="Data Visualization" />
  <img src="https://img.shields.io/badge/Git%20%26%20GitHub-Version%20Control-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
</p>

---

## 📁 Project Structure

```text
campus-placement-analysis-dashboard/
├── powerbi/
│   └── project 1.pbix              # Main Power BI Desktop report
├── screenshots/
│   └── dashboard-overview.png      # Dashboard front-page preview
├── data/                           # Source datasets (CSV / Excel)
├── docs/                           # Data dictionary & DAX measure notes
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/jonah-002/campus-placement-analysis--dashboard.git
   ```
2. **Open the report**
   - Launch **Microsoft Power BI Desktop** and open `powerbi/project 1.pbix`.
3. **Refresh data (optional)**
   - Place source datasets inside `data/` and update the data source path in Power BI if prompted.
