# IaC Trivy AWS — Skip Review

Steering file cho review logic và phát hiện outdated suppressions trong codebase.

## Khi nào load file này

- User nói: "review skip", "review suppression", "kiểm tra skip"
- User nói: "check outdated skip", "review outdate", "skip hết hạn"
- User nói: "audit suppressions", "suppression quality"
- User nói: "suppress {RULE_ID}" — add inline suppression
- Sau khi scan xong, user muốn đánh giá skip hiện có trong code

---

## Trivy Ignore Format

Trivy supports TWO ignore comment formats:

### Primary format (recommended):
```hcl
resource "aws_s3_bucket" "example" {
  #trivy:ignore:AVD-AWS-0089 Bucket is intentionally public for static website hosting
  bucket = "my-public-website"
}
```

### Legacy tfsec format (backward compatible):
```hcl
resource "aws_s3_bucket" "example" {
  #tfsec:ignore:AVD-AWS-0089 Bucket is intentionally public for static website hosting
  bucket = "my-public-website"
}
```

### Multiple rules on same resource:
```hcl
resource "aws_s3_bucket" "logs" {
  #trivy:ignore:AVD-AWS-0089
  #trivy:ignore:AVD-AWS-0132 Log bucket uses SSE-S3 default encryption
  bucket = "my-logs-bucket"
}
```

### Expiry format (Trivy supports expiry dates):
```hcl
resource "aws_security_group" "temp" {
  #trivy:ignore:AVD-AWS-0107:exp:2025-12-31 Temporary open for migration
  ingress {
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### Wildcard ignore (all checks for resource):
```hcl
resource "aws_s3_bucket" "legacy" {
  #trivy:ignore:* Legacy bucket, full review scheduled Q2
  bucket = "my-legacy-bucket"
}
```

### CloudFormation ignore (YAML comment):
```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      # trivy:ignore:AVD-AWS-0089 Static website bucket
      BucketName: my-website
```

### Dockerfile ignore:
```dockerfile
# trivy:ignore:AVD-DS-0002 Need to run as root for system setup
USER root
```

---

## Command: `review-skip`

### Workflow

1. **Scan for all ignore comments** (both formats):
```bash
# Find trivy:ignore comments
grep -rn "trivy:ignore\|tfsec:ignore" --include="*.tf" --include="*.yaml" --include="*.yml" --include="*.json" --include="Dockerfile" .

# Count total
grep -rc "trivy:ignore\|tfsec:ignore" --include="*.tf" --include="*.yaml" --include="*.yml" . | grep -v ":0$"
```

2. **Parse each ignore comment**:
   - Extract: file, line, rule_id, justification, expiry (if present)
   - Format: `#trivy:ignore:RULE_ID:exp:YYYY-MM-DD justification text`
   - Format: `#tfsec:ignore:RULE_ID:exp:YYYY-MM-DD justification text`

3. **Classify each suppression**:

| Classification | Criteria | Action |
|---|---|---|
| ✅ Valid | Has justification + rule exists in current scan | Keep |
| ⚠️ No Justification | Missing explanation text after rule ID | Flag for review |
| 🕐 Expiring Soon | Has expiry within 30 days | Warn team |
| ❌ Expired | Expiry date passed | Remove or renew |
| 👻 Orphaned | Rule ID not in current scan results (code changed) | Remove |
| 🔄 Legacy Format | Uses `#tfsec:ignore:` instead of `#trivy:ignore:` | Suggest migration |
| ⚠️ Wildcard | Uses `#trivy:ignore:*` | Flag for review — overly broad |

4. **Generate Report**:

```markdown
## Suppression Review — {date}

### Summary
| Status | Count |
|--------|-------|
| ✅ Valid | {N} |
| ⚠️ No Justification | {N} |
| 🕐 Expiring Soon | {N} |
| ❌ Expired | {N} |
| 👻 Orphaned | {N} |
| 🔄 Legacy Format | {N} |
| ⚠️ Wildcard | {N} |

### Action Items
| # | File:Line | Rule ID | Issue | Recommended Action |
|---|-----------|---------|-------|-------------------|
| 1 | s3.tf:5 | AVD-AWS-0089 | No justification | Add explanation |
| 2 | vpc.tf:12 | AVD-AWS-0107 | Expired 2025-01-15 | Remove or renew |
```

---

## Command: `review-outdate`

Focus specifically on:
1. **Expired skips** — expiry date passed
2. **Orphaned skips** — code changed, rule no longer applies
3. **Deprecated rules** — check ID deprecated/renamed

### Detection Logic

```python
import re
from datetime import datetime

# Parse ignore comments
pattern = r'#(trivy|tfsec):ignore:(AVD-AWS-\d{4}|\*)(?::exp:(\d{4}-\d{2}-\d{2}))?\s*(.*)'

# Check expiry
today = datetime.now().date()
for match in re.finditer(pattern, file_content):
    tool = match.group(1)       # "trivy" or "tfsec"
    rule_id = match.group(2)    # "AVD-AWS-0089" or "*"
    expiry = match.group(3)     # "2025-12-31" or None
    justification = match.group(4)
    
    if expiry:
        exp_date = datetime.strptime(expiry, '%Y-%m-%d').date()
        if exp_date < today:
            # EXPIRED — flag for removal
            pass
        elif (exp_date - today).days <= 30:
            # EXPIRING SOON — warn
            pass
```

---

## Command: `suppress {RULE_ID}`

### Workflow

1. **Find the resource** in scan results matching RULE_ID
2. **Ask for justification**: "Lý do suppress AVD-AWS-{NNNN}?"
3. **Ask for expiry** (optional): "Đặt expiry? (YYYY-MM-DD hoặc skip)"
4. **Add inline comment** to source file:

```hcl
# Before line with finding:
#trivy:ignore:AVD-AWS-0089:exp:2025-12-31 {user justification}
```

5. **Verify suppression works**:
```bash
trivy config {dir} --format json | python3 -c "
import json, sys
data = json.load(sys.stdin)
for r in data.get('Results', []):
    for m in r.get('Misconfigurations', []):
        if m.get('ID') == '{RULE_ID}':
            print(f'STILL_FOUND: {m.get(\"CauseMetadata\", {}).get(\"Resource\", \"\")}')
            sys.exit(1)
print('SUPPRESSED_OK')
"
```

6. **Update project-memory.md** with suppression decision

---

## Migration: tfsec → trivy ignore format

When `review-skip` detects `#tfsec:ignore:` comments:

```bash
# Find legacy format
grep -rn "tfsec:ignore" --include="*.tf" .

# Suggest migration (manual review recommended)
# #tfsec:ignore:AVD-AWS-0089 → #trivy:ignore:AVD-AWS-0089
```

**Agent recommends** migrating to `#trivy:ignore:` format for:
- Consistency with active tooling
- Future-proofing (tfsec is deprecated)
- Trivy-specific features (wildcard, better expiry handling)

**Agent does NOT auto-migrate** — requires user approval per file.

---

## Quality Criteria for Suppressions

A GOOD suppression has:
1. ✅ Specific rule ID (not wildcard)
2. ✅ Clear justification explaining WHY it's acceptable
3. ✅ Expiry date for temporary exceptions
4. ✅ Reference to ticket/decision (optional but preferred)

A BAD suppression has:
1. ❌ No justification
2. ❌ Wildcard (`*`) without strong reason
3. ❌ Expired date
4. ❌ Orphaned (code changed, suppression no longer relevant)
5. ❌ Suppressing CRITICAL severity without documented approval
