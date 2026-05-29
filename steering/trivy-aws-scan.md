# Trivy AWS Scan — Execution Workflow

Hướng dẫn chi tiết để AI agent thực thi scan trên máy local. PHẢI follow đúng thứ tự.

---

## PHASE 1: PLAN (Bắt buộc trước mọi scan)

### Step 1.1: Detect IaC Files

```bash
# Tìm Terraform files
find . -name "*.tf" -not -path "*/.terraform/*" -not -path "*/node_modules/*" | wc -l

# Tìm CloudFormation files
find . -name "*.yaml" -o -name "*.yml" -o -name "*.json" | xargs grep -l "AWSTemplateFormatVersion" 2>/dev/null | wc -l

# Tìm Dockerfiles
find . -name "Dockerfile" -o -name "*.dockerfile" | wc -l

# List directories chứa IaC files
find . \( -name "*.tf" -o -name "Dockerfile" \) -not -path "*/.terraform/*" -exec dirname {} \; | sort -u
```

### Step 1.2: Check Prerequisites

```bash
# Verify Trivy installed
trivy --version 2>/dev/null || echo "TRIVY_NOT_INSTALLED"
```

**Nếu TRIVY_NOT_INSTALLED:**
- Hỏi user: "Trivy chưa được cài. Cài bằng `brew install trivy` hoặc download binary?"
- KHÔNG tự install khi chưa được approve

### Step 1.3: Check Existing State

```bash
# Có tracking file từ lần scan trước không?
test -f .trivy-reports/state/tracking.md && echo "EXISTING_TRACKING" || echo "FIRST_SCAN"

# Có config không?
test -f trivy.yaml && echo "HAS_CONFIG" || echo "NO_CONFIG"
```

**Nếu EXISTING_TRACKING:**
- Đọc tracking.md → lấy scan history
- Báo user: "Đã có N lần scan trước. Lần scan gần nhất: {date}, {failed_count} findings."
- Suggest: re-scan để check delta

### Step 1.4: Create Plan

Tạo scan plan và trình user. Format:

```markdown
## 📋 Scan Plan

| Attribute | Value |
|-----------|-------|
| Target | {dir} ({N} IaC files) |
| Frameworks | {Terraform / CloudFormation / Dockerfile / mixed} |
| Scanner | Trivy {version} (Aqua Security) |
| Mode | **FULL SCAN** — tất cả AWS checks |
| Command | `trivy config` |
| Severity | Built-in (CRITICAL/HIGH/MEDIUM/LOW) |
| Output | .trivy-reports/ |
| Estimated Time | ~{N}s |

### Files Detected
- Terraform: {N} files
- CloudFormation: {N} files
- Dockerfile: {N} files

### Proceed?
```

---

## PHASE 2: SCAN (Execution)

### Step 2.1: Determine Scan Number

```bash
if [ -f .trivy-reports/scans/latest.txt ]; then
    LATEST=$(cat .trivy-reports/scans/latest.txt)
    NEXT=$(printf "%03d" $((10#$LATEST + 1)))
else
    NEXT="001"
fi
echo $NEXT
```

### Step 2.2: Create Directory Structure

```bash
mkdir -p .trivy-reports/state
mkdir -p .trivy-reports/scans/$NEXT
mkdir -p .trivy-reports/reports/compliance
```

### Step 2.3: Execute Trivy Scan

```bash
# CRITICAL: Use `trivy config` for IaC scanning, NOT `trivy fs`
trivy config {target_dir} \
  --format json \
  --output .trivy-reports/scans/$NEXT/results.json \
  --severity CRITICAL,HIGH,MEDIUM,LOW

# Optional: Include secrets scanning
# trivy config {target_dir} \
#   --format json \
#   --output .trivy-reports/scans/$NEXT/results.json \
#   --severity CRITICAL,HIGH,MEDIUM,LOW \
#   --scanners misconfig,secret
```

### Step 2.4: Verify Output

```bash
# Check file exists and is valid JSON
test -f .trivy-reports/scans/$NEXT/results.json && \
  python3 -c "import json; json.load(open('.trivy-reports/scans/$NEXT/results.json'))" && \
  echo "SCAN_SUCCESS" || echo "SCAN_FAILED"
```

