# Scan Plan — #{NNN}

| Attribute | Value |
|-----------|-------|
| Scan # | {NNN} |
| Date | {YYYY-MM-DD HH:MM} |
| Target | {target_directory} |
| Frameworks | {Terraform / CloudFormation / Dockerfile / mixed} |
| Scanner | Trivy {version} (Aqua Security) |
| Mode | FULL SCAN |
| Command | `trivy config` |
| Severity | Built-in (from Trivy output) |

## Scope

- Terraform files (.tf): {count}
- CloudFormation files: {count}
- Dockerfiles: {count}
- Directories: {list}
- Excluded: .terraform/, vendor/, node_modules/

## Approval

- Status: ✅ Approved
- Approved at: {timestamp}
