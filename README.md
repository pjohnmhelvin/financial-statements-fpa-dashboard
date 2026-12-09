# Automated Monthly Financial Statements & FP&A Dashboard (Excel + Claude)

A reusable Excel workbook that produces a monthly financial statements pack — income statement, balance sheet, cash flow, metrics, dashboard and commentary — from a single trial-balance input tab. Built with a custom Claude Cowork plugin with FP&A finance skills, as part of the Claude Masterclass.

> **Sample data:** the workbook uses a dataset for a fictional company (FY2024–FY2025), plus a January 2026 test month.

## Features
- Statements rebuild for any month picked on the Settings tab, with prior-month, same-month-prior-year and YTD comparisons
- One input tab: add each new month as a new column; an account-mapping table routes new accounts to the right line
- Indirect cash flow with reconciliation to balance-sheet cash
- Dashboard: KPI tiles, statement movement table, 13-month trend charts, driver charts
- Interactive tab: pivot tables with slicers (year, quarter, month, section)
- Metrics: margins, current/quick ratio, DSO/DPO, working capital, burn/runway, utilization, realization, bill rate, revenue per FTE
- Auto-ranked commentary on material movements (>10% or >$10k) with space for your own notes
- Live data checks: balance sheet balances, cash flow reconciles, unmapped accounts, missing months, unusual signs, outliers
- Instructions tab and cell comments for every input field

## Files
- `Financial Statements - Workbook.xlsx` — the workbook
- `2026-12-09_trial-balance_2026-01_SAMPLE_v2.xlsx` — sample January 2026 month to practise adding data
- `screenshots/` — one image per tab

## How to add a month
1. **Input_Actuals:** type the first day of the month in row 4 of the next empty column (e.g. 1/1/2026), paste the amounts below
2. **Mapping:** add any account flagged UNMAPPED
3. **Input_KPIs:** enter FTE, hours and bill rate in the same column
4. **Settings:** pick the year and month
5. **Data ▸ Refresh All** for the pivots; check the Summary data checks

## Screenshots

### Dashboard
![Dashboard](screenshots/03%20-%20Dashboard.png)

### Income Statement
![Income Statement](screenshots/06%20-%20Income%20Statement.png)

### Balance Sheet
![Balance Sheet](screenshots/07%20-%20Balance%20Sheet.png)

### Cash Flow
![Cash Flow](screenshots/08%20-%20Cash%20Flow.png)

### Input Actuals
![Input Actuals](screenshots/12%20-%20Input%20Actuals.png)

## Built with
Microsoft Excel · Claude (Cowork, custom plugin & skills)

No macros — formulas, Excel tables and pivot tables only.
