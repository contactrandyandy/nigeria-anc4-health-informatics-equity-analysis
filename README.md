# Multi-Source Health Indicator Harmonization & Equity Analysis: Antenatal Care (ANC4+) Coverage in Nigeria vs. Global Benchmarks (2018–2024)

[![Open In Colab](https://google.com)](https://colab.research.google.com/github/contactrandyandy/nigeria-anc4-health-informatics-equity-analysis/blob/main/Maternal_Health_%26_Antenatal_Care_(ANC)_Equity_Analysis.ipynb))

## 1. Project Overview
This repository presents an end-to-end **Monitoring & Evaluation (M&E)** and **Health Informatics** analytical pipeline evaluating sub-national equity gaps in maternal healthcare utilization across Nigeria alongside international benchmarks.

Using standardized global health indicator schemas (`WHO GHO: ANC4` / `DHS: RH_ANCN_W_N4P`), the workflow ingests live international API data and sub-national Nigeria Demographic and Health Survey (NDHS) records, executes automated data quality validation checks, quantifies socioeconomic and geographic disparities (2018–2024), and exports decision-ready analytical outputs.

---

## 2. Core Competencies & Technical Workflow
* **Health Informatics & Schema Harmonization:** Mapped disparate data schemas from the World Bank Open Data API (WHO/UNICEF Joint Estimates) and Nigeria DHS (`2018` & `2023–24`) into standardized metadata structures (`iso3_code`, `indicator_code`, `survey_year`).
* **Clinical & Survey Data Quality Auditing:** Built an automated validation pipeline verifying schema completeness, zero duplicate records, missing-value thresholds, and strict percentage boundary compliance (`0–100%`).
* **M&E Equity Disaggregation:** Quantified absolute percentage-point gaps, wealth disparity ratios, temporal shifts (`2018–2024`), and automated threshold flagging (`<50%` critical priority cutoff).
* **Reproducible Data Engineering:** Programmatically exported clean, analysis-ready CSV datasets and high-resolution (300 DPI) visual dashboards for downstream BI reporting.

---

## 3. Visual Dashboard & Key Findings

![Nigeria ANC4+ Equity Dashboard](nigeria_anc4_equity_dashboard.png)

### Summary of Analytical Insights

| Disaggregation Dimension | Key Metric / Comparison | 2023–24 Finding | M&E Takeaway |
| :--- | :--- | :--- | :--- |
| **Global Benchmark** | Nigeria (`52.0%`) vs. World (`69.1%`) | **-17.1 pp gap** | Trails global average and regional peers (Ghana: `88.2%`, Kenya: `66.1%`). |
| **Wealth Quintile** | Richest (`87.3%`) vs. Poorest (`27.4%`) | **59.9 pp gap (3.19x)** | Household wealth remains the strongest predictor of completing 4+ ANC visits. |
| **Residence** | Urban (`73.5%`) vs. Rural (`42.6%`) | **30.9 pp gap** | Rural coverage dropped by **3.1 pp** since 2018, widening the geographic divide. |
| **Geopolitical Zone** | South West (`88.9%`) vs. North West (`37.8%`) | **51.1 pp gap** | North West and North East (`43.1%`) fall below the `50%` critical threshold. |

---

## 4. Programmatic & Health Informatics Recommendations
1. **Geographic & Demographic Targeting (M&E Resource Allocation):** Shift maternal health funding from uniform national awareness campaigns toward targeted outreach in **High-Priority Zones (`<50%` coverage)**—specifically the **North West**, **North East**, and **bottom two wealth quintiles**.
2. **Community-Based Service Delivery:** Deploy incentivized Community Health Extension Workers (CHEWs) and mobile antenatal clinics in rural wards to offset transportation barriers and out-of-pocket facility costs.
3. **Sub-National Digital Surveillance (Health Informatics):** Integrate routine facility-level DHIS2 (`ANC4` dropout tracking) with periodic household survey benchmarks to flag quarterly service delivery declines at the Local Government Area (LGA) level between multi-year survey cycles.
4. **Data Triangulation & Limitations:** Household survey indicators capture self-reported historical births rather than real-time clinical quality. Future iterations should link NDHS equity baselines with routine DHIS2 service readiness indicators (e.g., blood pressure screening and iron-folic acid supplementation).

---

## 5. Repository Structure
```text
├── Maternal_Health_&_Antenatal_Care_(ANC)_Equity_Analysis.ipynb # Main Google Colab / Jupyter analytical notebook
├── nigeria_anc4_equity_dashboard.png                            # 300-DPI dual-panel benchmark & dumbbell visualization
├── harmonized_nigeria_anc4_equity.csv                           # Cleaned sub-national NDHS equity dataset (2018–2024)
├── harmonized_global_anc4_benchmarks.csv                        # Standardized WHO/UNICEF international benchmark dataset
└── README.md                                                    # Executive summary and technical documentation
```

---

## 6. Data Sources & Metadata Standards
* **Indicator Definition:** Percentage of women aged 15–49 with a live birth in a given time period who received antenatal care four or more times (`ANC4+`).
* **Global Benchmark Data:** World Health Organization (WHO) & UNICEF Joint Maternal Health Estimates via [World Bank Open Data API](https://worldbank.org "World Bank ANC4+ Indicator") (`SH.STA.ANV4.ZS`).
* **Sub-National Survey Data:** [Nigeria Demographic and Health Survey (NDHS) 2018 & 2023–24](https://dhsprogram.com "The DHS Program") (`DHS Indicator: RH_ANCN_W_N4P`).
* **Tech Stack:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), REST JSON API ingestion, Google Colab.
