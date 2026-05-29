# Parse Results Guide — Cách fill templates từ Trivy results.json

> Agent PHẢI follow hướng dẫn này để fill templates. KHÔNG đoán, KHÔNG bỏ trống.
> **KEY: Trivy provides severity BUILT-IN. Agent reads directly. No classification needed.**
> **KEY: Trivy output is NESTED — Results[].Misconfigurations[] — NOT a flat array like tfsec.**

## Cấu trúc results.json (Trivy `config` output)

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
          "Description": "S3 buckets should block public ACLs on buckets and any objects they contain...",
          "Message": "No public access block so not blocking public acls",
          "Resolution": "Enable blocking any PUT calls to S3 with a public ACL",
          "Severity": "HIGH",
          "PrimaryURL": "https://avd.aquasec.com/misconfig/avd-aws-0089",
          "References": ["https://avd.aquasec.com/misconfig/avd-aws-0089"],
          "Status": "FAIL",
          "Layer": {},
          "CauseMetadata": {
            "Resource": "aws_s3_bucket.example",
            "Provider": "AWS",
            "Service": "s3",
            "StartLine": 1,
            "EndLine": 10,
            "Code": {
              "Lines": [
                {"Number": 1, "Content": "resource \"aws_s3_bucket\" \"example\" {", "Highlighted": "..."}
              ]
            }
          }
        }
      ]
    }
  ]
}
```

## CRITICAL: Nested Structure

**Trivy output is NESTED — NOT flat like tfsec!**

```
tfsec:  data.results[]           → flat array of findings
Trivy:  data.Results[]           → array of file results
          .Misconfigurations[]   → array of findings per file
```

Agent MUST flatten: iterate `Results[]` then `Misconfigurations[]` within each result.

## Field Mapping — từ JSON → Template columns

| Template Column | JSON Path | Example |
|-----------------|-----------|---------|
| Rule ID | `Results[].Misconfigurations[].ID` | AVD-AWS-0089 |
| AVDID | `Results[].Misconfigurations[].AVDID` | AVD-AWS-0089 |
| Title | `Results[].Misconfigurations[].Title` | S3 Access block should block public ACLs |
| Severity | `Results[].Misconfigurations[].Severity` | HIGH |
| Resource | `Results[].Misconfigurations[].CauseMetadata.Resource` | `aws_s3_bucket.example` |
| File | `Results[].Target` | `s3.tf` |
| Start Line | `Results[].Misconfigurations[].CauseMetadata.StartLine` | 1 |
| End Line | `Results[].Misconfigurations[].CauseMetadata.EndLine` | 10 |
| Description | `Results[].Misconfigurations[].Description` | S3 buckets should block... |
| Message | `Results[].Misconfigurations[].Message` | No public access block... |
| Resolution | `Results[].Misconfigurations[].Resolution` | Enable blocking any PUT calls... |
| Service | `Results[].Misconfigurations[].CauseMetadata.Service` | s3 |
| Provider | `Results[].Misconfigurations[].CauseMetadata.Provider` | AWS |
| URL | `Results[].Misconfigurations[].PrimaryURL` | https://avd.aquasec.com/... |
| Framework | `Results[].Type` | terraform |
| Status | `Results[].Misconfigurations[].Status` | FAIL |
| Successes | `Results[].MisconfSummary.Successes` | 5 |
| Failures | `Results[].MisconfSummary.Failures` | 2 |

## Cách flatten findings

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
            cause = misconf.get('CauseMetadata', {})
            findings.append({
                'id': misconf.get('ID', ''),
                'avdid': misconf.get('AVDID', ''),
                'title': misconf.get('Title', ''),
                'severity': misconf.get('Severity', 'UNKNOWN'),
                'resource': cause.get('Resource', ''),
                'service': cause.get('Service', ''),
                'provider': cause.get('Provider', ''),
                'file': target,
                'start_line': cause.get('StartLine', 0),
                'end_line': cause.get('EndLine', 0),
                'resolution': misconf.get('Resolution', ''),
                'message': misconf.get('Message', ''),
                'description': misconf.get('Description', ''),
                'url': misconf.get('PrimaryURL', ''),
                'framework': framework
            })

total = len(findings)
```

