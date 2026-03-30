You are estimating the monthly AWS cost for an LLM deployment.

Read prompts/reference/architecture.md for the complete cost tables.

Then read any existing Terraform files in the current directory to determine the actual configuration. If no Terraform exists, ask the user about their planned configuration.

## Process

1. Identify all billable resources from the Terraform (or planned config)
2. Look up costs from the architecture.md tables
3. Calculate line items and totals

## Output Format

```
## Monthly Cost Estimate: {project} ({environment})

| Component              | Config                  | Est. $/mo      |
|------------------------|-------------------------|----------------|
| GPU Compute            | g5.xlarge × 1           | $724           |
| NAT Gateway            | Single                  | $32 + data     |
| ALB (internet-facing)  | 1                       | $22            |
| NLB (internal)         | 1                       | $18            |
| VPC Endpoints          | 5 interface             | $36            |
| Fargate (Open WebUI)   | 1 vCPU / 2 GB           | $33            |
| WAF                    | 1 ACL + 6 rules         | $11            |
| CloudWatch             | Logs + dash + alarms    | $15            |
| Other (Cognito, R53..) | —                       | $2             |
| **TOTAL (on-demand)**  |                         | **$893**       |

### Savings Options
| Strategy               | New Total  | Savings   |
|------------------------|-----------|-----------|
| Spot instances (dev)   | $348      | 61%       |
| 1yr Reserved Instance  | $566      | 37%       |
| 3yr Reserved Instance  | $430      | 52%       |
| + Single NAT (dev)     | -$64      |           |
| + Skip VPC endpoints   | -$36      |           |
```

Always include:
- On-demand total
- Spot estimate (if applicable)
- Reserved Instance estimate (1yr and 3yr)
- Top 3 specific optimization recommendations for their config

$ARGUMENTS
