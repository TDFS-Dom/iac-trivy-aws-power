---
name: "iac-trivy-aws"
displayName: "IaC Trivy AWS"
description: "Scan và bảo mật AWS Infrastructure as Code (Terraform, CloudFormation, Dockerfile) bằng Trivy. Actively maintained successor to tfsec. Built-in severity, multi-framework support."
keywords: ["iac", "trivy", "terraform", "cloudformation", "aws", "security", "compliance", "aqua", "cloud-security", "infrastructure-as-code", "devsecops", "scanning", "misconfig"]
author: "TDFS-Dom"
---

# IaC Trivy AWS — Kiro Power

Scan và bảo mật AWS Infrastructure as Code bằng [Trivy](https://github.com/aquasecurity/trivy) (Aqua Security). Power này chạy trực tiếp trên máy local, lifecycle-driven với plan → memory → tracking.

> ✅ **Recommended**: Trivy is the actively maintained successor to tfsec. Multi-framework support (Terraform, CloudFormation, Dockerfile, Kubernetes, Helm). Same AVD-AWS-* check IDs. Built-in compliance scanning.

## Overview

Power này cung cấp **lifecycle-driven SecOps workflow** — từ planning đến reporting, với state tracking và session continuity.

**SecOps Lifecycle:**
```
plan → scan → analyze → track → remediate → verify → report
```

**Key capabilities:**
- Chạy Trivy trực tiếp trên local machine
- **Multi-framework**: Terraform (.tf), CloudFormation (.yaml/.json), Dockerfile, Kubernetes, Helm
- Full scan mặc định (tất cả AWS checks)
- **Severity có sẵn trong output** — Trivy cung cấp CRITICAL/HIGH/MEDIUM/LOW trực tiếp
- **Built-in compliance** — `trivy config --compliance aws-cis-1.4` 
- Plan trước mỗi scan (user approve trước khi execute)
- Tracking history giữa các lần scan (delta comparison)
- Project memory (decisions, suppressions, patterns)
- State-aware continuation ("tiếp tục" → inspect → recommend)
- Auto-remediation với verify loop
- **Backward compatible** với `#tfsec:ignore` comments

**Key Advantages:**
- Actively maintained — new checks regularly
- Multi-framework (not just Terraform)
- Built-in severity — no classification script
- Built-in compliance scanning (CIS AWS 1.2, 1.4)
- Same AVD-AWS-* IDs as tfsec (migration-friendly)
- Also scans for secrets (`--scanners misconfig,secret`)
- Supports expiry on ignore comments

## When to Load Steering Files

### Always-loaded (core contract + routing)
- Understanding lifecycle, paths, prerequisites, behavior rules → `secops-contract.md`
- Routing user intent to correct workflow → `secops-routing.md`

### On-demand (load per active command)
- Running scan workflow → `trivy-aws-scan.md`
- Compliance analysis → `trivy-aws-compliance.md`
- Reviewing skip/suppression logic + outdated skips → `trivy-aws-skip-review.md`
- Detecting next step → `secops-contract.md` (Next Step section)
- Token budget management → `secops-token-budget.md`
- Export report to .docx → `docx-export.md`

## Quick Start

### Scan lần đầu
```
Scan infrastructure cho AWS security
```

### Tiếp tục sau session trước
```
Tiếp tục — bước tiếp theo là gì?
```

### Fix specific finding
```
Fix AVD-AWS-0089 trong s3.tf
```

### Compliance report (built-in!)
```
Report compliance CIS AWS 1.4
```

### Review skip logic
```
Review skip — kiểm tra logic các trivy:ignore trong code
```

### Scan CloudFormation
```
Scan CloudFormation templates cho AWS security
```

## Output Directory Structure

```
{project}/
├── .trivy-reports/
│   ├── state/
│   │   ├── tracking.md          # Scan timeline (append-only)
│   │   └── project-memory.md    # Decisions, config, suppressions
│   ├── scans/
│   │   ├── 001/                 # Per-scan self-contained snapshot
│   │   │   ├── plan.md
│   │   │   ├── metadata.md
│   │   │   ├── results.json
│   │   │   ├── summary.md
│   │   │   ├── remediation-plan.md
│   │   │   └── tech-debt.md
│   │   ├── 002/
│   │   │   ├── ... (same + delta.md)
│   │   └── latest.txt           # "002"
│   └── reports/
│       └── compliance/
└── trivy.yaml                   # Trivy config (optional)
```

## Behavior Rules (Summary)

Full rules in `secops-contract.md`. Key points:

1. **Plan-First** — KHÔNG scan khi chưa có user approve plan
2. **Full-Scan Default** — Quét TẤT CẢ checks, phân loại severity từ output
3. **Severity From Output** — Trivy provides severity directly. Agent reads it. NO self-classification.
4. **Multi-Framework** — Detect framework automatically (Terraform/CloudFormation/Dockerfile)
5. **Append-Only** — Tracking history chỉ append, KHÔNG overwrite
6. **Fail-Closed** — Ambiguous directory? Stop and ask
7. **Impact-First** — Thay đổi scope/suppression → impact analysis trước
8. **Auto-Verify** — Fix xong → tự re-scan check đó
9. **Overwrite Protection** — KHÔNG ghi đè files khi chưa approve
10. **Security** — KHÔNG scan directories chứa secrets

## Execution Model

### Phase 1: PLAN
- Detect IaC files (.tf, .yaml, .json, Dockerfile)
- Check Trivy installed
- Check existing state (tracking.md)
- Present plan → wait for approval

### Phase 2: SCAN (local execution)
```bash
trivy config {target_dir} --format json --output .trivy-reports/scans/{NNN}/results.json --severity CRITICAL,HIGH,MEDIUM,LOW
```

### Phase 3: ANALYZE
- Parse JSON → Results[].Misconfigurations[] → severity breakdown
- Top findings list (CRITICAL → HIGH → MEDIUM → LOW)
- Present summary tables

### Phase 4: TRACK
- Append scan entry to tracking.md
- Calculate delta vs previous scan
- Update remediation log

### Phase 5: REMEDIATE (on request)
- Read finding detail → suggest fix
- Apply fix → re-scan targeted → verify PASS/FAIL
- Update tracking

### Phase 6: VERIFY
- Re-scan targeted checks after fix
- Report PASS/FAIL

### Phase 7: REPORT
- Generate compliance report
- Built-in: `trivy config --compliance aws-cis-1.4`
- Map findings to frameworks

## Session Continuity

Khi user quay lại (new session):
1. Đọc `.trivy-reports/state/tracking.md` → scan history
2. Đọc `.trivy-reports/state/project-memory.md` → decisions
3. Báo context + recommend next action

```
📊 SecOps Status
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Scanner: Trivy (Aqua Security)
Scans: 3 performed
Last: 2026-05-26 — 12 findings (2 CRITICAL, 5 HIGH)
Fixed: 7/12
Pending: 5 (0 CRITICAL, 3 HIGH, 2 MEDIUM)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
→ Next: Fix 3 HIGH findings
→ Priority: AVD-AWS-0089 — s3.tf:15
```

## Key AWS Checks (Quick Reference)

| Rule ID | Service | Description | Severity |
|---------|---------|-------------|----------|
| AVD-AWS-0089 | S3 | S3 access block should block public ACLs | HIGH |
| AVD-AWS-0132 | S3 | S3 encryption should be enabled | HIGH |
| AVD-AWS-0086 | S3 | S3 bucket logging | MEDIUM |
| AVD-AWS-0091 | S3 | S3 versioning enabled | MEDIUM |
| AVD-AWS-0107 | VPC | Security group rule allows ingress from 0.0.0.0/0 | CRITICAL |
| AVD-AWS-0131 | EC2 | EBS volumes should be encrypted | HIGH |
| AVD-AWS-0080 | RDS | RDS encryption at rest | HIGH |
| AVD-AWS-0057 | IAM | IAM policy should not have wildcard actions | HIGH |
| AVD-AWS-0065 | CloudTrail | CloudTrail should be enabled | HIGH |
| AVD-AWS-0104 | EKS | EKS encryption enabled | HIGH |

## Multi-Framework Support

| Framework | File Types | Detected By |
|---|---|---|
| Terraform | `.tf`, `.tf.json` | HCL parser |
| CloudFormation | `.yaml`, `.json` (with AWSTemplateFormatVersion) | CFn parser |
| Dockerfile | `Dockerfile`, `*.dockerfile` | Dockerfile parser |
| Kubernetes | `.yaml` (with apiVersion/kind) | K8s parser |
| Helm | `Chart.yaml` + templates/ | Helm parser |

> **Note**: This power focuses on AWS misconfigurations. For Kubernetes-specific scanning, a dedicated power may be more appropriate.

## Trivy vs tfsec Migration

| Feature | tfsec (deprecated) | Trivy (active) |
|---|---|---|
| Status | ⚠️ Deprecated | ✅ Actively maintained |
| Frameworks | Terraform only | Terraform + CloudFormation + Dockerfile + K8s + Helm |
| Command | `tfsec .` | `trivy config .` |
| Check IDs | AVD-AWS-NNNN | AVD-AWS-NNNN (same!) |
| Severity | Built-in | Built-in |
| Compliance | Manual mapping | Built-in (`--compliance`) |
| Ignore format | `#tfsec:ignore:` | `#trivy:ignore:` (also supports `#tfsec:ignore:`) |
| Secrets scan | No | Yes (`--scanners misconfig,secret`) |
| Output dir | `.tfsec-reports/` | `.trivy-reports/` |

---

## Changelog

### v1.0.0 (2026-06-15)
- Initial release (successor to iac-tfsec-aws-power)
- Multi-framework support (Terraform + CloudFormation + Dockerfile)
- Built-in compliance scanning (`--compliance aws-cis-1.4`)
- Same AVD-AWS-* check IDs (backward compatible)
- Supports both `#trivy:ignore:` and `#tfsec:ignore:` comments
- Built-in severity — NO classification script needed
- Lifecycle-driven architecture (contract, routing, token-budget)
- 6 steering files (2 always-loaded + 4 on-demand)
- Plan → Scan → Analyze → Track → Remediate → Verify → Report
- State-aware continuation + project memory
