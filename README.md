# NVIDIA Corporation — Financial Modeling & Equity Valuation

An integrated financial model and equity valuation of NVIDIA Corporation (NASDAQ: NVDA), built for FIN 6450 Financial Modeling in the MSc Finance program at Western Michigan University's Haworth College of Business (November 2026).

![Executive summary](images/executive_summary.png)

## Project overview

The model brings together five years of historical financial statements (fiscal years ended January 2022 through January 2026), a five-year driver-based forecast (FY2027E–FY2031E), industry benchmarking, a CRSP market-risk regression and a discounted cash flow valuation. All of these feed one executive dashboard, and Excel's Scenario Manager switches the whole model between base, bull and bear cases.

## Analytical framework

- Integrated three-statement model (income statement, balance sheet, cash flow)
- Common-size and historical trend analysis
- Financial ratio analysis benchmarked against semiconductor-industry ratios
- Extended DuPont decomposition
- CAPM cost of equity and weighted average cost of capital (WACC)
- Economic Value Added (EVA) and Altman Z-Score
- Market-risk regression on CRSP monthly returns (beta, alpha, R², volatility)
- Five-year pro forma forecast
- Unlevered FCFF discounted cash flow valuation
- Two-way sensitivity table and Scenario Manager (base / bull / bear)
- Valuation of NVIDIA's senior notes
- Executive financial dashboard

## Key results (base case)

| Metric | Value |
|---|---|
| Intrinsic value per share (DCF) | **$223.74** |
| Market-price reference used in the model | $165.05 |
| Implied upside | 35.6% |
| WACC | 11.85% |
| Terminal growth rate | 4.00% |
| Revenue CAGR, FYE Jan 2022 – FYE Jan 2026 | 68.3% |
| Market beta (60-month, 2021–2025) | 2.32 |

| Scenario | Intrinsic value per share |
|---|---|
| Bear (CapEx slowdown) | $149.14 |
| Base | $223.74 |
| Bull (AI acceleration) | $308.72 |

The base case points to potential undervaluation. That result depends on AI infrastructure demand, margins and long-run growth holding up, and it is highly sensitive to the discount rate and terminal growth assumptions.

![DCF valuation](images/dcf_valuation.png)
![Scenarios and sensitivity](images/scenarios_sensitivity.png)
![Market risk](images/market_risk.png)

## Repository contents

| File | Description |
|---|---|
| `NVIDIA_Financial_Model.xlsx` | Integrated financial model (14 tabs, see the Overview_Guide tab) |
| `NVIDIA_Valuation_Report.pdf` | Written executive summary report |
| `NVIDIA_Presentation.pdf` | 10-slide executive presentation |
| `images/` | Slides from the presentation |
| `data_sources.md` | Data sources and methodology |

## Tools and data

Microsoft Excel (Scenario Manager, Data Tables, MegaStat), SEC EDGAR (Form 10-K), WRDS (CRSP, Compustat), S&P Capital IQ, U.S. Treasury 10-year rates, and NYU Stern (Damodaran) equity risk premium data.

**Data note:** to comply with the WRDS/CRSP license, the raw CRSP monthly return series has been removed from the public copy of the workbook. The regression outputs are kept as values.

## Disclaimer

This is an academic project. Valuation estimates reflect the model's assumptions and a historical market-price reference. They are not investment advice.

## Author

**Amos Otoo**, MSc Finance, Western Michigan University
[LinkedIn](https://www.linkedin.com/in/amos-otoo-317ba2191/) · [Portfolio](https://amosotoo60.github.io/portfolio/)
