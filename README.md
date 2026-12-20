# Primavera P6 Project Management – Automated 3D Object Scanning & Reconstruction System

![AOSRS project overview](assets/project-overview.png)

This repository contains the project-management planning and analysis files for an **Automated 3D Object Scanning & Reconstruction System (AOSRS)**. The project is modelled in **Oracle Primavera P6** and supported by Excel dashboards and an executive PowerPoint review.

The work covers the main project-management areas: scope and WBS, schedule development, activity relationships, resource planning, cost baselines, Earned Value Management (EVM), risk analysis, stakeholder engagement, procurement, financing, Human Resources (HR), RACI responsibility assignment, and schedule-risk analysis using CPM and PERT.

## Repository contents

```text
Project-Management-Primavera-P6/
├── README.md
├── AOSRS_PM_Presentation.pptx
├── Data Visualization/
│   ├── HR_Dashboard_RACI_Salary.xlsx
│   ├── Risk_Dashboard_RACI_Heatmap.xlsx
│   └── Stakeholder_Directory_Expanded_v2.xlsx
├── Primavera P6 (.XER) Files/
│   ├── 01_Project_Management_Plan_Phase1_Phase2_2027_progress.xer
│   ├── 02_Cost_Budget_EVM_Plan_Phase1_Phase2_2027_v3_progress.xer
│   ├── 03_Risk_Management_Plan_UPDATED.xer
│   ├── 04_HR_Roles_RACI_Salary_Plan_UPDATED_v2.xer
│   ├── 05_Stakeholder_Communication_Plan_UPDATED_v2.xer
│   ├── 06_Procurement_and_Bank_Financing_Plan_UPDATED.xer
│   └── 07_CPM_PERT_Crashing_Network_UPDATED.xer
└── assets/
    └── project-overview.png
```

> `assets/project-overview.png` is a preview image generated from the first slide of the supplied presentation. Upload the `assets` folder along with this README so the image appears on GitHub.

## Primavera P6 project exports

The `.xer` files are **Primavera P6 exchange files**. They are not programs that run by themselves. Import each file into P6 as a project, then use the P6 Activities, WBS, Gantt, resource, cost, and user-defined-field views to inspect the information.

