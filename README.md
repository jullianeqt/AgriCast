# AgriCast

**Would a rice price model trained before the September 2025 import ban have seen the 2026 price rise coming?**

AgriCast trains on Philippine rice prices up to August 2025, forecasts September 2025 to December 2026, and measures how far off it was in pesos per kilo. It covers the national price and each region.

> **Status:** just started. The folders and sample data are in place. The data scripts, models and website are not built yet.

## Contents

- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Sample data](#sample-data)
- [Tech stack](#tech-stack)
- [Limits](#limits)

## How it works

1. **Collect** national and regional prices of regular-milled rice from the Philippine Statistics Authority (PSA).
2. **Train** simple forecasting models on prices up to August 2025 only.
3. **Forecast** the 16 months from September 2025 to December 2026.
4. **Compare** the forecasts with the actual prices, nationally and by region.
5. **Explain** what the models missed and what helped.

## Project structure

```text
AgriCast/
├── .github/          Code owners
├── data/
│   ├── raw/          PSA download, never edited
│   └── processed/    monthly.csv, the clean table
├── docs/             Project plan
├── site/             Next.js website
│   └── public/
│       ├── brand/    Logo and app icon
│       └── data/     JSON files the website reads
├── src/              Cleaning, models, scoring and JSON export
├── summary/          One-page PDF
└── tests/            Cutoff and data checks
```

## Getting started

1. Download the [PSA cereals retail price table](https://openstat.psa.gov.ph/PXWeb/pxweb/en/DB/DB__2M__2018NEW/0042M4ARN01.px/) into `data/raw/` and note the download date.
2. Follow the checklist in the [project plan](docs/PLAN.md).
3. Add GitHub usernames to `.github/CODEOWNERS`.

## Sample data

The prices, forecasts and scores in `site/public/data/` are **invented**. They let the website be built before the models are ready. The regions in them, "Sample Region A" and "Sample Region B", are placeholders for the real PSA region names.

| File | Contents | Real or sample |
| --- | --- | --- |
| `prices.json` | Monthly prices | Sample |
| `forecasts.json` | Model predictions and ranges | Sample |
| `metrics.json` | Forecast errors | Sample |
| `events.json` | Policy and market events | Real, sources still to be confirmed |
| `meta.json` | Cutoff date, data source and sample flag | Settings |

While `"sample"` is `true` in `meta.json`, the site should show a "Sample data" label. The planned `src/export.py` script will replace the sample files and set it to `false`.

## Tech stack

This is the planned stack:

| Part | Tools |
| --- | --- |
| Data and models | Python, pandas, statsmodels |
| Website | Next.js, Tailwind CSS, Recharts |
| Hosting | Vercel |

## Limits

This project measures forecast error. It does not show what caused prices to rise, because fuel costs, tariffs and import rules also changed during this period.
