# Terraform Patterns

How Claude should structure the Terraform code it generates.

---

## Project Layout

Generate this structure for the user's environment:

```
{environment}/
  main.tf              # All resource/module calls, organized by concern
  variables.tf         # All input variables with descriptions, types, defaults, validations
  outputs.tf           # Stack outputs (URLs, IDs, sensitive creds)
  providers.tf         # Provider config with default_tags
  backend.tf           # S3 state backend config
  terraform.tfvars.example  # Documented example values (NEVER real secrets)
```

For larger deployments, split `main.tf` by concern:
```
  vpc.tf
  compute.tf
  auth.tf
  security.tf
  web-ui.tf
  monitoring.tf
  dns.tf
```

**Do NOT generate a separate modules directory.** Generate all resources directly in the environment directory, or use well-known community modules from the `terraform-aws-modules` organization. The whole point is that Claude generates exactly what's needed — no intermediary module layer.

---

## Provider Configuration

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket       = "{project}-{environment}-terraform-state"
    key          = "{project}/{environment}/terraform.tfstate"
    region       = "{region}"
    encrypt      = true
    use_lockfile = true  # TF >= 1.11; use dynamodb_table for older
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = var.project
      Environment = var.environment
      ManagedBy   = "terraform"
    }
  }
}
```

---

## Naming Convention

All resources: `${var.project}-${var.environment}-{purpose}`

Examples:
- `myapp-prod-gpu-inference` (ASG)
- `myapp-prod-webui` (ECS service)
- `myapp-prod-waf` (WAF ACL)

---

## Variable Conventions

Every variable must have:
- `description` — what it is, what values are valid
- `type` — always explicit
- `default` — where a sensible default exists
- `validation` — for critical inputs

```hcl
variable "instance_type" {
  description = "EC2 GPU instance type for inference"
  type        = string
  default     = "g5.xlarge"

  validation {
    condition     = can(regex("^(g5|g6|g6e|p4d|p4de|p5)\\.", var.instance_type))
    error_message = "Must be a GPU instance type (g5, g6, g6e, p4d, p4de, or p5 family)."
  }
}

variable "environment" {
  description = "Deployment environment"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Must be dev, staging, or prod."
  }
}
```

---

## Community Modules to Use

Prefer these over hand-rolled resources when they fit:

| Purpose | Module | Notes |
|---------|--------|-------|
| VPC | `terraform-aws-modules/vpc/aws` ~> 5.0 | Handles subnets, NAT, endpoints, flow logs |
| Security Groups | `terraform-aws-modules/security-group/aws` ~> 5.0 | Or use `aws_security_group` + `aws_vpc_security_group_*_rule` resources |
| ACM | `terraform-aws-modules/acm/aws` ~> 5.0 | DNS validation with Route53 |
| ECS | `terraform-aws-modules/ecs/aws` | Optional — raw resources are fine for simple setups |

**Do NOT use** community modules for:
- IAM roles/policies (generate directly — too security-critical for opaque modules)
- WAF rules (generate directly — need fine-grained control)
- Cognito (no mature community module; use resources directly)

---

## Resource Patterns

### Tagging
```hcl
locals {
  common_tags = {
    Purpose = "llm-inference"
    ModelId = var.model_id
  }
}

# Then on resources:
tags = merge(local.common_tags, { Name = "${var.project}-${var.environment}-gpu" })
```

### Conditional Resources
```hcl
# Use count for on/off toggles
resource "aws_wafv2_web_acl_association" "alb" {
  count        = var.enable_waf ? 1 : 0
  resource_arn = aws_lb.main.arn
  web_acl_arn  = aws_wafv2_web_acl.main[0].arn
}

# Use for_each for dynamic collections
resource "aws_route53_record" "validation" {
  for_each = {
    for dvo in aws_acm_certificate.main.domain_validation_options : dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }
  # ...
}
```

### Data Sources for Dynamic Values
```hcl
# Never hardcode AMI IDs
data "aws_ami" "deep_learning" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["Deep Learning AMI GPU PyTorch*Amazon Linux 2*"]
  }
  filter {
    name   = "architecture"
    values = ["x86_64"]
  }
}

# Never hardcode AZs
data "aws_availability_zones" "available" {
  state = "available"
}

# Never hardcode account ID
data "aws_caller_identity" "current" {}
data "aws_region" "current" {}
```

### Sensitive Outputs
```hcl
output "api_client_secret" {
  description = "Cognito API client secret for programmatic access"
  value       = aws_cognito_user_pool_client.api.client_secret
  sensitive   = true
}
```

---

## Anti-Patterns to Avoid

1. **Never hardcode** AWS account IDs, AMI IDs, or regions
2. **Never put secrets** in `.tfvars` files or `default` values
3. **Never use `aws_security_group` inline rules** — use separate `aws_vpc_security_group_ingress_rule` / `aws_vpc_security_group_egress_rule` resources (avoids rule conflicts)
4. **Never use `aws_iam_policy_document` with `"*"` actions or resources** in generated code
5. **Never set `target_group_arns = null`** on ASGs — use conditional: `length(var.target_group_arns) > 0 ? var.target_group_arns : null`
6. **Never create S3 buckets without** encryption + public access block
7. **Never create log groups without** explicit retention
8. **Never use `count` on security groups** — use `for_each` or separate resources to avoid index-shifting issues
