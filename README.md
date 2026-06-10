# Diagnosing BizGrow's Q3 Churn Spike

**Google Analytics Hackathon** | Team: Quantum Six  
Jingyi Chen · Ranxin Deng · Yiran Guo · Fangfei Li · Aaryan Magnani · Rongchuan Shi

---

## Overview

BizGrow, a SaaS inventory platform for SMBs, experienced a sudden churn spike from **4% in Q2 to 12% in Q3**. Three internal teams had conflicting theories — Sales blamed the product, Product blamed Sales, and Customer Support said they were overwhelmed.

We were given 3 raw, flawed datasets and 8 minutes to answer one question for the COO:

> *"What is the single biggest leak in our customer retention, and what should I do about it?"*

Our team systematically eliminated competing hypotheses, isolated the true 80/20 driver, and delivered an actionable recommendation — plus a forward-looking churn early warning system.

**Result:** 29/40 score · "Excellent" · "Very strong narrative / story telling"

---

## Key Findings

- **Sales was not the cause.** Non-sales acquisition channels (Inbound, SelfServe) showed higher churn increases than Outbound across all segments.
- **Ticket volume was not the cause.** Churned and retained customers contacted support at nearly identical rates (16.85% vs 17.54%).
- **Root cause: Urgent ticket handling collapsed in Q3.** Churn for customers with Urgent-priority tickets jumped **+6.7pp** — more than 3× any other category. Response times increased, resolution times increased, and resolution rate dropped by 7pp.
  - Geographically concentrated in **Netherlands and Germany** (vs. Canada in Q2)
  - Began impacting **1000+ enterprise accounts** for the first time
- **Secondary cause: Billing & Admin issues** emerged as acute churn triggers (+2.18pp), with two specific ticket types crossing 30% churn ratio in Q3.

## Recommendation

> Prioritize a targeted improvement in **Urgent ticket handling**, with focused interventions in **Germany and the Netherlands** and enhanced escalation for **large enterprise customers**.

Specific actions: dedicated escalation queue, local business-hour coverage, stricter SLA targets, named account ownership for 201–1000 and 1000+ customers.

## Churn Early Warning System

As a forward-looking deliverable, we trained a **Random Forest classifier** to score the entire user base by churn risk:

| Risk Tier | Customers | Avg. ARR | Primary Signal |
|---|---|---|---|
| Critical | 695 | $25K | Activity abandonment (−61.5% logins) |
| High | 140 | $24K | Low engagement (−33.8% logins) |
| Medium | 312 | $37K | Low exploration (−13.6% logins) |
| Low | 1,853 | $41K | Healthy usage |

**$20.7M ARR at risk · $6.2M potentially recoverable · Top 20 "Must-Call" list generated**

---

## Repository Structure

```
.
├── data/
│   ├── salesforce_raw.csv          # SalesForce export (contract dates, company size, industry)
│   ├── salesforce_cleaned.csv      # Cleaned version with imputed/standardized fields
│   ├── usage_logs_q1q2.csv         # Daily login activity, Q1–Q2 (large file, gitignored)
│   ├── usage_logs_q3q4.csv         # Daily login activity, Q3–Q4 (large file, gitignored)
│   └── support_tickets.csv         # Unstructured support ticket text
├── notebooks/
│   ├── 01_data_joining.ipynb       # Merge Salesforce + support ticket datasets
│   ├── 02_q2_analysis.ipynb        # Q2 baseline churn analysis
│   ├── 03_q3_analysis.ipynb        # Q3 root cause analysis (main analysis)
│   └── 04_further_analysis.ipynb   # Churn early warning system (Random Forest)
├── docs/
│   ├── problem_statement.pdf       # Original hackathon brief
│   ├── presentation.pdf            # Final slide deck presented to judges
│   ├── evaluation.pdf              # Judge scorecards and feedback
│   └── writeup.md                  # Full project retrospective and write-up
├── .gitignore
└── README.md
```

---

## Tech Stack

- **Python** — pandas, scikit-learn, matplotlib, seaborn
- **Notebooks** — Jupyter
- **Models** — Random Forest (churn risk scoring)
- **Data** — 3 raw datasets with real-world flaws: missing values (~30% Industry field), corrupted logs (EU September), unstructured text

---

## Reproducing the Analysis

1. Clone the repo
2. Install dependencies: `pip install pandas scikit-learn matplotlib seaborn jupyter`
3. Place the usage log files (`usage_logs_q1q2.csv`, `usage_logs_q3q4.csv`) in `data/` (excluded from repo due to size)
4. Run notebooks in order: `01` → `02` → `03` → `04`

---

## Full Write-Up

See [`docs/writeup.md`](docs/writeup.md) for the complete project retrospective, including what worked, what didn't, and key analytical takeaways.
