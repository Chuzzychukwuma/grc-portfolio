# 02: Statement of Applicability (ISO 27001:2022)

**Purpose:** List the Annex A controls, say whether each applies to NimbusDesk and why, and record how far each one is implemented. Controls are chosen **because of the risks in the register**, not by default.

**File:** [`soa.csv`](soa.csv)

## Columns explained

| Column | Meaning |
| --- | --- |
| Control ref | e.g. 5.15 (Access control), 8.15 (Logging) |
| Control name | Annex A title |
| Theme | Organisational (5.x) / People (6.x) / Physical (7.x) / Technological (8.x) |
| Applicable | Yes / No |
| Justification | Why it applies (risk IDs, contracts, law), or why it's excluded |
| Related risk IDs | e.g. R-003, R-007 |
| Implementation status | Not started / Partial / Implemented |
| Evidence | What would prove it works (policy doc, screenshot, log) |
| Owner | Role responsible |
| Testing approach | How I'd test it: control objective, procedure, evidence requested (fill for 3+ areas, e.g. access, backup, incident) |
| Test result | Effective / Exception found, plus the conclusion |
| Exceptions | What failed and the recommended fix (links to a remediation action in the register) |

## Common mistake to avoid
Don't mark everything "Applicable" and "Implemented". A real SoA has justified exclusions (e.g. physical controls that are mostly covered by AWS) and honest gaps.

## Done when
- [ ] All 93 Annex A controls listed
- [ ] Every "Yes" links to at least one risk ID or obligation
- [ ] Every "No" has a reason
