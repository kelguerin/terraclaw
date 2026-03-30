# AWS Service Patterns

Terraform patterns for each AWS service used in the stack. These are the specific resource configurations Claude should generate.

---

## VPC

Use the community module — it handles the complexity of subnets, route tables, NAT, and endpoints:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "${var.project}-${var.environment}"
  cidr = var.vpc_cidr  # default "10.0.0.0/16"

  azs             = slice(data.aws_availability_zones.available.names, 0, 3)
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24", "10.0.13.0/24"]

  enable_nat_gateway     = true
  single_nat_gateway     = !var.ha_nat  # true for dev (saves $64/mo), false for prod
  one_nat_gateway_per_az = var.ha_nat

  enable_dns_hostnames = true
  enable_dns_support   = true

  # VPC Flow Logs
  enable_flow_log                      = true
  create_flow_log_cloudwatch_iam_role  = true
  create_flow_log_cloudwatch_log_group = true
  flow_log_max_aggregation_interval    = 60
  flow_log_cloudwatch_log_group_retention_in_days = 90

  tags = { Purpose = "llm-platform" }
}
```

### VPC Endpoints (generate as separate resources)

```hcl
# S3 Gateway endpoint (free)
resource "aws_vpc_endpoint" "s3" {
  vpc_id       = module.vpc.vpc_id
  service_name = "com.amazonaws.${var.aws_region}.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = module.vpc.private_route_table_ids
  tags = { Name = "${var.project}-${var.environment}-s3" }
}

# Interface endpoints (each ~$7/mo)
locals {
  interface_endpoints = toset([
    "ecr.api", "ecr.dkr", "secretsmanager", "logs", "sts"
  ])
}

resource "aws_vpc_endpoint" "interface" {
  for_each = local.interface_endpoints

  vpc_id              = module.vpc.vpc_id
  service_name        = "com.amazonaws.${var.aws_region}.${each.value}"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = module.vpc.private_subnets
  security_group_ids  = [aws_security_group.vpc_endpoints.id]
  private_dns_enabled = true

  tags = { Name = "${var.project}-${var.environment}-${each.value}" }
}

resource "aws_security_group" "vpc_endpoints" {
  name        = "${var.project}-${var.environment}-vpc-endpoints"
  description = "Allow HTTPS from VPC to VPC endpoints"
  vpc_id      = module.vpc.vpc_id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
  }
}
```

---

## ALB (Internet-Facing, for Web UI)

```hcl
resource "aws_lb" "main" {
  name               = "${var.project}-${var.environment}-web"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = module.vpc.public_subnets

  tags = { Purpose = "web-ui" }
}

resource "aws_lb_target_group" "webui" {
  name                 = "${var.project}-${var.environment}-webui"
  port                 = 8080
  protocol             = "HTTP"
  vpc_id               = module.vpc.vpc_id
  target_type          = "ip"  # Required for Fargate
  deregistration_delay = 30

  health_check {
    path                = "/health"
    protocol            = "HTTP"
    interval            = 30
    healthy_threshold   = 2
    unhealthy_threshold = 3
    matcher             = "200"
  }
}

# HTTPS listener with Cognito auth
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.certificate_arn

  default_action {
    type = "authenticate-cognito"
    authenticate_cognito {
      user_pool_arn       = aws_cognito_user_pool.main.arn
      user_pool_client_id = aws_cognito_user_pool_client.web.id
      user_pool_domain    = aws_cognito_user_pool_domain.main.domain
      session_timeout     = 3600
    }
    order = 1
  }

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.webui.arn
    order            = 2
  }
}

# HTTP redirect
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}
```

---

## NLB (Internal, for Inference)

```hcl
resource "aws_lb" "inference" {
  name               = "${var.project}-${var.environment}-inference"
  internal           = true
  load_balancer_type = "network"
  subnets            = module.vpc.private_subnets

  tags = { Purpose = "inference-nlb" }
}

resource "aws_lb_target_group" "inference" {
  name        = "${var.project}-${var.environment}-vllm"
  port        = 8000
  protocol    = "TCP"
  vpc_id      = module.vpc.vpc_id
  target_type = "instance"

  health_check {
    enabled             = true
    protocol            = "HTTP"
    path                = "/health"
    port                = "8000"
    healthy_threshold   = 2
    unhealthy_threshold = 3
    interval            = 30
  }
}

