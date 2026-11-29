# Evidence

Proof that controls were tested and fixes worked. This is what an auditor would ask for.

```
evidence/
└── aws/
    ├── before/   screenshots and exports of failed checks
    └── after/    the same checks after remediation
```

## File naming
`YYYY-MM-DD_F-001_short-description.png`, e.g. `2027-02-10_F-003_s3-public-access-block.png`

## Before committing anything
- [ ] Account IDs, access keys and ARNs blurred or removed
- [ ] No real personal data
