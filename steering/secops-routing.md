# IaC Trivy AWS — Routing

Khi user dùng ngôn ngữ tự nhiên, route intent theo bảng sau. Đây là dispatcher — KHÔNG tự làm downstream work.

## Routing Table

| User nói... | Route to | Load steering |
|---|---|---|
| Scan toàn bộ dự án / scan full / quét hết | `plan` → `scan` → `analyze` → `track` (full pipeline) | `trivy-aws-scan.md` |
| Scan Terraform / quét IaC / check security | `plan` → `scan` | `trivy-aws-scan.md` |
| Scan CloudFormation / quét CFn | `plan` → `scan` | `trivy-aws-scan.md` |
| Scan Dockerfile / check Docker security | `plan` → `scan` | `trivy-aws-scan.md` |
| Kiểm tra compliance / CIS / AWS Best Practices | `compliance` | `trivy-aws-compliance.md` |
| Fix finding / sửa lỗi {RULE_ID} | `fix` | `trivy-aws-scan.md` (Phase 5) |
| Tiếp tục / bước tiếp theo | `next` | Inspect artifacts → recommend |
| Trạng thái / status / đang ở đâu | `status` | Inspect `.trivy-reports/` |
| Suppress / bỏ qua check | `suppress` | `trivy-aws-skip-review.md` (Suppress Command) |
| Review skip / review suppression / kiểm tra skip | `review-skip` | `trivy-aws-skip-review.md` |
| Check outdated skip / review outdate / skip hết hạn | `review-outdate` | `trivy-aws-skip-review.md` |
| Report / báo cáo | `report` | `trivy-aws-compliance.md` |
| Tạo remediation plan / plan fix | `remediation-plan` | Generate from results + template |
| Tạo tech debt / debt register | `tech-debt` | Generate from results.json + template |
| Scan lại / re-scan | `plan` → `scan` | `trivy-aws-scan.md` |
| So sánh / delta / thay đổi gì | `delta` | Inspect tracking.md |
| Cài đặt trivy / install | `install` | `trivy-aws-scan.md` (Auto-Install) |
| Xuất docx / export word / tạo file word / gửi report | `export-docx` | `docx-export.md` |
| Scan secrets / check secrets | `scan` (with `--scanners misconfig,secret`) | `trivy-aws-scan.md` |

## Routing Priority

Khi ambiguous:
- **Prefer `plan` → `scan`** nếu chưa có scan nào (first time)
- **Prefer `next`** nếu user nói "tiếp tục" và đã có scan trước đó
- **Prefer `fix`** nếu user mention RULE_ID cụ thể (AVD-AWS-*)
- **Prefer `compliance`** nếu user nói framework name (CIS, AWS Best Practices)
- **Prefer full pipeline** nếu user nói "scan toàn bộ" hoặc "quét hết"

## Natural Language Aliases

| User nói | Agent hiểu |
|---|---|
| Scan toàn bộ dự án / scan full / quét hết | plan → scan → analyze → track (full pipeline) |
| Quét / scan / check | plan → scan |
| Scan CFn / CloudFormation | plan → scan (CloudFormation focus) |
| An toàn không? / secure? | plan → scan → analyze |
| Có lỗi gì? / findings? | analyze (nếu có results) hoặc scan (nếu chưa) |
| Fix / sửa / remediate | fix (cần RULE_ID) |
| Bỏ qua / suppress / skip | suppress |
| Review skip / kiểm tra skip / audit skip | review-skip |
| Outdate / hết hạn / expired skip / review outdate | review-outdate |
| Báo cáo / report / tổng hợp | report |
| Tiếp tục / next / làm gì tiếp | next |
| Delta / so sánh / thay đổi | delta (so sánh 2 scans) |
| CIS / CIS 1.4 / AWS Best Practices | compliance {framework} |
| Plan fix / ưu tiên / roadmap | remediation-plan |
| Tech debt / debt / nợ kỹ thuật | tech-debt |
| Xuất file / export / word / docx / gửi report | export-docx |
| Secrets / check secrets / scan secrets | scan with --scanners misconfig,secret |

## Rule ID Formats (Trivy)

Trivy uses AVD-AWS-NNNN format (same as tfsec — inherited from Aqua VDB):

| Format | Example | Context |
|---|---|---|
| AVD-AWS-NNNN | AVD-AWS-0089 | Aqua Vulnerability Database ID (primary) |
| AVDID | AVD-AWS-0089 | Same ID in Trivy JSON `AVDID` field |

Khi user nói rule ID → agent tìm trong results.json qua `Results[].Misconfigurations[].ID` hoặc `Results[].Misconfigurations[].AVDID`.

## Framework Detection Routing

| File pattern detected | Framework | Note |
|---|---|---|
| `*.tf` files | Terraform | Most common |
| `*.yaml`/`*.json` with `AWSTemplateFormatVersion` | CloudFormation | AWS CFn |
| `Dockerfile` | Dockerfile | Docker security |
| `*.yaml` with `apiVersion`/`kind` | Kubernetes | K8s manifests |
| `Chart.yaml` | Helm | Helm charts |
| Mixed | Multi-framework | Trivy handles all |
