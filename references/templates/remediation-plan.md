# Remediation Plan — Scan #{NNN}

## Priority Matrix

| Priority | Severity | Count | Timeline |
|----------|----------|-------|----------|
| P0 | CRITICAL | {N} | Fix in 24h |
| P1 | HIGH | {N} | Fix this sprint |
| P2 | MEDIUM | {N} | Plan next quarter |
| P3 | LOW | {N} | Backlog/suppress |

---

## P0 — CRITICAL (Fix Immediately)

### {rule_id} — {title} ({count} findings)

| # | Resource | File | Line | Framework | Resolution |
|---|----------|------|------|-----------|------------|
| 1 | {resource} | {filename} | {start_line} | {terraform/cfn} | {resolution} |

---

## P1 — HIGH (Fix This Sprint)

### {rule_id} — {title} ({count} findings)

| # | Resource | File | Line | Framework | Resolution |
|---|----------|------|------|-----------|------------|
| 1 | {resource} | {filename} | {start_line} | {terraform/cfn} | {resolution} |

---

## P2 — MEDIUM (Plan Remediation)

### {rule_id} — {title} ({count} findings)

| # | Resource | File | Line | Framework |
|---|----------|------|------|-----------|
| 1 | {resource} | {filename} | {start_line} | {terraform/cfn} |

---

## P3 — LOW (Track/Suppress)

### {rule_id} — {title} ({count} findings)

| # | Resource | File | Line | Framework |
|---|----------|------|------|-----------|
| 1 | {resource} | {filename} | {start_line} | {terraform/cfn} |

---

## Notes

- Severity read DIRECTLY from Trivy output (no manual classification)
- Each finding listed individually with resource + file + line + framework
- Resolution guidance from Trivy's `Resolution` field
- Message field provides specific issue context
- PrimaryURL links to Aqua VDB for full documentation
