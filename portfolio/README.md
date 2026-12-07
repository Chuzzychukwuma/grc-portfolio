# Portfolio: End-to-End Risk & Compliance Assessment

## The company (fictional)

**NimbusDesk Ltd**: a UK B2B SaaS company, about 60 staff, selling helpdesk software to UK and EU businesses. It runs on AWS (EC2, S3, RDS), uses Microsoft 365, and holds customer contact data and support tickets. Its helpdesk includes an AI assistant that drafts replies to customer tickets using a third-party AI model, so ticket data is sent to that provider. A large customer has asked for ISO 27001, so leadership wants to know where it stands.

*(Rename or adjust it, but keep one company across all four deliverables.)*

## How the four pieces connect

```
01 Risk Register  ──►  02 Statement of Applicability  ──►  03 AWS Assessment  ──►  04 Executive Report
   (R-001…R-015)         (controls chosen BECAUSE            (findings become        (top 5 risks,
                          of specific risk IDs)               new/updated risks,      same IDs)
                                                              residual risk drops)
```

| Link | How it shows up |
| --- | --- |
| Register → SoA | Every applicable control lists the risk IDs it treats |
| AWS → Register | Each failed check adds or updates a risk (e.g. R-016) |
| AWS → Register | The original score is kept; residual risk is updated after the fix and retest |
| Register → Report | The report uses the same IDs and scores |

## Scoring method (used everywhere)

5×5 matrix: **Risk score = Likelihood (1–5) × Impact (1–5)**

| Score | Rating |
| --- | --- |
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 20–25 | Critical |