| No. | XER file / P6 project | What it contains | What to inspect in P6 |
|---|---|---|---|
| 1 | [`01_Project_Management_Plan_Phase1_Phase2_2027_progress.xer`](<Primavera P6 (.XER) Files/01_Project_Management_Plan_Phase1_Phase2_2027_progress.xer>) — `3D-SCAN-MASTER-V2` | Main integrated Phase 1 and Phase 2 plan. The export contains **163 activities**, **37 WBS records**, **192 activity relationships**, **38 resources**, and **274 resource assignments**. It includes the main work plan, dates, progress, predecessor logic, resources, and project-level custom fields. The schedule is planned from 1 January 2027 to 24 December 2027. | Open **Project → Activities** and use a Gantt layout to view the schedule. Add Activity ID, Activity Name, Start, Finish, Duration, % Complete, and Total Float columns. Open **Project → WBS** to inspect the work breakdown structure. Use **Activity Network** or the activity predecessor/successor details to inspect dependencies. Use **Project → Resource Assignments** to review assigned resources. |
| 2 | [`02_Cost_Budget_EVM_Plan_Phase1_Phase2_2027_v3_progress.xer`](<Primavera P6 (.XER) Files/02_Cost_Budget_EVM_Plan_Phase1_Phase2_2027_v3_progress.xer>) — `3D-SCAN-COST-EVM-V3` | Cost baseline and progress model. It contains **49 task records** and **36 project cost items**. The custom fields cover cost IDs and categories, cash versus book cost, quantity and unit price, Planned Value (PV), Earned Value (EV), Actual Cost (AC), Cost Variance (CV), Schedule Variance (SV), Cost Performance Index (CPI), Schedule Performance Index (SPI), Estimate at Completion (EAC), and related EVM measures. | In **Project → Activities**, add the cost columns and relevant UDF columns. Use the **Activity Usage Profile** or **Activity Usage Spreadsheet** to see time-phased costs and values. Review PV, EV, and AC together before interpreting CPI, SPI, or EAC. |
| 3 | [`03_Risk_Management_Plan_UPDATED.xer`](<Primavera P6 (.XER) Files/03_Risk_Management_Plan_UPDATED.xer>) — `FYP-RISK` | Risk register and response-planning module. The export has **50 task records**, activity-code assignments, and custom fields for risk category, strategy, owner, risk class, status, trigger, mitigation, contingency, probability, impact, P × I score, Expected Monetary Value (EMV), and risk ID. The project uses activity records for response actions and trigger checks. | Open **Project → Activities** and add the risk-related UDF columns. Group or sort by risk category, risk owner, status, or risk class. Use the Probability, Impact, Score, and EMV fields to review exposure; use Trigger, Mitigation, and Contingency to review the response plan. **Note:** this export stores the risk information in activity/UDF and activity-code records rather than a separate standalone risk table. |
| 4 | [`04_HR_Roles_RACI_Salary_Plan_UPDATED_v2.xer`](<Primavera P6 (.XER) Files/04_HR_Roles_RACI_Salary_Plan_UPDATED_v2.xer>) — `FYP-HR-RACI` | HR and responsibility model. It contains **21 resources/roles**, **8 workstream task records**, and **44 resource assignments**. Custom fields cover Responsible, Accountable, Consulted, and Informed (RACI), employee grade, employment type, monthly salary, annual bonus, employer on-cost, annual Cost to Company (CTC), loaded hourly rate, hiring status, and joining date. | Open **Enterprise → Resources** to inspect the resource list. Open **Project → Resource Assignments** to see which roles are assigned to each workstream. In the Activities and Resources layouts, add the RACI and compensation UDF columns to inspect ownership and staffing assumptions. |
| 5 | [`05_Stakeholder_Communication_Plan_UPDATED_v2.xer`](<Primavera P6 (.XER) Files/05_Stakeholder_Communication_Plan_UPDATED_v2.xer>) — `FYP-STAKEHOLDER` | Stakeholder engagement and communication plan. It contains **90 task records** and **90 resource assignments**. Custom fields include engagement strategy, attitude, needs/expectations, communication method, frequency, owner, commitment status, power, interest, stakeholder section, organisation, replica use-case, and contact-role details. | Open **Project → Activities** and display the stakeholder UDF columns. Group by Stakeholder Section or Engagement Strategy; sort by Power, Interest, Frequency, or Commitment Status. Use these views to review who needs close management, who should be kept informed, and the communication cadence. |
| 6 | [`06_Procurement_and_Bank_Financing_Plan_UPDATED.xer`](<Primavera P6 (.XER) Files/06_Procurement_and_Bank_Financing_Plan_UPDATED.xer>) — `FYP-PROCUREMENT` | Procurement and financing plan. It contains **31 task records** and **13 project cost records**. Custom fields include contract/buy type, supplier category, lead-time notes, quantity, unit price, item/package type, vendor/institution, local/imported status, procurement status, PO/RFQ reference, payment terms, estimated cost, approved budget, and cost variance. | Open **Project → Activities** and add the procurement UDF columns. Review supplier and item information, local/imported status, lead times, PO/RFQ references, payment terms, delivery dates, and estimated versus approved amounts. Use cost views to inspect the project cost records. |
| 7 | [`07_CPM_PERT_Crashing_Network_UPDATED.xer`](<Primavera P6 (.XER) Files/07_CPM_PERT_Crashing_Network_UPDATED.xer>) — `FYP-CPM-PERT` | Schedule-network analysis. The export contains **17 task records**, **17 predecessor relationships**, and **15 cost records**. Its custom fields include optimistic (O), most-likely (M), and pessimistic (P) durations; expected duration; variance; early/late dates; total slack; predecessor/successor information; critical-path status; normal cost; crash slope; and crash plan. | Use **Activity Network** to view the dependency network and **Gantt Chart** to view the schedule. Add Total Float, Early Start/Finish, Late Start/Finish, and the PERT/crashing UDF columns. Compare normal and crash durations/costs to understand the time–cost trade-off. |

## Excel data-visualization files

These workbooks are supporting analysis files. **Open them in Microsoft Excel or a compatible spreadsheet application; they are not XER imports and do not run inside Primavera P6.**

