# Happy Hour Co — M&A DCF Valuation & Scenario Analysis

![Excel](https://img.shields.io/badge/Model-Excel_DCF-217346?style=flat-square&logo=microsoft-excel)
![Finance](https://img.shields.io/badge/Domain-M%26A_Valuation-0F2C59?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-0D9488?style=flat-square)

## Executive Summary
This project presents an institutional **10-year Discounted Cash Flow (DCF) valuation** of **Happy Hour Co** prepared from the perspective of an M&A advisory team advising **WorldWide Brewing Co** on a potential acquisition.

In addition to the preliminary standalone valuation, the analysis evaluates the valuation impact of an operational disruption (**post-fire FY21 scenario**: revenue reduced to $1,100m and gross margin compressed to 50%) and provides a disciplined bidding recommendation amid competitive interest above $650m.

| Valuation Summary (8.5% WACC, 0.5% TGR) | Preliminary (Base Case) | Revised (Post-Fire) |
| :--- | :---: | :---: |
| **PV of Unlevered FCF (FY21E–FY30E)** | $409.1m (50.9%) | $344.5m (46.7%) |
| **PV of Terminal Value** | $394.0m (49.1%) | $394.0m (53.3%) |
| **Implied Enterprise Value (EV)** | **$803.1m** | **$738.5m** |
| **Less: Net Debt (Mar-20E)** | ($84.6m) | ($84.6m) |
| **Implied Equity Value** | **$718.5m** | **$653.9m** |
| **Implied Offer Price** | **361c** | **329c** |
| **Premium to Current Price (165c)** | **+118.8%** | **+99.1%** |

---

## Key Visuals & Analysis

### 1. 10-Year Revenue & EBITDA Margin Forecast (FY20E–FY30E)
Combines the 5-year Management Business Plan (FY20E–FY24E) with an outside-in extrapolation (FY25E–FY30E), where top-line growth moderates linearly from 2.0% to 1.0% and EBITDA margins expand gradually toward 9.0%.

![Revenue and EBITDA Forecast](assets/01_revenue_ebitda_forecast.png)

### 2. Preliminary vs. Post-Fire Valuation Impact
Because the fire represents a temporary FY21 earnings shock (normalizing from FY22 onward), Terminal Value remains unchanged at $394m. Implied Enterprise Value declines by **$64.6m (-8.0%)** to **$738.5m**, and Equity Value adjusts to **$653.9m (329c/share)**.

![Valuation Bridge Comparison](assets/02_valuation_bridge_comparison.png)

### 3. Sensitivity Analysis (WACC vs. Perpetuity Growth Rate)
Across a WACC range of **7.5%–9.5%** and Perpetuity Growth Rate (TGR) range of **0.00%–1.00%**, implied Enterprise Value spans **$691m–$964m** (**305c–442c** per share).

![Sensitivity Heatmap](assets/03_sensitivity_heatmap.png)

### 4. Unlevered vs. Discounted Free Cash Flow Profile
Tracks unlevered FCF generation across the 10-year explicit forecast window alongside present-value contributions discounted at 8.5% WACC.

![FCF Trajectory](assets/04_fcf_trajectory.png)

---

## Model Audit & Fixes Applied
* **Exit Multiple Terminal Value Discounting (`DCF input!N76`):** Corrected discount factor from Year 9 (`R67`) to Year 10 (`S67`), adjusting Exit Multiple EV from $988.2m to $942.8m.
* **Ratio Formula Fixes:** Repaired FY20 D&A % of Capex (`' Financials'!L22`) and FY17 D&A % of Capex (`DCF input!F33`).
* **Unit Standardization:** Standardized sensitivity labels from pence (`p`) to cents (`c`) and aligned email notation (`$m`) with summary tables.
* **Presentation Cleanup:** Removed leftover template notes, off-canvas shapes, and third-party contact metadata.

---

## Strategic Recommendation
* **Non-Structural Impact:** The FY21 fire reduces near-term cash flow by ~$65m on a PV basis but does not impair long-term earnings power.
* **Bidding Discipline:** With competing bids reportedly exceeding $650m (close to our revised standalone equity value of $654m), WorldWide Brewing Co should maintain strict pricing discipline and ensure any bid above standalone value is backed by clearly quantifiable and achievable synergies.

---

## Repository Contents
* `model/Happy_Hour_Co_DCF_Model_Fixed.xlsx` — Fully audited and formula-corrected 10-year DCF model.
* `presentations/Illustrative_DCF_Analysis_Happy_Hour_Co.pptx` — Executive DCF summary & visual analysis deck.
* `presentations/WorldWide_Brewing_Co_Management_Email.pptx` — Post-fire valuation comparison and management advisory email.
* `assets/` — High-resolution financial charts embedded above.

---

## Author
**Abhinav Dubey**  
*Financial Modeling & M&A Valuation Portfolio*
