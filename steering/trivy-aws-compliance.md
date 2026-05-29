# Trivy AWS Compliance Mapping

Mapping of Trivy checks to compliance frameworks for AWS infrastructure.

> ✅ **Trivy has BUILT-IN compliance scanning** — use `--compliance` flag directly!
> Check IDs use AVD-AWS-NNNN format (Aqua Vulnerability Database — same as tfsec).

---

## Built-in Compliance Commands (Trivy Native)

Trivy supports compliance scanning natively — no manual rule mapping needed:

```bash
# CIS AWS Foundations Benchmark 1.4 (recommended)
trivy config . --compliance aws-cis-1.4 --format json

# CIS AWS Foundations Benchmark 1.2
trivy config . --compliance aws-cis-1.2

# Human-readable table output
trivy config . --compliance aws-cis-1.4 --format table

# JSON output for processing
trivy config . --compliance aws-cis-1.4 --format json --output compliance-results.json
```

### Available Built-in Compliance Specs

| Compliance Spec | Flag | Description |
|---|---|---|
| CIS AWS 1.4 | `aws-cis-1.4` | CIS Amazon Web Services Foundations v1.4 |
| CIS AWS 1.2 | `aws-cis-1.2` | CIS Amazon Web Services Foundations v1.2 |

> **Note**: For custom compliance specs, Trivy supports user-defined YAML policies via `--policy` flag.

---

## CIS AWS Foundations Benchmark — Rule Mapping

### Storage

| Rule ID | CIS Control | Description | Severity |
|---------|-------------|-------------|----------|
| AVD-AWS-0132 | 2.1.1 | S3 bucket encryption at rest | HIGH |
| AVD-AWS-0091 | 2.1.3 | S3 bucket versioning | MEDIUM |
| AVD-AWS-0086 | 2.1.5 | S3 bucket access logging | MEDIUM |
| AVD-AWS-0089 | 2.1.1 | S3 public access blocked | HIGH |
| AVD-AWS-0090 | 2.1.1 | S3 block public policy | HIGH |
| AVD-AWS-0131 | 2.9 | EBS encryption | HIGH |

### Networking

| Rule ID | CIS Control | Description | Severity |
|---------|-------------|-------------|----------|
| AVD-AWS-0107 | 4.1 | SG not open to 0.0.0.0/0 | CRITICAL |
| AVD-AWS-0104 | 4.2 | SG ingress restricted | HIGH |

### Identity & Access

| Rule ID | CIS Control | Description | Severity |
|---------|-------------|-------------|----------|
| AVD-AWS-0057 | 1.16 | IAM no wildcard actions | HIGH |
| AVD-AWS-0065 | 1.1 | CloudTrail enabled | HIGH |

### Database

| Rule ID | CIS Control | Description | Severity |
|---------|-------------|-------------|----------|
| AVD-AWS-0080 | 2.3.1 | RDS storage encrypted | HIGH |
| AVD-AWS-0077 | 2.3.2 | RDS backup retention | MEDIUM |

---

## AWS Security Best Practices

### Encryption at Rest

| Rule ID | Service | Description | Severity |
|---------|---------|-------------|----------|
| AVD-AWS-0132 | S3 | Bucket encryption enabled | HIGH |
| AVD-AWS-0131 | EC2/EBS | EBS volume encryption | HIGH |
| AVD-AWS-0080 | RDS | RDS storage encryption | HIGH |
| AVD-AWS-0025 | DynamoDB | Table encryption | MEDIUM |
| AVD-AWS-0035 | EFS | File system encryption | HIGH |

### Encryption in Transit

| Rule ID | Service | Description | Severity |
|---------|---------|-------------|----------|
| AVD-AWS-0004 | ALB | HTTPS listeners | CRITICAL |
| AVD-AWS-0132 | S3 | SSL enforcement on bucket | HIGH |
| AVD-AWS-0047 | Elasticsearch | Node-to-node encryption | HIGH |

### Access Control

