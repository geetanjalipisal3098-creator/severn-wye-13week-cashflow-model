# Severn & Wye Trading Ltd — 13-Week Cash Flow & Working Capital Optimization Model

A UK treasury and commercial finance portfolio project modeling a rolling 13-week direct cash flow forecast (Q3 2026: Week 1 commencing 2026-07-06 to Week 13 commencing 2026-09-28) and working capital optimization plan under UK HMRC VAT/PAYE cycles and FRS 102 inventory accounting.

## Project Overview

This repository contains a macro-free, dynamic 13-week direct cash flow and working capital model for Severn & Wye Trading Ltd (a UK omnichannel homeware importer and distributor), accompanied by a 1-page Treasury & Liquidity Memorandum and raw weekly trading/ledger schedules.

The model is designed to answer three treasury and commercial questions:
1. When and why does Severn & Wye breach its £25,000 board minimum cash buffer despite £1,238,800 in Q3 revenue?
2. How much of the £75,000 committed overdraft facility is drawn at the mid-quarter liquidity trough?
3. Which combination of working capital levers eliminates the overdraft draw and restores the £25,000 cash buffer across all 13 weeks?

## Key Financial Findings (Q3 2026: 13-Week Forecast)

| Scenario | Wk 13 Closing Cash | Min Cash Trough | Trough Week | Peak Overdraft | OD Interest Saved |
| :--- | ---: | ---: | :---: | ---: | ---: |
| Baseline (Status Quo) | £207,700 | -£48,930 | Week 7 | £48,930 | £0 |
| Lever 1: B2B Lag 7→5 Wks + Open AR -1 Wk | £332,800 | £6,500 | Week 5 | £0 | £100 |
| Lever 2: 15% Seasonal PO Trim (Wks 3–8) | £258,271 | -£37,734 | Week 7 | £37,734 | £21 |
| Lever 3: Extend Supplier PO Lag 4→6 Wks | £277,800 | £20,500 | Week 5 | £0 | £100 |
| **Combined Plan (L1+L2+L3+CapEx Wk 6→11)** | **£447,650** | **£28,800** | **Week 4** | **£0** | **£100** |

- **Mid-Quarter Cash Crunch:** Despite £68,000 opening cash and £1,238,800 in Q3 sales (£452,300 DTC online + £786,500 B2B wholesale), closing cash breaches the £25,000 board minimum buffer across Weeks 5–8 (-£1,500 in Week 5) and troughs at -£48,930 in Week 7 (65.2% of the £75,000 overdraft limit).
- **Root Causes:** A £34,500 quarterly HMRC VAT payment and £22,000 Week 1 PO settlement hit in Week 5 (£71,800 total outflows), followed by £18,000 warehouse racking CapEx in Week 6, peak Q4 inventory POs across Weeks 3–8 (£288,000 total), and a 7-week (49-day) B2B collection lag (£159,000 of the £249,000 opening AR ledger sits in Weeks 8–9).
- **Working Capital Recovery:** No single lever clears the £25,000 buffer alone. The Combined Plan lifts the minimum cash trough by +£77,730 (to +£28,800 in Week 4), eliminates all overdraft borrowing, improves the Cash Conversion Cycle by 25.5 days (26.6d to 1.1d), and increases Week 13 closing cash by +£239,950 to £447,650.

## Model Snapshots

### 1. Executive Treasury & Liquidity Summary
![Executive Treasury and Liquidity Summary](images/01_executive_summary.png)

### 2. 13-Week Direct Cash Flow Model
![13-Week Direct Cash Flow Model](images/02_13week_cash_model.png)

### 3. Working Capital Levers & Scenario Comparison
![Working Capital Levers and Scenario Comparison](images/03_working_capital_levers.png)

## Modeling Standards and Workbook Architecture

The master workbook (`02_Final_Portfolio_Deliverables/Severn_Wye_13Week_Cash_and_WC_Model_FINAL.xlsx`) is macro-free and built with dynamic lag formulas and scenario toggles:
- **Color Coding:** Blue font for hardcoded inputs, black font for same-sheet formulas, and green font for cross-sheet links.
- **Tabs Included:**
  - `Executive_Summary`: Baseline vs. Combined Plan KPI comparison, weekly cash trajectory, and liquidity buffer checks.
  - `13_Week_Cash_Model`: Direct weekly cash receipts, supplier/VAT/PAYE/payroll/CapEx outflows, overdraft sweep, and interest calculation.
  - `Working_Capital_Levers`: Individual and combined scenario modeling (B2B AR acceleration, seasonal PO trim, supplier AP extension, CapEx deferral) plus FRS 102 landed-cost inventory and CCC tracking.
  - `Treasury_&_WC_Assumptions`, `13_Week_Trading_Schedule`, and `Opening_AR_&_AP_Ledgers`: Read-only input schedules.

## Repository Structure

```text
02_Final_Portfolio_Deliverables/
  Severn_Wye_13Week_Cash_and_WC_Model_FINAL.xlsx
  Severn_Wye_Treasury_Liquidity_Memo.pdf
Raw Data/
  Severn_Wye_13_Week_Cash_Flow_Dataset.csv
  Severn_Wye_13_Week_Cash_Flow_Dataset.xlsx
images/
  01_executive_summary.png
  02_13week_cash_model.png
  03_working_capital_levers.png
00_Severn_Wye_Project_Capsule_03_README_and_Pipeline.docx
.gitignore
README.md
```

## Sources & Standards

- UK HMRC Quarterly VAT & PAYE/NIC payment cycles, FRS 102 landed-cost inventory accounting, and FAST financial modeling discipline.
