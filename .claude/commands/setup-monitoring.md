You are configuring monitoring for an LLM deployment on AWS.

Read these reference files first:
- prompts/reference/aws-services.md (CloudWatch monitoring section)
- prompts/reference/vllm-config.md (monitoring metrics section)
- prompts/reference/architecture.md (cost estimates for monitoring)

Then read the existing Terraform files to identify deployed resources (ALB ARNs, ECS clusters, ASG names, WAF ACLs).

## Ask the User

What monitoring level do they want?

### Basic (good for dev)
- CloudWatch log groups with explicit retention for all components
- Alarm: unhealthy targets (critical — means inference is down)
- Alarm: 5xx error spike
- SNS topic with email notification

### Standard (good for staging/prod)
Everything in Basic, plus:
- Alarm: high response latency (p99 > 5s for 7B, > 10s for 70B)
- Alarm: WAF blocked request spike
- CloudWatch dashboard with key widgets (request count, latency, 5xx, healthy hosts, ECS CPU/memory, WAF metrics)
- ALB access logs to S3

### Advanced
Everything in Standard, plus:
- vLLM Prometheus metrics scraped by CloudWatch agent (GPU cache usage, queue depth, TTFT, throughput)
- Custom CloudWatch namespace `Terraclaw/Inference`
- Auto-scaling policies based on custom metrics (GPU utilization or queue depth)
- Cost anomaly detection

For Advanced, generate:
1. CloudWatch agent config JSON (see vllm-config.md)
2. Prometheus scrape config (`/metrics` on localhost:8000)
3. Agent installation in the user data script
4. Custom metric alarms

## Generate Terraform

Add the monitoring resources to the user's existing Terraform. Wire all ARNs and names from their deployed infrastructure. Use the exact patterns from aws-services.md.

## After Generation

Show the user:
1. What was configured
2. Dashboard URL: `https://{region}.console.aws.amazon.com/cloudwatch/home?region={region}#dashboards:name={dashboard_name}`
3. Reminder to confirm the SNS email subscription
4. Estimated additional monthly cost for monitoring

$ARGUMENTS
