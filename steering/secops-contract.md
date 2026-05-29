# IaC Trivy AWS — Contract

Core contract cho IaC Trivy AWS Power. File này được load TRƯỚC mọi steering file khác.

## Defaults

- Language: `vi` (Vietnamese) cho giải thích, English cho commands/output
- Scan mode: **FULL SCAN** — tất cả checks Trivy cung cấp cho AWS
- Framework: **Multi-framework** (Terraform, CloudFormation, Dockerfile)
- Command: `trivy config` (NOT `trivy fs` — that's for vulnerabilities)
- Execution: Trực tiếp trên máy local
- Output format: JSON
- Tracking: Append-only (KHÔNG overwrite history)

## SecOps Lifecycle

```
plan → scan → analyze → track → remediate → verify → report
```

| Phase | Command | Output |
|---|---|---|
| 1. Plan | `plan` | scans/{NNN}/plan.md |
| 2. Scan | `scan` | scans/{NNN}/results.json |
| 3. Analyze | `analyze` | Summary tables + severity breakdown |
| 4. Track | `track` | tracking.md (append scan entry) |
| 5. Remediate | `fix` | Modified source files |
| 6. Verify | `verify` | Re-scan targeted checks |
| 7. Report | `report` | compliance-report.md |

## Paths

```yaml
# State (persistent, read every session)
state_tracking: .trivy-reports/state/tracking.md
state_memory: .trivy-reports/state/project-memory.md

# Scans (versioned per scan)
scans_dir: .trivy-reports/scans/
scan_folder: .trivy-reports/scans/{NNN}/
scan_metadata: .trivy-reports/scans/{NNN}/metadata.md
scan_results: .trivy-reports/scans/{NNN}/results.json
scan_summary: .trivy-reports/scans/{NNN}/summary.md
scan_plan: .trivy-reports/scans/{NNN}/plan.md
scan_delta: .trivy-reports/scans/{NNN}/delta.md
scan_latest: .trivy-reports/scans/latest.txt

# Per-scan artifacts (snapshot per scan)
scan_remediation_plan: .trivy-reports/scans/{NNN}/remediation-plan.md
scan_tech_debt: .trivy-reports/scans/{NNN}/tech-debt.md

# Reports (on-demand, aggregated cross-scan)
reports_dir: .trivy-reports/reports/
compliance_report: .trivy-reports/reports/compliance/{framework}.md
```

### Scan Versioning Rules
- Folder name = 3-digit zero-padded: `001/`, `002/`, `003/`
- `latest.txt` = single line containing current scan number (e.g. "003")
- `delta.md` created from scan #002 onwards
- `results.json` = raw Trivy JSON output (KHÔNG modify)
- `summary.md` = human-readable (generated from results.json)
- `metadata.md` = scan context (date, version, scope, duration)
- Templates in `references/templates/` — agent PHẢI dùng đúng format

## Commands & Prerequisites

| Command | Requires | Outputs |
|---|---|---|
| plan | IaC files detected | scans/{NNN}/plan.md |
| scan | plan approved + trivy installed | scans/{NNN}/results.json |
| analyze | scan results exist | Summary (display only) |
| track | scan results exist | tracking.md (append) |
| fix {RULE_ID} | scan results + finding in JSON | Modified source file |
| verify {RULE_ID} | fix applied | Re-scan result (PASS/FAIL) |
| report | ≥1 scan in tracking | compliance-report.md |
| status | — | Current state inspection |
| next | — | Recommended next action |
| compliance {framework} | scan results exist | Filtered compliance view |
| suppress {RULE_ID} | scan results | Inline comment added to source |

## Trivy-Specific Rules

### Command Format
```bash
# IaC misconfiguration scanning — ALWAYS use `trivy config`
trivy config {target_dir} --format json --output {output_path} --severity CRITICAL,HIGH,MEDIUM,LOW

# NEVER use `trivy fs` — that scans for package vulnerabilities, NOT IaC misconfigs
# NEVER use `trivy image` — that's for container image scanning
```

### Multi-Framework Detection
Agent PHẢI auto-detect framework:
- `.tf` files → Terraform
- `.yaml`/`.json` with `AWSTemplateFormatVersion` → CloudFormation
- `Dockerfile` → Dockerfile
- `.yaml` with `apiVersion`/`kind` → Kubernetes
- `Chart.yaml` → Helm

### JSON Structure (Trivy config output)
Trivy output is NESTED — different from tfsec flat array:
```
Results[] → each has Target, Class, Type, Misconfigurations[]
```
Agent PHẢI iterate: `for result in Results: for misconf in result.Misconfigurations:`

### Ignore Comment Format
Trivy supports BOTH formats:
```hcl
#trivy:ignore:AVD-AWS-0089 Justification here
#tfsec:ignore:AVD-AWS-0089 Also works (backward compat)
```

### Expiry Format
```hcl
#trivy:ignore:AVD-AWS-0089:exp:2025-12-31 Temporary exception
```

## Behavior Rules

1. **Plan-First** — KHÔNG scan khi chưa có user approve plan
2. **Full-Scan Default** — Quét TẤT CẢ checks, phân loại severity từ output
3. **Severity From Output** — Trivy cung cấp severity trực tiếp. KHÔNG classify riêng.
4. **Multi-Framework** — Auto-detect, report framework type per finding
5. **Append-Only** — Tracking chỉ append, KHÔNG overwrite
6. **Fail-Closed** — Ambiguous directory? Stop and ask
7. **Impact-First** — Thay đổi scope/suppression → impact analysis trước
8. **Auto-Verify** — Fix xong → tự re-scan check đó
9. **Overwrite Protection** — KHÔNG ghi đè files khi chưa approve
10. **Security** — KHÔNG scan directories chứa secrets (trừ `--scanners secret`)
11. **Use `trivy config`** — NEVER `trivy fs` or `trivy image` for IaC scanning
