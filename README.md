# SCMS Pharmaceutical Supply Chain: Delivery Delay Analysis

## Project overview

This project examines delivery performance and logistics-cost patterns in a pharmaceutical supply chain supporting healthcare programmes across multiple countries. Using shipment-level identifiers and line-item logistics data, the analysis explores where delivery delays are concentrated, how performance changes over time, and which operational dimensions warrant closer monitoring.

The work combines Python-based exploratory data analysis (EDA) with an interactive Tableau dashboard and a written project report. The objective is to turn shipment records into operational insights that can support more focused delivery-risk monitoring and supply-chain planning.

## Business problem

Reliable delivery is essential in pharmaceutical distribution. A shipment arriving after its scheduled date can create downstream planning pressure and increase the risk of stock disruption. At the same time, transportation decisions affect logistics expenditure and the efficient use of programme funds.

The analysis considers delivery timeliness alongside shipment mode, destination country, vendor, fulfilment channel, manufacturing site, procurement lead time, and freight-cost measures.

## Business questions

1. What proportion of recorded shipments arrived on time, early, or late?
2. How did delivery performance change between 2006 and 2015?
3. Which transportation modes and destination countries show elevated delay risk?
4. Which vendors and manufacturing sites should be prioritised for performance monitoring?
5. How do fulfilment channels and INCO terms relate to delivery outcomes?
6. How does freight expenditure compare with shipment value and weight across transportation modes?
7. What practical monitoring and process improvements are supported by the observed patterns?

## Dataset

The repository includes two related CSV inputs:

| File | Purpose |
|---|---|
| `data/raw/SCMS_Delivery_History_Dataset.csv` | Shipment and line-item source data used for initial data inspection |
| `data/processed/SCMS_Freight_Weight_Resolved.csv` | Prepared dataset containing resolved freight-cost and weight fields used in the cleaning and analysis workflow |

### Dataset profile

The supplied source data contains:

- **10,324** line-item records
- **33** columns in the original dataset
- **7,030** distinct ASN/DN shipment identifiers
- **43** destination countries
- **73** vendors
- **88** manufacturing sites
- Four shipment modes: Air, Air Charter, Ocean, and Truck
- Scheduled delivery dates spanning **2006–2015**

**Important data-grain distinction:** the source file is at line-item level. Multiple rows can belong to the same ASN/DN shipment identifier. Therefore, 10,324 rows should not be described as 10,324 distinct shipments. The project report's headline shipment metrics refer to 7,030 shipment identifiers.

The resolved dataset has the same 10,324 records and retains the original 33 columns, with two additional fields: `Freight Cost resolved` and `Weight resolved`. The two supplied files were checked against one another by the unique `ID` field; their shared columns match after aligning records by `ID`.

### Data provenance

The dataset files are included as supplied for this project. The original provider attribution and redistribution terms were not stated in the accompanying project materials. Confirm the original source's attribution and data-sharing requirements before making the data publicly available.

## Analytical workflow

The notebook follows a structured EDA process:

1. **Data understanding** — inspect dimensions, data types, descriptive statistics, unique values, duplicate records, and missingness.
2. **Data-quality assessment** — review placeholder strings, incomplete dates, and missing logistics attributes.
3. **Data preparation** — use the supplied freight/weight-resolved file, standardise date and numeric types, and remove fields outside the logistics-analysis scope.
4. **Missing-value treatment** — impute shipment mode within country and fulfilment groups where a group mode is available; estimate missing insurance using the median insurance-to-item-value ratio; retain other unresolvable values as missing.
5. **Feature engineering** — derive delivery delay, on-time status, delay category, procurement lead time, freight as a percentage of item value, freight per kilogram, calendar year/quarter, and cost per unit.
6. **Univariate analysis** — examine shipment volumes, delivery delays, freight costs, weights, product groups, countries, vendors, and shipment modes.
7. **Bivariate analysis** — compare delivery outcomes across shipment mode, destination country, vendor, fulfilment channel, freight-cost burden, and procurement lead time.
8. **Multivariate analysis** — explore annual trends, quarterly patterns, vendor scorecards, country-by-mode comparisons, correlations, and pairwise relationships.
9. **Business interpretation** — translate descriptive patterns into targeted operational recommendations.

## Key findings

The following headline findings are reported in the supplied project analysis and report:

| Area | Finding |
|---|---|
| Overall delivery performance | **88.56%** on time; **11.44%** delayed |
| Annual performance | The highest reported delay rate occurred in **2011 (21.99%)**; performance improved in 2012 before delays rose again during 2013–2014 |
| Transportation mode | Truck shipments recorded a **20.67%** delay rate |
| Destination countries | Burundi, Congo (DRC), South Africa, Mozambique, and Zambia were highlighted as higher-risk destinations after considering shipment volume |
| External vendors | Aurobindo Pharma Limited, Orgenics Ltd, and CIPLA Limited were highlighted for supplier-performance review after excluding RDC fulfilment |
| INCO terms | Vendor-side DDP shipments recorded an **18.18%** delay rate; missing INCO-term information among RDC shipments limits operational traceability |

