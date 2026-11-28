# Sapphire IQ — Smoking and Health Analysis Dashboard

![Dashboard Preview](screenshots/dashboard.png)

## 1. Project Overview
This project presents an interactive, single-page healthcare analytics dashboard built in **Microsoft Power BI Desktop** for **Sapphire IQ**. Using patient-level clinical and lifestyle records, the dashboard examines smoking habits, daily cigarette consumption, cumulative smoking exposure (pack-years), blood pressure risk levels, cholesterol profiles, affected organs, and diagnosed health conditions across regions, genders, and age brackets.

* **Live Preview / Exports:** View the static full-page preview in [`screenshots/dashboard.png`](screenshots/dashboard.png) or inspect the high-resolution single-page export in [`screenshots/dashboard.pdf`](screenshots/dashboard.pdf).
* **Interactive Source File:** Open [`dashboard/Smoking_and_Health_Dashboard.pbix`](dashboard/Smoking_and_Health_Dashboard.pbix) in Power BI Desktop.

---

## 2. Business Objectives Covered
The dashboard directly addresses all four analytical objectives defined in the project brief:

* **Objective 1 — Core Patient & Smoking KPIs:**
  * **1.1** Total number of patients (`Total Patients`)
  * **1.2** Total number of current smokers (`Total Current Smokers`)
  * **1.3** Total number of patients with a recorded affected organ (`Patients with Recorded Organ`)
  * **1.4** Total number of patients with a recorded health condition (`Patients with Health Condition`)
* **Objective 2 — Demographic & Clinical Risk Segmentation (DAX Columns):**
  * **2.1** Categorized patients into chronological age brackets (`18–29`, `30–44`, `45–59`, `60+`)
  * **2.2** Classified blood pressure readings into clinical risk tiers (`Lower Range`, `Elevated`, `High`)
  * **2.3** Grouped lifetime smoking exposure (`Pack_Years`) into exposure tiers (`None (0)`, `Light (0.1–10)`, `Moderate (10.1–25)`, `Heavy (25+)`)
* **Objective 3 — Smoking Behavior & Health Risk Patterns:**
  * **3.1** Compared average daily cigarette consumption across smoking statuses
  * **3.2** Analyzed health condition distribution across diagnosed organs (`Lungs`, `Heart`, `Liver`, `Kidneys`)
  * **3.3** Evaluated overall patient distribution by smoking status (`Current Smoker`, `Former Smoker`, `Never Smoked`)
  * **3.4** Compared average total cholesterol (`mg/dL`) across blood pressure risk categories
* **Objective 4 — Demographic & Exposure Breakdown:**
  * **4.1** Tracked current smoker counts across age groups
  * **4.2** Examined diagnosed health condition share across smoking exposure levels

---

## 3. Data Preparation & DAX Modeling

### Data Inspection & Cleaning (Power Query)
* Imported `Smoking_Health_Analysis.csv` into Power BI Desktop and verified column data types (`Patient_ID` as text/ID, `Age`, `Cigarettes_Per_Day`, `Systolic_BP`, `Diastolic_BP`, and `Total_Cholesterol_mg_dL` as numeric fields, and `Pack_Years` as decimal).
* Checked for duplicate `Patient_ID` records and standardized text categories for `Smoking_Status`, `Diagnosed_Organ`, and `Health_Condition`, keeping explicit non-recorded labels (`"No Recorded Organ Condition"`, `"No Diagnosed Condition"`) intact in the data model while filtering them out on condition-specific visuals where appropriate.

### Calculated Columns (Objective 2)
```dax
Age Group = 
SWITCH(
    TRUE(),
    'Smoking_Health_Analysis'[Age] >= 18 && 'Smoking_Health_Analysis'[Age] <= 29, "18–29",
    'Smoking_Health_Analysis'[Age] >= 30 && 'Smoking_Health_Analysis'[Age] <= 44, "30–44",
    'Smoking_Health_Analysis'[Age] >= 45 && 'Smoking_Health_Analysis'[Age] <= 59, "45–59",
    'Smoking_Health_Analysis'[Age] >= 60, "60+",
    "Unknown"
)

Age Group Sort = 
SWITCH(
    'Smoking_Health_Analysis'[Age Group],
    "18–29", 1,
    "30–44", 2,
    "45–59", 3,
    "60+", 4,
    5
)

BP Risk Category = 
SWITCH(
    TRUE(),
    'Smoking_Health_Analysis'[Systolic_BP] >= 140 || 'Smoking_Health_Analysis'[Diastolic_BP] >= 90, "High",
    ('Smoking_Health_Analysis'[Systolic_BP] >= 120 && 'Smoking_Health_Analysis'[Systolic_BP] <= 139) || 
    ('Smoking_Health_Analysis'[Diastolic_BP] >= 80 && 'Smoking_Health_Analysis'[Diastolic_BP] <= 89), "Elevated",
    "Lower Range"
)

Smoking Exposure Level = 
SWITCH(
    TRUE(),
    'Smoking_Health_Analysis'[Pack_Years] = 0, "None (0)",
    'Smoking_Health_Analysis'[Pack_Years] <= 10, "Light (0.1–10)",
    'Smoking_Health_Analysis'[Pack_Years] <= 25, "Moderate (10.1–25)",
    "Heavy (25+)"
)
```

