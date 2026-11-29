# 03: AWS CIS Benchmark Assessment

**Purpose:** Assess a **real** AWS sandbox against the CIS AWS Foundations Benchmark using AWS Security Hub, then treat the results like an auditor: map → remediate → retest → update the risk register.

**File:** [`findings.csv`](findings.csv) · Evidence goes in [`/evidence/aws/`](../../evidence/aws/)

## Before starting (cost and safety)
- [ ] Dedicated sandbox AWS account, not a personal account holding anything real
- [ ] Billing alert and budget set (Config and Security Hub charge small amounts)
- [ ] Current Config and Security Hub pricing checked
- [ ] No real credentials or customer data anywhere in this repo

## Steps
1. Build a small realistic setup: S3 bucket, IAM users/roles, optionally one EC2 instance.
2. Enable CloudTrail, AWS Config and Security Hub with the CIS AWS Foundations Benchmark.
3. Export failed checks and screenshot them → `evidence/aws/before/`.
4. For each finding, fill in a row of `findings.csv`.
5. Add or update the matching risk in the risk register (keep the original score).
6. Apply safe fixes, rerun the checks, screenshot them → `evidence/aws/after/`.
7. Update the residual risk in the register.
8. Disable paid services and delete unneeded resources.

## Columns explained

| Column | Meaning |
| --- | --- |
| Finding ID | F-001… |
| CIS control | Benchmark control number and title |
| Resource | What failed (bucket, user, trail…) |
| What failed / Why it matters | In plain English |
| Risk ID | New or existing risk in the register |
| ISO 27001 control | e.g. 8.5 Secure authentication |
| Remediation | What I changed |
| Before / After evidence | File names in `/evidence/aws/` |
| Retest result | Pass / Fail |
| Residual score | Updated score in the register |

## Done when
- [ ] Before vs after shown for every fixed finding
- [ ] Medium write-up published and linked here
