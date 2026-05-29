# Tech Debt Register — Scan #{NNN}

## Summary

| Category | Count |
|----------|-------|
| Accepted Debt | {N} |
| Needs Review | {N} |
| Suppression Candidates | {N} |

---

## Accepted Debt

Items with clear justification for deferral.

| # | Rule ID | Resource | File | Severity | Framework | Justification |
|---|---------|----------|------|----------|-----------|---------------|
| 1 | {rule_id} | {resource} | {file}:{line} | {severity} | {framework} | {justification} |

---

## Needs Review

Items that need team decision.

| # | Rule ID | Resource | File | Severity | Framework | Context |
|---|---------|----------|------|----------|-----------|---------|
| 1 | {rule_id} | {resource} | {file}:{line} | {severity} | {framework} | {context} |

---

## Suppression Candidates

Likely false positives or architecture-specific exceptions.

| # | Rule ID | Resource | File | Severity | Framework | Reason |
|---|---------|----------|------|----------|-----------|--------|
| 1 | {rule_id} | {resource} | {file}:{line} | {severity} | {framework} | {reason} |

---

## Notes

- Tech debt = P2 (MEDIUM) + P3 (LOW) findings
- Severity from Trivy output (built-in)
- Level 1: auto-generated from scan results
- Level 2: user-enriched with acceptance criteria and review dates
- Suppression format: `#trivy:ignore:AVD-AWS-NNNN:exp:YYYY-MM-DD justification`
