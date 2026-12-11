# Data Sources & Methodology

| Model component | Source | Coverage | Notes |
|---|---|---|---|
| Historical income statement, balance sheet, cash flows | NVIDIA SEC Form 10-K filings; Compustat Fundamentals | Fiscal years ended Jan 2022 – Jan 2026 | USD millions. Integrated three-statement baseline with segment and geographic revenue splits. |
| Industry ratio benchmarks | S&P Capital IQ semiconductor peer group | FY2025 trailing | Benchmarks for profitability, liquidity, leverage and efficiency. |
| Monthly equity and market returns | CRSP Monthly Stock File (PERMCO 16382); S&P 500 total return | Jan 2006 – Dec 2025 (241 months) | Main 60-month estimation window (2021–2025) plus the full-sample window. **Raw series removed from the public workbook to comply with the license.** |
| Descriptive return statistics and box plots | MegaStat add-in | 241 monthly observations | Mean, median, quartiles, IQR and outlier bounds. |
| Risk-free rate and equity risk premium | U.S. Treasury 10-year CMT; NYU Stern (Damodaran) | Annual | CAPM cost of equity: Ke = Rf + β × ERP. Market-value weights for WACC. |
| Five-year operating forecast | Bottom-up driver model (Forcasting tab) | FY2027E – FY2031E | Revenue growth, gross margin, operating expense intensity, working-capital days (DSO/DIO/DPO), capital expenditure. |
| DCF valuation and sensitivity | Unlevered FCFF with a Gordon growth terminal value | FY2027E – FY2031E plus terminal value | WACC 11.85%, terminal g 4.00%, 24,804M diluted shares. 5×5 data table across WACC and g. |
| Scenario analysis | Excel Scenario Manager with INDEX/MATCH dashboard control | Base, bull, bear | Compares an AI-acceleration (bull) case with a capex-slowdown (bear) case. |