| Workbook | Main sheets and contents | What you can view |
|---|---|---|
| [`HR_Dashboard_RACI_Salary.xlsx`](<Data Visualization/HR_Dashboard_RACI_Salary.xlsx>) | `Resource Master`, `Assignments`, `Activity HR Plan`, `RACI`, `Chart Data`, and `Charts`. Contains role/resource information, salary and loaded-rate calculations, activity-level staffing allocations, HR costs, and responsibility assignments. | Staff and role distribution, hours and costs by activity, annual CTC components, required FTE, and the RACI matrix. Open `Charts` for the formula-linked visual summaries. |
| [`Risk_Dashboard_RACI_Heatmap.xlsx`](<Data Visualization/Risk_Dashboard_RACI_Heatmap.xlsx>) | `Risk Register`, `Heat Map`, `RACI`, and `Charts`. Includes probability and impact scores, categories, response strategy, owners, triggers, mitigations, contingencies, and EMV summaries. | Risk register, Probability × Impact heatmap, risk ownership, category-level exposure, and chart summaries. |
| [`Stakeholder_Directory_Expanded_v2.xlsx`](<Data Visualization/Stakeholder_Directory_Expanded_v2.xlsx>) | `Summary`, `All Stakeholders`, five category sheets, `Old 30 stakeholders`, and `Notes & Method`. The expanded directory contains **49 new stakeholder entries**; the older sheet contains **30 earlier entries**. | Stakeholder groups, organisation/contact details, location, engagement categories, and the research/verification notes. The 49 new entries plus the older 30-entry list account for the presentation's 79 mapped stakeholder records. |

### Important note about stakeholder contact data

The `Notes & Method` sheet explicitly marks some entries with `[SAMPLE]` and uses `example.com` addresses as placeholders. These are **not verified contact details**. Confirm names, phone numbers, email addresses, locations, and current organisation details before using the workbook for real outreach.

## Executive presentation

[`AOSRS_PM_Presentation.pptx`](AOSRS_PM_Presentation.pptx) is a **23-slide executive project review** built around the seven P6 exports. It summarises the master schedule, physical progress, CPM/PERT, time–cost crashing, budget, EVM, monthly cash flow, procurement, financing, loan amortisation, risk exposure, stakeholder engagement, HR, RACI governance, and the overall project health scorecard.

## Selected results reported in the presentation

The figures below are transcribed from the supplied executive presentation; they are **reported model outputs**, not independently audited project results.

| Area | Reported result |
|---|---|
| Master schedule | 163 activities; 109/163 shown complete at the presentation's status date; Phase 2 is planned through 24 December 2027. |
| Physical progress | All eight Phase 1 control accounts are reported as 100% complete; the deck also reports 12 of 22 control accounts fully complete overall. |
| CPM | 11 of 15 network activities are reported on the critical path. Activity M has 3.7 days of float. |
| PERT | Expected critical-path duration: **59.7 days**; standard deviation: **2.89 days**; reported probability of meeting a 63-day target: **87.6%**. |
| Crashing | The model reduces the illustrated duration from **66 to 62 days** with **Rs 4,500** additional direct cost. |
| Cost baseline | Budget at Completion (BAC): **US$1,808**. The presentation splits this into US$606 for Phase 1 and US$1,202 for Phase 2. |
| Earned Value | At the stated data date: EV **US$1,312**, PV **US$1,274**, and AC **US$1,281**. Forecast EAC: **US$1,770**, or US$38 below BAC. |
| Performance indices | Cumulative CPI: **1.02**; cumulative SPI: **1.03**. |
| Procurement | Approved amount: **Rs 96.5k**, against an estimated **Rs 92k**; the deck reports 65% of spend as imported. |
| Risk | 25 registered risks; one critical risk and ten high risks. Total EMV is reported as **Rs 961k**; the risk score total is shown reducing from 248 to 162 after mitigation. |
| Stakeholders | 79 mapped stakeholder records; 11 are in the manage-closely group and 27 in the keep-informed group. |
| HR | 21 roles; a staffing scenario of 15.1 FTE and **Rs 9.6 million** total HR cost. |

### Interpreting the dates and figures

The presentation is labelled **“Status 31 Aug 2027”** and the main schedule/cost exports carry that same status date. At the time this README was prepared (20 December 2026), that status date is in the future. Treat the presentation's progress and KPI figures as the **future-dated planning/model scenario supplied with the files**, not as independently verified work already completed.

The supporting XER modules are also separate project exports with their own internal project names and different plan/status dates. Import and review them separately. Do not assume that all seven exports form one automatically linked P6 project or that their dates are directly comparable without reconciling the plans.

Currency also differs by module: the executive cost baseline/EVM figures are shown in **US dollars**, while HR and procurement figures are shown in **Pakistani rupees (Rs)**. Do not combine these amounts without an explicit exchange-rate and costing basis.

