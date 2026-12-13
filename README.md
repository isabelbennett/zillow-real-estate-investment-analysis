# Zillow Real Estate Investment Analysis

An academic financial modeling project evaluating estimated rental cash flow and cash-on-cash returns for a hypothetical $5 million real estate portfolio across six U.S. metropolitan areas.

## Overview

This repository presents my individual contribution (Question 6) to a four-person SEIS 631-01 Data Preparation & Analysis project at the University of St. Thomas. The team selected the candidate markets; I developed the rental analysis, financing scenarios, break-even calculations and dashboard. Andrew, Emily and Harish completed the other questions, which are excluded here.

## Data and methodology

- [Zillow Research data](https://www.zillow.com/research/data/): ZHVI (all homes) and ZORI (all homes plus multifamily), using June 2026 and one- and five-year historical comparisons.
- Merge metro-level home values and rents using RegionID.
- Calculate rental yields, historical growth and monthly cash flow.
- Compare 20%, 50%, 75% and 100% down payment scenarios with a modeled 30-year mortgage at 6.65%.
- Include property taxes, 10% renovation cost, 7% vacancy, 3% maintenance and 8% management assumptions.
- Estimate break-even financing and annual cash-on-cash returns for each metro.

## Original results

All six markets had negative modeled monthly cash flow at 20% and 50% down and positive cash flow at 75% down and all cash. Syracuse led the all-cash scenario, with 16 renovated properties, approximately $13,061 monthly net modeled income, $156,727 annual income and 3.28% annual cash-on-cash return on deployed capital.

![Original rental analysis dashboard](visuals/rental_dashboard.png)

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook rental_investment_analysis.ipynb
```

Keep the `data/` directory beside the notebook. In Colab, upload the two snapshot CSV files into a folder named `data` in the runtime working directory.

The original full Zillow CSV files were not supplied. The included compact snapshots reconstruct the relevant six metros and three dates from saved notebook tables. Historical values are rounded to cents and current values to six decimals, so reproduced results may differ slightly. The dashboard is the original saved output. The portfolio edition uses a new independent data loader and excludes the other team members' code.

## Limitations

This historical academic simulation uses metro-level index estimates rather than actual property transactions. It excludes costs not modeled in the original project, including insurance and closing costs, and does not account for future market changes. The modeled ROI is not a total investment return or a forecast.

## Author

Isabel Bennett — M.S. Data Science, University of St. Thomas.
