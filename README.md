




# Healthcare Dataset Analysis Report

> **A Structured Healthcare Dataset Analysis Using Excel, SQL and PowerBI | Prepared by Victoria Onyenso**

### Key Metrics

* **Total Patients:** **21.491K** 
* **Total Admissions:** **24.579K** 
* **Total Billing Amount:** **630.59M**
* **Average Billing Per Patient:** **29.34K**
* **Average Length of Stay:** **15.50** days









## Table of Contents

1. [Introduction](#1-introduction)
2. [Executive Summary](#2-executive-summary)
3. [Data Description](#3-data-description)
4. [Methodology](#4-methodology)
5. [Analysis and Findings](#5-analysis-and-findings)
6. [Key Insights](#6-key-insights)
7. [Recommendations](#7-recommendations)
8.  [Limitations](#8-limitations)
9. [Conclusion](#9-conclusion)
10.  [Appendix](#10-appendix)







## 1. Introduction

## Domain and Context
This project utilizes the synthetic *Healthcare Dataset* (`healthcare_dataset.csv`). The dataset captures patients hospital admission records across multiple variables encompassing patient demographics (`Name`, `Age`, `Gender`, `Blood Type`), clinical profiles (`Medical Condition`, `Medication`, `Test Results`), admission logistics (`Date of Admission`, `Discharge Date`, `Admission Type`, `Room Number`, `Doctor`, `Hospital`), and financial details (`Insurance Provider`, `Billing Amount`).

In real-world hospital networks, unscheduled emergency admissions strain ward capacity, prolonged patient stays tie up bed space and variations in treatment costs directly impact insurance reimbursements. Analyzing these operational, clinical, and financial dimensions together gives healthcare administrators an evidence based view of resource utilization and insurance provider dynamics

## Background and Purpose of Study
Hospital groups continuously balance two competing pressures: **maintaining sufficient bed availability and clinical staffing** for incoming patients while **securing fair, predictable reimbursement agreements with insurance providers**. Without a unified view of what drives admission volume, length of stay and billed charges, leadership risks ward troubles during seasonal admission surges, inefficient staffing across seasonal, admission surges and suboptimal contract terms with major insurance providers

The purpose of this study is to clean, structure, and analyze patient admission and billing records  to answer core operational and financial questions for hospital leadership


### Key Business Questions Answered

1. **Physician Performance & Length of Stay:** Do longer hospital stays generate higher revenue, or is total billing Amount driven by how many patients a doctor treats?
2. **Hospital & Facility Revenue:** How do patient admission numbers and average billing Amount affect total revenue across different hospitals?
3. **Chronic Conditions & Bed Use:** Which medical conditions take up the most inpatient bed space, and is that driven by longer stays or more frequent admissions?
4. **Patient Age & Ward Demand:** Which patient age groups put the greatest demand on hospital beds, and how do their length of stay and turnover patterns differ?
5. **Unplanned vs. Planned Admissions:** How much of the hospital's bed capacity is taken up by unscheduled Urgent and Emergency visits versus planned care?
6. **Monthly & Seasonal Trends:** How does patient admission volume change from month to month, and when are the busiest and quietest times for staffing and maintenance?
7. **Medication Billing Impact:** Which medications generate the highest total billing, and how much does drug choice change a patient's overall bill?
8. **Insurance Provider Performance:** How does total revenue and average per-patient billing compare across different insurance providers, including commercial insurers and Medicare?











The project was carried out as a multi-tool data analytics project using:

- **Microsoft Excel** — initial data inspection and cleaning, Duplicate Checks, Sheet organization, and pivot charts
- **SQL Server Management Studio (SSMS) & SQLite** — structured queries, and default-rate breakdowns
- **Power BI** — interactive dashboarding, Visual KPI tracking, Slicers



### 2. Executive Summary

This report reviews **24,579** hospital admissions, representing **630,586,250.89** in total billing amount and **380,860** total bed-days. Overall, hospital revenue and bed use are driven mainly by **how many patients are treated and how quickly beds turn over**, rather than longer hospital stays or higher prices per visit.

#### Key Findings
* **Treating More Patients Generates More Revenue Than Longer Stays:** Doctors who handle more admissions with shorter stays—like John Smith (**313,339.36** across **11** admissions)—bring in more total billing than doctors whose patients stay longer.
* **Patient Volume vs. average billing Amount Across Hospitals:** High admission volume hospitals like Johnson PLC (**655,584.18** across **21** admissions) and Ltd Smith (**465,114.51** across **20** admissions) lead overall billing amount through steady patient flow, while average billing Amount help boost revenue at smaller admission volume hospitals like LLC Johnson (**35,287.57** average bill).
* **Two Conditions and Two Age Groups Use Most of the Beds:** **Arthritis** (**65,271** bed-days) and **Hypertension** (**64,385** bed-days) take up about **34%** (**129,656** bed-days) of all inpatient bed capacity. By age, **Seniors (65+)** (**113,162** bed-days; **15.55**-day average stay) and **Young Adults (18–35)** (**98,184** bed-days; **15.41**-day average stay) make up **55.54%** of all admissions and **55.49%** of total bed-days.
* **Most Admissions Are Unplanned:** **65.91%** (**16,200**) of admissions arrive without an appointment—with **Urgent** visits (**33.49%**) slightly higher than **Emergency** visits (**32.42%**) leaving **34.09%** for elective care. 
* **Consistent Billing Across Medications and Insurers:** Average bills stay nearly the same across all medications (**25,145.33** to **25,948.62**, within **3.1%**, with **Penicillin** leading total billing Amount at **127.80M**).
Across all insurance providers (**25,568.47** to **25,737.00**, less than **0.7%** difference, with **Cigna** leading total billing Amount at **127.40M**).

#### Action Plan
* **Speed Up Discharges and Bed Turnover:** Longer hospital stays do not lead to higher total revenue. Instead, doctors who treat more patients with shorter stays, like John Smith (**313,339.36** across **11** admissions), generate the most billing. Focus on discharging patients safely and quickly to free up beds and increase patient flow.
* **Balance High Patient Volume with Strong Revenue:** Support high-volume facilities like Johnson PLC and Ltd Smith in keeping patient numbers high, while improving billing efficiency at lower-volume facilities so overall revenue stays stable.
* **Focus Preventative Care on Arthritis and Hypertension:** **Arthritis** (**65,271** bed-days) and **Hypertension** (**64,385** bed-days) take up roughly **34%** of all hospital bed capacity (**129,656** out of **380,860** bed-days). Improve outpatient check-ups and medication follow-ups for these two conditions to prevent repeat hospital stays.
* **Match Ward Workflows to Patient Age Groups:** Set up stronger discharge planning and long-stay support for **Seniors (65+)** (**113,162** bed-days; **15.55**-day average stay), while creating faster admission and discharge processes for **Young Adults (18–35)** (**98,184** bed-days; **15.41**-day average stay).
* **Protect Scheduled Surgeries from Unplanned Arrivals:** Because **65.91%** (**16,200**) of admissions arrive without an appointment—and **Urgent** cases (**33.49%**) slightly outnumber **Emergency** cases (**32.42%**) set aside dedicated beds for scheduled procedures and direct urgent cases to outpatient clinics so planned care is not canceled.
* **Plan Staffing and Maintenance Around Monthly Demand:** Ensure full staffing ahead of **March (2,138)** and during busy months like **August (2,212)** and **January**. Schedule equipment repairs and staff leave during slower months like **February** and **April (1,942)**.
* **Control Pharmacy Costs Through Bulk Purchasing:** Since average patient bills vary by only **3.1%** across medications (**25,145.33** to **25,948.62**) and **Penicillin** leads total billing (**127.80M**) due to high usage, review prescribing habits and negotiate bulk discounts for top used drugs.
* **Maintain Strong Relationships Across All Insurance Providers:** Keep balanced contracts with all five insurers, since each brings in roughly the same average billing amount (**25,568.47** to **25,737.00**, less than **0.7%** difference) across both commercial insurers and **Medicare**, while continuing to support strong patient volume from top partners like **Cigna**.















## 3. Data Description 

## Dataset Overview

The dataset (`healthcare_dataset.csv`) contains **55,500 rows** and **15 columns** (expanded to **54,860 validated rows** and **17 columns** after cleaning representing patient demographics, clinical diagnoses, hospital stay, and insurer billing records.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Name` | String | Full name of the admitted patient (standardized to proper title case) |
| `Age` | Integer | Age of the patient at admission (`13`–`89` years) |
| `Gender` | String | Patient gender category (`Male`, `Female`) |
| `Blood Type` | String | Patient blood group (`A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, `O-`) |
| `Medical Condition` | String | Primary clinical diagnosis (`Arthritis`, `Asthma`, `Cancer`, `Diabetes`, `Hypertension`, `Obesity`) |
| `Date of Admission` | Date (`YYYY-MM-DD`) | Date the patient was admitted to the hospital (`2019-05-08` to `2024-05-07`) |
| `Doctor` | String | Attending physician assigned to the patient's admission |
| `Hospital` | String | Name of the healthcare facility where care was provided |
| `Insurance Provider` | String | Payer covering the admission (`Aetna`, `Blue Cross`, `Cigna`, `Medicare`, `UnitedHealthcare`) |
| `Billing Amount` | Decimal | Total billed charge for the hospital stay  (rounded to 2 decimal places) |
| `Room Number` | Integer | Hospital room number assigned during the inpatient stay |
| `Admission Type` | String | Urgency classification of the visit (`Elective`, `Emergency`, `Urgent`) |
| `Discharge Date` | Date (`YYYY-MM-DD`) | Date the patient was discharged (`2019-05-09` to `2024-06-06`) |
| `Medication` | String | Prescribed medication administered during care (`Aspirin`, `Ibuprofen`, `Lipitor`, `Paracetamol`, `Penicillin`) |
| `Test Results` | String | Diagnostic laboratory/clinical test outcome (`Normal`, `Abnormal`, `Inconclusive`) |
| `Length_of_Stay` *(Derived)* | Integer | Total inpatient duration in days (`Discharge Date - Date of Admission`, ranging from `1` to `30` days) |
| `Age_Group` *(Derived)* | String | Standardized demographic age bracket (`0-17`, `18-35`, `36-50`, `51-65`, `65+`) |

## Data Cleaning

To ensure analytical reproducibility, the raw dataset underwent a multi-step transformation across structured Excel worksheets (`Raw_Data`, `Clean_Data`, and `Final_Data`):

### 1. Worksheet Architecture & Row Retention
* **Imported `healthcare_dataset.csv` (`A1:O55501`, `55,500` rows × `15` columns)** into `Raw_Data` as an unaltered baseline. Created `Clean_Data` (`A1:Q55501`) to execute text standardization
* **Analysis Ready Dataset (`Final_Data`):** Extracted **`54,860` validated records** (`A1:Q54861`) into `Final_Data` after removing **`534` exact duplicate rows** and **`106` negative billing records** (`Billing Amount <= 0`).

### 2. Baseline Rule Checks & Text Standardization
* **Completeness :** checked columns `A:O` for missing/blank cells (`0` found) and exact duplicate rows (`534` found and removed, leaving `54,966` unique records).
* **Text Standardization:**
  * Standardized mixed-case patient names in `Name` using `TRIM(PROPER())` across all `55,500` records (e.g., `Bobby JacksOn` $\rightarrow$ `Bobby Jackson`).
  * Cleaned `4,776+` inconsistent `Hospital` entries by stripping extra whitespace, trailing punctuation (`,`, `.`, `-`), and stray leading or trailing `"and"` connectors.
* **Financial & Date Consistency:**
  * Flagged and excluded **`106` records** with negative `Billing Amount` values (`< 0`, down to `-2,008.49`; `0` zero  records existed) so invalid entries would not distort `SUM` or `AVG` revenue calculations, then rounded valid amounts to `2` decimal places.
  * Validated `Date of Admission` and `Discharge Date` formatting (`YYYY-MM-DD`) and confirmed `Discharge Date > Date of Admission` across all `54,860` records (`0` date anomalies).

### 3. Derived Clinical & Demographic Bands
Standardized continuous patient attributes to support Excel Pivot Table grouping, SQL aggregation, and Power BI slicing:

| Derived Feature | Grouping Logic & Thresholds |
| :--- | :--- |
| `Length_of_Stay` | Computed as `Discharge Date - Date of Admission` (`1` to `30` days; cohort mean = `15.50` days) to measure inpatient bed-day alongside raw admission counts. |
| `Age_Group` | Pediatric (`0–17`), Young Adult (`18–35`), Middle Adult (`36–50`), Older Adult (`51–65`), Senior (`65+`) |





## 4. Methodology

### Analytical Tools

This project uses a multi-stage analytical workflow combining Excel and Pivot Table analysis, SQL querying, and interactive Power BI reporting across a **55,500-row × 15-column** healthcare dataset (`healthcare_dataset.csv`, `54,860` validated rows × `17` columns post-cleaning).

| Stage | Tool | Core Activities & Deliverables |
| :--- | :--- | :--- |
| **1. Data Preparation & Exploratory Analysis** | **Microsoft Excel** (`Raw_Data`, `Clean_Data`, `Final_Data`, `PivotTables`) | Imported `healthcare_dataset.csv`; standardized names and hospital labels; removed `534` duplicates and `106` negative billing records; created`Length_of_Stay` and `Age_Group` column; built Pivot Tables for length of stay, insurer, provider, medications, test results, and physician workload. |
| **2. Operational & Revenue Querying** | **SQL** | Queried the cleaned admission records to aggregate admissions, total and average length of stay (bed-days), total and average billing amounts, and subgroup breakdowns across conditions, payers, age bands, and facilities. |
| **3. Interactive Visualization** | **Microsoft Power BI** | Modeled the cleaned dataset to build interactive executive dashboards, KPI cards (`Total Patients`, `Total Billing`, `Average Billing per Patient`, `Average Length of Stay`), and cross-filtering visuals across time, demographics, care settings, and insurers. |

### Excel Functions and Tools Used

1. **`TRIM()` & `PROPER()`:** Used to clean excess spaces and standardize text casing across patient names and facility labels.
2. **`IF()`:** Used to apply conditional logic when categorizing age brackets (`Age_Group`) .
3. **`COUNT()` & `COUNTIF()`:** Used to count admissions across medical conditions, admission types, age groups, insurance providers, test outcomes, and doctors.
4. **`SUM()` :** Used to calculate total billed Amount, total admission.
5. **`AVERAGE`:** Used to compute average length of stay and average billing per admission across insurance providers and physicians.
6. **Pivot Tables:** Used to summarize, filter, sort, and admission volume, bed-days, length of stay, and billing amounts for hospital capacity and insurer.

### SQL Expressions / Logic and Purpose in Analysis

| SQL Expression / Logic | Purpose in Analysis |
| :--- | :--- |
| `COUNT(*)` / `COUNT(Name)` with `GROUP BY` | Measures patient admission counts by `Medical Condition`, `Admission Type`, `Age_Group`, `Insurance Provider`, `Hospital`, `Medication`, `Test Results`, and `Doctor`. |
| `SUM(Length_of_Stay)` & `AVG(Length_of_Stay)` | Quantifies total bed-days occupied and average stay duration per condition, age group, admission type, and physician. |
| `SUM(Billing Amount)` & `AVG(Billing Amount)` | Evaluates total billed revenue and average cost per stay across insurers, medical conditions, age brackets, facilities, and test outcomes. |






## 5. Analysis and Findings


#DASHBOARD OVERVIEW
<img width="922" height="498" alt="image" src="https://github.com/user-attachments/assets/9111485b-d2a4-495c-b177-30f62b92ff37" />



### 1. Bed Capacity & Length of Stay by Medical Condition

Across the analyzed patient records (**380,860** total bed-days and an overall average stay of **15.50 days**), bed occupancy is distributed steadily across all six chronic conditions rather than being concentrated in a single diagnosis.

| Medical Condition | Total Length of Stay (Bed-Days) | Average Length of Stay (Days) |
| :--- | :---: | :---: |
| **Arthritis** | `65,271` | `15.53` |
| **Hypertension** | `64,385` | `15.54` |
| **Asthma** | `63,297` | `15.58` |
| **Cancer** | `63,184` | `15.56` |
| **Diabetes** | `62,504` | `15.35` |
| **Obesity** | `62,219` | `15.41` |
| **Grand Total** | **`380,860`** | **`15.50`** |

#### Key Hospital Findings 
* **Total Bed Demand Is Led by Arthritis and Hypertension:** **Arthritis** consumes the largest share of inpatient capacity at **`65,271` bed-days** (`15.53` days average), followed closely by **Hypertension** at **`64,385` bed-days** (`15.54` days average). Together, these two conditions account for **`129,656` bed-days**.
  
* **Longest Average Stays Occur in Asthma and Cancer:** **Asthma** records the longest average stay at **`15.58` days** (`63,297` total bed-days), closely followed by **Cancer** at **`15.56` days** (`63,184` total bed-days). Longer patient bed stays tie up beds increasing ward congestion risk when admissions surge.
  
* **Diabetes** has the shortest average stay at **`15.35` days** (`62,504` total bed-days), while **Obesity** records the lowest cumulative bed-days at **`62,219`** (`15.41` days average).




### 2. Bed Capacity & Length of Stay by Age Group

Across the **24,579** analyzed adult admissions (**380,860** total bed-days and an overall average stay of **15.50 days**), inpatient bed demand is heavily concentrated in the **`65+`** senior group, followed by the **`18–35`** young adult age group.

| Age Group | Number of Admissions | Total Bed Stay (Bed-Days) | Average Bed Stay (Days) |
| :--- | :---: | :---: | :---: |
| **65+** | `7,279` | `113,162` | `15.55` |
| **18–35** | `6,371` | `98,184` | `15.41` |
| **36–50** | `5,456` | `84,816` | `15.55` |
| **51–65** | `5,473` | `84,698` | `15.48` |
| **Grand Total** | **`24,579`** | **`380,860`** | **`15.50`** |

#### Key Hospital Findings 
* **Seniors (`65+`) Drive the Heaviest Overall Bed Demand:** The **`65+`** group has the highest admission count (**`7,279`**), the largest  bed occupancy (**`113,162` bed-days**), and the longest average stay (**`15.55` days**).
  
* **Young Adults (`18–35`) Rank Second Through High Admission Volume:** The **`18–35`** age group accounts for the second-highest admissions (**`6,371`**) and total bed stay (**`98,184` bed-days**), despite having the fastest bed turnover (**`15.41` days** average stay). Together, **`65+`** and **`18–35`** account for **`211,346` bed-days**—more than half of all inpatient bed occupancy.
* **Middle-Aged (`36–50`) and Older Adults (`51–65`) :** Both show nearly identical admission counts (**`5,456`** vs. **`5,473`**) and cumulative bed-days (**`84,816`** vs. **`84,698`**). Notably, **`36–50`** patients match seniors in average stay length (**`15.55` days**), indicating that while they are admitted less frequently, their inpatient episodes require comparable recovery durations.




### 3. Unscheduled vs. Planned Admission Capacity (`Admission Type`)

Across the **24,579** analyzed admissions, patient intake is split  across the three admission categories. (`65.91%`) of total hospital demand is unscheduled** (`Emergency` + `Urgent`) compared to  (`34.09%`) planned** (`Elective`).

| Admission Type | Number of Admissions | Percentage of Admissions |
| :--- | :---: | :---: |
| **Elective** *(Planned)* | `8,379` | `34.09%` |
| **Urgent** *(Unscheduled)* | `8,232` | `33.49%` |
| **Emergency** *(Unscheduled)* | `7,968` | `32.42%` |
| **Grand Total** | **`24,579`** | **`100.00%`** |

#### Key Hospital Insights
* **About(`65.91%`) of Bed Capacity  Accommodate Unscheduled Demand:** Combining **Urgent** (**`8,232`** admissions; **`33.49%`**) and **Emergency** (**`7,968`** admissions; **`32.42%`**) produces **`16,200` unscheduled admissions**.



 ### 4. Monthly Admission Surge Periods

Across the **24,579** analyzed admissions with notable seasonal peaks in **August** and **March** and quieter periods in **February** and **April**.

| Month of Admission | Number of Admissions | Share of Annual Admissions |
| :--- | :---: | :---: |
| **Jan** | `2,090` | `8.50%` |
| **Feb** | `1,898` | `7.72%` |
| **Mar** | `2,138` | `8.70%` |
| **Apr** | `1,942` | `7.90%` |
| **May** | `2,032` | `8.27%` |
| **Jun** | `2,085` | `8.48%` |
| **Jul** | `2,076` | `8.45%` |
| **Aug** | `2,212` | `9.00%` |
| **Sep** | `1,982` | `8.06%` |
| **Oct** | `2,083` | `8.47%` |
| **Nov** | `2,012` | `8.19%` |
| **Dec** | `2,029` | `8.26%` |
| **Grand Total** | **`24,579`** | **`100.00%`** |

#### Key Hospital Findings 
* **August and March Drive the Highest Admission Surges:** **August** is the busiest month with **`2,212` admissions**. *March** ranks second at **`2,138` admissions** (`8.70%`), followed by **January** (`2,090`; `8.50%`)
  
* **February and April Record the Lowest Intake:** **February** has the lowest volume at **`1,898` admissions** (`7.72%`, followed by **April** (`1,942`; `7.90%`) and **September** (`1,982`; `8.06%`).
  


### 5. Billing Performance by Medication

Across the **24,579** analyzed admissions (**630,586,250.89** in total billed charges and an overall average bill of **25,655.49**), total billing is distributed evenly across all five medications (each contributing roughly **20%** of total revenue), with **Penicillin** leading cumulative billing and **Paracetamol** recording the highest average bill per admission.

| Medications | Total Billing Amount | Average Billing Amount |
| :--- | :---: | :---: |
| **Penicillin** | `127,802,734.63` | `25,586.13` |
| **Ibuprofen** | `126,721,422.45` | `25,787.84` |
| **Paracetamol** | `126,681,140.11` | `25,948.62` |
| **Lipitor** | `125,098,000.76` | `25,145.33` |
| **Aspirin** | `124,282,952.94` | `25,822.35` |
| **Grand Total** | **`630,586,250.89`** | **`25,655.49`** |

#### Key Hospital Findings 
* **Penicillin** generates the highest total billing Amount at **`127,802,734.63`**
  
* **Paracetamol Has the Highest Average Billing Amount While Lipitor Has the Lowest:** **Paracetamol** records the highest average billing amount per admission at **`25,948.62`** (`126,681,140.11` total), followed by **Aspirin** (**`25,822.35`**) and **Ibuprofen** (**`25,787.84`**). **Lipitor** has the lowest average billing amount at **`25,145.33`** (`125,098,000.76` total)
  





### 6. Billing Performance by Age Group

Across the **24,579** analyzed admissions (**630,586,250.90** in total billing and an overall average bill of **25,655.49**), cumulative billing is led by the **`65+`** and **`18–35`** age groups due to their higher admission counts, while average billing per admission stays nearly identical across all four groups.

| Age Group | Total Billing Amount | Average Billing Amount | Admissions |
| :--- | :---: | :---: | :---: |
| **65+** | `186,285,403.50` | `25,592.17` | `7,279` |
| **18–35** | `163,100,492.30` | `25,600.45` | `6,371` |
| **51–65** | `140,884,786.00` | `25,741.78` | `5,473` |
| **36–50** | `140,315,569.10` | `25,717.66` | `5,456` |
| **Grand Total** | **`630,586,250.90`** | **`25,655.49`** | **`24,579`** |

#### Key Findings
* **`65+` and `18–35` Lead Total Billing: Amount ** **`65+`** generates the highest total billing at **`186,285,403.50`** (`7,279` admissions), followed by **`18–35`** at **`163,100,492.30`** (`6,371` admissions). Together, these two groups account for **`349,385,895.80`** (`55.41%`) of total billing Amount.
* **Admission Volume Drives Total Billing: Amount ** Average billing amount per admission varies by only **`149.61`** across all age groups (`25,592.17` to `25,741.78`). Higher total billing Amount in **`65+`** and **`18–35`** is therefore driven by higher admission volume (`7,279` and `6,371`) rather than higher average bills per admission.
  
* **`51–65` and `36–50` Have the Highest Average Billing: Amount ** **`51–65`** records the highest average billing Amount per admission at **`25,741.78`** (`140,884,786.00` total across `5,473` admissions), followed closely by **`36–50`** at **`25,717.66`** (`140,315,569.10` total across `5,456` admissions), while **`65+`** records the lowest average billing amount at **`25,592.17`**.





### 7. Billing Performance & Admissions by Medical Condition

Across all six medical conditions (**24,579** total admissions), total billing Amount is **`630,586,250.90`** with an overall average billing amount of **`25,655.49`** (`25,655.48846`).

| Medical Condition | Total Billing Amount | Average Billing Amount | Number of Admissions |
| :--- | :---: | :---: | :---: |
| **Arthritis** | `107,172,209.60` | `25,505.05` (`25,505.0475`) | `4,202` |
| **Hypertension** | `105,892,060.70` | `25,559.27` (`25,559.27122`) | `4,143` |
| **Asthma** | `104,896,091.10` | `25,817.40` (`25,817.39874`) | `4,063` |
| **Diabetes** | `104,857,365.90` | `25,750.83` (`25,750.8266`) | `4,072` |
| **Obesity** | `104,661,947.50` | `25,919.25` (`25,919.25396`) | `4,038` |
| **Cancer** | `103,106,576.20` | `25,389.45` (`25,389.45486`) | `4,061` |
| **Grand Total** | **`630,586,250.90`** | **`25,655.49`** (`25,655.48846`) | **`24,579`** |

#### Key Findings
* **Highest Total Billing Amount & Admissions:** **Arthritis** has the highest total billing amount at **`107,172,209.60`** and the highest number of admissions at **`4,202`**, followed by **Hypertension** at **`105,892,060.70`** and **`4,143`** admissions.
* **Lowest Total Billing Amount & Admissions:** **Cancer** has the lowest total billing amount at **`103,106,576.20`** (`4,065,633.40` below **Arthritis**), while **Obesity** has the lowest number of admissions at **`4,038`** (`164` fewer than **Arthritis**).
  
* **Highest Average Billing Amount:** **Obesity** has the highest average billing amount at **`25,919.25`** (`25,919.25396`), which is **`263.77`**  followed by **Asthma** at **`25,817.40`** (`25,817.39874`) and **Diabetes** at **`25,750.83`** (`25,750.8266`).
  
* **Lowest Average Billing Amount:** **Cancer** has the lowest average billing amount at **`25,389.45`** (`25,389.45486`).







### 8. Billing Performance & Admissions by Insurance Provider

Across all five insurance providers (**24,579** total admissions), total billing is **`630,586,250.90`** with an overall average billing amount of **`25,655.49`** (`25,655.48846`).

| Insurance Provider | Total Billing Amount | Average Billing Amount | Number of Admissions |
| :--- | :---: | :---: | :---: |
| **Cigna** | `127,395,920.70` | `25,669.14` (`25,669.13573`) | `4,963` |
| **UnitedHealthcare** | `126,811,897.70` | `25,686.02` (`25,686.02344`) | `4,937` |
| **Blue Cross** | `126,461,655.60` | `25,568.47` (`25,568.47059`) | `4,946` |
| **Aetna** | `125,056,067.60` | `25,737.00` (`25,736.99682`) | `4,859` |
| **Medicare** | `124,860,709.40` | `25,617.71` (`25,617.70813`) | `4,874` |
| **Grand Total** | **`630,586,250.90`** | **`25,655.49`** (`25,655.48846`) | **`24,579`** |

#### Key Findings
* **Highest Total Billing & Admissions:** **Cigna** has the highest total billing amount at **`127,395,920.70`** and the highest number of admissions at **`4,963`**, followed by **UnitedHealthcare** in total billing at **`126,811,897.70`** (`4,937` admissions) and **Blue Cross** in admissions at **`4,946`** (`126,461,655.60` total billing).
* **Lowest Total Billing & Admissions:** **Medicare** has the lowest total billing amount at **`124,860,709.40`** (`4,874` admissions), which is **`2,535,211.30`** below **Cigna**, while **Aetna** has the lowest number of admissions at **`4,859`** (`104` fewer than **Cigna**).
* **Highest Average Billing Amount:** **Aetna** has the highest average billing amount at **`25,737.00`** (`25,736.99682`), which is **`81.51`** above the grand total average (`25,655.48846`), followed by **UnitedHealthcare** at **`25,686.02`** (`25,686.02344`) and **Cigna** at **`25,669.14`** (`25,669.13573`).
* **Lowest Average Billing Amount:** **Blue Cross** has the lowest average billing amount at **`25,568.47`** (`25,568.47059`), which is **`168.53`** lower than **Aetna** and **`87.02`** below the grand total average (`25,655.48846`), below **Medicare** at **`25,617.71`** (`25,617.70813`).



### 9. Length of Stay, Admissions, and Billing Amount by Top 16 Doctors

Across the top 16 doctors (**130** total admissions), total length of stay is **`1,924`** with an overall average length of stay of **`14.8`** and a total billing amount of **`3,273,910.55`**.

| Doctors | Total Length of Stay | Average of Length of Stay | Number of Admissions | Total Billing Amount |
| :--- | :---: | :---: | :---: | :---: |
| **Michael Smith** | `170` | `15.45` | `11` | `309,027.08` |
| **William Johnson** | `152` | `21.71` | `7` | `219,304.95` |
| **Robert Smith** | `146` | `16.22` | `9` | `273,241.71` |
| **Michael Johnson** | `141` | `17.63` | `8` | `182,262.34` |
| **Melissa Smith** | `139` | `19.86` | `7` | `197,992.33` |
| **Michael Williams** | `137` | `17.13` | `8` | `114,350.83` |
| **Matthew Smith** | `131` | `13.10` | `10` | `251,879.10` |
| **John Smith** | `128` | `11.64` | `11` | `313,339.36` |
| **Christopher Williams** | `114` | `16.29` | `7` | `182,084.70` |
| **James Smith** | `113` | `14.13` | `8` | `236,629.44` |
| **Rachel Smith** | `110` | `15.71` | `7` | `159,712.73` |
| **Daniel Smith** | `100` | `14.29` | `7` | `179,135.80` |
| **Christopher Smith** | `97` | `10.78` | `9` | `215,062.55` |
| **Daniel Johnson** | `90` | `12.86` | `7` | `159,051.41` |
| **David Johnson** | `80` | `11.43` | `7` | `185,568.75` |
| **Michael Davis** | `76` | `10.86` | `7` | `95,267.47` |
| **Grand Total** | **`1,924`** | **`14.8`** | **`130`** | **`3,273,910.55`** |

#### Key Findings
* **Highest & Lowest Total Length of Stay:** **Michael Smith** has the highest total length of stay for patients at **`170`** (`11` admissions), followed by **William Johnson** at **`152`** (`7` admissions) and **Robert Smith** at **`146`** (`9` admissions). **Michael Davis** has the lowest total length of stay for patients at **`76`** (`7` admissions), which is **`94`** lower than **Michael Smith**.
  
* **Highest & Lowest Average Length of Stay:** **William Johnson** has the highest average length of stay for patients at **`21.71`** (`152` across `7` admissions), followed by **Melissa Smith** at **`19.86`** (`139` across `7` admissions). **Christopher Smith** has the lowest average length of stay for patients at **`10.78`** (`97` across `9` admissions), which is **`10.93`** lower than **William Johnson**
  
* **Highest & Lowest Admissions:** **Michael Smith** and **John Smith** are tied for the highest number of admissions at **`11`** each, followed by **Matthew Smith** at **`10`**, while eight doctors are tied at the lowest count of **`7`** admissions (**William Johnson**, **Melissa Smith**, **Christopher Williams**, **Rachel Smith**, **Daniel Smith**, **Daniel Johnson**, **David Johnson**, and **Michael Davis**).
  
* **Highest & Lowest Total Billing Amount:** **John Smith** has the highest total billing amount at **`313,339.36`** (`11` admissions), followed closely by **Michael Smith** at **`309,027.08`** (`11` admissions) and **Robert Smith** at **`273,241.71`** (`9` admissions). **Michael Davis** has the lowest total billing amount at **`95,267.47`** (`7` admissions), which is **`218,071.89`** lower than **John Smith**.







### 10. Billing Performance & Admissions by Hospital

Across all 10 hospitals (**155** total admissions), total billing amount is **`4,251,871.64`** with an overall average billing amount of **`27,431.43`**.

| Hospitals | Total Billing Amount | Number of Admissions | Average Billing Amount |
| :--- | :---: | :---: | :---: |
| **Johnson PLC** | `655,584.18` | `21` | `31,218.29` |
| **Ltd Smith** | `465,114.51` | `20` | `23,255.73` |
| **Smith PLC** | `452,423.50` | `16` | `28,276.47` |
| **Johnson Inc** | `413,300.47` | `16` | `25,831.28` |
| **LLC Johnson** | `388,163.28` | `11` | `35,287.57` |
| **Williams LLC** | `386,224.73` | `14` | `27,587.48` |
| **Johnson LLC** | `385,041.38` | `13` | `29,618.57` |
| **Smith Group** | `371,192.81` | `16` | `23,199.55` |
| **Smith Ltd** | `370,724.14` | `16` | `23,170.26` |
| **Johnson Sons** | `364,102.64` | `12` | `30,341.89` |
| **Grand Total** | **`4,251,871.64`** | **`155`** | **`27,431.43`** |

#### Key Findings
* **Highest & Lowest Total Billing Amount:** **Johnson PLC** has the highest total billing amount at **`655,584.18`** (`21` admissions), followed by **Ltd Smith** at **`465,114.51`** (`20` admissions) and **Smith PLC** at **`452,423.50`** (`16` admissions). **Johnson Sons** has the lowest total billing amount at **`364,102.64`** (`12` admissions), which is **`291,481.54`** lower than **Johnson PLC**.
  
* **Highest & Lowest Number of Admissions:** **Johnson PLC** has the highest number of admissions at **`21`**, followed by **Ltd Smith** at **`20`**, while four hospitals are tied at **`16`** admissions each (**Johnson Inc**, **Smith Group**, **Smith Ltd**, and **Smith PLC**). **LLC Johnson** has the lowest number of admissions at **`11`** (`10` fewer than **Johnson PLC**).
* **Highest & Lowest Average Billing Amount:** **LLC Johnson** has the highest average billing amount at **`35,287.57`** (`388,163.28` across `11` admissions), which is **`7,856.14`** above the grand total average (`27,431.43`), followed by **Johnson PLC** at **`31,218.29`**. **Smith Ltd** has the lowest average billing amount at **`23,170.26`** (`370,724.14` across `16` admissions), which is **`12,117.31`** lower than **LLC Johnson** and **`4,261.17`** below the grand total average (`27,431.43`).





#### 6. Key Insights 

### 1. Physician Billing & Length of Stay
* **Longer Hospital Stays Do Not Automatically Generate Higher Billing: ** William Johnson (**152** total days; **21.71** average day stay) and Melissa Smith (**139** total days; **19.86** average day stay)  with lesser total billing Amount 

Yet John Smith generates the highest total billing (**313,339.36**) with a much shorter average stay, proving that total revenue is driven by **patient admission volume)** rather than prolonged inpatient stays.
* **High-Volume Doctors Anchor Top Revenue:** John Smith (**313,339.36**) and Michael Smith (**309,027.08**) lead all physicians in total billing because they account for the highest admission volume (**11** each), followed by Robert Smith (**273,241.71** across **9** admissions). Together, the top two admission leaders generate **622,366.44** in total billing.

---

### 2. Hospital Revenue Dynamics
* **High Patient Volume Drives Top Total Revenue Even When Average Billing Amount Is Low:** Johnson PLC leads both admissions (**21**) and total billing Amount (**655,584.18**), combining high billing Amount with an average bill per admission (**31,218.29** vs. the **27,431.43** overall average). Meanwhile, Ltd Smith ranks second in total billing Amount(**465,114.51**) strictly due to high admission volume (**20** admissions), even though its average billing Amount is low.
  


---

### 3. Chronic Medical Conditions & Bed Occupancy
* **Admission Counts Volume Drive Medical Conditions Occupancy:** Average length of stay is virtually identical across all six chronic conditions. Because stay durations are almost identical, differences in total bed occupancy (**62,219** to **65,271** bed-days) are driven by patient admission counts rather than individual patients staying longer for a specific diagnosis.
* **Two Chronic Conditions Account for majority of Total Bed Capacity:** Arthritis (**65,271** bed-days; **15.53**-day average) and Hypertension (**64,385** bed-days; **15.54**-day average) together have **129,656** bed-days. roughly **34%** of the entire **380,860** bed-day capacity making them the primary drivers of ongoing inpatient bed demand.

---

### 4. Patient Age Demographics 
* **Two Age Groups Drive majority of All Inpatient Capacity:** Together, Seniors (65+) (**7,279** admissions; **113,162** bed-days) and Young Adults (18–35) (**6,371** admissions; **98,184** bed-days) account for **13,650** admissions (**55.54%**) and **211,346** bed-days (**55.49%** of total inpatient occupancy), meaning ward capacity planning is dependent on these two age groups.
* ** Seniors (65+) create  pressure through both high admission volume (**7,279**) and the longest average stay (**15.55** days), resulting in the highest cumulative bed occupancy (**113,162** bed-days). Also Young Adults (18–35) rank second in total bed-days (**98,184**) through high admission frequency (**6,371** visits) while maintaining the fastest bed turnover (**15.41**-day average stay), as they have rapid admission rate and-discharge.
  


---

### 5. Admission Types & Unscheduled Bed Demand
* ** Exactly **65.91%** (**16,200** admissions) occur without prior scheduling, leaving the hospital with limited control over when most of its beds are filled.
* **Urgent Cases Outnumber True Emergencies:** Urgent admissions (**33.49%**; **8,232** cases) slightly exceed Emergency admissions (**32.42%**; **7,968** cases), demonstrating that life-threatening emergencies don't drive the bulk of unplanned bed demand.
* ** Because unscheduled patients take priority, elective admissions (the remaining **34.09%**) face constant risk of delays, cancellations, and overcrowding whenever unscheduled arrivals spike.

---

### 6. Monthly & Seasonal Admission Trends

* **Admission Volume jumps directly from its lowest point in **February (1,898)** to its second highest peak in **March (2,138)** in 30 days before dropping back down in **April (1,942)**.
* **Optimal Windows for Maintenance and Staff Leave:** **February (1,898)** and **April (1,942)** offer the clearest low volume windows for scheduling equipment maintenance, ward renovations, and staff leave, whereas **August**, **March**, and **January** require full staffing.

---

### 7. Medication Billing Performance
* **Revenue Is Evenly Balanced Across All Medications:** The gap between the highest-grossing medication (**Penicillin: 127.80M**) and the lowest (**Lipitor: 125.10M**) is only **2.70M**  confirming that revenue is well diversified rather than dependent on a single high earning drug.
* **High Prescription Volume Puts Penicillin at #1:** **Paracetamol** generates the highest average revenue per patient (**25,948.62**), yet **Penicillin** leads in total revenue (**127.80M** vs. **126.68M**), proving that Penicillin is prescribed to more patients and relies on volume as its primary revenue driver.


---

### 8. Insurance Provider (Payer) Performance
* **Admission Volume Drives  insurance Providers Revenue:** **Aetna** records the highest average bill per patient (**25,737.00**) yet ranks lowest in admission volume (**4,859**). Meanwhile, **Cigna** leads total revenue (**127.40M**) simply by bringing in the most patients (**4,963**), showing that patient volume outweighs minor differences in average billing Amount.






### 7. Recommendations



* **Speed Up Discharges and Bed Turnover:** Longer hospital stays do not lead to higher total revenue. Instead, physicians who treat more patients with shorter stays, like John Smith (**313,339.36** across **11** admissions), generate the most billing. Focus on discharging patients safely and quickly to free up beds and increase patient flow.
* **Balance High Patient Volume hich generate good Revenue:** Support high-volume facilities like Johnson PLC and Ltd Smith in keeping patient numbers high, while improving billing efficiency at lower-volume facilities so overall revenue stays stable.
* **Focus Preventative Care on Arthritis and Hypertension:** **Arthritis** (**65,271** bed-days) and **Hypertension** (**64,385** bed-days) take up roughly **34%** of all hospital bed capacity (**129,656** out of **380,860** bed-days). Improve outpatient check ups and medication follow-ups for these two conditions to prevent repeat hospital stays.
* **Match Ward Workflows to Patient Age Groups:** Set up stronger discharge planning and long-stay support for **Seniors (65+)** (**113,162** bed-days; **15.55**-day average stay), while creating faster admission and discharge processes for **Young Adults (18–35)** (**98,184** bed-days; **15.41**-day average stay).
* **Protect Scheduled Surgeries from Unplanned Arrivals:** Because **65.91%** (**16,200**) of admissions arrive without an appointment and **Urgent** cases (**33.49%**) slightly outnumber **Emergency** cases (**32.42%**), set aside dedicated beds for scheduled procedures and direct urgent cases to outpatient clinics so planned care is not canceled.
* **Plan Staffing and Maintenance Around Monthly Demand:** Ensure full staffing ahead of **March (2,138)** and during busy months like **August (2,212)** and **January**. Schedule equipment repairs and staff leave during slower months like **February** and **April (1,942)**.
* **Control Pharmacy Costs Through Bulk Purchasing:** Since average patient bills vary by only **3.1%** across medications (**25,145.33** to **25,948.62**) and **Penicillin** leads total billing (**127.80M**) due to high usage, review prescribing habits and negotiate bulk discounts for top used drugs.
* **Maintain Strong Relationships Across All Insurance Providers:** Keep balanced contracts with all five insurers, since each brings in roughly same( average* billing Amount **25,568.47** to **25,737.00**, less than **0.7%** difference) across both commercial insurers and **Medicare**, while continuing to support strong patient volume from top partners like **Cigna**.



### 8. Limitations

* **No Cost or Profit Information:** The data only shows the billing amount of patients, not the hospital's actual expenses, insurance payouts, or unpaid bills. High billing numbers (like **313,339.36** for John Smith or **655,584.18** for Johnson PLC) show total charges, not actual profit.
* **Small Sample Sizes for Individual Doctors and Hospitals:** Comparisons between specific doctors and hospitals are based on small patient numbers (**9** to **21** admissions each). 
* **Missing Details on Illness Severity:** While the data lists main conditions (like Arthritis and Hypertension) and admission urgency, it does not show how severely ill a patient was, whether they had multiple conditions, or if they needed complex surgery.all of which explain why some visits cost more or last longer.

* **Cannot Track Repeat Visits by the Same Patient:** Each admission is recorded separately without linking back to the same individual, making it impossible to see how often patients return after discharge or measure long-term recovery outcomes.





### 9. Conclusion

Across **24,579** analyzed admissions (**630,586,250.89** in total billing and **380,860** total bed-days), hospital revenue and bed occupancy are driven primarily by **patient volume rather than longer hospital stays . While revenue remains evenly balanced across medications and insurance providers, **65.91%** of bed capacity is absorbed by unscheduled Urgent and Emergency arrivals and over half of all inpatient bed-days are concentrated among **Seniors (65+)** and **Young Adults (18–35)**, alongside **Arthritis** and **Hypertension**. Improving discharge speed, protecting capacity for scheduled procedures, and strengthening preventative outpatient care for high-demand patient groups provide the clearest path to optimizing bed utilization and sustaining revenue growth.





### 10. Appendix 

### Data Dictionary

* `Admission_ID`: Unique identifier assigned to each inpatient admission record.
* `Patient_Age`: Age of the patient at the time of admission.
* `Age_Group`: Demographic age bracket used for grouping patients and analyzing ward capacity.
* `Admission_Type`: Classification of how the patient was admitted (such as Urgent, Emergency, or Elective).
* `Admission_Date`: Calendar date on which the patient was admitted to the facility.
* `Discharge_Date`: Calendar date on which the patient was discharged from the facility.
* `Length_of_Stay`: Total number of inpatient days per visit, calculated from admission to discharge.
* `Medical_Condition`: Primary chronic diagnosis recorded for the admission.
* `Medication`: Primary medication prescribed during the hospital stay.
* `Doctor`: Attending physician responsible for the patient's admission and care.
* `Hospital`: Healthcare facility or hospital entity where the admission took place.
* `Insurance_Provider`: Insurance payer organization billed for the patient's stay.
* `Billing_Amount`: Total amount billed for the inpatient admission.












  

