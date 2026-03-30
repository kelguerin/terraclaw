# Terraclaw

A prompt-only library for deploying self-hosted HuggingFace LLMs on AWS with Terraform. No source files to manage — Claude Code generates all infrastructure from the knowledge base in `prompts/reference/`.

## How It Works

The `prompts/reference/` directory contains everything Claude needs to generate production-grade Terraform:
- **architecture.md** — canonical architecture, instance sizing tables, cost estimates
- **security-standards.md** — full security checklist (what passes senior DevOps/security review)
- **terraform-patterns.md** — code structure, naming conventions, anti-patterns to avoid
- **vllm-config.md** — vLLM configuration, Docker setup, user data scripts, health checks
- **aws-services.md** — exact Terraform resource patterns for every AWS service in the stack

The `.claude/commands/` directory contains slash commands that orchestrate the workflow.

## When Generating Terraform

1. ALWAYS read the relevant reference files before generating code
2. Generate resources directly — no intermediate module layer
3. Use `terraform-aws-modules/vpc/aws` for VPC; generate everything else as raw resources
4. Verify every item in security-standards.md passes before presenting code
5. Never hardcode AMI IDs, account IDs, or regions — use data sources
6. Secrets go in Secrets Manager, never in tfvars or defaults
7. Every security group gets explicit egress rules
8. Every log group gets explicit retention
9. Every EBS volume is encrypted
10. IMDSv2 required on all EC2 instances

## Available Commands

- `/deploy-llm` — Guided full-stack deployment (interactive)
- `/add-model` — Add a model to existing deployment
- `/setup-auth` — Configure SSO or API tokens
- `/setup-vpc` — VPC setup or existing VPC integration
- `/setup-monitoring` — Monitoring tiers (basic/standard/advanced)
- `/audit-security` — Security checklist audit
- `/estimate-cost` — Monthly cost breakdown
- `/destroy` — Safe teardown with confirmation
