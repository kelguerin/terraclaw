# Architecture Reference

## Canonical Architecture

```
Internet
  │
  ▼
Route53 (custom domain, optional)
  │
  ▼
ALB (internet-facing, HTTPS only, public subnets)
  ├── Cognito authenticate-cognito action (SSO enforcement)
  ├── WAF Web ACL (rate limiting, managed rules)
  │
  ├── /chat/* ──► ECS Fargate (Open WebUI, private subnets, no GPU)
  │                   │
  │                   ▼
  └── /v1/*  ──► Internal NLB ──► EC2 GPU ASG (vLLM, private subnets)
                                       │
                                       ├── SSM Parameter Store (vLLM config)
                                       ├── Secrets Manager (HF token)
                                       └── CloudWatch (logs + metrics)
```

### Key Design Principles

1. **GPU instances never touch the internet directly.** They sit in private subnets behind a NAT gateway. Traffic reaches them only through an internal NLB.
2. **Auth is enforced at the ALB**, not in the application. Open WebUI runs with `WEBUI_AUTH=false` because the ALB's Cognito action rejects unauthenticated users before they reach the container.
3. **The web UI and inference are separate compute.** Open WebUI runs on Fargate (cheap, no GPU). vLLM runs on GPU EC2 instances. They communicate over the internal NLB.
4. **Flat module composition.** Environment-level `main.tf` calls all modules. Modules never call other modules.

---

## Instance Sizing

### GPU Instance Selection by Model Size

| Parameters | FP16 VRAM | INT4 VRAM | Recommended Instance    | GPU                | On-Demand $/hr |
|-----------|-----------|-----------|------------------------|--------------------|---------------|
| 1-3B      | 2-6 GB    | 1-2 GB    | g5.xlarge              | 1× A10G (24 GB)   | $1.01         |
| 7-8B      | 14-16 GB  | 4-6 GB    | g5.xlarge              | 1× A10G (24 GB)   | $1.01         |
| 13-14B    | 26-28 GB  | 8-10 GB   | g5.2xlarge             | 1× A10G (24 GB)   | $1.52         |
| 30-34B    | 60-68 GB  | 18-20 GB  | g5.12xlarge            | 4× A10G (96 GB)   | $7.09         |
| 70B       | 140 GB    | 35-40 GB  | p4d.24xlarge           | 8× A100 (320 GB)  | $32.77        |
| 70B (Q)   | —         | 35-40 GB  | g5.48xlarge            | 8× A10G (192 GB)  | $16.29        |
| 180B+     | 360+ GB   | 90+ GB    | p5.48xlarge            | 8× H100 (640 GB)  | $98.32        |

**Rules of thumb:**
- FP16 VRAM ≈ parameters × 2 bytes (7B model ≈ 14 GB)
- INT4 VRAM ≈ parameters × 0.5 bytes + 2 GB overhead
- Always leave ~15-20% GPU memory headroom for KV cache (vLLM's `gpu-memory-utilization 0.85-0.90`)
- `tensor-parallel-size` = number of GPUs in the instance

### Tensor Parallel Mapping

| Instance       | GPUs | tensor-parallel-size |
|---------------|------|---------------------|
| g5.xlarge      | 1    | 1                   |
| g5.2xlarge     | 1    | 1                   |
| g5.12xlarge    | 4    | 4                   |
| g5.48xlarge    | 8    | 8                   |
| p4d.24xlarge   | 8    | 8                   |
| p5.48xlarge    | 8    | 8                   |

### Fargate Sizing for Open WebUI

| Usage          | CPU    | Memory | Est. $/mo |
|---------------|--------|--------|-----------|
| 1-5 users      | 1024   | 2048   | ~$33      |
| 5-20 users     | 2048   | 4096   | ~$66      |
| 20+ users      | 4096   | 8192   | ~$132     |

Use ARM64 (`runtime_platform { cpu_architecture = "ARM64" }`) for ~20% cost savings on Fargate.

---

## Monthly Cost Estimates

### Compute

| Instance        | On-Demand/mo | Spot/mo (est.) | 1yr RI/mo  |
|----------------|-------------|---------------|-----------|
| g5.xlarge       | $724        | ~$216          | ~$434     |
| g5.2xlarge      | $1,091      | ~$327          | ~$655     |
| g5.12xlarge     | $5,105      | ~$1,531        | ~$3,063   |
| g5.48xlarge     | $11,727     | ~$3,518        | ~$7,036   |
| p4d.24xlarge    | $23,597     | ~$7,079        | ~$14,158  |
| p5.48xlarge     | $70,790     | ~$21,237       | ~$42,474  |

### Supporting Infrastructure

| Component                        | Est. $/mo     |
|---------------------------------|--------------|
| NAT Gateway (single)             | $32 + data    |
| NAT Gateway (per-AZ, 3 AZs)     | $96 + data    |
| ALB (internet-facing)            | $16-30        |
| NLB (internal, inference)        | $16-25        |
| VPC Interface Endpoints (×5)     | $36           |
| Fargate (Open WebUI, 1 vCPU)    | $33           |
| WAF Web ACL + rules              | $10-15        |
| CloudWatch (logs, metrics, dash) | $10-30        |
| Cognito (first 50K MAU free)     | $0            |
| Route53 hosted zone              | $0.50         |
| ACM certificate                  | Free          |
| Secrets Manager (1 secret)       | $0.40         |

### Total Estimates (full stack)

| Config           | On-Demand/mo | With Spot | With 1yr RI |
|-----------------|-------------|-----------|-------------|
| 7-8B (g5.xl)    | ~$900       | ~$400     | ~$600       |
| 70B (p4d)       | ~$23,800    | ~$7,300   | ~$14,400    |
| 70B quantized   | ~$11,900    | ~$3,700   | ~$7,200     |

### Cost Optimization Strategies

1. **Spot instances for dev/test** — up to 70% savings; g5 spot availability is generally good
2. **Quantization** — INT4/AWQ halves the instance cost with ~1-2% quality loss
3. **Reserved Instances** — 40% (1yr) to 60% (3yr) savings for steady-state production
4. **Scale to zero** — schedule ASG to `desired_capacity=0` outside business hours for dev
5. **Single NAT gateway** — saves ~$64/mo vs per-AZ NAT for non-prod
6. **Skip VPC endpoints in dev** — saves ~$36/mo; traffic goes through NAT instead