| Rule ID | Service | Description | Severity |
|---------|---------|-------------|----------|
| AVD-AWS-0057 | IAM | No wildcard actions | HIGH |
| AVD-AWS-0107 | VPC | Security group restrictions | CRITICAL |
| AVD-AWS-0089 | S3 | Block public ACLs | HIGH |

### Logging & Monitoring

| Rule ID | Service | Description | Severity |
|---------|---------|-------------|----------|
| AVD-AWS-0065 | CloudTrail | Enable logging | HIGH |
| AVD-AWS-0086 | S3 | Bucket access logging | MEDIUM |
| AVD-AWS-0016 | CloudWatch | Log group encryption | MEDIUM |

---

## Running Compliance Scans

### Method 1: Built-in Compliance (Recommended)

```bash
# Use Trivy's native compliance flag — zero manual work
trivy config . --compliance aws-cis-1.4 --format json --output .trivy-reports/reports/compliance/cis-aws-1.4.json
```

### Method 2: Full Scan + Filter (Alternative)

```bash
# Full scan first
trivy config . --format json --output results.json

# Then filter for CIS-relevant rules
python3 -c "
import json
CIS_RULES = ['AVD-AWS-0132','AVD-AWS-0091','AVD-AWS-0086','AVD-AWS-0089','AVD-AWS-0090',
             'AVD-AWS-0131','AVD-AWS-0107','AVD-AWS-0104','AVD-AWS-0057','AVD-AWS-0065',
             'AVD-AWS-0080','AVD-AWS-0077']
with open('results.json') as f:
    data = json.load(f)
findings = []
for result in data.get('Results', []):
    for m in result.get('Misconfigurations', []):
        if m.get('ID') in CIS_RULES and m.get('Status') == 'FAIL':
            findings.append(m)
print(f'CIS-relevant findings: {len(findings)}')
for f in findings:
    res = f.get('CauseMetadata', {}).get('Resource', '')
    print(f'  {f[\"ID\"]} | {f[\"Severity\"]} | {res}')
"
```

---

## Compliance Report Generation

When user requests compliance report, generate to `.trivy-reports/reports/compliance/{framework}.md`:

```markdown
# CIS AWS 1.4 Compliance Report — {project_name}
Generated: {date}
Scanner: Trivy {version}
Method: Built-in compliance scanning (`--compliance aws-cis-1.4`)

## Summary
| Status | Count |
|--------|-------|
| ✅ Compliant | {N} |
| ❌ Non-Compliant | {N} |
| ⏭️ Not Applicable | {N} |

## Findings by CIS Section
### Section 1: Identity & Access
| Rule ID | Control | Status | Resource | Severity |
|---------|---------|--------|----------|----------|
| AVD-AWS-0057 | 1.16 | ❌ FAIL | aws_iam_policy.admin | HIGH |

### Section 2: Storage
...

### Section 4: Networking
...
```

---

## Compliance Matrix Summary

| Framework | Trivy Support | Method |
|-----------|---------------|--------|
| CIS AWS v1.4 | ✅ Built-in | `--compliance aws-cis-1.4` |
| CIS AWS v1.2 | ✅ Built-in | `--compliance aws-cis-1.2` |
| AWS Best Practices | ✅ Rule mapping | Filter by categories |
| Custom Policies | ✅ Rego/YAML | `--policy` flag |

> **Advantage over tfsec**: Trivy has NATIVE compliance scanning. No need to manually map rules to CIS controls — Trivy does it internally with `--compliance` flag.

---

## Custom Policies (Advanced)

Trivy supports custom Rego policies:

```bash
# Scan with custom policy directory
trivy config . --policy ./custom-policies/ --format json

# Custom policy example (custom-policies/deny_public_s3.rego)
# package user.aws.s3
# deny[msg] {
#   input.resource_type == "aws_s3_bucket"
#   not input.values.acl == "private"
#   msg := "S3 bucket must have private ACL"
# }
```

---

*Trivy compliance scanning replaces manual CIS mapping from tfsec era*
