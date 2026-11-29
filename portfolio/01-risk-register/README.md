# 01: Risk Register

**Purpose:** Identify and score NimbusDesk's information security risks, and decide how each will be treated. Everything else in the portfolio builds on this.

**File:** [`risk-register.csv`](risk-register.csv). Open it in Excel or Google Sheets, then save it back as CSV so GitHub shows it as a table.

## Columns explained

| Column | Meaning |
| --- | --- |
| Risk ID | R-001, R-002… Never reused or renumbered |
| Asset | What's at risk (customer database, admin accounts…) |
| Threat | What could cause harm (attacker, careless insider, outage…) |
| Vulnerability | The weakness the threat exploits |
| Risk description | Threat + vulnerability → business impact, in one sentence |
| Likelihood / Impact | 1–5 each |
| Inherent score | Likelihood × Impact **before** new controls |
| Existing controls | What's already in place |
| Treatment | Treat / Tolerate / Transfer / Terminate |
| Planned controls | What will be added (link to ISO control refs) |
| Residual L / I / score | Expected scores **after** planned controls |
| Owner | A role, not a person (e.g. Head of Engineering) |
| Status | Open / In progress / Closed |
| Review date | When the risk is next reviewed |
| Source | Initial assessment, supplier assessment, or AWS assessment |
| Remediation action → Closure evidence | The action tracker: what's being done, who owns it, due date, priority, follow-up date, and proof it's done |

## Done when
- [ ] 15 risks covering people, process and technology
- [ ] Every risk has an owner and a treatment
- [ ] Scores are justified (I can explain each one in an interview)
