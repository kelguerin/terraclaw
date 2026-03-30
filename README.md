# Terraclaw

A Claude Code prompt library for deploying self-hosted HuggingFace LLMs on AWS with Terraform. No Terraform source files — Claude generates everything from a curated knowledge base of architecture patterns, security standards, and AWS service configurations.

## What You Get

Run `/deploy-llm` and answer a few questions. Claude generates a complete, production-grade Terraform stack:

- **GPU inference**: vLLM serving any HuggingFace model on EC2 GPU instances
- **Chat interface**: Open WebUI on ECS Fargate, behind Cognito SSO
- **API access**: OpenAI-compatible REST API with token auth
- **Security**: WAF, VPC isolation, IMDSv2, encrypted EBS, least-privilege IAM
- **Monitoring**: CloudWatch dashboards, alarms, SNS notifications

All generated code meets the bar of a senior DevOps/security engineer review.

## Setup

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- AWS CLI configured with credentials
- Terraform >= 1.5.0

### Option 1: Clone as a Project Skill

Clone this repo and use Claude Code from within it. The `.claude/commands/` directory is automatically picked up:

```bash
git clone https://github.com/youruser/terraclaw.git
cd terraclaw

# Claude Code now has access to all /commands
claude
```

Then in Claude Code:
```
/deploy-llm
```

### Option 2: Add as a Skill to an Existing Project

If you have an existing Terraform project and want Terraclaw's commands available there:

1. Copy the prompt files into your project:
   ```bash
   # From your existing project directory
   cp -r /path/to/terraclaw/prompts ./prompts
   cp -r /path/to/terraclaw/.claude/commands/* .claude/commands/
   ```

2. If you don't have a `.claude/` directory yet:
   ```bash
   mkdir -p .claude/commands
   cp -r /path/to/terraclaw/.claude/commands/* .claude/commands/
   cp -r /path/to/terraclaw/prompts ./prompts
   ```

The slash commands will now appear in your Claude Code session.

### Option 3: Symlink for Multi-Project Use

Keep one copy of Terraclaw and symlink it into multiple projects:

```bash
# Clone once
git clone https://github.com/youruser/terraclaw.git ~/tools/terraclaw

# In any project where you want Terraclaw commands:
mkdir -p .claude/commands
ln -s ~/tools/terraclaw/.claude/commands/* .claude/commands/
ln -s ~/tools/terraclaw/prompts ./prompts
```

### Option 4: Global Claude Code Commands

To make Terraclaw commands available in ALL Claude Code sessions, put them in your home directory:

```bash
# Clone
git clone https://github.com/youruser/terraclaw.git ~/tools/terraclaw

# Add to global Claude Code commands
mkdir -p ~/.claude/commands
for f in ~/tools/terraclaw/.claude/commands/*.md; do
  ln -s "$f" ~/.claude/commands/
done
```

Note: with global commands, the `prompts/reference/` files need to be accessible. Either clone Terraclaw to a fixed path and update the reference file paths in the commands, or copy the prompts directory into your working directory.

## Commands

| Command | What it does |
|---------|-------------|
| `/deploy-llm` | Interactive guided deployment — asks questions, sizes infrastructure, generates complete Terraform |
| `/add-model` | Add another model to an existing deployment (replace or multi-model) |
| `/setup-auth` | Configure SSO (Okta/Azure AD/Google/Keycloak) or API token auth |
| `/setup-vpc` | New VPC, use existing VPC, or VPC peering |
| `/setup-monitoring` | Basic / Standard / Advanced monitoring with vLLM metrics |
| `/audit-security` | 40+ check security audit against production standards |
| `/estimate-cost` | Detailed monthly cost breakdown with optimization suggestions |
| `/destroy` | Safe teardown with prod confirmation and data loss warnings |

## How It Works

Terraclaw is **just markdown**. The repo contains:

```
.claude/commands/     # Slash commands — the user-facing interface
  deploy-llm.md       # Main deployment workflow
  audit-security.md   # Security audit checklist
  ...

prompts/reference/    # Knowledge base — Claude reads these before generating
  architecture.md     # Architecture patterns, instance sizing, cost tables
  security-standards.md  # Full security checklist (40+ checks)
  terraform-patterns.md  # Code structure, naming, anti-patterns
  vllm-config.md      # vLLM Docker config, user data scripts, health checks
  aws-services.md     # Terraform resource patterns for every AWS service
```

When you run `/deploy-llm`, Claude:
1. Reads the reference files for current best practices
2. Asks you questions to determine your needs
3. Generates Terraform directly — no modules to install or maintain
4. Verifies the output against the security checklist
5. Provides deployment instructions

Because there are no frozen `.tf` files, Claude always generates code using current provider syntax, up-to-date AMI lookups, and the latest security recommendations.

## Architecture

```
Internet
  │
  ▼
Route53 (optional) → ALB (HTTPS, public subnets)
                        ├── Cognito SSO auth
                        ├── WAF (rate limits, managed rules)
                        │
                        ├── Open WebUI → ECS Fargate (private, no GPU)
                        │                    │
                        └──────────────► Internal NLB → EC2 GPU ASG (private)
                                                            │ vLLM
                                                            ├── SSM Parameter Store
                                                            ├── Secrets Manager
                                                            └── CloudWatch
```

## Security

Generated Terraform enforces:
- GPU instances in private subnets, no public IPs, IMDSv2 required
- Cognito SRP auth (no plaintext passwords), MFA, advanced security mode
- WAF with AWS managed rules + per-IP rate limiting
- Least-privilege IAM scoped to specific resource ARNs
- EBS/S3 encryption, TLS everywhere, secrets in Secrets Manager
- SSM Session Manager for access (no SSH keys)
- VPC flow logs, CloudWatch with explicit retention, alarms on failure states

Run `/audit-security` against any Terraform to verify compliance.

## Updating

Since this is a prompt library, updating is just `git pull`. No Terraform modules to re-init, no version pins to bump. The knowledge base evolves independently of any deployed infrastructure.
