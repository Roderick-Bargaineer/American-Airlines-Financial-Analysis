# American Airlines Group — Financial Performance, Forecasting & Risk Analysis

**Roderick Bargaineer | B.S. Mathematics**  
**Tools:** Excel, Tableau  
**Historical analysis:** Q1 2023–Q3 2026 | **Illustrative forecast:** Q4 2026–FY 2027

## Business question

Why can airline revenue growth fail to translate into higher operating profitability, and how sensitive is projected performance to fuel prices and other operating assumptions?

## Executive dashboard

![Tableau financial overview](tableau_dashboard.png)

## Key findings from the saved workbook

| Q3 2026 metric | Model result |
|---|---:|
| Operating revenue | $16.335B |
| YoY revenue growth | 19.31% |
| YoY operating expense growth | 19.79% |
| Operating income | $115M |
| YoY operating income change | -23.84% |
| Operating margin | 0.70% |

The model indicates that operating costs grew faster than revenue, compressing operating margin from 1.10% to 0.70%. This motivates a closer look at fuel and non-fuel expense growth.

## Forecast and risk analysis

| Baseline model output | Value |
|---|---:|
| FY 2027 projected revenue | $73.04B |
| FY 2027 projected operating income | $5.52B |
| FY 2027 projected operating margin | 7.56% |
| Q4 2026 assumed fuel price | $3.85/gal |
| Q4 2026 modeled break-even fuel price | $3.93/gal |
| Fuel-price headroom | $0.08/gal |

Forecast results are conditional on the workbook assumptions; they are not company guidance or predictions of realized performance.

## Excel executive summary

![Excel executive summary](excel_dashboard.png)

## Project files

- [Excel financial model](AAL%20Financial%20Analysis.xlsx) — nine worksheets covering source data, operating statistics, KPIs, expense variance, forecasting, sensitivity, validation and executive reporting.
- [Packaged Tableau workbook](AAL%20Forecast%20Overview%20-%20Recovered.twbx) — quarterly revenue, operating income, operating margin and year-over-year growth dashboard.
- [Excel dashboard image](excel_dashboard.png) and [Tableau dashboard image](tableau_dashboard.png) — static previews of the deliverables.

## Methodology

1. Organize quarterly financial and operating data and calculate financial KPIs.
2. Compare year-over-year revenue and expense changes and analyze operating profitability.
3. Build a driver-based forecast using revenue, non-fuel expense, fuel price and fuel consumption assumptions.
4. Evaluate downside and upside scenarios and fuel-price sensitivity.
5. Summarize findings in an executive dashboard and document internal reconciliation checks.

## Validation and limitations

The saved Excel workbook reports passing internal financial and operating checks for all 15 historical quarters. Its Sources worksheet contains references to earnings releases and SEC filings; full reconciliation of historical inputs against those primary disclosures remains outstanding. Internal checks do not establish external data accuracy. See the Sources and Validation worksheets for details. [SEC EDGAR](https://www.sec.gov/edgar/search/) is an additional reference.

The Tableau package contains a workbook and a bundled Hyper extract; successful reopening in Tableau still needs to be confirmed. The original Python data extraction notebook is not included in this restored folder, so the automated extraction workflow cannot yet be reproduced from this repository.

All reported values are outputs from the saved portfolio model. This is an independent educational analysis, not official American Airlines financial guidance or internal company analysis.
