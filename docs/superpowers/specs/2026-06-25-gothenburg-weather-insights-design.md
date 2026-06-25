# Gothenburg Weather Insights — Design Spec

**Date:** 2026-06-25
**Context:** "Build with Python" hackathon (CS4Everyone), beginner-friendly online hackathon.
**Author Python level:** Medium (compact, professional code; comments on key logic).

## 1. Purpose

A small but complete **data analysis project** on Gothenburg weather: fetch a public
dataset, analyze it with pandas, visualize with matplotlib, and present insights two ways —
a static one-page HTML report and an interactive Streamlit web app. The project is judged on
creativity, Python usage, functionality, demo, and learning effort.

## 2. Data Source & Scope

- **Source:** Open-Meteo Archive API (historical archive, free, no registration).
- **Location:** Gothenburg, Sweden — lat `57.71`, lon `11.97`.
- **Variables (daily):** temperature max / min / mean, precipitation sum, precipitation hours.
- **Time span:** 1991 – present. End date is set dynamically to the run date; the Open-Meteo
  archive lags ~5 days, so it returns data up to the most recent available day. A long span
  is required for the warming comparison and for stable monthly probability statistics.
  - Annual trend / warming aggregates use **complete calendar years only** (1991–2025) to
    avoid the partial current year (2026) skewing yearly means.
  - Monthly climatology, rain probability, and extreme-value scans use **all available days**,
    including the partial current year.
- **Caching (Approach A):** First run fetches from the API and writes a snapshot to
  `data/gothenburg_weather.csv`. All later runs (analysis, report, Streamlit) read the CSV.
  Rationale: demo stability > real-time freshness; a complete fetch→clean→store pipeline is a
  strong demonstration of Python skill, and the snapshot can be included in the submission.

## 3. Project Structure

```
dataAnalysis/
├── data/                      # cached CSV snapshot
├── src/
│   ├── weather_data.py        # fetch + cache (data pipeline)
│   ├── analysis.py            # pure functions: compute all insights (core, unit-testable)
│   ├── charts.py              # matplotlib chart functions
│   └── report.py              # generate one-page HTML report
├── tests/
│   └── test_analysis.py       # unit tests for analysis functions
├── app.py                     # Streamlit interactive web app
├── generate_report.py         # CLI: run once to produce the static report
├── requirements.txt
└── README.md
```

**Key architectural point:** `analysis.py` is pure logic (DataFrame in → numbers / small
tables out). Both the report and the web app call it. Analysis and presentation are
decoupled — an engineering highlight to mention in the submission.

## 4. The Three Insights (how they are computed)

### A. Seasonal & Trends
- **Monthly climatology:** average temperature per calendar month, aggregated over 30 years.
- **Warming comparison:** mean annual temperature for two equal-length windows
  `1991–2008` vs `2009–2025` (complete years only), plus an annual-mean-temperature trend
  line (linear fit slope → "warming of X °C per decade").

### B. Extreme Weather Statistics
- All-time highest / lowest temperature with dates.
- Frost days (min temp < 0 °C) per year.
- Longest consecutive rainy-day streak.
- Simple heatwave detection (≥ 3 consecutive days above a max-temp threshold).

### C. Rain Probability / Lifestyle Insights
- Monthly **rain probability** = days with precipitation ÷ total days in that month.
- "Best month to go out" (lowest rain probability + comfortable temperature).
- A one-line lifestyle summary, e.g. "Gothenburg is nicest in July, rainiest in November."

## 5. Charts (matplotlib)

1. Monthly average temperature curve (with min/max range shading).
2. Monthly rain-probability bar chart.
3. Annual mean temperature + trend line (warming visualization).
4. Extreme statistics presented as number cards / a small table.

## 6. Two Deliverables

- **Static report:** `generate_report.py` runs the pipeline and outputs `report.html` — a
  single page with the 3 charts + insight text. Used for the required screenshot.
- **Streamlit app** (`app.py`): sidebar selects time range / month; main area shows the same
  charts and auto-generated insight text. Used for the demo video.

## 7. Testing

Unit tests for the core functions in `analysis.py` using small hand-made DataFrames to verify
probability, extreme-value, and trend calculations. Lets the submission state "I used TDD to
ensure the analysis logic is correct."

## 8. Out of Scope (YAGNI)

- No live/real-time data refresh in the demo (snapshot only).
- No multi-city comparison.
- No database; CSV is sufficient.
- No deployment/hosting requirement (runs locally; link via GitHub).

## 9. Submission Mapping (Devpost checklist)

- Title, short description, explanation → from this project.
- Python usage → data pipeline (requests/pandas), analysis (pandas/numpy), viz
  (matplotlib), app (Streamlit), tests.
- Screenshot → `report.html` and/or Streamlit app.
- Code link → GitHub.
- Demo video (1–3 min) → screen-record the Streamlit app.
- Challenges / learnings → API data fetching & caching, decoupling analysis from
  presentation, computing trends/probabilities correctly (validated with tests).
```