resource "aws_lb_listener" "inference" {
  load_balancer_arn = aws_lb.inference.arn
  port              = 8000
  protocol          = "TCP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.inference.arn
  }
}
```

---

## ECS Fargate (Open WebUI)

```hcl
resource "aws_ecs_cluster" "webui" {
  name = "${var.project}-${var.environment}-webui"
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_ecs_task_definition" "webui" {
  family                   = "${var.project}-${var.environment}-webui"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = var.webui_cpu     # 1024
  memory                   = var.webui_memory  # 2048
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn

  runtime_platform {
    operating_system_family = "LINUX"
    cpu_architecture        = "ARM64"  # 20% cheaper
  }

  container_definitions = jsonencode([{
    name      = "open-webui"
    image     = "ghcr.io/open-webui/open-webui:main"
    essential = true
    portMappings = [{ containerPort = 8080, protocol = "tcp" }]
    environment = [
      { name = "OPENAI_API_BASE_URL", value = "http://${aws_lb.inference.dns_name}:8000/v1" },
      { name = "OPENAI_API_KEY",      value = "not-needed" },
      { name = "WEBUI_AUTH",          value = "false" },
      { name = "ENABLE_SIGNUP",       value = "false" },
    ]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.webui.name
        "awslogs-region"        = var.aws_region
        "awslogs-stream-prefix" = "webui"
      }
    }
  }])
}

resource "aws_ecs_service" "webui" {
  name                              = "${var.project}-${var.environment}-webui"
  cluster                           = aws_ecs_cluster.webui.id
  task_definition                   = aws_ecs_task_definition.webui.arn
  desired_count                     = var.webui_desired_count  # 1
  launch_type                       = "FARGATE"
  platform_version                  = "LATEST"
  health_check_grace_period_seconds = 120

  network_configuration {
    subnets          = module.vpc.private_subnets
    security_groups  = [aws_security_group.webui.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.webui.arn
    container_name   = "open-webui"
    container_port   = 8080
  }

  depends_on = [aws_lb_listener.https]
}
```

---

## EC2 GPU (Launch Template + ASG)

```hcl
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

resource "aws_launch_template" "gpu" {
  name          = "${var.project}-${var.environment}-gpu"
  image_id      = data.aws_ami.deep_learning.id
  instance_type = var.instance_type

  vpc_security_group_ids = [aws_security_group.gpu.id]

  iam_instance_profile {
    name = aws_iam_instance_profile.inference.name
  }

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"  # IMDSv2
    http_put_response_hop_limit = 2
  }

  monitoring { enabled = true }

  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_size           = 200
      volume_type           = "gp3"
      encrypted             = true
      delete_on_termination = true
    }
  }

  block_device_mappings {
    device_name = "/dev/sdf"
    ebs {
      volume_size           = var.model_storage_gb
      volume_type           = "gp3"
      encrypted             = true
      delete_on_termination = true
    }
  }

  user_data = base64encode(templatefile("${path.module}/user_data.sh.tftpl", {
    ssm_parameter_name = aws_ssm_parameter.vllm_config.name
    hf_secret_arn      = var.hf_secret_arn
    inference_port     = var.inference_port
  }))

  tag_specifications {
    resource_type = "instance"
    tags = { Name = "${var.project}-${var.environment}-gpu" }
  }
  tag_specifications {
    resource_type = "volume"
    tags = { Name = "${var.project}-${var.environment}-gpu" }
  }
}

resource "aws_autoscaling_group" "gpu" {
  name                = "${var.project}-${var.environment}-gpu"
  min_size            = var.min_instances
  max_size            = var.max_instances
  desired_capacity    = var.desired_instances
  vpc_zone_identifier = module.vpc.private_subnets
  target_group_arns   = [aws_lb_target_group.inference.arn]

  health_check_type         = "ELB"
  health_check_grace_period = var.health_check_grace_period  # 900 for 7B, 1800 for 70B

  launch_template {
    id      = aws_launch_template.gpu.id
    version = "$Latest"
  }

  instance_refresh {
    strategy = "Rolling"
    preferences { min_healthy_percentage = 50 }
  }

  tag {
    key                 = "Name"
    value               = "${var.project}-${var.environment}-gpu"
    propagate_at_launch = true
  }
}
```

---

## Cognito

See the full configuration in security-standards.md. Key resources:
- `aws_cognito_user_pool`
- `aws_cognito_user_pool_domain`
- `aws_cognito_user_pool_client` (web — auth code grant)
- `aws_cognito_user_pool_client` (api — with secret)
- `aws_cognito_identity_provider` (optional, for OIDC SSO)

---

## WAF

See security-standards.md for rule configuration. Key resources:
- `aws_wafv2_web_acl` (regional, with managed rules + rate limits)
- `aws_wafv2_web_acl_association` (attach to ALB)
- `aws_wafv2_web_acl_logging_configuration` (to CloudWatch)
- `aws_cloudwatch_log_group` (name MUST start with `aws-waf-logs-`)

---

## Route53 + ACM

```hcl
data "aws_route53_zone" "main" {
  name = var.domain_name
}