### Step 2.5: Update latest.txt

```bash
echo "$NEXT" > .trivy-reports/scans/latest.txt
```

---

## PHASE 3: ANALYZE

### Step 3.1: Parse Results

Trivy output structure for `trivy config`:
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
          "Description": "...",
          "Message": "No public access block...",
          "Resolution": "Enable blocking any PUT calls...",
          "Severity": "HIGH",
          "PrimaryURL": "https://avd.aquasec.com/misconfig/avd-aws-0089",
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

### Step 3.2: Extract All Findings (Flatten nested structure)

```python
import json

with open('results.json') as f:
    data = json.load(f)

findings = []
for result in data.get('Results', []):
    target = result.get('Target', '')
    framework = result.get('Type', 'unknown')
    for misconf in result.get('Misconfigurations', []):
        if misconf.get('Status') == 'FAIL':
            findings.append({
                'id': misconf.get('ID', ''),
                'title': misconf.get('Title', ''),
                'severity': misconf.get('Severity', 'UNKNOWN'),
                'resource': misconf.get('CauseMetadata', {}).get('Resource', ''),
                'service': misconf.get('CauseMetadata', {}).get('Service', ''),
                'file': target,
                'start_line': misconf.get('CauseMetadata', {}).get('StartLine', 0),
                'end_line': misconf.get('CauseMetadata', {}).get('EndLine', 0),
                'resolution': misconf.get('Resolution', ''),
                'message': misconf.get('Message', ''),
                'url': misconf.get('PrimaryURL', ''),
                'framework': framework
            })

total = len(findings)
```

### Step 3.3: Count by Severity

```python
sev_count = {}
for f in findings:
    s = f['severity']
    sev_count[s] = sev_count.get(s, 0) + 1
```

### Step 3.4: MisconfSummary Quick Stats

```python
total_successes = sum(r.get('MisconfSummary', {}).get('Successes', 0) for r in data.get('Results', []))
total_failures = sum(r.get('MisconfSummary', {}).get('Failures', 0) for r in data.get('Results', []))
total_exceptions = sum(r.get('MisconfSummary', {}).get('Exceptions', 0) for r in data.get('Results', []))
```

### Step 3.5: Present Summary

Display severity breakdown, top findings, service breakdown, file breakdown.

---

## PHASE 4: TRACK

### Step 4.1: Append to tracking.md

Add new entry to `.trivy-reports/state/tracking.md` with scan stats.

### Step 4.2: Create delta.md (scan #002+)

Compare current vs previous scan using match key: `(ID, Resource, Target)`.

---

## PHASE 5: REMEDIATE

### Step 5.1: Find Target Finding

```python
# Locate finding by rule ID
target_finding = next(
    (f for f in findings if f['id'] == rule_id),
    None
)
```

### Step 5.2: Read Source File

Read the file at `finding['file']` around `finding['start_line']`.

### Step 5.3: Apply Fix

Based on `finding['resolution']` guidance, modify source file.

### Step 5.4: Verify Fix

```bash
# Re-scan specific check
trivy config {target_dir} --format json --severity CRITICAL,HIGH,MEDIUM,LOW | \
  python3 -c "
import json, sys
data = json.load(sys.stdin)
found = False
for r in data.get('Results', []):
    for m in r.get('Misconfigurations', []):
        if m.get('ID') == '{rule_id}' and m.get('Status') == 'FAIL':
            if '{resource}' in m.get('CauseMetadata', {}).get('Resource', ''):
                found = True
                break
print('FAIL' if found else 'PASS')
"
```

---

## PHASE 6: VERIFY

Re-scan after fix. Same as Step 5.4.

---

## PHASE 7: REPORT

### Generate All Artifacts

Using templates from `references/templates/`:
1. `plan.md` — from Step 1.4
2. `metadata.md` — scan context
3. `summary.md` — from analyze phase
4. `remediation-plan.md` — grouped by priority
5. `tech-debt.md` — P2+P3 findings
6. `delta.md` — scan #002+ only

### Update State

- Append entry to `tracking.md`
- Update `project-memory.md` if new patterns detected

---

## Auto-Install (Optional)

Nếu user approve cài Trivy:

```bash
# macOS
brew install trivy

# Linux
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Verify
trivy --version
```
