# Monoclonal Antibody Clinical Trial Attrition & Operational Risk Analysis

## Executive Summary
Clinical trial delays and early terminations represent one of the largest drivers of R&D capital burn and lost patent exclusivity in biopharmaceutical development. Using live regulatory data from the **ClinicalTrials.gov REST API v2** ($n = 500$ monoclonal antibody studies), this project combines **Python** and **SQL** to quantify trial attrition rates across sponsor types and classify the primary operational and clinical drivers of study termination.

![Monoclonal Antibody Trial Attrition Summary](biologics_attrition_summary.png)

---

## Key Findings & Commercial Takeaways
1. **Commercial Sponsors Carry 8x Higher Enrollment Exposure:** Industry-sponsored biologics trials averaged **488 patients per study** compared to **61 patients** for academic/institutional sponsors (`OTHER`), while exhibiting a **16.0% termination/withdrawal rate** (vs. 14.7% for academic and 8.3% for NIH-sponsored studies).
2. **Patient Recruitment—Not Molecule Failure—Is the #1 Bottleneck:** Out of **74 terminated or withdrawn trials**, **Slow Patient Accrual (39.2%, $n=29$)** was the single leading cause of failure, followed by operational/protocol issues ($n=19$) and business/funding reprioritization ($n=11$). Only 4 trials cited safety/toxicity or lack of efficacy.
3. **Strategic R&D Implication:** Because operational recruitment delays outnumber scientific failures in this cohort, biopharma sponsors can protect late-stage ROI more effectively by investing in **real-world data (RWD) site feasibility modeling** and **decentralized patient recruitment** prior to Phase 2/3 initiation.

---

## Technical Architecture & Methods
* **Data Extraction (`Python`, `requests`):** Queried the live ClinicalTrials.gov v2 JSON API and flattened nested protocol, sponsor, design, and status modules into a structured `pandas` DataFrame.
* **Relational Aggregation (`SQLite`, `SQL`):** Loaded trial records into an in-memory SQLite database to compute sponsor-level attrition percentages (`CASE WHEN`, `GROUP BY`) and mean enrollment benchmarks.
* **Root-Cause Text Classification & Visualization (`Python`, `matplotlib`):** Built a rule-based NLP classifier to categorize unstructured `whyStopped` regulatory text into standardized clinical and business failure modes.

---

## Repository Structure
* `01_test_clinical_api.ipynb` — End-to-end Jupyter Notebook containing API extraction, SQL queries, text classification, and charts.
* `biologics_attrition_summary.png` — Exported executive summary visualization.

---

### Author
**Taiwo Adewale David** — MSc Protein Science | MBA Health Business Management | Data Analytics & Bioinformatics (University of Oulu)  
[Connect on LinkedIn](https://linkedin.com)


