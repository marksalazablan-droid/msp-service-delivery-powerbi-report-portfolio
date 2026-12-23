# MSP Service Delivery — Q3 2026 Power BI Report Portfolio

An executive two-page Power BI report (`.pbip`) designed for an MSP Service Delivery Manager to monitor ticket throughput, SLA compliance, open backlog, technician utilization, and billing profitability across Q3 2026 (`7/1/2026 – 9/30/2026`).

## Report Architecture & Navigation
- **Page 1 — Ticket Overview:** Header with custom pill page navigator (`Ticket Overview` | `Time Utilization`), `Date Range`, `Client`, and `Board` slicers; 5 KPI cards; `Ticket Volume by Day of Week` area chart; `Open Tickets` stacked horizontal bar chart (by priority and status); `Opened by Type` donut chart; and client-level SLA & backlog matrix.
- **Page 2 — Time Utilization:** Synchronized header with `Date Range`, `Technician`, and `Work Type` slicers; 5 utilization/financial KPI cards; `Weekly Hours & Utilization` combo chart; `Hours Logged by Work Type` bar chart; and client-level agreement, hours, revenue, and labor cost matrix.
- **Data Modeling & SLA Logic:** Galaxy schema data model anchored by `Dim_Date` with `USERELATIONSHIP` handling separate created/closed date contexts, plus Power Query `fnBusinessHours` (Mon–Fri, 08:00–17:00) for business-hour minute calculations (weekend/after-hours tickets evaluate to `0` business minutes against business-hour SLAs).

## Executive KPI Summary (Q3 2026)

### Ticket Overview
| Metric | Value | Notes / Target |
| :--- | :---: | :--- |
| Opened Tickets | 236 | Unique tickets in Q3 2026 |
| Closed Tickets | 149 | Includes Closed/Resolved definitions |
| Kill Rate % | 63.1% | Below `Target: ≥ 90%` |
| Avg Response Hrs | 0.67 | Business-hour average |
| Avg Resolution Hrs | 2.70 | Business-hour average |
| Open Backlog | 87 | Active `In Progress` + `Waiting on Client` |
| Response SLA % | 69.07% | Portfolio total |
| Resolution SLA % | 71.81% | Portfolio total |

### Time Utilization & Financials
| Metric | Value | Notes |
| :--- | :---: | :--- |
| Billable Capacity Utilization % | 67.8% | Based on 8 working hours/day |
| Billable Revenue | $311.21K | Table total: `$311,207.85` |
| Gross Profit | $162.28K | Derived from revenue less labor cost |
| Effective Hourly Rate | $97.59 | Portfolio blended rate |
| Gross Margin % | 52.15% | Portfolio margin |
| Actual Hours | 3,189.00 | `2,148.24` billable / `1,040.76` non-billable |
| Labor Cost | $148,925.00 | Portfolio total |

## Key Findings & Operational Takeaways
- **Monday backlog surge & kill-rate gap:** Ticket intake peaks sharply on Mondays (`89` opened vs. `54` closed), driving a `63.1%` kill rate against the `90%` target and leaving `87` tickets open (`Critical: 13`, `High: 26`, `Medium: 27`, `Low: 21`), with `Waiting on Client` accounting for the majority of `High` (`15`) and `Medium` (`16`) open items.
- **Incident-heavy demand:** `Incident` is the largest ticket category (`107`, `45.34%`), followed by `Service Request` (`54`, `22.88%`), `Proactive Alert` (`49`, `20.76%`), and `Project` (`26`).
- **Client SLA & backlog details:** **Frontier Financial** (`Platinum Managed`) carries the highest ticket volume (`53` opened) and weakest SLA performance (`39.62%` response, `32.35%` resolution, `19` open). **Beacon Health Clinic** (`Platinum Managed`) also lags (`47.37%` response, `36.36%` resolution, `16` open). **Evergreen Retail Group** (`Break-Fix / T&M`) leads resolution SLA (`100.00%`) and response SLA (`92.86%`) yet holds the largest open backlog (`21`).
- **Utilization & revenue concentration:** **Frontier Financial** (`$76,412.85`, `526.21` billable hrs) and **Beacon Health Clinic** (`$53,810.00`, `377.25` billable hrs) anchor Q3 billable revenue, while `Troubleshooting` (`683.20` hrs), `Remote Support` (`593.18` hrs), and `Onsite Visit` (`546.18` hrs) represent the top logged work types.
- **Weekly pacing:** Weekly utilization stays mostly in the mid-60s to mid-70s range across Q3, peaking in mid-July (`75.3%`) before tapering in the final partial week (`66.5%`).

## Caveats & Limitations
- **Synthetic dataset:** All ticket records, clients, technicians, rates, and time entries come from a synthetic mock dataset (`data/msp_operations_raw_extract_updated-final.csv` — `1,176` rows, `31` columns, `236` unique tickets, `3,189.00` total hours across `7/1/2026 – 9/30/2026`) generated with Gemini and iteratively adjusted for realism; KPIs and trends reflect portfolio-modeling scenarios.
- **Closed-ticket & capacity definitions:** `Closed Tickets` / `Kill Rate %` reflect the report's combined closed/resolved rule, and `Billable Capacity Utilization %` assumes a flat 8-hour weekday standard without PTO, holidays, or partial-week adjustments.

## Repository Structure & Data Archive
- Versioned as a Power BI Project (`.pbip`) with a feature-branch workflow for version control
- **Archived extracts (`data/archive/`):** Initial synthetic data source (`msp_operations_raw_extract_final.csv` is kept in `data/archive/` for historical reference only and is **not** the active source loaded by the semantic model.

## Dashboard Preview

### Page 1 — Ticket Overview
<img width="1908" height="942" alt="image" src="https://github.com/user-attachments/assets/e2707c83-cb29-46bc-9d9d-2a692e05ff37" />

### Page 2 — Time Utilization
<img width="1919" height="943" alt="image" src="https://github.com/user-attachments/assets/0066bc00-f1b5-487c-9acd-974538afe6e1" />

### Data Model (Galaxy/Constellation schema)
<img width="808" height="674" alt="image" src="https://github.com/user-attachments/assets/1b8652a7-5847-43ef-9009-14810556aeca" />