resource "aws_acm_certificate" "main" {
  domain_name               = "${var.subdomain}.${var.domain_name}"
  validation_method         = "DNS"
  subject_alternative_names = []

  lifecycle { create_before_destroy = true }
}

resource "aws_route53_record" "validation" {
  for_each = {
    for dvo in aws_acm_certificate.main.domain_validation_options : dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  zone_id = data.aws_route53_zone.main.zone_id
  name    = each.value.name
  type    = each.value.type
  records = [each.value.record]
  ttl     = 60
}

resource "aws_acm_certificate_validation" "main" {
  certificate_arn         = aws_acm_certificate.main.arn
  validation_record_fqdns = [for r in aws_route53_record.validation : r.fqdn]
}

resource "aws_route53_record" "app" {
  zone_id = data.aws_route53_zone.main.zone_id
  name    = "${var.subdomain}.${var.domain_name}"
  type    = "A"

  alias {
    name                   = aws_lb.main.dns_name
    zone_id                = aws_lb.main.zone_id
    evaluate_target_health = true
  }
}
```

---

## CloudWatch Monitoring

```hcl
resource "aws_cloudwatch_log_group" "inference" {
  name              = "/terraclaw/${var.project}/${var.environment}/inference"
  retention_in_days = var.environment == "prod" ? 90 : 30
}

resource "aws_cloudwatch_log_group" "webui" {
  name              = "/terraclaw/${var.project}/${var.environment}/webui"
  retention_in_days = var.environment == "prod" ? 90 : 30
}

# SNS Topic for alarms
resource "aws_sns_topic" "alerts" {
  name              = "${var.project}-${var.environment}-alerts"
  kms_master_key_id = "alias/aws/sns"
}

resource "aws_sns_topic_subscription" "email" {
  count     = var.alert_email != "" ? 1 : 0
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

# Unhealthy targets alarm (critical)
resource "aws_cloudwatch_metric_alarm" "unhealthy" {
  alarm_name          = "${var.project}-${var.environment}-unhealthy-targets"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = 2
  metric_name         = "HealthyHostCount"
  namespace           = "AWS/ApplicationELB"
  period              = 60
  statistic           = "Minimum"
  threshold           = 1
  alarm_actions       = [aws_sns_topic.alerts.arn]
  ok_actions          = [aws_sns_topic.alerts.arn]
  treat_missing_data  = "breaching"

  dimensions = {
    LoadBalancer = aws_lb.main.arn_suffix
    TargetGroup  = aws_lb_target_group.webui.arn_suffix
  }
}

# 5XX alarm
resource "aws_cloudwatch_metric_alarm" "http_5xx" {
  alarm_name          = "${var.project}-${var.environment}-5xx-spike"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "HTTPCode_Target_5XX_Count"
  namespace           = "AWS/ApplicationELB"
  period              = 300
  statistic           = "Sum"
  threshold           = 10
  alarm_actions       = [aws_sns_topic.alerts.arn]

  dimensions = {
    LoadBalancer = aws_lb.main.arn_suffix
  }
}
```

---

## Terraform State Bootstrap

Before any deployment, the user needs a state bucket. Generate this or provide CLI commands:

```bash
# One-liner state bootstrap (or use the bootstrap command)
aws s3api create-bucket --bucket {project}-{env}-terraform-state --region {region}
aws s3api put-bucket-versioning --bucket {project}-{env}-terraform-state --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket {project}-{env}-terraform-state --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-public-access-block --bucket {project}-{env}-terraform-state --public-access-block-configuration '{"BlockPublicAcls":true,"IgnorePublicAcls":true,"BlockPublicPolicy":true,"RestrictPublicBuckets":true}'
```
