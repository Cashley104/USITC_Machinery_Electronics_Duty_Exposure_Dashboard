# U.S. Import Duty Exposure Dashboard: Machinery and Electronics

Power BI dashboard analyzing 2025 U.S. imports for consumption in machinery and electronics using official public data from the U.S. International Trade Commission (USITC) DataWeb.

This project was built independently for portfolio and interview preparation. It is not affiliated with or prepared for KPMG.

## Dashboard Preview

[View PDF dashboard preview](preview/dashboard_preview.pdf)

## Business Question

Which sourcing countries and HTS product groups contribute most to U.S. import value and calculated duty exposure for machinery and electronics imports?

## Scope

| Item | Selection |
| --- | --- |
| Source | USITC DataWeb |
| Trade flow | Imports for Consumption |
| Calendar period | 2025, monthly |
| HTS scope | Chapters 84 and 85 |
| Product level | HTS-4 with descriptions |
| Geography | Countries reported separately |
| Measures | Customs Value, Dutiable Value, Calculated Duties |

HTS Chapter `84` covers machinery, computers, mechanical appliances, and related parts. HTS Chapter `85` covers electrical machinery, electronics, and related equipment. These sectors are relevant to Trade & Customs analytics because they represent high-value, globally sourced imports where product classification, country of origin, and duty exposure are important considerations.

## Dashboard KPIs

| KPI | Result |
| --- | ---: |
| Total Import Value | $1.14T |
| Total Calculated Duties | $80.0B |
| Effective Duty Rate | 6.99% |
| Dutiable Value Share | 34.13% |

## Power BI Work Demonstrated

- Imported and transformed an official USITC Excel export in Power Query.
- Removed report headers, blank separators, and total rows from the source output.
- Reshaped measure values for analysis and created business-readable product groupings.
- Created DAX measures for import value, dutiable value, duties, and effective rate.
- Designed an executive dashboard with KPI cards, date and category filters, a monthly duty trend, top sourcing-country exposure, and leading HTS product groups.

## Deliverables

| File | Purpose |
| --- | --- |
| `USITC_Machinery_Electronics_Duty_Exposure_Dashboard.pbix` | Power BI dashboard file |
| `preview/dashboard_preview.pdf` | Quick visual preview without Power BI Desktop |
| `data/usitc_2025_hts84_85_import_duty_exposure.xlsx` | Official USITC DataWeb export used as the data source |
| `images/trade-cover.png` | Portfolio cover image |

## Data Source

Data was downloaded from [USITC DataWeb](https://dataweb.usitc.gov/), using a query for 2025 U.S. imports for consumption of HTS Chapters 84 and 85 with monthly detail, country breakout, HTS-4 product descriptions, and the Customs Value, Dutiable Value, and Calculated Duties measures.
