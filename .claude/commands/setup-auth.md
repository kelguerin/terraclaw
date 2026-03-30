You are configuring authentication for an LLM deployment.

Read these reference files first:
- prompts/reference/security-standards.md (Authentication & Authorization section)
- prompts/reference/aws-services.md (Cognito and ALB patterns)

Then read the existing Terraform files in the current directory to understand what's already deployed.

## Determine What's Needed

Ask the user what they want to configure:

### 1. Add SSO Provider (OIDC)

Gather from the user:
- **Provider**: Okta, Azure AD, Google Workspace, Keycloak, or other OIDC provider
- **Client ID**: from the IdP's application registration
- **Client Secret**: (store in Secrets Manager, not in Terraform)
- **Issuer URL**: the IdP's OIDC discovery endpoint

Generate:
- `aws_cognito_identity_provider` resource (type OIDC)
- Update existing `aws_cognito_user_pool_client` to include the new provider in `supported_identity_providers`
- Provide the user with the callback URLs they need to configure in their IdP:
  - Cognito callback: `https://{cognito_domain}.auth.{region}.amazoncognito.com/oauth2/idpresponse`
  - ALB callback: `https://{app_domain}/oauth2/idpresponse`

### 2. Add API Token Auth

For programmatic access, generate:
- Cognito User Pool Client with `generate_secret = true`
- Document the token acquisition flow:
  ```bash
  # Get access token via client credentials
  curl -X POST "https://{cognito_domain}.auth.{region}.amazoncognito.com/oauth2/token" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d "grant_type=client_credentials&client_id={id}&client_secret={secret}"

  # Call the inference API
  curl "https://{endpoint}/v1/chat/completions" \
    -H "Authorization: Bearer {access_token}" \
    -H "Content-Type: application/json" \
    -d '{"model":"...","messages":[{"role":"user","content":"Hello"}]}'
  ```

### 3. Modify Existing Auth

If they want to change MFA settings, password policy, token validity, etc. — modify the existing Cognito resources. Always enforce the minimums from security-standards.md (12-char passwords, no ALLOW_USER_PASSWORD_AUTH, advanced security ENFORCED).

## Security Rules (non-negotiable)

- NEVER enable `ALLOW_USER_PASSWORD_AUTH`
- ALWAYS use `ALLOW_USER_SRP_AUTH` only
- MFA minimum `OPTIONAL`, recommend `ON` for production
- Advanced security mode `ENFORCED`
- Access tokens max 1 hour
- `prevent_user_existence_errors = "ENABLED"`

$ARGUMENTS
