# 🏥 Clinical Operations & Healthcare Financial Analytics (Power BI)

![Power BI](https://shields.io)
![DAX](https://shields.io)
![UI/UX](https://shields.io)

An interactive, 4-page executive **Microsoft Power BI** dashboard analyzing **3,000 hospital encounters** and **\$116.9M in total treatment spend** across 6 clinical departments and 10 medical diagnoses. Designed to unify operational efficiency, payer reimbursement dynamics, and clinical quality outcomes into a cohesive, app-like reporting experience.

---

## 📸 Dashboard Preview

| 1. Executive Overview | 
| :---: | :---: |
| <img width="1651" height="925" alt="Page 1 Overview" src="https://github.com/user-attachments/assets/87ed8323-203f-48cf-9c58-8e3c567560ea" />

| 2. Financial & Insurance Cost Analytics |
| :---: | :---: |
 | <img width="1537" height="867" alt="Page 2 Financial" src="https://github.com/user-attachments/assets/42132212-0420-4e26-94d2-db83f6aa9ab0" />
 |

| 3. Patient Care & Clinical Outcomes |
| :---: | :---: |
|<img width="1542" height="870" alt="Page 3 Patient Care" src="https://github.com/user-attachments/assets/a1e989b4-8409-4c96-94b8-cd2df13d5f7a" />
| 4. Executive Insights & Recommendations |
| :---: | :---: |
 | <img width="1540" height="867" alt="Page 4 Insights" src="https://github.com/user-attachments/assets/cfcbcc1c-51bd-4739-a3f0-a9d81e2b90cc" />
 |
 

---

## 🎯 Business Problem & Objectives
Healthcare administrators often review patient throughput, insurance billing, and clinical readmission metrics in disconnected reports. This solution consolidates those domains into four focused views to answer key leadership questions:
1. **Operational Throughput:** How are patient admissions and average length of stay trending across departments and admission types?
2. **Financial & Payer Mix:** What proportion of treatment spend is reimbursed by insurance versus borne out-of-pocket by patients, and which diagnoses drive the highest costs?
3. **Clinical Quality & Outcomes:** Which departments and diagnoses experience elevated readmission rates, and how does stay duration impact patient satisfaction?
4. **Actionable Prioritization:** Where should hospital leadership focus discharge planning and cost-containment initiatives?

---

## 🔍 Key Analytical Insights
* **Volume & Capacity:** Tracked **2,970 unique patients** across **3,000 encounters** with an **8.1-day average length of stay**, highlighting seasonal volume peaks and high-throughput clinical units.
* **Payer & Cost Structure:** Of the **\$116.9M** total treatment spend, **86.1% (\$100.6M)** was covered by insurance providers while **\$23.3M (13.9%)** represented direct patient out-of-pocket payments, with *Hypertension* and *Fracture* emerging as top cost drivers.
* **Readmission & Follow-Up Risk:** Identified an overall **14.5% readmission rate** (peaking at **19.1% for Hypertension**) alongside a **58.5% follow-up compliance rate** and an average satisfaction score of **3.0 / 5.0**.

---

## 🛠️ Technical Architecture & Features
* **Star-Schema Data Modeling:** Connected the `Clinical_Data` fact table to a dedicated DAX `Calendar` dimension table (`1:Many` single-direction filtering) and organized all calculations inside a central `_Measures` table.
* **Advanced DAX & Time Intelligence:** Built dynamic Month-over-Month (`MoM %`) variance measures using `DATEADD`, formatted badge strings, and context-aware natural-language executive summaries (`TOPN`, `CONCATENATEX`, `UNICHAR(10)`).
* **Custom UI/UX & App Navigation:**
  * Designed custom high-resolution background wireframes in **PowerPoint** using a unified **Teal (`#0D9488`)**, **Deep Navy (`#0F172A`)**, and **Slate Blue (`#3B82F6`)** palette.
  * Implemented synced rounded-pill slicers (`Month-Year`, `Department`, `Admission Type`, `Insurance Type`) across all pages.
  * Wired up transparent **Page Navigation** buttons on the left sidebar and a global **Reset All Filters** bookmark attached to the settings gear icon.

---

## 📂 Repository Structure
```text
├── data/
│   └── Clinical_Data_3000_Rows.xlsx            # Source dataset
├── docs/
│   └── Clinical_Healthcare_PowerBI_Design_Documentation.pdf
├── images/
│   ├── 01_Overview.png                         # Page 1 screenshot
│   ├── 02_Financials.png                       # Page 2 screenshot
│   ├── 03_Patient_Care.png                     # Page 3 screenshot
│   └── 04_Insights.png                         # Page 4 screenshot
├── wireframes/
│   └── Dashboard_Wireframes.pptx               # Custom PowerPoint UI backgrounds
├── Clinical_Operations_Analytics.pbix          # Complete Power BI Desktop report
└── README.md
```

---

## 🚀 How to Use This Project
1. Clone or download this repository to your local machine.
2. Open `Clinical_Operations_Analytics.pbix` using **Microsoft Power BI Desktop** (free download from Microsoft).
3. Use the **top-right pill slicers** to filter by timeframe, clinical department, admission type, or insurance payer.
4. Click the **left navigation rail icons** (`Ctrl + Click` in Power BI Desktop) to switch between `Overview`, `Financials`, `Patient Care`, and `Insights`, or click the bottom-left **Gear icon** to reset all active filters.

---

## 📬 Connect & Feedback
Built as an end-to-end Healthcare Business Intelligence portfolio project. Feel free to open an issue, fork the repository, or connect on LinkedIn to discuss Power BI, DAX, and healthcare data storytelling!
