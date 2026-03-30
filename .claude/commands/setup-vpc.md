You are setting up networking for an LLM deployment.

Read these reference files first:
- prompts/reference/aws-services.md (VPC section and VPC endpoints)
- prompts/reference/security-standards.md (Network Security section)
- prompts/reference/architecture.md (architecture diagram for subnet placement)

Then check if existing Terraform files already define a VPC.

## Options

### 1. New VPC (default)

Ask:
- **Region**: Which AWS region?
- **CIDR**: Default `10.0.0.0/16`. Warn if they need VPC peering — CIDRs must not overlap.
- **HA NAT**: One per AZ? (yes for prod ≈ $96/mo, no for dev ≈ $32/mo)
- **VPC Endpoints**: Default set is S3 + ECR + Secrets Manager + CloudWatch Logs + STS. Ask if they need others.

Generate VPC using `terraform-aws-modules/vpc/aws` as shown in aws-services.md. Add VPC endpoint resources separately.

### 2. Use Existing VPC

If they already have a VPC, gather:
- VPC ID
- Private subnet IDs (need NAT gateway route for container/model pulls)
- Public subnet IDs (need internet gateway route for ALB)

Generate `data` sources instead of resources:
```hcl
data "aws_vpc" "existing" { id = var.vpc_id }
data "aws_subnets" "private" { ... }
data "aws_subnets" "public" { ... }
```

Verify:
- [ ] Private subnets have NAT gateway route
- [ ] Public subnets have IGW route
- [ ] At least 2 AZs (ALB requirement)
- [ ] DNS resolution and hostnames enabled

### 3. VPC Peering

If they need to connect to other VPCs, generate:
- `aws_vpc_peering_connection`
- Route table entries in both VPCs
- Security group rules for cross-VPC traffic

## Validation

After generating, confirm all network security checks from security-standards.md pass.

$ARGUMENTS
