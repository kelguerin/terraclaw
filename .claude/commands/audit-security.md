You are performing a security audit of Terraform infrastructure for an LLM deployment.

Read the full security checklist from: prompts/reference/security-standards.md

Then read ALL Terraform files (.tf) in the current directory (and subdirectories if present).

## Audit Process

Evaluate every resource against the checklist in security-standards.md. For each item, report:

- **PASS** — requirement met, cite the specific resource/line
- **FAIL** — security gap found. Explain the risk, show the current code, and provide the exact fix
- **WARN** — not critical but recommended. Explain the improvement.
- **N/A** — not applicable (e.g., no DNS module means DNS checks are N/A)

## Categories

Check every section from security-standards.md:
1. Network Security (VPC, subnets, security groups, flow logs, endpoints)
2. Authentication & Authorization (Cognito config, ALB auth, token validity)
3. IAM (wildcard checks, instance profiles, scoping)
4. Data Protection (encryption, secrets, TLS, state)
5. WAF (rules, rate limiting, logging)
6. Compute (IMDSv2, SSM, monitoring)
7. Logging & Monitoring (log groups, retention, alarms)
8. Terraform State (remote, encrypted, locked)

## Output Format

```
## Security Audit Results

### Network Security
- [PASS] GPU instances in private subnets — aws_launch_template.gpu uses module.vpc.private_subnets
- [FAIL] Security group allows 0.0.0.0/0 egress — aws_security_group.gpu has no explicit egress
  Risk: ...
  Fix: ...
...

### Summary
- PASS: X / Y checks
- FAIL: X (must fix before production)
- WARN: X (recommended improvements)

### Critical Fixes Required
1. ...
2. ...
```

If the user provides arguments, scope the audit to those specific areas.

$ARGUMENTS
