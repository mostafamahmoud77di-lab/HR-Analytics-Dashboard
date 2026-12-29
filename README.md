# 👥 HR Analytics Dashboard — Tableau Public

🔗 **Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/views/HRproject_17930141702890/HrAnalytics?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

An interactive **Tableau Public** dashboard analyzing **employee demographics, attrition drivers, and job satisfaction** across **1,470 employees**. Designed to help HR teams and leadership pinpoint high-risk attrition groups by department, age, gender, and education field.

---

## 🖼️ Dashboard Preview

![HR Analytics Dashboard](screenshots/01-hr-analytics-dashboard.png)

---

## 📊 Executive Snapshot (Key KPIs)
* **Employee Count:** 1,470
* **Active Employees:** 1,233
* **Attrition Count:** 237
* **Attrition Rate:** 16%
* **Average Age:** 37

---

## 🧭 Dashboard Sections & Visuals
1. **KPI Banner & Education Field Filter:** High-level workforce metrics with a dynamic dropdown filter for **Education Field**.
2. **Attrition by Gender:** Lollipop chart highlighting attrition split between **Male** (150) and **Female** (87).
3. **Department by Attrition:** Pie chart breaking down turnover share across **R&D**, **Sales**, and **HR**.
4. **No. of Employees by Age:** Interactive histogram with a dynamic **Bin Size** slider (currently set to 3).
5. **Job Satisfaction Rating:** Heatmap table comparing satisfaction scores (1–4) across all 9 job roles.
6. **Education by Attrition:** Horizontal bar chart ranking employee turnover by academic background.
7. **Attrition Rate by Age Group:** Donut charts showing total attrition count and gender percentage split across 5 age brackets (`Under 25` to `Over 55`).

---

## 🔍 Key Business Insights
* **R&D Drives the Highest Turnover Volume:** The **R&D** department accounts for **56.12%** (**133**) of total attrition, followed by **Sales** (**38.82%**, **92**) and **HR** (**5.06%**, **12**).
* **Peak Attrition Age Bracket:** The **25–34** age group represents the largest share of departures (**112** employees), followed by **35–44** (**51**) and **Under 25** (**38**).
* **Gender Disparity in Turnover:** Male employees account for **150** departures (**~63.3%** of total attrition) compared to **87** female employees (**~36.7%**).
* **Education Background Trends:** **Life Sciences** (**89**) and **Medical** (**63**) have the highest attrition counts, followed by **Marketing** (**35**) and **Technical Degree** (**32**).
* **Workforce Age Concentration:** The largest employee concentration sits between ages **30 and 36**, peaking at age **33** (**213** employees).
* **Role-Level Job Satisfaction:** **Sales Executives** (**326** total), **Research Scientists** (**292**), and **Laboratory Technicians** (**259**) make up the largest share of the workforce; notably, **Sales Executives** (**112**) and **Research Scientists** (**95**) also show high counts in the top satisfaction tier (**4**).

---

## 🛠️ Tools & Skills Demonstrated
* **Tableau Public**
* **Calculated Fields & Parameters** (Dynamic Age Bin Size Slider, Attrition Rate %)
* **Interactive Dashboard Design** (Lollipop Charts, Donut Charts, Heatmap Matrices, Histograms, and Global Filtering)

---

## 📁 Repository Contents
* `data/` — Tableau workbook file (`.twb` / `.twbx`) and raw HR dataset
* `screenshots/` — Preview image of the dashboard (`01-hr-analytics-dashboard.png`)

---

## 🚀 How to Use
1. **Explore Live:** Open the [interactive dashboard on Tableau Public](https://public.tableau.com/views/HRproject_17930141702890/HrAnalytics?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) directly in your browser.
2. **Or Run Locally:** Download the Tableau workbook from the `data/` folder and open it in **Tableau Desktop** or **Tableau Public**.
3. Use the **Education Field** dropdown filter in the top right to slice all visuals dynamically, and adjust the **Bin Size** slider above the age distribution chart to explore demographics at different granularities.
