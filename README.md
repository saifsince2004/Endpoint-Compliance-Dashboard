📌 Overview

Security teams need to know, at a glance, which devices are non-compliant, how risky they are and what to fix first. This project analyses an endpoint compliance dataset of 85 Windows devices checked against 5 security controls (TPM, BitLocker, Defender, Firewall, Patch) and presents the results in an interactive Power BI dashboard.

The design is inspired by a "risk-driven self-healing" endpoint compliance prototype: KPI strip on top, filters, risk distribution, violations by control and a ranked list of devices that need action.

Key findings
Insight	Result
Devices analysed	85
Compliance rate	76.5% (65 compliant, 20 non-compliant)
Average risk score	14.2
Risk bands	Low 65 · Medium 15 · High 5
Total control violations	57
Fully healthy devices (0 failures)	43
Compliant devices with a hidden failed control	22

What the analysis shows

Patch is the #1 problem. 17 violations, the most of any control, and about 42% of all risk points.
Every device failing Patch is non-compliant (17 of 17).
What-if: fixing Patch alone lifts compliance from 76.5% to 91.8% and removes every High-risk device. Fixing Patch and TPM together reaches 96.5%.
The 4 devices failing three controls all include Patch and TPM, so they are the first escalation targets.
TPM + Patch is the most common failing pair (6 devices).
22 "compliant" devices still have a failed control. They pass today but are one failure away from non-compliance.
🧰 Tech stack
Layer	Tool
Visualisation / BI	Microsoft Power BI Desktop
Data source	Microsoft Excel (.xlsx)
Data preparation	Power Query (M language)
Calculations	DAX (measures)
Styling	Custom Power BI theme (JSON), Segoe UI
Data analysis (validation)	Python (pandas) to reverse-engineer the scoring rules and verify values
📂 Repository structure
endpoint-compliance-dashboard/
├── README.md
├── data/
│   └── PowerBI_Endpoint_Compliance_Dataset.xlsx
├── powerbi/
│   └── Endpoint_Compliance_Dashboard.pbix
└── images/
    └── dashboard snapshot.png
🗃️ Dataset

File: PowerBI_Endpoint_Compliance_Dataset.xlsx · Sheet: Devices · 85 rows, 8 columns

Column	Description
Device Name	Unique device identifier (e.g. WIN11-001)
Compliance Status	Compliant or Non-Compliant
TPM	TPM check: Yes = passed, No = failed
BitLocker	Disk encryption check
Defender	Antivirus / Defender check
Firewall	Firewall check
Patch	OS patch check
Risk Score	Weighted risk score (0–100)
Rules discovered in the data (verified on all 85 rows)

Risk score = sum of the weights of failed controls

Control	Weight
Patch	30
BitLocker	20
Defender	20
TPM	15
Firewall	15

Compliance rule: Risk Score < 30 → Compliant, ≥ 30 → Non-Compliant.

Risk bands (defined for the dashboard): Low 0–29 · Medium 30–49 · High ≥ 50.

The dataset has no timestamps or remediation logs, so time-based panels (trend, "last seen", remediation activity) are not included.

🔄 What was done: step by step
1. Understand and profile the data
Loaded the Excel file and checked data types, nulls, uniqueness of Device Name and value distributions.
Reverse-engineered the risk-score weights and the compliance threshold, then confirmed them on every row.
Calculated the headline numbers and what-if scenarios in Python before building anything, so the dashboard values could be verified.
2. Data preparation in Power Query

Two queries were created.

Devices (one row per device) with added columns:

Failed Controls: number of controls marked No
Risk Band: Low / Medium / High
Risk Band Sort: sort order for the band
Violations: text list of failed controls (e.g. TPM, Patch)
Action: Escalate / Remediate / Monitor / No action

Violations (one row per device per control):

Built by unpivoting the five control columns.
Adds Status (Passed / Failed), Risk Weight and Risk Points.
3. Data model
Devices[Device Name] → Violations[Device Name], one-to-many, single direction.
4. DAX measures

Core measures:

dax
Total Devices = COUNTROWS ( Devices )

Compliant Devices =
CALCULATE ( [Total Devices], Devices[Compliance Status] = "Compliant" )

Compliance Rate = DIVIDE ( [Compliant Devices], [Total Devices] )

Average Risk = AVERAGE ( Devices[Risk Score] )

High Risk Devices = CALCULATE ( [Total Devices], Devices[Risk Band] = "High" )

Hidden Risk Devices =
CALCULATE (
    [Total Devices],
    Devices[Compliance Status] = "Compliant",
    Devices[Failed Controls] > 0
)

Total Violations =
CALCULATE ( COUNTROWS ( Violations ), Violations[Status] = "Failed" )

Compliance Target = 0.90

Additional measures: Non-Compliant Devices, Medium Risk Devices, Low Risk Devices, Fully Healthy Devices, Control Pass Rate, Risk Points, Share of Total Risk, conditional-colour measures, and Compliance Rate If Patch Fixed (what-if).

5. Dashboard design
Custom theme (navy #0F1B33, green #2E9E5B, amber #F2A33A, red #D64545, blue #2F6FDE) on a 1280 × 720 canvas.
Consistent card layout, one font family and a limited set of font sizes.
6. Validation

All values were checked against the Python analysis (85 devices, 76.5% compliance, 14.2 average risk, 5 High-risk devices, 57 violations, Patch 17 / TPM 11 / BitLocker 10 / Firewall 10 / Defender 9).

📊 Dashboard components
Component	Purpose
KPI cards (6)	Compliance Rate, Total Devices, High-Risk Devices, Fully Healthy Devices, Average Risk, Hidden Risk Devices
Slicers	Filter by Risk Band, Compliance Status and Control
Donut: Devices by Risk Band	Shows the Low / Medium / High split
Bar chart: Total Violations by Control	Shows which control fails most often
Table: Priority Remediation Queue	Non-compliant devices with score, band, violations and recommended action
Gauge: Compliance vs Target	Current compliance against the 90% target
🚀 How to run it
Clone the repository:
bash
git clone https://github.com/<your-username>/endpoint-compliance-dashboard.git
Open powerbi/Endpoint_Compliance_Dashboard.pbix in Power BI Desktop.
If the data does not load, go to Home → Transform data → Data source settings and point the source to data/PowerBI_Endpoint_Compliance_Dataset.xlsx on your machine.
Click Refresh.

To build it from scratch, follow docs/PowerBI_Endpoint_Compliance_Build_Guide.md and import theme/Endpoint_Compliance_Theme.json via View → Themes → Browse for themes.

🔮 Future improvements
Add a Device Reports table with timestamps to build compliance trends over time.
Detect persistent violations (same control failing in several consecutive reports) and tampering (a control changing from pass to fail).
Add a remediation log and a detect-to-fix time metric.
Add drill-through pages per device.
Connect to a live source (Intune / SQL) with scheduled refresh.
👤 Author

Saif Ahmad Ansari · GitHub · LinkedIn
