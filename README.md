# ADHD Medications - Adverse Drug Reactions Analysis

## 📌 Project Overview
This project analyzes adverse drug reactions (ADRs) reported for ADHD medications using the FDA's FAERS (FDA Adverse Event Reporting System) database for **Q2 2025**.  
The goal was to identify the most common side effects, explore differences between medications, and assess whether the route of administration impacts reported ADRs.

---

## 🎯 Objectives
- Identify and compare common ADRs for **Methylphenidate** and **Atomoxetine**
- Evaluate how the **route of administration** (oral vs. transdermal) influences reported ADRs
- Highlight potential risks that may require closer clinical monitoring

---

## 📊 Data Source
- **Source:** [FDA FAERS Public Dashboard](https://www.fda.gov/drugs/questions-and-answers-fdas-adverse-event-reporting-system-faers/fda-adverse-event-reporting-system-faers-public-dashboard)
- **Dataset:** ASCII data files, Q2 2025 release
- **Note:** FAERS data consists of **self-reported cases**, which may include incomplete or unverified information.

---

## 🔍 Methodology
1. Downloaded FAERS ASCII dataset for Q2 2025
2. Loaded and cleaned data in **Python** using:
   - pandas
   - matplotlib / seaborn
3. Filtered records for **ADHD medications**
4. Grouped ADRs by:
   - Drug name
   - Route of administration
5. Created visualizations to compare:
   - Top 10 reported ADRs for each medication
   - ADR differences between oral and transdermal methylphenidate

---

## 📈 Key Findings

**Methylphenidate – Top 10 ADRs**
![Methylphenidate ADRs](methylphenidate_top10.png)

**Atomoxetine – Top 10 ADRs**
![Atomoxetine ADRs](atomoxetine_top10.png)

**Methylphenidate ADRs by Route of Administration**
![Route of Administration](methylphenidate_route.png)

**Insights:**
- **Methylphenidate** had a higher proportion of serious ADRs compared to Atomoxetine.
- **Route of administration matters**:
  - Oral methylphenidate: More systemic and neurological ADRs
  - Transdermal methylphenidate: More skin-related ADRs
- Most common ADRs align with known side effects reported in literature.
- No available data for patient **age** or **sex** in this dataset.

---

## ⚠️ Limitations
- FAERS data is **self-reported** — may contain duplicates, incomplete, or unverified reports.
- No control group — cannot directly determine causality.
- Missing demographic data (age, sex).
- Atomoxetine had insufficient data for transdermal analysis.

---

## 💡 Recommendations
**For healthcare providers:**
- Monitor patients closely, especially with **oral methylphenidate**.
- Consider **transdermal route** if skin reactions are manageable.

**For researchers:**
- Combine FAERS data with **real-world usage data** for more balanced insights.

**For data analysts:**
- Always interpret FAERS results with caution and context.

---

## 📂 Repository Structure