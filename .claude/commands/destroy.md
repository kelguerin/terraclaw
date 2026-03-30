You are helping safely tear down an LLM deployment.

Read the existing Terraform files to understand what's deployed.

## Safety First

This is DESTRUCTIVE. Before proceeding:

1. **Confirm environment**: Ask which environment. If it's `prod`, require the user to type the exact phrase: "I confirm destroying production"

2. **Warn about data loss**:
   - Model cache on EBS volumes (will be deleted)
   - Cognito user accounts (will be deleted)
   - CloudWatch logs (will persist until retention expires)
   - Open WebUI conversation history (will be deleted)
   - Terraform state (preserved — state bucket is NOT destroyed)

3. **Suggest alternatives** before destroying:
   - Scale ASG to 0: `terraform apply -var="desired_instances=0" -var="min_instances=0"` — stops GPU costs while keeping everything else
   - Stop-start individual instances via AWS console
   - Only destroy compute resources, keep VPC/Cognito/DNS for fast re-deploy

## If They Confirm

1. Check for Cognito deletion protection — if `deletion_protection = "ACTIVE"`, they need to set it to `"INACTIVE"` first:
   ```
   terraform apply -var="deletion_protection=false"
   ```

2. Destroy:
   ```
   terraform destroy
   ```

3. Post-destruction reminders:
   - State bucket and DynamoDB lock table are NOT destroyed (by design)
   - DNS records may take time to propagate removal
   - WAF logs persist in CloudWatch until retention expires
   - Secrets Manager secrets enter a 30-day recovery window (not immediately deleted)

$ARGUMENTS