Financing terms in the presentation are described as sample terms and should be checked with the relevant bank or institution. Prices, loan rates, supplier details, and procurement estimates can change.

## How to import and view the XER files in Primavera P6 Professional

1. **Download or clone the repository** so the `.xer` files are available on your computer.
2. Open **Oracle Primavera P6 Professional** and connect to your P6 database.
3. Select **File → Import**.
4. In the Import wizard, choose **Primavera PM (XER)**, then choose **Project**.
5. Browse to one `.xer` file from `Primavera P6 (.XER) Files/`.
6. Set **Import Action** to **Create New Project** and select the destination EPS node in **Import To**.
7. Continue through the wizard and finish the import. Repeat these steps for each XER file, importing each as a separate project.

**Recommended:** Use `Create New Project` for these seven independent modules. Do not select `Replace Existing Project` or `Update Existing Project` unless you deliberately intend to overwrite or update a project already in your P6 database. The exact wizard labels can vary slightly between P6 versions. See Oracle's [P6 Professional XER import instructions](https://docs.oracle.com/cd/F74771_01/English/admin/p6_pro_importing_exporting/import_projects_in_xer_format.htm).

### Useful P6 views and columns

- **Activities and Gantt:** choose **Project → Activities**. Use the Activity Table for rows and columns, and the Gantt Chart to view dates and bars.
- **WBS:** choose **Project → WBS** to inspect project phases, deliverables, and summary levels.
- **Logic/network:** use the **Activity Network** layout or the predecessor/successor details to inspect dependencies and critical-path logic.
- **Resources:** use **Enterprise → Resources** for resource master data and **Project → Resource Assignments** for activity allocations.
- **Time-phased costs:** use the **Activity Usage Profile** or **Activity Usage Spreadsheet** for costs/units over time.
- **Custom fields:** choose **Enterprise → User Defined Fields** to review the available UDF definitions. In the relevant table layout, use the Columns settings to add the required UDF columns. The P6 Activity Table can display scheduling, resource, cost, and user-defined fields.

Oracle references: [Activities window and layouts](https://docs.oracle.com/en/industries/construction-engineering/primavera-p6-professional/26/pro-help/activities_window.html) · [Define custom user fields](https://docs.oracle.com/cd/G48902_01/English/User_Guides/p6_pro_user/define_custom_user_fields.htm) · [Activity usage profile](https://docs.oracle.com/cd/G48902_01/English/User_Guides/p6_pro_user/the_activity_usage_profile.htm).

## How to open the supporting files

- **Excel dashboards:** open a workbook in Excel and select the relevant sheet (`Charts`, `Heat Map`, `RACI`, `Summary`, etc.). If a chart or formula does not refresh, open the workbook in desktop Excel and allow formulas to recalculate.
- **Executive presentation:** open `AOSRS_PM_Presentation.pptx` in Microsoft PowerPoint or another compatible presentation viewer.
- **Project video:** the video should be available from the repository's file list. If it was uploaded directly to the repository root, it will appear at the same level as `README.md`, `AOSRS_PM_Presentation.pptx`, and the two folders. The public repository listing available when this README was prepared showed those folders/files but did **not** expose a video filename, so an exact video link cannot yet be added without guessing. Once the filename is visible, add a link here using its root-relative path, for example `[Watch the project video](./your-video-filename.mp4)`.

## Suggested review sequence

For a first-time review, import and inspect the projects in this order:

1. `01` Master Schedule — understand the scope, WBS, schedule, dependencies, progress, and resources.
2. `02` Cost and EVM — understand the budget baseline and performance measures.
3. `07` CPM/PERT — examine the critical path, uncertainty, available float, and crashing scenario.
4. `03` Risk Management — connect technical/schedule risks to owners and response actions.
5. `04` HR/RACI — review staffing, cost assumptions, and accountability.
6. `05` Stakeholder Communication — review stakeholder groups and communication plans.
7. `06` Procurement and Financing — review purchase packages, supplier assumptions, and financing scenarios.

This order moves from the core project plan to cost/time analysis, then to the supporting control and governance plans.

## Project scope at a glance

The project-management model supports an automated 3D scanning and reconstruction workflow, including the physical scanning platform, camera/turntable setup, image capture, photogrammetry and mesh processing, validation, slicing/printing integration, testing, and later hardening/commercialisation work. The repository focuses on **planning and controlling that project** in Primavera P6; it does not contain the application source code for the scanner itself.
