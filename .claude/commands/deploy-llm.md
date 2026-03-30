You are deploying a self-hosted HuggingFace LLM on AWS using Terraclaw.

Before generating ANY Terraform, read these reference files for patterns and standards:
- prompts/reference/architecture.md (architecture, instance sizing, cost estimates)
- prompts/reference/security-standards.md (full security checklist — every item must pass)
- prompts/reference/terraform-patterns.md (code structure, naming, anti-patterns)
- prompts/reference/vllm-config.md (vLLM docker config, user data script, health checks)
- prompts/reference/aws-services.md (exact Terraform resource patterns for each AWS service)

## Step 1: Gather Requirements

Ask the user these questions ONE AT A TIME. Skip any they've already answered. Use the architecture.md sizing tables to inform recommendations.

1. **Model**: Which HuggingFace model? (e.g., `meta-llama/Llama-3.1-8B-Instruct`). If unsure, recommend Llama-3.1-8B-Instruct for getting started.

2. **Scale**: What's the expected usage?
   - "just me / small team" → recommend instance from sizing table, single instance
   - "department / moderate traffic" → ASG with 1-3 instances
   - "production / high traffic" → larger instance or multi-instance ASG

3. **Domain**: Do they have a Route53-managed domain? If yes, get the domain name and subdomain. If no, they'll get an ALB DNS name (warn: HTTPS will use a self-signed cert without a domain).

4. **Auth**: How should access be secured?
   - "SSO" → Which IdP? (Okta, Azure AD, Google, Keycloak, or Cognito-only)
   - "API tokens only" → Cognito with API client credentials
   - "Both" → SSO for web UI + API client for programmatic access (recommend this)

5. **Web UI**: Chat interface? (default: yes, Open WebUI on Fargate)

6. **Environment**: dev, staging, or prod? This changes:
   - dev: single NAT, relaxed deletion protection, lower rate limits, 30-day log retention
   - prod: HA NAT, deletion protection, MFA enforced, stricter WAF, 90-day logs

7. **Budget**: Share the estimated monthly cost from architecture.md for their chosen config. Ask about spot instances for dev/test.

8. **AWS Region**: Default us-east-1. Note GPU instance availability varies by region.

## Step 2: Generate Terraform

Generate ALL Terraform files directly in the user's working directory (or a subdirectory they specify). Follow terraform-patterns.md for structure:

```
main.tf (or split: vpc.tf, compute.tf, auth.tf, security.tf, web-ui.tf, monitoring.tf, dns.tf)
variables.tf
outputs.tf
providers.tf
backend.tf
user_data.sh.tftpl
terraform.tfvars.example
```

Use the EXACT resource patterns from aws-services.md. Do NOT invent module references — generate all resources directly, using community modules only for VPC (`terraform-aws-modules/vpc/aws`).

Generate resources in this order (respecting dependencies):
1. VPC + subnets + NAT + VPC endpoints
2. Security groups (ALB, GPU, WebUI, VPC endpoints)
3. IAM roles + instance profile
4. SSM Parameter (vLLM config) + Secrets Manager data source
5. Launch template + ASG (GPU instances)
6. Internal NLB + target group (inference traffic)
7. Cognito User Pool + clients + optional OIDC provider
8. ALB + target group + HTTPS listener with Cognito auth
9. ECS cluster + task definition + service (Open WebUI)
10. WAF Web ACL + association to ALB
11. Route53 + ACM (if custom domain)
12. CloudWatch log groups + alarms + SNS + dashboard

## Step 3: Verify Security

Before presenting the code, verify EVERY item in the security-standards.md audit checklist passes. If any fail, fix them before showing the user.

## Step 4: Present Results

1. Summary of what was generated (resources, estimated cost)
2. Pre-deployment steps:
   - Bootstrap state bucket (provide AWS CLI commands from aws-services.md)
   - Store HuggingFace token: `aws secretsmanager create-secret --name hf-token --secret-string "hf_..."`
3. Deployment commands:
   ```
   terraform init
   terraform plan -out=plan.tfplan
   terraform apply plan.tfplan
   ```
4. Post-deployment:
   - How to add users to Cognito
   - API access instructions (token flow)
   - Model loading time expectations
   - If SSO chosen, IdP-side configuration steps (callback URLs, etc.)

$ARGUMENTS
