# Power BI Insurance Claims Project — MediAssist

An end-to-end Power BI analytics solution built on a real health insurance claims dataset (Reliance General Insurance, processed via Medi Assist TPA), covering claim volumes, financial performance, and hospital/city-level claims patterns for a group corporate policy.

## Business Problem

Insurance claims data is raw, transactional, and hard to act on in its native form. This project turns a 424-row, 49-column raw claims extract into a decision-ready dashboard that lets stakeholders answer:
- Where is claim spend concentrated — by ailment, hospital, and city?
- How healthy is the loss ratio, and how much is being lost to claim leakage?
- What share of claims are cashless vs. reimbursement, and how does that affect approval behavior?
- Which hospitals and cities are driving the highest claimed amounts?

## Data Model

Built as a **star schema** in Power BI, with one fact table and three dimension tables:

| Table | Role | Key fields |
|---|---|---|
| `Facts_Claim` | Fact table | Claim No, Claimed/Approved/Incurred Amount, Claim Type, Ailment Group |
| `Claims_Policy` | Dimension | Policy Type, Claim Status, Claim TAT, Loss Ratio |
| `Claims_Hospital` | Dimension | Hospital Name, City Name |
| `Dim_Claimant` | Dimension | Employee Name, Beneficiary Sex, Relation |

This structure keeps the fact table lean and lets every measure slice cleanly across hospital, city, claimant, and policy dimensions without duplicating data.

## Key DAX Measures

- **Loss Ratio %** — Incurred claims as a percentage of premium/sum insured exposure
- **Claim Leakage** — Gap between claimed and approved amounts, surfacing potential over-claiming or processing inefficiency
- **Approval Ratio** — Share of claimed amount actually approved
- **Total Claimed / Total Approved / Total Incurred** — Core financial rollups, sliceable by every dimension
- **Total Claims** — Distinct claim count for volume tracking

## Dashboard Pages

**1. Claims Overview** — Headline KPIs (claim count, claimed amount, approved amount, approval ratio, loss ratio), plus a detailed claims table with filters by gender, claim type, city, and ailment group.

**2. Finance Analysis** — Financial deep-dive: loss ratio, claim leakage, and approval ratio as headline cards, a claims-category bar chart comparing claimed vs. approved vs. incurred amounts, and a claim-status donut breakdown.

**3. Hospital & City** — Top 10 hospitals by claimed amount, filterable by city, to identify where spend is concentrated geographically and by provider.

## About the Data

- **Source:** Reliance General Insurance claims dump, processed via Medi Assist TPA, as of 24 Jan 2022
- **Scope:** 424 claims across a single group corporate policy, 87 cities, 232 hospitals
- **Claim mix:** 219 Cashless, 158 Reimbursement, 41 Post-Hospitalisation, 6 Re-Open
- **Status split:** 334 Paid, 44 Repudiated, remainder in various processing stages
- **Financials:** ₹3.24 Cr claimed, ₹2.17 Cr approved, ₹2.18 Cr incurred
- **Top ailment categories:** Respiratory disorders, Cataract, Kidney disorders, Caesarean Section, Gastrointestinal disorders

*Note: this is a real anonymized-at-source operational claims extract, used here purely for analytics demonstration.*

## Tools Used

Power BI (Data Modeling, DAX, Star Schema Design) · Power Query (data cleaning & transformation) · Excel (source data)

## Files in this folder

- `Claims_data_-_Lockton_1.pbix` — the full Power BI file (open in Power BI Desktop to explore live)
- `data/Claims_Dump_-_As_on_24th_Jan_2022_Base_Policy.xls` — source dataset
- `screenshots/` — static dashboard views (for anyone browsing without Power BI Desktop)

---
*Part of Manoj Jujagar's data analytics portfolio.*
