# 🏭 Manufacturing Quality Control Dashboard

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-charts-3F4F75?logo=plotly&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

An interactive **quality-control analytics dashboard** for a factory: track defect rates across production lines, shifts and products, find the biggest defect causes (Pareto), and spot quality incidents over time. Every chart is powered by **SQL** run against a **SQLite** database.

> ⚙️ **Note:** the data is **simulated** by a seeded, documented generator ([`src/generate_data.py`](src/generate_data.py)). The schema and defect rates are modelled on realistic manufacturing QC — the focus of this project is the **SQL + analytics + dashboarding**, not the data source.

---

## 🎯 What it answers

- What is our overall **defect rate**, and how is it trending?
- Which **production line / shift / product** has a quality problem?
- What are the **top defect causes** (Pareto 80/20)?
- When did quality **incidents** happen?

## 🔑 Key findings (from the included data)

- **Line D** has by far the highest defect rate (**9.4%** vs ~3.7% for the best line) — with a clear **spike in Jul–Aug**.
- The **Night shift** (6.9%) and **Model-Pro** underperform across the board.
- The **top 3 defect causes account for ~76%** of all defects — classic Pareto, so quality efforts should start there.

| Defect Pareto | Defect rate by line | Monthly trend by line |
| --- | --- | --- |
| ![pareto](reports/pareto.png) | ![by line](reports/defect_rate_by_line.png) | ![trend](reports/monthly_trend.png) |

## 🧩 Dashboard features

- **KPI header** — units inspected, defect rate, total defects, worst line, top defect
- **Filters** — date range, production line, shift, product (all charts update via SQL `WHERE`)
- **Trend by line**, **Pareto of defect causes** (with cumulative % and the 80% line)
- Breakdowns **by shift / line / product** and a **severity** donut
- An **"SQL behind this dashboard"** panel showing the actual queries

## 🧮 SQL highlights

All analytics run in SQL (see [`sql/queries.sql`](sql/queries.sql)) — including a **window-function Pareto**:

```sql
SELECT defect_type,
       COUNT(*) AS count,
       ROUND(100.0 * SUM(COUNT(*)) OVER (ORDER BY COUNT(*) DESC)
                    / SUM(COUNT(*)) OVER (), 2) AS cumulative_pct
FROM inspections
WHERE status = 'Fail'
GROUP BY defect_type
ORDER BY count DESC;
```

## 🗂️ Project structure

```
manufacturing-quality-dashboard/
├── app.py                   # Streamlit dashboard (SQL-powered)
├── src/
│   ├── generate_data.py     # seeded simulated-data generator
│   ├── db.py                # SQLite build/connect + query loader
│   └── report_figures.py    # static charts for the README
├── sql/queries.sql          # analytical SQL queries
├── data/quality_inspections.csv
├── reports/                 # chart images
├── requirements.txt
└── README.md
```

## ⚙️ Run it yourself

```bash
git clone https://github.com/elayeboussama/manufacturing-quality-dashboard.git
cd manufacturing-quality-dashboard
pip install -r requirements.txt

# data is included; to regenerate:  python src/generate_data.py
streamlit run app.py
```

## 🧰 Tech stack

Python · SQL (SQLite) · pandas · Streamlit · Plotly · Matplotlib

## 👤 Author

**Oussama Elayeb** — [@elayeboussama](https://github.com/elayeboussama)

## 📄 License

MIT — see [LICENSE](LICENSE).