### DAX Measures (Objectives 1 & 3)
```dax
Total Patients = DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID])

Total Current Smokers = 
CALCULATE(
    [Total Patients],
    'Smoking_Health_Analysis'[Smoking_Status] = "Current Smoker"
)

Patients with Recorded Organ = 
CALCULATE(
    [Total Patients],
    NOT(ISBLANK('Smoking_Health_Analysis'[Diagnosed_Organ])),
    'Smoking_Health_Analysis'[Diagnosed_Organ] <> "No Recorded Organ Condition"
)

Patients with Health Condition = 
CALCULATE(
    [Total Patients],
    NOT(ISBLANK('Smoking_Health_Analysis'[Health_Condition])),
    'Smoking_Health_Analysis'[Health_Condition] <> "No Diagnosed Condition"
)

Avg Cigarettes Per Day = AVERAGE('Smoking_Health_Analysis'[Cigarettes_Per_Day])

Avg Cholesterol = AVERAGE('Smoking_Health_Analysis'[Total_Cholesterol_mg_dL])
```

---

## 4. Key Insights & Findings
*(Update the bracketed placeholders below with the exact numbers displayed on your unfiltered dashboard when all four slicers are set to **All**.)*

1. **Overall Cohort & Smoking Prevalence (Objectives 1 & 3.3):** Out of **`[XXX]` total patients**, **`[XXX]` (`[XX.X]%`)** are active **Current Smokers**, **`[XXX]` (`[XX.X]%`)** are **Former Smokers**, and **`[XXX]` (`[XX.X]%`)** have **Never Smoked**.
2. **Organ Involvement & Diagnosed Conditions (Objectives 1 & 3.2):** A total of **`[XXX]` patients** have a recorded affected organ and **`[XXX]` patients** have a diagnosed health condition, with **`[Top Organ, e.g., Lungs / Heart]`** showing the highest concentration of recorded conditions (led by **`[Top Condition, e.g., COPD / Hypertension]`**).
3. **Daily Cigarette Consumption (Objective 3.1):** Current smokers average **`[XX.X]` cigarettes per day**, whereas former and never smokers record `0` current daily cigarettes.
4. **Cholesterol & Blood Pressure Risk Alignment (Objective 3.4):** Average cholesterol measures **`[XXX]` mg/dL** in the **High** BP risk group, **`[XXX]` mg/dL** in the **Elevated** group, and **`[XXX]` mg/dL** in the **Lower Range** group.
5. **Age Group & Exposure Trends (Objectives 4.1 & 4.2):** The **`[Top Age Group, e.g., 30–44 or 45–59]`** age bracket accounts for the largest share of current smokers (**`[XX]` patients**), while patients in the **Moderate** and **Heavy (25+)** pack-year exposure tiers exhibit a higher concentration of chronic respiratory and cardiovascular diagnoses.

---

## 5. Actionable Recommendations
1. **Targeted Smoking Cessation Programs for Peak Age Brackets:** Prioritize workplace and outpatient cessation counseling, nicotine replacement therapy, and digital check-ins for adults in the **`[30–44 / 45–59]`** age groups, where active smoker volume is highest.
2. **Integrated Cardio-Metabolic Screening:** Because patients in **Elevated** and **High** blood pressure tiers also carry elevated average cholesterol levels, bundle routine lipid panels and blood pressure monitoring during smoking-cessation visits.
3. **Early Pulmonary & Organ Screening for Heavy Exposure Tiers:** Flag patients exceeding **10+ pack-years (`Moderate` and `Heavy` exposure)** for proactive lung function (spirometry) and cardiovascular screenings before acute complications develop.

---

## 6. How to Use the Dashboard
1. Open `dashboard/Smoking_and_Health_Dashboard.pbix` in **Microsoft Power BI Desktop**.
2. Use the **four interactive dropdown slicers** across the top of the page to slice all KPI cards and charts dynamically:
   * **Region:** Filter by geographic region (`Central`, `East`, `North`, `South`, `West`).
   * **Gender:** Filter by patient gender (`Female`, `Male`, `Other`).
   * **Age Group:** Filter by chronological age tier (`18–29`, `30–44`, `45–59`, `60+`).
   * **Smoking Status:** Filter by smoking history (`Current Smoker`, `Former Smoker`, `Never Smoked`).
3. Hover over any bar, column, or donut slice to inspect detailed tooltips, and click the **Clear selections** (eraser) icon on any slicer to reset the view back to the full patient cohort.

---

## 7. Repository Structure
```text
smoking-health-analysis-powerbi/
├── README.md
├── data/
│   └── Smoking_Health_Analysis.csv
├── dashboard/
│   └── Smoking_and_Health_Dashboard.pbix
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```

---

## 8. Limitations & Scope Disclaimer
* **Exploratory Purpose Only:** This analysis is intended strictly for educational and exploratory healthcare reporting; it does not establish clinical diagnoses or prove medical causation.
* **Cross-Sectional Snapshot:** Metrics reflect point-in-time patient records rather than longitudinal follow-up outcomes.
* **Self-Reported Lifestyle Inputs:** Daily cigarette counts and pack-year histories rely on patient reporting and may be subject to recall variance.