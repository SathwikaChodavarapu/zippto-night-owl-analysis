# zippto-night-owl-analysis
# Zippto Night Owl — Night-Shift Feasibility & Experiment Analysis

Data analysis, unit economics evaluation, and interactive executive dashboard for **Zippto's** night-shift operations (`00:00–04:00`) and free-delivery A/B experiment across Bengaluru, Mumbai, Gurugram, and Hyderabad.

## Live Deliverables
* **Interactive Dashboard (Looker Studio):**https://datastudio.google.com/reporting/f64d8968-d8c5-4d31-800a-311e691a20ab
* **Final Report & CFO Memo (Google Doc):** https://docs.google.com/document/d/1oVOk49dmReRKk5YRllO4kQMHXqTXV8lhvmlcHAOESVo/edit?usp=sharing

## Repository Contents
* `Zippto_Night_Owl.ipynb` — Google Colab notebook containing data cleaning, exploratory analysis, unit economics calculations, and experiment readout.
* `zippto_dashboard_summary.csv` — Aggregated, cleaned dataset powering the Looker Studio dashboard (optional if uploaded).

## Key Metrics (Weeks 1–8)
* **Total Orders:** 173,726
* **Gross Merchandise Value (GMV):** ₹97,003,805.44
* **Variable Contribution Margin (`var_cm`):** ₹15,459,600.33

## Key Findings
* **Regional Volume:** Bengaluru and Mumbai drive the majority of total orders and variable contribution margin.
* **Free-Delivery Experiment:** Observed a Week 1 novelty spike in orders that steadily fades back toward the control baseline by Week 8.
* **Operational Viability:** Night-shift orders remain viable in top cities, though broad free-delivery incentives should be tapered to protect margins.

## Tools Used
Python (Pandas) · Google Colab · Google Looker Studio (Data Studio) · GitHub
