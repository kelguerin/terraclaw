You are adding a new HuggingFace model to an existing LLM deployment.

Read these reference files first:
- prompts/reference/architecture.md (instance sizing table)
- prompts/reference/vllm-config.md (Docker config, parameters, health checks)
- prompts/reference/aws-services.md (NLB, ASG, launch template patterns)

Then read the existing Terraform files to understand the current deployment.

## Process

1. **Identify the model**: Ask which HuggingFace model to add.

2. **Size the infrastructure**: Use the sizing table in architecture.md to recommend:
   - Instance type and tensor parallel size
   - Quantization options if they want to reduce cost
   - Model storage volume size (rough guide: model size in GB × 1.5)

3. **Check auth**: Does the model require a HuggingFace token (gated models like Llama)? Ensure a Secrets Manager secret exists or create one.

4. **Determine approach**:

   **Option A: Replace current model** (simpler, causes downtime)
   - Update the SSM Parameter with new model config
   - Update instance type in launch template if needed
   - Trigger ASG instance refresh

   **Option B: Add alongside existing** (no downtime, multi-model)
   - New launch template + ASG + NLB target group for the new model
   - ALB path-based routing: `/v1/models/{model-a}/*` → Target Group A, etc.
   - Update Open WebUI's `OPENAI_API_BASE_URLS` with comma-separated endpoints

5. **Generate Terraform**: Add new resources to the existing config. Wire to existing VPC, security groups, IAM roles (may need broader SSM/Secrets permissions for new model config).

6. **Remind the user**:
   - `terraform plan` to verify changes
   - Check GPU instance availability in their region
   - First model download takes 5-40 minutes depending on model size
   - Health check grace period should match model load time

$ARGUMENTS
