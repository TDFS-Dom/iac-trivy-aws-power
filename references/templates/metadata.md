# Scan Metadata — #{NNN}

| Field | Value |
|-------|-------|
| Scan # | {NNN} |
| Date | {YYYY-MM-DD HH:MM:SS} |
| Scanner | Trivy (Aqua Security) |
| Version | {trivy_version} |
| Target | {target_directory} |
| Frameworks | {terraform, cloudformation, dockerfile} |
| IaC files scanned | {count} |
| Duration | {seconds}s |
| Config | {trivy.yaml path or "none"} |
| Severity Source | Built-in (Trivy output) |
| Command | `trivy config {target} --format json --severity CRITICAL,HIGH,MEDIUM,LOW` |

## Environment

| Field | Value |
|-------|-------|
| OS | {os} |
| Hostname | {hostname} |
| Working Directory | {cwd} |

## MisconfSummary (from Trivy output)

| Metric | Count |
|--------|-------|
| Successes (passed checks) | {total_successes} |
| Failures (findings) | {total_failures} |
| Exceptions (ignored) | {total_exceptions} |
