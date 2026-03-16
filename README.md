# NHTSA ADS SGO 2021-01 Dashboard

Sortable incident table | Severity-Weighted Rate Modifiers | Dynamic News Panel | Monthly History

---

## Setup (one-time)

```
pip install -r requirements.txt
```

## Run

```
py -m streamlit run dashboard.py
```

---

## File structure

```
ads_dashboard/
├── dashboard.py        # Entry point — orchestration only
├── config.py           # All constants: weights, thresholds, column names
├── data.py             # CSV loading, validation, monthly append, history
├── metrics.py          # Rate modifier, KPI summary, trend — pure functions
├── ui/
│   ├── sidebar.py      # Upload, filters, metric definitions
│   ├── table.py        # KPI strip + sortable incident table
│   ├── rate_table.py   # Severity-Weighted Risk Index table
│   ├── news.py         # Dynamic Google News panel
│   └── trend.py        # Monthly incident trend chart
├── tests/
│   ├── test_metrics.py
│   └── test_data.py
├── data/
│   └── history.csv     # Auto-created on first upload; persists across sessions
├── assets/
│   └── nhtsa_logo.svg  # Optional: download from nhtsa.gov and place here
└── requirements.txt
```

---

## Monthly data workflow

1. Download the latest SGO CSV from [NHTSA](https://www.nhtsa.gov/vehicle-safety/automated-driving-systems)
2. Open the dashboard and use the **Upload Monthly Data** sidebar uploader
3. The app validates the file, appends new records to `data/history.csv`, and skips duplicates automatically
4. Repeat each month — history accumulates automatically
5. To start fresh: use **History controls → Reset history** in the sidebar

---

## Running tests

```
py -m pytest tests/ -v
```

---

## Rate Modifier methodology

| Severity | Weight |
|---|---|
| Fatal | +1.00 |
| Serious | +0.60 |
| Minor | +0.20 |
| Property Damage Only | +0.05 |
| None / Unknown | +0.00 |

`Rate Modifier = 1.00 + Average Severity Weight per entity`

Confidence flags: **High** = 15+ incidents | **Moderate** = 5–14 | **Insufficient Exposure** = <5

Not a substitute for filed actuarial rates. Does not normalize for VMT or fleet size.
