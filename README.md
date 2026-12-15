# NovaMotion Automotive | Supplier Performance & Risk Intelligence

Independent Power BI portfolio project for a fictional automotive manufacturer. The report is designed to help purchasing teams monitor supplier delivery reliability, product quality and purchasing expenditure.

## Business objectives
- Monitor purchasing spend, purchase orders, supplier count, lead time and quality.
- Compare delivery and quality performance across suppliers.
- Prioritize suppliers for further review using a transparent, rule-based risk score.
- Explore purchasing expenditure by category, country and time period.

## Tools and methodology
Power BI Desktop, Power Query, DAX and GitHub. The CSV is imported into a single Orders table, with explicit data types for dates, quantities and prices. DAX measures calculate order counts, quantity-weighted quality rates, spend and risk indicators. The dataset has one row per order.

## Data
`data/synthetic_supplier_orders.csv` contains 300 synthetic purchase orders from eight fictional suppliers and six electronic component categories. Orders were placed during 2025; some deliveries occurred in 2026. No employer or confidential supplier data is used. Supplier names are illustrative and do not represent real supplier assessments.

## Expected validation results
| KPI | Expected value |
|---|---:|
| Total orders | 300 |
| Total spend | EUR 1,510,225.19 |
| Total suppliers | 8 |
| On-time delivery | 82.33% |
| Average lead time | 21.01 days |
| Defect rate | 1.59% |
| Late orders | 53 |
| Purchased units | 156,798 |
| Defective units | 2,492 |
| Average delay (late orders only) | 7.70 days |

## Risk scoring methodology
Risk score = 100 × (0.7 × min(1, late delivery rate / 25%) + 0.3 × min(1, defect rate / 3%)). High risk: >=75; medium risk: >=45 and <75; low risk: <45. The weights and thresholds are illustrative business assumptions. The score is a descriptive prioritization heuristic, not a validated prediction of future supplier failure.

## Findings and recommendations
- Nova Circuits has the lowest on-time delivery rate (73.68%) and the longest average lead time (23.87 days). Review delivery constraints and corrective actions.
- Orion Parts has the highest spend (EUR 262,887.86) and highest defect rate (1.82%). Investigate quality issues and purchasing exposure.
- Nova Circuits, Aster Semiconductor and Vertex Systems are classified as high risk under the illustrative scoring rule. Prioritize a review rather than treating the score as proof of supplier failure.
- Helix Electronics has the highest on-time delivery rate (91.89%); consider its delivery performance as a benchmark, while also reviewing quality.

## Report preview
![Executive Overview](screenshots/01-executive-overview.png)

![Supplier Performance](screenshots/02-supplier-performance.png)

![Risk Intelligence](screenshots/03-risk-intelligence.png)

![Spend Analysis](screenshots/04-spend-analysis.png)

## How to open
1. Download or clone this repository.
2. Open `NovaMotion_Supplier_Dashboard.pbix` in Power BI Desktop.
3. To refresh, use Transform data > Data source settings > Change Source and select the local copy of `data/synthetic_supplier_orders.csv` if the original path is unavailable.
4. Review the report and use slicers to explore the dataset. Screenshots provide a preview without Power BI.

## Limitations and future improvements
Synthetic data, a single order table, descriptive historical KPIs and assumed risk weights limit real-world conclusions. Future enhancements could include a date dimension, supplier master data, order-line grain, open-order handling, validated risk thresholds and scenario testing.
