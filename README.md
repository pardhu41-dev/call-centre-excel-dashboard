# 📊 Call Centre Operations & Performance Dashboard

An interactive, end-to-end Call Centre Analytics Dashboard built entirely in Microsoft Excel. This project models 1,000+ customer interaction records to track operational throughput, agent productivity, revenue generation, and customer satisfaction.

<div align="center">
  <video src="docs/Recording%202026-08-26%20160959.mp4" controls width="100%" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
    Your browser does not support the video tag.
  </video>
</div>

---

## 🎯 Key Objectives
- Evaluate call volume trends across monthly and day-of-week cycles.
- Benchmark representative performance across call volume, revenue contribution, and efficiency.
- Segment interaction patterns across demographics (Gender, Age) and regional clusters (Cincinnati, Cleveland, Columbus).
- Provide dynamic, single-click drill-downs into individual agent scorecards using interactive Excel controls.

---

## 📈 Executive Summary & Key Insights
- **High-Volume Drivers:** Cleveland recorded the highest concentration of calls (389 interactions), heavily weighted toward female callers.
- **Top Revenue Contributor:** **R03** delivered the highest gross revenue (**$20,872**) despite ranking second in overall call volume.
- **Throughput Leader:** **R02** led overall interaction throughput with **218 completed calls** (21.8% market share).
- **Service Quality:** Maintained an overall average customer rating of **3.89 / 5.0**, with **307 perfect 5-star ratings**.

---

## 🛠️ Data Architecture & Excel Techniques
- **Modular Design:** 3-tier workbook architecture separating raw master data (`Data`), backend aggregation/calculation staging (`pivott`), and presentation UI (`Report`).
- **Dynamic Chart Highlighting:** Custom calculation arrays to dynamically highlight the selected representative's metric against the cohort baseline.
- **Advanced Lookups & Logic:** Used `INDEX/MATCH`, `XLOOKUP`, and `RANK` to drive dynamic KPI cards and profile visuals.
- **Pivot Tables & Slicers:** Connected multi-table pivot caches to support seamless filtering across multiple views.

---

## 📂 File Structure
```text
call-centre-excel-analytics/
│
├── call centre data.xlsx                           # Main dynamic dashboard workbook
├── docs/
│   └── Recording 2026-08-26 160959.mp4             # Interactive video demonstration
└── README.md                                       # Project documentation