These results point to a delivery-risk profile that varies across time, geography, transportation, and supply-chain partners rather than a single uniform issue.

### Freight-cost perspective

The notebook compares freight expenditure with shipment value and weight. It uses freight cost as a percentage of item value and freight cost per kilogram to make comparisons more meaningful than raw freight totals alone. Extreme freight-percentage values are capped for selected visualisations to improve readability; this is a presentation filter, not a claim that the underlying observations are invalid.

## Business implications and recommendations

The project report recommends a targeted response:

1. **Introduce risk-based monitoring.** Prioritise destinations, vendors, and manufacturing sites where elevated delay rates coincide with meaningful shipment volumes.
2. **Review truck operations.** Investigate route reliability, carrier performance, scheduling, and border-clearance processes for truck shipments.
3. **Strengthen supplier performance management.** Review recurring delivery outcomes for Aurobindo Pharma Limited, Orgenics Ltd, CIPLA Limited, and their associated manufacturing sites.
4. **Investigate DDP shipments.** Segment the higher observed delay rate by vendor, country, and transportation mode before deciding on corrective action.
5. **Improve logistics data governance.** Standardise INCO-term recording and shipment-responsibility information, particularly for RDC fulfilment, to improve traceability and future reporting.

Any change to transportation mix should be assessed against service-level requirements, route feasibility, lead-time variability, and total landed cost. Lower freight cost alone does not establish that a mode is suitable for every medicine or destination.

## Tools and technologies

- **Python** — analysis and data preparation
- **Pandas** — data manipulation and aggregation
- **NumPy** — numerical operations and feature engineering
- **Matplotlib** and **Seaborn** — statistical and exploratory visualisations
- **Plotly** — interactive visual analysis
- **Jupyter Notebook** — analytical workflow
- **Tableau** — interactive dashboard and business-facing presentation

## Repository structure

```text
SCMS-Pharmaceutical-Supply-Chain-Analysis/
├── data/
│   ├── raw/
│   │   └── SCMS_Delivery_History_Dataset.csv
│   └── processed/
│       └── SCMS_Freight_Weight_Resolved.csv
├── notebooks/
│   └── SCMS_Delivery_Delay_Analysis.ipynb
├── reports/
│   └── SCMS_Delivery_Delay_Analysis.docx
├── tableau/
│   └── SCMS_Delivery_Delay_Analysis_Dashboard.twbx
├── .gitignore
├── README.md
└── requirements.txt
```

## Reproducibility

The notebook has been configured to read both CSV inputs from the repository rather than from remote GitHub URLs. It can locate the data paths when the notebook is opened with either the repository root or the `notebooks/` directory as the working directory.

Python 3.10 or later is recommended.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open `notebooks/SCMS_Delivery_Delay_Analysis.ipynb` in Jupyter or VS Code and execute the cells in order. The derived analysis dataset is written to `data/processed/scms_viz_main.csv`.

The supplied notebook has been structurally updated to use the packaged local data files. This repository preparation did not execute the notebook again.

## Dashboard and report

- The packaged Tableau workbook is available at `tableau/SCMS_Delivery_Delay_Analysis_Dashboard.twbx`.
- The accompanying written analysis is available at `reports/SCMS_Delivery_Delay_Analysis.docx`.

The Tableau workbook is included as supplied; its dashboard calculations and visual design have not been modified in this release.

## Assumptions and limitations

- **Line-item versus shipment grain:** the raw dataset contains repeated ASN/DN identifiers across line items. Shipment-level metrics should use a clearly defined shipment-level aggregation.
- **Missing data:** the notebook applies group-mode imputation to shipment mode and a median insurance-to-value ratio to missing insurance values. These are analytical assumptions and may introduce estimation error.
- **Freight and weight resolution:** the prepared input contains freight and weight values resolved using reference-ID matching in the original spreadsheet workflow. The matching process should be documented further if the project is extended.
- **Critical-delay threshold:** the notebook uses a 14-day threshold to segment moderate and critical delays. This is an analytical classification choice, not a clinically validated stock-coverage or patient-impact threshold.
- **Association is not causation:** observed differences by country, vendor, fulfilment channel, or shipment mode do not establish that the category itself caused a delay.
- **Quarterly aggregation:** quarter-level summaries pooled across years are descriptive and should not be interpreted as proof of a recurring seasonal effect.
- **Operational context:** the dataset does not, by itself, establish all route-level, carrier-level, inventory, customs, or patient-outcome causes behind delayed deliveries.
- **Metric consistency:** when extending the dashboard or notebook, keep the definitions of shipment count, late delivery, unknown delivery status, and critical delay consistent across tools.

## Conclusion

This project demonstrates an end-to-end analytical approach to a practical supply-chain performance problem: understanding delivery reliability, identifying where delays are concentrated, evaluating logistics-cost patterns, and translating the evidence into focused operational recommendations.

The central takeaway is that delivery performance should be monitored at the right level of detail. A combination of shipment-volume context, destination and supplier risk, transport-mode performance, and stronger logistics data quality provides a more actionable basis for improvement.
