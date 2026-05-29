# Output Directory Structure Template

> Agent PHẢI tạo đúng cấu trúc này khi chạy. Không tự ý thêm/bớt folders.

## Khi lần đầu scan (init)

```bash
mkdir -p .trivy-reports/state
mkdir -p .trivy-reports/scans/001
mkdir -p .trivy-reports/reports/compliance
```

Tạo files:
```
.trivy-reports/
├── state/
│   ├── tracking.md            ← from templates/tracking.md
│   └── project-memory.md     ← from templates/project-memory.md
└── scans/
    ├── 001/
    │   ├── plan.md            ← scan plan đã approve
    │   ├── metadata.md        ← from templates/metadata.md
    │   ├── results.json       ← trivy output (raw, không sửa)
    │   ├── summary.md         ← from templates/summary.md
    │   ├── remediation-plan.md ← from templates/remediation-plan.md
    │   └── tech-debt.md       ← from templates/tech-debt.md
    └── latest.txt             ← nội dung: "001"
```

## Khi scan lần 2+

```bash
LATEST=$(cat .trivy-reports/scans/latest.txt)
NEXT=$(printf "%03d" $((10#$LATEST + 1)))
mkdir -p .trivy-reports/scans/$NEXT
```

## Full structure

```
.trivy-reports/
├── state/
│   ├── tracking.md
│   └── project-memory.md
├── scans/
│   ├── 001/
│   │   ├── plan.md
│   │   ├── metadata.md
│   │   ├── results.json
│   │   ├── summary.md
│   │   ├── remediation-plan.md
│   │   └── tech-debt.md
│   ├── 002/
│   │   ├── ... (same + delta.md)
│   └── latest.txt
└── reports/
    └── compliance/
        ├── cis-aws-1.4.md
        └── aws-best-practices.md
```

## Rules

| Rule | Description |
|------|-------------|
| Scan folder = immutable | SAU khi tạo, KHÔNG sửa files trong `scans/{NNN}/` |
| State = append-only | `tracking.md` chỉ append |
| Memory = update in-place | `project-memory.md` có thể update |
| Reports = overwrite ok | Reports regenerate khi user yêu cầu |
| latest.txt = overwrite | Luôn chứa số scan mới nhất |
| Folder naming = 3 digits | 001, 002, ..., 999 |