## Cách fill summary.md

```python
# Count by severity — READ DIRECTLY from output
sev_count = {}
for f in findings:
    s = f['severity']
    sev_count[s] = sev_count.get(s, 0) + 1

# Count by service
service_count = {}
for f in findings:
    svc = f['service'] or 'other'
    service_count[svc] = service_count.get(svc, 0) + 1

# Count by file
file_count = {}
for f in findings:
    file_count[f['file']] = file_count.get(f['file'], 0) + 1

# Count by framework
framework_count = {}
for f in findings:
    fw = f['framework']
    framework_count[fw] = framework_count.get(fw, 0) + 1

# Quick summary from MisconfSummary
total_successes = sum(r.get('MisconfSummary', {}).get('Successes', 0) for r in data.get('Results', []))
total_failures = sum(r.get('MisconfSummary', {}).get('Failures', 0) for r in data.get('Results', []))

# Top findings (sorted by severity)
severity_order = {'CRITICAL': 0, 'HIGH': 1, 'MEDIUM': 2, 'LOW': 3}
top = sorted(findings, key=lambda x: severity_order.get(x['severity'], 4))[:10]
```

## Cách fill remediation-plan.md

```python
# Group by priority — DIRECT from severity field (NO classification script)
# CRITICAL→P0, HIGH→P1, MEDIUM→P2, LOW→P3
def get_priority(finding):
    sev = finding['severity']
    return {'CRITICAL': 'P0', 'HIGH': 'P1', 'MEDIUM': 'P2', 'LOW': 'P3'}.get(sev, 'P2')

p0 = [f for f in findings if get_priority(f) == 'P0']
p1 = [f for f in findings if get_priority(f) == 'P1']
p2 = [f for f in findings if get_priority(f) == 'P2']
p3 = [f for f in findings if get_priority(f) == 'P3']

# CRITICAL: For each finding, ALWAYS list resource + file + line
for f in findings:
    # f['id'], f['resource'], f['file'], f['start_line'], f['resolution']
    pass

# NEVER just write "8 findings" without listing WHERE they are
```

## Cách fill delta.md

```python
# Load previous and current
with open(f'scans/{prev}/results.json') as f:
    prev_data = json.load(f)
with open(f'scans/{curr}/results.json') as f:
    curr_data = json.load(f)

# Flatten both
def flatten(data):
    findings = set()
    for result in data.get('Results', []):
        target = result.get('Target', '')
        for m in result.get('Misconfigurations', []):
            if m.get('Status') == 'FAIL':
                resource = m.get('CauseMetadata', {}).get('Resource', '')
                findings.add((m['ID'], resource, target))
    return findings

prev_keys = flatten(prev_data)
curr_keys = flatten(curr_data)

new_findings = curr_keys - prev_keys
resolved = prev_keys - curr_keys
unchanged = curr_keys & prev_keys
```

## Cách fill tech-debt.md

```python
# Tech debt = P2 + P3 findings (MEDIUM + LOW)
tech_debt = [f for f in findings if f['severity'] in ('MEDIUM', 'LOW')]

# Separate into:
# 1. "Accepted Debt" — clear justification
# 2. "Needs Review" — needs decision
# 3. "Suppression Candidates" — false positives
```

## QUAN TRỌNG — Agent Rules

1. **Severity đọc TRỰC TIẾP từ JSON** — Trivy đã cung cấp. KHÔNG classify.
2. **PHẢI flatten nested structure** — iterate Results[] then Misconfigurations[]
3. **Filter by Status == "FAIL"** — only failed checks are findings
4. **PHẢI parse results.json** — KHÔNG hardcode values
5. **Remediation plan PHẢI liệt kê TẤT CẢ findings** — không chỉ top 3
6. **Mỗi finding = 1 row** với resource + file + line
7. **Trivy cung cấp `Resolution` field** — dùng nó cho remediation guidance
8. **Trivy cung cấp `Message` field** — dùng nó cho specific issue description
9. **MisconfSummary gives quick counts** — use for overview stats
10. **Agent KHÔNG ĐƯỢC** tạo file trống rồi nói "sẽ fill sau"
