# IaC Trivy AWS — Kiro Power

Scan và bảo mật AWS Infrastructure as Code (Terraform, CloudFormation, Dockerfile) bằng [Trivy](https://github.com/aquasecurity/trivy) (Aqua Security). Chạy trực tiếp trên máy local, tự động tạo report đầy đủ sau mỗi scan.

> ✅ **Actively Maintained** — Trivy is the recommended successor to tfsec. Same AVD-AWS-* check IDs, multi-framework support, built-in compliance scanning.

## Cài đặt

### 1. Cài Trivy

```bash
# macOS
brew install trivy

# Linux (Debian/Ubuntu)
sudo apt-get install wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt-get update && sudo apt-get install trivy

# Linux (binary download)
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Docker
docker pull aquasec/trivy
```

### 2. Cài Power vào Kiro

Mở Kiro → Powers panel → Install from repository:

```
https://github.com/TDFS-Dom/iac-trivy-aws-power
```

## Sử dụng

Mở chat trong Kiro, nói:

```
Scan toàn bộ dự án
```

Power tự động chạy full pipeline — không cần thêm lệnh nào:

```
Plan → Scan (all AWS checks) → Analyze → Report đầy đủ
```

### Các lệnh khác

| Bạn nói | Power làm |
|---------|-----------|
| Scan toàn bộ dự án | Full pipeline + report |
| Scan CloudFormation | Scan chỉ CloudFormation templates |
| Fix AVD-AWS-0089 | Sửa file source + verify |
| Tiếp tục | Xem state → recommend next |
| Report CIS AWS 1.4 | Built-in compliance report |
| Review skip | Đánh giá logic các `#trivy:ignore` trong code |
| Review outdate | Tìm skip hết hạn, orphaned, deprecated |
| Suppress AVD-AWS-0086 | Thêm inline skip với justification |
| Tạo baseline | Lock current state |
| Export docx | Xuất security report .docx |
| Scan secrets | Scan IaC + secrets (`--scanners misconfig,secret`) |

## Key Advantages

### 1. Multi-Framework Support
Trivy scans MORE than just Terraform:
- **Terraform** (.tf) — full HCL parsing
- **CloudFormation** (.yaml/.json) — native CFn support
- **Dockerfile** — Docker security best practices
- **Kubernetes** (.yaml) — K8s security policies
- **Helm** (Chart.yaml + templates) — Helm chart scanning

### 2. Built-in Severity
**Trivy provides severity (CRITICAL/HIGH/MEDIUM/LOW) directly in JSON output.** This eliminates:
- ❌ External classification scripts
- ❌ Severity lookup maps
- ❌ Manual severity-map.md maintenance
- ❌ Risk of agent misclassification

### 3. Built-in Compliance Scanning
```bash
# CIS AWS Foundations 1.4 — one command!
trivy config . --compliance aws-cis-1.4

# Other built-in compliance frameworks
trivy config . --compliance aws-cis-1.2
```

### 4. Backward Compatible with tfsec
- Same `AVD-AWS-NNNN` check IDs
- Supports `#tfsec:ignore:AVD-AWS-NNNN` comments (backward compat)
- New format: `#trivy:ignore:AVD-AWS-NNNN`

### 5. Secrets Scanning (Bonus)
```bash
# Scan for misconfigs AND secrets in one pass
trivy config . --scanners misconfig,secret
```

## Output — Mỗi scan tạo gì?

Mỗi scan tạo 1 folder hoàn chỉnh (self-contained snapshot):

```
.trivy-reports/
├── state/
│   ├── tracking.md                # Timeline tất cả scans
│   └── project-memory.md          # Decisions, suppressions
├── scans/
│   ├── 001/
│   │   ├── plan.md                # Scan plan đã approve
│   │   ├── metadata.md            # Context (date, version, scope)
│   │   ├── results.json           # Raw Trivy output
│   │   ├── summary.md             # Findings overview
│   │   ├── remediation-plan.md    # Priority fix plan (P0→P3)
│   │   └── tech-debt.md           # Accepted debt register
│   ├── 002/
│   │   ├── ... (same)
│   │   └── delta.md               # Changes vs scan trước
│   └── latest.txt                 # "002"
└── reports/
    └── compliance/
        └── cis-aws-1.4.md
```

## Workflow

```mermaid
flowchart TD
    START([User: Scan toàn bộ dự án]) --> PLAN[📋 Plan — detect files, approve]
    PLAN --> SCAN[🔍 Scan — trivy config full checks]
    SCAN --> ANALYZE[📊 Analyze — parse results.json]
    ANALYZE --> OUTPUT[📁 Generate ALL files]
    OUTPUT --> PRESENT[📋 Show summary to user]
```

## Trivy JSON Output Structure (IaC/Config Scanning)

```json
{
  "SchemaVersion": 2,
  "Results": [
    {
      "Target": "s3.tf",
      "Class": "config",
      "Type": "terraform",
      "MisconfSummary": {
        "Successes": 5,
        "Failures": 2,
        "Exceptions": 0
      },
      "Misconfigurations": [
        {
          "Type": "Terraform Security Check",
          "ID": "AVD-AWS-0089",
          "AVDID": "AVD-AWS-0089",
          "Title": "S3 Access block should block public ACLs",
          "Description": "S3 buckets should block public ACLs...",
          "Message": "No public access block so not blocking public acls",
          "Resolution": "Enable blocking any PUT calls to S3 with a public ACL",
          "Severity": "HIGH",
          "PrimaryURL": "https://avd.aquasec.com/misconfig/avd-aws-0089",
          "References": ["..."],
          "Status": "FAIL",
          "CauseMetadata": {
            "Resource": "aws_s3_bucket.example",
            "Provider": "AWS",
            "Service": "s3",
            "StartLine": 1,
            "EndLine": 10
          }
        }
      ]
    }
  ]
}
```

## remediation-plan.md — Chi tiết

Mỗi finding có đầy đủ:

| # | Rule ID | Finding | Resource | File | Line | Severity | Status |
|---|---------|---------|----------|------|------|----------|--------|
| 1 | AVD-AWS-0089 | S3 public ACL | `aws_s3_bucket.data` | `s3.tf` | 15 | HIGH | ⬚ Open |

Grouped theo priority:
- **P0 (CRITICAL)** — fix trong 24h
- **P1 (HIGH)** — fix sprint này
- **P2 (MEDIUM)** — plan quarter tới
- **P3 (LOW)** — backlog hoặc suppress

## Coverage

- **All Trivy AWS checks** (full scan, không filter)
- **Frameworks**: Terraform, CloudFormation, Dockerfile
- **Severity**: Built-in (CRITICAL/HIGH/MEDIUM/LOW) — NO external lookup needed
- **Compliance**: CIS AWS 1.2, CIS AWS 1.4 (built-in), AWS Well-Architected
- **Check IDs**: `AVD-AWS-NNNN` (Aqua Vulnerability Database)
- **Secrets**: Optional (`--scanners misconfig,secret`)

## Dành cho Landing Zone

Scan recursive toàn bộ workspace:

```
your-landing-zone/
├── level0-foundation/      ← scan
├── level1-security/        ← scan
├── level2-connectivity/    ← scan
├── _modules/               ← scan
├── cloudformation/         ← scan (CFn templates)
└── ...                     ← scan hết
```

Command: `trivy config . --format json`

## Architecture

```
iac-trivy-aws-power/
├── POWER.md                             # Kiro entry point
├── README.md                            # Bạn đang đọc
├── references/
│   └── templates/                       # Templates cho mọi output
│       ├── parse-results-guide.md       # JSON→template mapping (Trivy format)
│       ├── directory-structure.md       # Folder rules
│       ├── plan.md
│       ├── metadata.md
│       ├── summary.md
│       ├── delta.md
│       ├── remediation-plan.md
│       ├── tech-debt.md
│       ├── tracking.md
│       └── project-memory.md
└── steering/                            # Kiro loads on-demand (7 files)
    ├── secops-contract.md               # Core rules (always-loaded)
    ├── secops-routing.md                # Intent dispatch (always-loaded)
    ├── secops-token-budget.md           # Context management
    ├── trivy-aws-scan.md                # Execution workflow
    ├── trivy-aws-compliance.md          # Compliance mapping + built-in
    ├── trivy-aws-skip-review.md         # Review skip logic + detect outdated
    └── docx-export.md                   # Export to .docx
```

## Key Principles

- **Full Scan Default** — all checks, không filter, không skip
- **Severity From Output** — read directly from Trivy JSON, NO self-classification
- **Multi-Framework** — auto-detect Terraform/CloudFormation/Dockerfile
- **Full Pipeline** — "scan dự án" = chạy hết + report tự động
- **Per-Scan Snapshot** — mỗi scan folder là self-contained
- **Session Continuity** — nhớ state giữa sessions
- **Parse Real Data** — extract từ results.json, không để placeholder
- **Built-in Compliance** — use `--compliance` flag, no manual mapping needed
- **Backward Compatible** — supports tfsec ignore comments

## Yêu cầu

- [Kiro IDE](https://kiro.dev)
- Trivy (`brew install trivy`)
- IaC files (`.tf`, CloudFormation `.yaml`/`.json`, or `Dockerfile`)

## License

MIT
