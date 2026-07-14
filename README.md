# Operation Synthwave Horizon — Call Center Revenue Leakage Analysis

A synthetic call center operation (100 agents, telephony logs, CRM records, supervision layer, training events) built to investigate where an operation is quietly leaking revenue — and to practice a skill developed over 20 years in retail banking sales: reading the signal, finding the leak, and making the case for what to do about it.

This is a portfolio project for my transition into Data & Business Analysis. All data is synthetically generated (`Faker`, seed `88` for full reproducibility) — no real customer or company data is used.

## Key Findings

| Area | Finding |
|---|---|
| **Revenue Leakage** | USD 46,628.78/month lost to system drops and operator fraud (annualized: USD 559,545.41) |
| **Operational Fraud** | 5 agents identified gaming their short-call rate to avoid handling calls |
| **Cross-Sell Opportunity** | Veteran agents (365+ days) convert cross-sell offers **~20x more often** than newcomers |
| **Hidden Training Cost** | USD 31,166.99 in retraining costs over 6 months, plus a 30% AHT penalty in the 14 days after each event |
| **Supervision Bottleneck** | Hold time scales sharply with supervisor seniority (Junior supervisors: ~182 sec vs. Mid-Level: ~71 sec) |

## Data Architecture (Star Schema)

| Dataset | Description |
|---|---|
| `df_agents_dim` | 100 agents — team, supervisor, tenure, salary |
| `df_pabx_logs_fact` | Telephony/dialer log — duration, queue, system drops, telecom cost |
| `df_crm_records_fact` | CRM tabulation — call outcome, revenue generated, free-text notes |
| `df_quality_financials_fact` | CSAT, First Call Resolution, infrastructure cost |
| `df_supervisors_dim` / `df_internal_consultations_fact` | Supervisor seniority and internal escalation hold time |
| `df_campaign_events` | Product/training events and their hidden financial cost |
| `df_cross_sell_fact` | Cross-sell attempts and conversions during inbound support |
| `df_master` | Central merge of PABX + CRM + Agents, used across the EDA and dashboards |

## Tech Stack

Python · pandas · numpy · matplotlib · seaborn · Faker

## Visual Identity

All charts follow a custom "Synthwave Horizon" color system (deep violet backgrounds, cyan/pink/orange/yellow accents) applied consistently across every visualization in the notebook.

## Project Status

🚧 **In progress.** Phases 1–3 (revenue leakage, supervision, training cost, cross-sell) and the consolidated executive summary are complete. Next up: **Phase 2 – Part 4**, an administrative overhead allocation module.

## How to Run

```bash
pip install faker pandas numpy matplotlib seaborn
jupyter notebook CallCenterAnalysis.ipynb
```

Run all cells top to bottom — `np.random.seed(88)` and `Faker.seed(88)` guarantee the same synthetic dataset and results shown above.

## Author

**Marco Sitta** — transitioning into Data & Business Analysis after 20 years in retail banking.
[LinkedIn](https://linkedin.com/in/marcositta) · Based in Rolândia, PR, Brazil · Open to remote / EU-based roles
