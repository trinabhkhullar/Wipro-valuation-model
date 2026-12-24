# Wipro Limited (NSE: WIPRO | BSE: 507685) — Financial Modelling & Valuation Analysis

Institutional 16-sheet corporate valuation workbook and 19-page equity research report for **Wipro Limited**, built from audited IFRS filings and NSE market data.

- **Valuation Date:** 30-Sep-2026
- **Market Data Date:** 27-Nov-2026 (CMP: INR 192.10 | 52W Range: INR 159.35 – 269.00)
- **Author:** Trinabh Khullar ([LinkedIn](https://www.linkedin.com/in/trinabh-khullar))

---

## Valuation Summary

| Methodology | Valuation Range (INR/sh) | Midpoint / Base (INR/sh) | Implied vs. CMP (INR 192.10) |
| :--- | :---: | :---: | :---: |
| **DCF — Base Case (Primary)** | **173.8 – 194.5** | **183.47** | **(4.49%)** |
| DCF — Bear Case | 147.6 – 163.3 | 155.0 | (19.3%) |
| DCF — Bull Case | 208.1 – 235.8 | 221.0 | +15.0% |
| DCF — Exit Multiple Cross-Check (13.12x) | — | 253.8 | +32.1% |
| Trading Comps — EV / EBITDA (LTM Sep-26) | 242.7 – 284.7 | 268.9 (Median) | +40.0% |
| Trading Comps — P / E (LTM Sep-26) | 236.0 – 322.9 | 282.9 (Median) | +47.3% |
| 52-Week High / Low | 159.4 – 269.0 | 214.2 | +11.5% |

**Core Verdict:** Wipro screens fairly valued on intrinsic cash flows (**Base DCF: INR 183.47/sh** at **12.58% WACC** and **5.00% terminal growth**). Trading multiples imply higher values against Tier-1 peers (TCS, Infosys, HCL Tech, LTIMindtree, Tech Mahindra), but capturing that re-rating requires sustained revenue acceleration and margin convergence.

---

## Repository Contents

- **`Wipro_Valuation_Model.xlsx`** — Fully dynamic 16-sheet audited Excel workbook with zero formula errors, zero circularity, live Bear/Base/Bull case switcher, passing balance-sheet checks (`TRUE` across all historical and forecast periods), and exact `0.00` 3-statement-to-DCF FCFF tie-outs.
- **`Wipro_Valuation_Report.pdf`** — Print-ready 19-page valuation report reconciled 100% to the Excel model.

---

## Workbook Architecture (16 Sheets)

1. **Cover** — Report metadata and attribution
2. **Historical FS** — 10-year standardized IFRS Income Statement, Balance Sheet, and Cash Flow Statement (FY17–FY26 + LTM Sep-26)
3. **3-Statement Forecast** — Integrated FY26A–FY31E projection on an opening-balance basis (Diluted EPS: INR 12.58 to INR 18.60)
4. **Forecasting** — Revenue, EBITDA, and 3-statement Diluted EPS trajectory
5. **Ratio Analysis** — 10-year profitability, efficiency, cash conversion (FY26 CFO/EBITDA: 83.83%; FCF Margin: 14.44%), and working capital metrics
6. **Common Size** — Vertical IS (% revenue) and BS (% assets, isolating Goodwill from Fixed/ROU/Intangibles)
7. **WACC** — Bottom-up peer beta (0.86 re-levered), CAPM Ke (13.37%), post-tax Kd (5.84%), and WACC (12.58%)
8. **Beta Regression** — 2-year weekly OLS regression vs. Nifty 50 (102 return pairs; Raw Beta: 0.6907, R²: 0.1253)
9. **Intrinsic Growth** — ROIC (4Y Avg: 21.59%; Tangible ex-Goodwill: 63.32%) and Reinvestment Rate analysis
10. **DCF** — Mid-year stub-period FCFF valuation, WACC × g sensitivity, 3-case scenarios, and Exit Multiple cross-check
11. **Comps** — Consolidated LTM Sep-26 Indian IT Services peer benchmarking
12. **Football Field** — Consolidated intrinsic and relative valuation range comparison
13. **VaR Historical** — 1-week Historical Value at Risk (90% / 95% / 99% / 99.5% confidence)
14. **VaR Simulation** — 5,000-trial Monte Carlo simulation and 12-bin return distribution
15. **DuPont Analysis** — 7-year ROE and ROA decomposition (FY20–FY26) and Sep-26 quarter highlights
16. **Altman Z Score** — 5-year credit stability assessment (FY26 Z-Score: 4.30 — Strong)

---

*Disclaimer: This model and report were prepared strictly for educational and portfolio demonstration purposes and do not constitute investment advice.*
