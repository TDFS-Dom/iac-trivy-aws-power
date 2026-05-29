# SecOps Report — DOCX Export Rules

Khi user yêu cầu xuất report sang `.docx`, agent PHẢI follow quy trình dưới đây.

> Adapted for Trivy. Same workflow as tfsec version, adjusted paths for `.trivy-reports/`.

---

## Khi nào áp dụng

- User nói: "xuất docx", "export word", "tạo file word", "gửi report"

---

## Scope — Nội dung gom vào 1 file .docx

```markdown
# IaC Security Report — {project_name}

## 1. Executive Summary       ← summary.md
## 2. Scan Context            ← metadata.md
## 3. Findings Detail         ← remediation-plan.md
## 4. Tech Debt Register      ← tech-debt.md
## 5. Suppression Review      ← (nếu đã chạy review-skip)
## 6. Delta                   ← delta.md (scan #002+)
## 7. Scan History            ← state/tracking.md
## 8. Project Context         ← state/project-memory.md
## Appendix A: Scan Plan      ← plan.md
```

---

## Workflow

### Step 1: Assemble Markdown
- Gom nội dung từ `.trivy-reports/scans/{NNN}/` + `state/`
- Giữ nguyên tables
- Replace emoji → text markers
- Remove agent-only sections
- Add scanner info: "Scanner: Trivy {version} (Aqua Security)"

### Step 2: Convert to .docx (Pandoc)
```bash
pandoc {assembled}.md \
  -o "{project_name}-security-report-{NNN}.docx" \
  --toc --toc-depth=3 \
  --wrap=none \
  --columns=10000
```

### Step 3: Post-process (python-docx)
- Body: Times New Roman 12pt
- Headings: Arial (16/13/12/11pt)
- Tables: Arial 10pt, header row gray
- Page breaks before H1

---

## Output Location

```
.trivy-reports/
└── reports/
    └── {project_name}-security-report-{NNN}.docx
```

---

## Emoji → Text Replacement

| Emoji | Text |
|---|---|
| ✅ | [PASS] |
| ❌ | [FAIL] |
| 🔴 CRITICAL | **CRITICAL** |
| 🟠 HIGH | **HIGH** |
| 🟡 MEDIUM | MEDIUM |
| 🟢 LOW | LOW |
| 📋 | [PLAN] |
| 🔍 | [SCAN] |
| 📊 | [ANALYZE] |

---

## Prerequisites

- `pandoc` installed (`brew install pandoc` or `apt install pandoc`)
- Optional: `python-docx` for post-processing (`pip install python-docx`)

---

*Adapted from iac-tfsec-aws-power docx-export.md — same style guide and post-processing rules apply.*
