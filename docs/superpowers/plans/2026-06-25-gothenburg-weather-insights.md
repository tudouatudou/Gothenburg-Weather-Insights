# Gothenburg Weather Insights Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Gothenburg weather data-analysis project that fetches a public dataset, computes insights with pandas, and presents them both as a static one-page HTML report and an interactive Streamlit app.

**Architecture:** A cached data pipeline (`weather_data.py`) loads Open-Meteo archive data into a pandas DataFrame. Pure, unit-tested analysis functions (`analysis.py`) turn the DataFrame into numbers/small tables. A chart layer (`charts.py`) renders matplotlib figures. Two thin presentation layers — a static HTML report (`report.py` + `generate_report.py`) and a Streamlit app (`app.py`) — both call the same analysis and chart functions.

**Tech Stack:** Python 3, requests, pandas, numpy, matplotlib, streamlit, pytest.

---

## File Structure

```
dataAnalysis/
├── data/                      # cached CSV snapshot (gitignored except .gitkeep)
├── src/
│   ├── __init__.py
│   ├── weather_data.py        # fetch + cache + load (data pipeline)
│   ├── analysis.py            # pure functions: all insights (unit-tested)
│   ├── charts.py              # matplotlib chart functions
│   └── report.py              # build one-page HTML report string
├── tests/
│   ├── __init__.py
│   └── test_analysis.py       # unit tests for analysis functions
├── app.py                     # Streamlit interactive web app
├── generate_report.py         # CLI: fetch (if needed) + write report.html
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Task 1: Project scaffold + git

**Files:**
- Create: `requirements.txt`, `.gitignore`, `src/__init__.py`, `tests/__init__.py`, `data/.gitkeep`

- [ ] **Step 1: Initialize git**

Run:
```bash
cd e:/claude/hackthon/dataAnalysis
git init
```
Expected: "Initialized empty Git repository".

- [ ] **Step 2: Create `requirements.txt`**

```
requests>=2.31
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
streamlit>=1.30
pytest>=7.4
```

- [ ] **Step 3: Create `.gitignore`**

```
__pycache__/
*.pyc
.venv/
venv/
data/*.csv
report.html
.pytest_cache/
```

- [ ] **Step 4: Create package markers and data dir**

Create `src/__init__.py` (empty), `tests/__init__.py` (empty), and `data/.gitkeep` (empty).

- [ ] **Step 5: Create and activate a virtual environment, install deps**

Run (Windows PowerShell):
```
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```
Expected: all packages install successfully.

> Note for later steps: run python/pytest via `.venv\Scripts\python.exe` and `.venv\Scripts\pytest.exe` so the venv is used.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "chore: project scaffold, deps, gitignore"
```

---

## Task 2: Data pipeline — fetch, cache, load

**Files:**
- Create: `src/weather_data.py`

This task is verified by a real run, not a unit test (it hits a live API). The pure functions it produces a DataFrame for are tested in later tasks.

- [ ] **Step 1: Write `src/weather_data.py`**

```python
"""Fetch, cache, and load Gothenburg daily weather from the Open-Meteo archive."""
from __future__ import annotations

import datetime as dt
from pathlib import Path

import pandas as pd
import requests

# Gothenburg, Sweden
LATITUDE = 57.71
LONGITUDE = 11.97
START_DATE = "1991-01-01"
ARCHIVE_URL = "https://archive-api.open-meteo.com/v1/archive"

DATA_DIR = Path(__file__).resolve().parent.parent / "data"
CSV_PATH = DATA_DIR / "gothenburg_weather.csv"

# Maps Open-Meteo daily field names -> our column names.
DAILY_FIELDS = {
    "temperature_2m_max": "temp_max",
    "temperature_2m_min": "temp_min",
    "temperature_2m_mean": "temp_mean",
    "precipitation_sum": "precip",
    "precipitation_hours": "precip_hours",
}


def _end_date() -> str:
    """Most recent date to request. Archive lags a few days; ask for yesterday."""
    return (dt.date.today() - dt.timedelta(days=1)).isoformat()


def fetch_from_api() -> pd.DataFrame:
    """Download daily data from Open-Meteo and return a tidy DataFrame."""
    params = {
        "latitude": LATITUDE,
        "longitude": LONGITUDE,
        "start_date": START_DATE,
        "end_date": _end_date(),
        "daily": ",".join(DAILY_FIELDS.keys()),
        "timezone": "Europe/Stockholm",
    }
    resp = requests.get(ARCHIVE_URL, params=params, timeout=60)
    resp.raise_for_status()
    daily = resp.json()["daily"]

    df = pd.DataFrame({"date": pd.to_datetime(daily["time"])})
    for api_name, col in DAILY_FIELDS.items():
        df[col] = daily[api_name]
    return df


def _enrich(df: pd.DataFrame) -> pd.DataFrame:
    """Add helper columns and ensure dtypes."""
    df = df.copy()
    df["date"] = pd.to_datetime(df["date"])
    df["year"] = df["date"].dt.year
    df["month"] = df["date"].dt.month
    return df


def load_weather(force_refresh: bool = False) -> pd.DataFrame:
    """Return the weather DataFrame, fetching + caching to CSV on first use."""
    DATA_DIR.mkdir(exist_ok=True)
    if force_refresh or not CSV_PATH.exists():
        df = fetch_from_api()
        df.to_csv(CSV_PATH, index=False)
    else:
        df = pd.read_csv(CSV_PATH)
    return _enrich(df)


if __name__ == "__main__":
    data = load_weather(force_refresh=True)
    print(f"Rows: {len(data)}  Range: {data['date'].min().date()} -> {data['date'].max().date()}")
    print(data.head())
```

- [ ] **Step 2: Run it to fetch and cache real data**

Run:
```
.venv\Scripts\python.exe src/weather_data.py
```
Expected: prints ~12000+ rows, range starting 1991-01-01 to a recent date, and a CSV appears at `data/gothenburg_weather.csv`.

- [ ] **Step 3: Commit**

```bash
git add src/weather_data.py
git commit -m "feat: Open-Meteo data pipeline with CSV caching"
```

---

## Task 3: Analysis — seasonal & trends

**Files:**
- Create/Modify: `src/analysis.py`
- Test: `tests/test_analysis.py`

- [ ] **Step 1: Write failing tests**

Create `tests/test_analysis.py`:
```python
import pandas as pd
import pytest

from src import analysis


def _make_df(rows):
    """rows: list of (date_str, temp_max, temp_min, temp_mean, precip)."""
    df = pd.DataFrame(rows, columns=["date", "temp_max", "temp_min", "temp_mean", "precip"])
    df["date"] = pd.to_datetime(df["date"])
    df["precip_hours"] = 0.0
    df["year"] = df["date"].dt.year
    df["month"] = df["date"].dt.month
    return df


def test_monthly_climatology_averages_by_month():
    df = _make_df([
        ("2020-01-15", 5, -1, 2, 0),
        ("2021-01-15", 7, 1, 4, 0),   # Jan mean of temp_mean = (2+4)/2 = 3
        ("2020-07-15", 22, 12, 17, 0),
    ])
    clim = analysis.monthly_climatology(df)
    assert clim.loc[1, "temp_mean"] == pytest.approx(3.0)
    assert clim.loc[7, "temp_mean"] == pytest.approx(17.0)


def test_annual_mean_temperature_excludes_incomplete_years():
    rows = []
    # 2020: full year of 12 monthly samples, all temp_mean = 10
    for m in range(1, 13):
        rows.append((f"2020-{m:02d}-15", 12, 8, 10, 0))
    # 2026: only 2 months -> incomplete, must be excluded
    rows.append(("2026-01-15", 0, -5, -2, 0))
    rows.append(("2026-02-15", 1, -4, -1, 0))
    df = _make_df(rows)
    annual = analysis.annual_mean_temperature(df)
    assert 2020 in annual.index
    assert 2026 not in annual.index
    assert annual.loc[2020] == pytest.approx(10.0)


def test_warming_comparison_returns_period_means_and_diff():
    rows = []
    for y in (1995, 2000):           # period 1 (1991-2008), mean 5
        for m in range(1, 13):
            rows.append((f"{y}-{m:02d}-15", 8, 2, 5, 0))
    for y in (2015, 2020):           # period 2 (2009-2025), mean 7
        for m in range(1, 13):
            rows.append((f"{y}-{m:02d}-15", 10, 4, 7, 0))
    df = _make_df(rows)
    result = analysis.warming_comparison(df)
    assert result["period1_mean"] == pytest.approx(5.0)
    assert result["period2_mean"] == pytest.approx(7.0)
    assert result["difference"] == pytest.approx(2.0)
```

- [ ] **Step 2: Run tests to verify they fail**

Run:
```
.venv\Scripts\pytest.exe tests/test_analysis.py -v
```
Expected: FAIL — `module 'src.analysis' has no attribute 'monthly_climatology'`.

- [ ] **Step 3: Implement the functions**

Create `src/analysis.py`:
```python
"""Pure analysis functions: DataFrame in -> numbers / small tables out."""
from __future__ import annotations

import numpy as np
import pandas as pd

# Calendar-year window boundaries for the warming comparison.
PERIOD1 = (1991, 2008)
PERIOD2 = (2009, 2025)


def monthly_climatology(df: pd.DataFrame) -> pd.DataFrame:
    """Average temp_mean/temp_max/temp_min per calendar month (index 1..12)."""
    return df.groupby("month")[["temp_mean", "temp_max", "temp_min"]].mean()


def annual_mean_temperature(df: pd.DataFrame) -> pd.Series:
    """Mean temp_mean per year, using complete years only (12 months present)."""
    months_present = df.groupby("year")["month"].nunique()
    complete = months_present[months_present == 12].index
    sub = df[df["year"].isin(complete)]
    return sub.groupby("year")["temp_mean"].mean()


def warming_comparison(df: pd.DataFrame) -> dict:
    """Compare mean annual temperature between PERIOD1 and PERIOD2."""
    annual = annual_mean_temperature(df)
    p1 = annual[(annual.index >= PERIOD1[0]) & (annual.index <= PERIOD1[1])].mean()
    p2 = annual[(annual.index >= PERIOD2[0]) & (annual.index <= PERIOD2[1])].mean()
    return {
        "period1_label": f"{PERIOD1[0]}–{PERIOD1[1]}",
        "period2_label": f"{PERIOD2[0]}–{PERIOD2[1]}",
        "period1_mean": float(p1),
        "period2_mean": float(p2),
        "difference": float(p2 - p1),
    }


def warming_trend_per_decade(df: pd.DataFrame) -> float:
    """Linear-fit slope of annual mean temperature, expressed as deg C per decade."""
    annual = annual_mean_temperature(df)
    if len(annual) < 2:
        return 0.0
    slope = np.polyfit(annual.index.to_numpy(dtype=float), annual.to_numpy(), 1)[0]
    return float(slope * 10)
```

- [ ] **Step 4: Run tests to verify they pass**

Run:
```
.venv\Scripts\pytest.exe tests/test_analysis.py -v
```
Expected: PASS (3 passed).

- [ ] **Step 5: Commit**

```bash
git add src/analysis.py tests/test_analysis.py
git commit -m "feat: seasonal & warming-trend analysis with tests"
```

---

## Task 4: Analysis — extreme weather

**Files:**
- Modify: `src/analysis.py`
- Test: `tests/test_analysis.py`

- [ ] **Step 1: Add failing tests**

Append to `tests/test_analysis.py`:
```python
def test_temperature_extremes_finds_hottest_and_coldest():
    df = _make_df([
        ("2020-07-01", 30, 18, 24, 0),
        ("2020-01-01", 2, -15, -7, 0),
        ("2021-08-01", 28, 17, 22, 0),
    ])
    ext = analysis.temperature_extremes(df)
    assert ext["hottest_temp"] == 30
    assert ext["hottest_date"] == "2020-07-01"
    assert ext["coldest_temp"] == -15
    assert ext["coldest_date"] == "2020-01-01"


def test_frost_days_per_year_counts_subzero_min():
    df = _make_df([
        ("2020-01-01", 2, -3, -1, 0),   # frost
        ("2020-01-02", 4, 0, 2, 0),     # not frost (0 is not < 0)
        ("2020-01-03", 1, -1, 0, 0),    # frost
        ("2021-01-01", 5, 1, 3, 0),     # not frost
    ])
    frost = analysis.frost_days_per_year(df)
    assert frost.loc[2020] == 2
    assert frost.loc[2021] == 0


def test_longest_rain_streak_finds_consecutive_rainy_days():
    df = _make_df([
        ("2020-01-01", 5, 0, 2, 0),     # dry
        ("2020-01-02", 5, 0, 2, 3),     # rain
        ("2020-01-03", 5, 0, 2, 1),     # rain
        ("2020-01-04", 5, 0, 2, 2),     # rain -> streak of 3
        ("2020-01-05", 5, 0, 2, 0),     # dry
    ])
    streak = analysis.longest_rain_streak(df)
    assert streak["length"] == 3
    assert streak["start_date"] == "2020-01-02"
    assert streak["end_date"] == "2020-01-04"
```

- [ ] **Step 2: Run to verify failure**

Run:
```
.venv\Scripts\pytest.exe tests/test_analysis.py -v
```
Expected: FAIL — new tests error on missing `temperature_extremes`.

- [ ] **Step 3: Implement**

Append to `src/analysis.py`:
```python
RAIN_THRESHOLD_MM = 1.0  # a day counts as "rainy" if precip > this


def temperature_extremes(df: pd.DataFrame) -> dict:
    """All-time hottest (temp_max) and coldest (temp_min) days."""
    hot = df.loc[df["temp_max"].idxmax()]
    cold = df.loc[df["temp_min"].idxmin()]
    return {
        "hottest_temp": float(hot["temp_max"]),
        "hottest_date": hot["date"].strftime("%Y-%m-%d"),
        "coldest_temp": float(cold["temp_min"]),
        "coldest_date": cold["date"].strftime("%Y-%m-%d"),
    }


def frost_days_per_year(df: pd.DataFrame) -> pd.Series:
    """Count of days with temp_min < 0 per year."""
    return df.assign(frost=df["temp_min"] < 0).groupby("year")["frost"].sum()


def longest_rain_streak(df: pd.DataFrame) -> dict:
    """Longest run of consecutive days with precip > RAIN_THRESHOLD_MM."""
    s = df.sort_values("date").reset_index(drop=True)
    is_rain = s["precip"] > RAIN_THRESHOLD_MM
    best_len = best_end = 0
    cur = 0
    for i, rain in enumerate(is_rain):
        cur = cur + 1 if rain else 0
        if cur > best_len:
            best_len, best_end = cur, i
    if best_len == 0:
        return {"length": 0, "start_date": None, "end_date": None}
    start_i = best_end - best_len + 1
    return {
        "length": int(best_len),
        "start_date": s.loc[start_i, "date"].strftime("%Y-%m-%d"),
        "end_date": s.loc[best_end, "date"].strftime("%Y-%m-%d"),
    }
```

- [ ] **Step 4: Run to verify pass**

Run:
```
.venv\Scripts\pytest.exe tests/test_analysis.py -v
```
Expected: PASS (6 passed).

- [ ] **Step 5: Commit**

```bash
git add src/analysis.py tests/test_analysis.py
git commit -m "feat: extreme-weather analysis with tests"
```

---

## Task 5: Analysis — rain probability & lifestyle

**Files:**
- Modify: `src/analysis.py`
- Test: `tests/test_analysis.py`

- [ ] **Step 1: Add failing tests**

Append to `tests/test_analysis.py`:
```python
def test_monthly_rain_probability_is_fraction_of_rainy_days():
    df = _make_df([
        ("2020-01-01", 5, 0, 2, 0),     # dry
        ("2020-01-02", 5, 0, 2, 5),     # rain
        ("2020-01-03", 5, 0, 2, 2),     # rain -> Jan = 2/3
        ("2020-07-01", 20, 12, 16, 0),  # dry -> Jul = 0/1
    ])
    prob = analysis.monthly_rain_probability(df)
    assert prob.loc[1] == pytest.approx(2 / 3)
    assert prob.loc[7] == pytest.approx(0.0)


def test_best_month_to_go_out_prefers_dry_and_warm():
    rows = []
    # July: dry and warm -> best
    for d in range(1, 11):
        rows.append((f"2020-07-{d:02d}", 22, 12, 17, 0))
    # November: wet and cool
    for d in range(1, 11):
        rows.append((f"2020-11-{d:02d}", 8, 3, 5, 6))
    df = _make_df(rows)
    best = analysis.best_month_to_go_out(df)
    assert best["month"] == 7
```

- [ ] **Step 2: Run to verify failure**

Run:
```
.venv\Scripts\pytest.exe tests/test_analysis.py -v
```
Expected: FAIL — missing `monthly_rain_probability`.

- [ ] **Step 3: Implement**

Append to `src/analysis.py`:
```python
import calendar


def monthly_rain_probability(df: pd.DataFrame) -> pd.Series:
    """Fraction of days per calendar month with precip > RAIN_THRESHOLD_MM."""
    rainy = df["precip"] > RAIN_THRESHOLD_MM
    return rainy.groupby(df["month"]).mean()


def best_month_to_go_out(df: pd.DataFrame) -> dict:
    """Pick the month that balances low rain probability and comfortable warmth.

    Score = (1 - rain_probability) plus a normalized warmth term; higher is better.
    """
    rain = monthly_rain_probability(df)
    warmth = monthly_climatology(df)["temp_mean"]
    warmth_norm = (warmth - warmth.min()) / (warmth.max() - warmth.min())
    score = (1 - rain) + warmth_norm
    month = int(score.idxmax())
    return {
        "month": month,
        "month_name": calendar.month_name[month],
        "rain_probability": float(rain.loc[month]),
        "avg_temp": float(warmth.loc[month]),
    }


def lifestyle_summary(df: pd.DataFrame) -> str:
    """One-line, human-readable summary of the nicest and rainiest months."""
    rain = monthly_rain_probability(df)
    best = best_month_to_go_out(df)
    rainiest = int(rain.idxmax())
    return (
        f"Gothenburg is nicest in {calendar.month_name[best['month']]} "
        f"(rain on {best['rain_probability'] * 100:.0f}% of days, "
        f"avg {best['avg_temp']:.1f}°C), and rainiest in "
        f"{calendar.month_name[rainiest]} "
        f"({rain.loc[rainiest] * 100:.0f}% of days)."
    )
```

- [ ] **Step 4: Run to verify pass**

Run:
```
.venv\Scripts\pytest.exe tests/test_analysis.py -v
```
Expected: PASS (8 passed).

- [ ] **Step 5: Commit**

```bash
git add src/analysis.py tests/test_analysis.py
git commit -m "feat: rain-probability & lifestyle analysis with tests"
```

---

## Task 6: Charts (matplotlib)

**Files:**
- Create: `src/charts.py`

Charts are verified by a smoke run (figures are created without error), not unit-tested.

- [ ] **Step 1: Write `src/charts.py`**

```python
"""Matplotlib chart builders. Each returns a matplotlib Figure."""
from __future__ import annotations

import calendar

import matplotlib

matplotlib.use("Agg")  # non-interactive backend; safe for report + Streamlit
import matplotlib.pyplot as plt

from . import analysis

MONTH_LABELS = [calendar.month_abbr[m] for m in range(1, 13)]


def monthly_temperature_chart(df):
    """Monthly mean temperature line with min/max range shading."""
    clim = analysis.monthly_climatology(df).reindex(range(1, 13))
    fig, ax = plt.subplots(figsize=(7, 4))
    ax.plot(MONTH_LABELS, clim["temp_mean"], marker="o", color="#d6604d", label="Mean")
    ax.fill_between(MONTH_LABELS, clim["temp_min"], clim["temp_max"],
                    color="#f4a582", alpha=0.3, label="Min–Max range")
    ax.set_title("Gothenburg monthly temperature")
    ax.set_ylabel("°C")
    ax.legend()
    fig.tight_layout()
    return fig


def monthly_rain_chart(df):
    """Monthly rain-probability bar chart."""
    prob = analysis.monthly_rain_probability(df).reindex(range(1, 13)) * 100
    fig, ax = plt.subplots(figsize=(7, 4))
    ax.bar(MONTH_LABELS, prob, color="#4393c3")
    ax.set_title("How often does it rain in Gothenburg?")
    ax.set_ylabel("% of days with rain")
    fig.tight_layout()
    return fig


def warming_trend_chart(df):
    """Annual mean temperature with a linear trend line."""
    import numpy as np

    annual = analysis.annual_mean_temperature(df)
    fig, ax = plt.subplots(figsize=(7, 4))
    ax.plot(annual.index, annual.values, marker="o", linewidth=1,
            color="#999999", label="Annual mean")
    if len(annual) >= 2:
        coeffs = np.polyfit(annual.index.to_numpy(dtype=float), annual.to_numpy(), 1)
        ax.plot(annual.index, np.polyval(coeffs, annual.index.to_numpy(dtype=float)),
                color="#d6604d", linewidth=2, label="Trend")
    ax.set_title("Is Gothenburg getting warmer?")
    ax.set_ylabel("Annual mean °C")
    ax.legend()
    fig.tight_layout()
    return fig
```

- [ ] **Step 2: Smoke-test the charts**

Run:
```
.venv\Scripts\python.exe -c "from src.weather_data import load_weather; from src import charts; df=load_weather(); [f.savefig('data/_smoke_'+n+'.png') for n,f in [('temp',charts.monthly_temperature_chart(df)),('rain',charts.monthly_rain_chart(df)),('warm',charts.warming_trend_chart(df))]]; print('charts OK')"
```
Expected: prints "charts OK"; three `data/_smoke_*.png` files created. Delete them afterward: `rm data/_smoke_*.png`.

- [ ] **Step 3: Commit**

```bash
git add src/charts.py
git commit -m "feat: matplotlib chart builders"
```

---

## Task 7: Static one-page HTML report

**Files:**
- Create: `src/report.py`, `generate_report.py`

- [ ] **Step 1: Write `src/report.py`**

```python
"""Build a one-page HTML report string from the weather DataFrame."""
from __future__ import annotations

import base64
import io

from . import analysis, charts


def _fig_to_base64(fig) -> str:
    """Render a matplotlib figure to an inline base64 PNG data URI."""
    buf = io.BytesIO()
    fig.savefig(buf, format="png", dpi=110)
    buf.seek(0)
    encoded = base64.b64encode(buf.read()).decode("ascii")
    return f"data:image/png;base64,{encoded}"


def build_report_html(df) -> str:
    """Return a self-contained HTML page with charts + insight text."""
    ext = analysis.temperature_extremes(df)
    warming = analysis.warming_comparison(df)
    trend = analysis.warming_trend_per_decade(df)
    streak = analysis.longest_rain_streak(df)
    summary = analysis.lifestyle_summary(df)

    temp_img = _fig_to_base64(charts.monthly_temperature_chart(df))
    rain_img = _fig_to_base64(charts.monthly_rain_chart(df))
    warm_img = _fig_to_base64(charts.warming_trend_chart(df))

    start = df["date"].min().strftime("%Y-%m-%d")
    end = df["date"].max().strftime("%Y-%m-%d")

    return f"""<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Gothenburg Weather Insights</title>
<style>
  body {{ font-family: system-ui, sans-serif; max-width: 900px; margin: 2rem auto;
          padding: 0 1rem; color: #222; }}
  h1 {{ margin-bottom: 0; }}
  .sub {{ color: #666; margin-top: .25rem; }}
  .summary {{ background: #eef6fb; border-left: 4px solid #4393c3;
              padding: .75rem 1rem; margin: 1.5rem 0; font-size: 1.1rem; }}
  .cards {{ display: flex; gap: 1rem; flex-wrap: wrap; margin: 1rem 0; }}
  .card {{ flex: 1 1 200px; background: #f7f7f7; border-radius: 8px;
           padding: 1rem; }}
  .card .num {{ font-size: 1.6rem; font-weight: 700; color: #d6604d; }}
  img {{ width: 100%; margin: 1rem 0; }}
</style>
</head>
<body>
  <h1>Gothenburg Weather Insights</h1>
  <p class="sub">Open-Meteo daily archive &middot; {start} to {end}</p>

  <div class="summary">{summary}</div>

  <div class="cards">
    <div class="card"><div class="num">{ext['hottest_temp']:.1f}°C</div>
      Hottest day<br><small>{ext['hottest_date']}</small></div>
    <div class="card"><div class="num">{ext['coldest_temp']:.1f}°C</div>
      Coldest day<br><small>{ext['coldest_date']}</small></div>
    <div class="card"><div class="num">{streak['length']} days</div>
      Longest rainy streak<br><small>{streak['start_date']} → {streak['end_date']}</small></div>
    <div class="card"><div class="num">+{trend:.2f}°C</div>
      Warming per decade<br><small>{warming['period1_label']} vs {warming['period2_label']}:
      +{warming['difference']:.2f}°C</small></div>
  </div>

  <img src="{temp_img}" alt="Monthly temperature">
  <img src="{rain_img}" alt="Monthly rain probability">
  <img src="{warm_img}" alt="Warming trend">
</body>
</html>"""
```

- [ ] **Step 2: Write `generate_report.py`**

```python
"""CLI entry point: ensure data is cached, then write report.html."""
from pathlib import Path

from src.report import build_report_html
from src.weather_data import load_weather


def main() -> None:
    df = load_weather()
    html = build_report_html(df)
    out = Path("report.html")
    out.write_text(html, encoding="utf-8")
    print(f"Wrote {out.resolve()} ({len(html)} bytes)")


if __name__ == "__main__":
    main()
```

- [ ] **Step 3: Generate the report**

Run:
```
.venv\Scripts\python.exe generate_report.py
```
Expected: prints "Wrote .../report.html"; open it in a browser and confirm the summary box, four cards, and three charts render.

- [ ] **Step 4: Commit**

```bash
git add src/report.py generate_report.py
git commit -m "feat: static one-page HTML report"
```

---

## Task 8: Streamlit app

**Files:**
- Create: `app.py`

- [ ] **Step 1: Write `app.py`**

```python
"""Interactive Streamlit app for Gothenburg weather insights."""
import streamlit as st

from src import analysis, charts
from src.weather_data import load_weather

st.set_page_config(page_title="Gothenburg Weather Insights", page_icon="\U0001f326️",
                   layout="wide")


@st.cache_data
def get_data():
    return load_weather()


df = get_data()

st.title("\U0001f326️ Gothenburg Weather Insights")
st.caption(f"Open-Meteo daily archive · "
           f"{df['date'].min().date()} to {df['date'].max().date()}")

# Sidebar: filter by year range.
years = sorted(df["year"].unique())
lo, hi = st.sidebar.select_slider("Year range", options=years,
                                  value=(years[0], years[-1]))
view = df[(df["year"] >= lo) & (df["year"] <= hi)]

st.info(analysis.lifestyle_summary(view))

# Metric cards.
ext = analysis.temperature_extremes(view)
trend = analysis.warming_trend_per_decade(view)
c1, c2, c3, c4 = st.columns(4)
c1.metric("Hottest day", f"{ext['hottest_temp']:.1f}°C", ext["hottest_date"])
c2.metric("Coldest day", f"{ext['coldest_temp']:.1f}°C", ext["coldest_date"])
c3.metric("Longest rainy streak", f"{analysis.longest_rain_streak(view)['length']} days")
c4.metric("Warming / decade", f"+{trend:.2f}°C")

# Charts in tabs.
t1, t2, t3 = st.tabs(["Temperature", "Rain", "Warming trend"])
with t1:
    st.pyplot(charts.monthly_temperature_chart(view))
with t2:
    st.pyplot(charts.monthly_rain_chart(view))
with t3:
    st.pyplot(charts.warming_trend_chart(view))
```

- [ ] **Step 2: Run the app**

Run:
```
.venv\Scripts\streamlit.exe run app.py
```
Expected: browser opens at http://localhost:8501; sidebar year slider filters the data; cards and three chart tabs render. Stop with Ctrl+C.

- [ ] **Step 3: Commit**

```bash
git add app.py
git commit -m "feat: Streamlit interactive app"
```

---

## Task 9: README + final verification

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write `README.md`**

```markdown
# Gothenburg Weather Insights

A small Python data-analysis project for the CS4Everyone "Build with Python" hackathon.
It fetches 30+ years of Gothenburg daily weather from the free Open-Meteo archive,
analyzes it with pandas, and presents insights as both a static HTML report and an
interactive Streamlit web app.

## What it answers
- **Seasons & trends:** monthly temperature climatology; is Gothenburg getting warmer?
- **Extremes:** hottest/coldest days, frost days, longest rainy streak.
- **Rain & lifestyle:** monthly rain probability and the best month to go out.

## How Python is used
- `requests` to fetch the Open-Meteo archive API; cached to CSV for reproducible demos.
- `pandas` / `numpy` for all analysis (grouping, trends, probabilities).
- `matplotlib` for charts.
- `streamlit` for the interactive app.
- `pytest` unit tests for the analysis logic (TDD).

## Architecture
Analysis is decoupled from presentation: pure functions in `src/analysis.py` take a
DataFrame and return numbers/tables; the report and the app both call them.

## Run it
```bash
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt

# Static report -> report.html
.venv\Scripts\python.exe generate_report.py

# Interactive app
.venv\Scripts\streamlit.exe run app.py

# Tests
.venv\Scripts\pytest.exe -v
```

## Data source
[Open-Meteo Historical Weather API](https://open-meteo.com/) (free, no key required).
```

- [ ] **Step 2: Run the full test suite**

Run:
```
.venv\Scripts\pytest.exe -v
```
Expected: all tests pass (8 passed).

- [ ] **Step 3: Final commit**

```bash
git add README.md
git commit -m "docs: README with run instructions and submission notes"
```

---

## Self-Review Notes

- **Spec coverage:** data source/caching (Task 2), seasonal & trends (Task 3), extremes
  (Task 4), rain/lifestyle (Task 5), charts (Task 6), static report (Task 7), Streamlit
  (Task 8), tests (Tasks 3-5), README/submission mapping (Task 9). All spec sections covered.
- **Type consistency:** column names (`temp_max`, `temp_min`, `temp_mean`, `precip`,
  `precip_hours`, `year`, `month`) are consistent across data pipeline, analysis, charts,
  report, and app. `RAIN_THRESHOLD_MM` is defined once in `analysis.py` and reused.
- **No placeholders:** every code step contains complete, runnable code.
```
