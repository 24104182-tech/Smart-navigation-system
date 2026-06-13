# Security & Secrets Management Guide

**Classifications**: Internal - Security  
**Target Audience**: DevOps, Security Team, Team Leads  
**Last Updated**: June 2026

---

## Table of Contents

1. [Overview](#overview)
2. [Secret Types & Handling](#secret-types--handling)
3. [Secret Storage Solutions](#secret-storage-solutions)
4. [Secrets Rotation](#secrets-rotation)
5. [Audit & Compliance](#audit--compliance)
6. [Incident Response](#incident-response)

---

## Overview

This guide defines how to securely manage sensitive data (passwords, API keys, tokens) across all Smart Navigation environments.

**Key Principles**:
- ✅ Never commit secrets to version control
- ✅ Use dedicated secret management solutions
- ✅ Rotate secrets regularly (quarterly minimum)
- ✅ Audit all secret access
- ✅ Use least-privilege principle

---

## Secret Types & Handling

### 1. Database Credentials

**Examples**: PostgreSQL password, Redis password

**Storage**:
- **Production**: Azure Key Vault, HashiCorp Vault
- **Staging**: Azure Key Vault
- **Development**: .env file (not committed)

**Rotation Policy**: Quarterly
**Minimum Length**: 32 characters
**Requirements**: Mixed case, numbers, symbols

**Generation**:
```bash
# Generate secure password
openssl rand -base64 32
# Output: vF3x9kL2mN7pQ4rS8tU5vW6xY9zAbCdE=

# Store in Key Vault
az keyvault secret set --vault-name smart-nav-prod \
  --name "db-password" \
  --value "vF3x9kL2mN7pQ4rS8tU5vW6xY9zAbCdE="
```

### 2. JWT Secrets

**Examples**: JWT secret, JWT refresh secret

**Storage**:
- **Production**: Azure Key Vault
- **Staging**: Azure Key Vault
- **Development**: .env file

**Rotation Policy**: Semi-annually or on compromise
**Minimum Length**: 64 characters
**Requirements**: Cryptographically secure random

**Generation**:
```bash
# Generate JWT secret
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
# Output: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f

# Securely store
az keyvault secret set --vault-name smart-nav-prod \
  --name "jwt-secret-prod" \
  --value "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f"
```

### 3. API Keys (Third-party Services)

**Examples**: Mapbox API key, Weather API key, Stripe API key

**Storage**:
- **All environments**: Azure Key Vault only
- **Never** in code, .env files (production), or config files

**Rotation Policy**: When compromised or annually
**Requirements**: Use restricted API keys when possible

**Configuration**:
```bash
# Store Mapbox key
az keyvault secret set --vault-name smart-nav-prod \
  --name "mapbox-api-key" \
  --value "pk_live_xxx..."

# In deployment, inject via environment variable
export VITE_MAPBOX_ACCESS_TOKEN=$(az keyvault secret show \
  --vault-name smart-nav-prod \
  --name "mapbox-api-key" \
  --query value -o tsv)
```

### 4. Service Principal Credentials

**Examples**: Azure service principal, cloud provider credentials

**Storage**: Azure Key Vault only

**Rotation Policy**: Annually or when compromised

**Handling**:
```bash
# Create service principal
az ad sp create-for-rbac --name smart-nav-deployer

# Store credentials
az keyvault secret set --vault-name smart-nav-prod \
  --name "azure-sp-password" \
  --value "service-principal-password"

# Use via Managed Identity (preferred)
az container create --assign-identity \
  /subscriptions/xxx/resourceGroups/smart-nav-prod/providers/Microsoft.ManagedIdentity/userAssignedIdentities/smart-nav-deployer
```

### 5. OAuth Tokens & Refresh Tokens

**Examples**: GitHub token, Azure token

**Storage**: Azure Key Vault with TTL

**Rotation Policy**: According to OAuth provider standards (usually weekly)

**Handling**:
```bash
# Never log or expose tokens
# Store refresh tokens only
az keyvault secret set --vault-name smart-nav-prod \
  --name "github-token" \
  --value "ghp_xxx..." \
  --expires $(date -d '+90 days' +%s)

# Check token expiry
az keyvault secret show --vault-name smart-nav-prod \
  --name "github-token" --query "attributes.expires"
```

---

## Secret Storage Solutions

### Option 1: Azure Key Vault (Recommended)

**Pros**:
- ✅ Enterprise-grade encryption
- ✅ RBAC integration
- ✅ Audit logging included
- ✅ Automatic rotation support
- ✅ High availability & disaster recovery

**Setup**:
```bash
# Create Key Vault
az keyvault create \
  --resource-group smart-nav-prod \
  --name smart-nav-kv \
  --enable-rbac-authorization \
  --enable-purge-protection

# Set access policy
az keyvault set-policy \
  --vault-name smart-nav-kv \
  --object-id <service-principal-id> \
  --secret-permissions get list

# Store secret
az keyvault secret set \
  --vault-name smart-nav-kv \
  --name "db-password" \
  --value "secure_password_here"

# Retrieve secret (in deployment)
az keyvault secret show \
  --vault-name smart-nav-kv \
  --name "db-password" \
  --query value -o tsv
```

### Option 2: HashiCorp Vault

**Pros**:
- ✅ Multi-cloud support
- ✅ Dynamic secret generation
- ✅ Audit trail
- ✅ Encryption as a service

**Setup**:
```bash
# Initialize Vault
vault operator init

# Store secret
vault kv put secret/smart-nav/db \
  password="secure_password_here"

# Access control
vault policy write smart-nav-read - <<EOH
path "secret/smart-nav/*" {
  capabilities = ["read", "list"]
}
EOH
```

### Option 3: GitHub Secrets (CI/CD Only)

**Use Case**: GitHub Actions workflows only

**Setup**:
```bash
# Via GitHub UI:
1. Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Name: DB_PASSWORD
4. Value: <secure-password>

# In workflow:
env:
  DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
```

### Option 4: Docker Secrets (Swarm Only)

**Use Case**: Docker Swarm deployments (not recommended for prod)

```bash
# Create secret
echo "secure_password" | docker secret create db_password -

# Use in service
docker service create \
  --secret db_password \
  --env DATABASE_PASSWORD_FILE=/run/secrets/db_password \
  myapp
```

---

## Secrets Rotation

### quarterly Rotation Schedule

```
Week 1: Plan rotation (communicate with team)
Week 2: Test new secrets in staging
Week 3: Deploy new secrets to production
Week 4: Archive old secrets, audit logs
```

### Automated Rotation (Recommended)

```bash
# Azure Key Vault automatic rotation
az keyvault secret set \
  --vault-name smart-nav-kv \
  --name "db-password" \
  --value "new_secure_password" \
  --rotation-enabled true \
  --rotation-interval-days 90
```

### Manual Rotation Steps

**1. Generate New Secret**:
```bash
# Generate 32-character random password
openssl rand -base64 32
```

**2. Update Secret in Vault**:
```bash
# Update in Azure Key Vault
az keyvault secret set \
  --vault-name smart-nav-kv \
  --name "db-password" \
  --value "new_password_generated_above"
```

**3. Update Application Configuration**:
```bash
# For Kubernetes, update secret
kubectl patch secret db-secrets -n smart-nav-prod \
  -p '{"data":{"password":"'$(echo -n new_password | base64)'"}}'

# Restart pods to load new secret
kubectl rollout restart deployment/backend -n smart-nav-prod
```

**4. Verify New Secret Works**:
```bash
# Test database connection
psql postgresql://user:new_password@db-host/db_name \
  -c "SELECT 1"
```

**5. Archive Old Secret**:
```bash
# Add version history tag
az keyvault secret set \
  --vault-name smart-nav-kv \
  --name "db-password-archived-2026-06" \
  --value "old_password_for_reference"
```

---

## Audit & Compliance

### Access Logging

```bash
# Enable Key Vault audit logging
az monitor diagnostic-settings create \
  --resource-group smart-nav-prod \
  --resource-type "Microsoft.KeyVault/vaults" \
  -n KeyVaultDiagnostics \
  --logs '[{"category": "AuditEvent", "enabled": true}]' \
  --workspace /subscriptions/xxx/resourcegroups/smart-nav-prod/providers/microsoft.operational insights/workspaces/smart-nav-logs

# Query access logs
az monitor metrics list \
  --resource-group smart-nav-prod \
  --resource-type "Microsoft.KeyVault/vaults" \
  --resource smart-nav-kv
```

### Compliance Requirements

**GDPR**: ✅ Implemented
- Data access logging enabled
- Minimum retention: 90 days
- PII encrypted at rest

**SOC 2 Type II**: ✅ Supported
- All secret access audited
- Quarterly rotation enforced
- Incident response documented

**ISO 27001**: ✅ Supported
- Access control via RBAC
- Encryption standards met
- Asset management documented

### Audit Report

```bash
# Generate access report (last 30 days)
az monitor metrics list \
  --resource-group smart-nav-prod \
  --resource-type "Microsoft.KeyVault/vaults" \
  --resource smart-nav-kv \
  --start-time $(date -d '30 days ago' -I) \
  --end-time $(date -I) \
  --time-grain P1D

# Who accessed what secret when
az monitor activity-log list \
  --resource-group smart-nav-prod \
  --start-time $(date -d '7 days ago' -I)T00:00:00Z \
  --end-time $(date -I)T23:59:59Z \
  --filter "resourceProvider eq 'Microsoft.KeyVault'"
```

---

## Incident Response

### Secret Compromise Detection

**Indicators**:
- ❌ Unexpected account access from unknown location
- ❌ Database connection errors after maintenance
- ❌ 401 Unauthorized errors across services
- ❌ Third-party API rate limiting

### Immediate Actions (First Hour)

```bash
# 1. Isolate affected systems
kubectl scale deployment/backend --replicas=0 -n smart-nav-prod

# 2. Revoke compromised secret
az keyvault secret delete \
  --vault-name smart-nav-kv \
  --name "db-password"

# 3. Generate new secret immediately
NEW_PASSWORD=$(openssl rand -base64 32)

# 4. Update in vault
az keyvault secret set \
  --vault-name smart-nav-kv \
  --name "db-password" \
  --value "$NEW_PASSWORD"

# 5. Update database user
psql postgresql://admin:admin_pass@db-host/smart_navigation \
  -c "ALTER USER app_user WITH PASSWORD '$NEW_PASSWORD'"

# 6. Restart application
kubectl scale deployment/backend --replicas=3 -n smart-nav-prod
```

### Investigation (First Day)

```bash
# Check access logs
az monitor activity-log list \
  --resource-group smart-nav-prod \
  --start-time $(date -d '1 day ago' -I)T00:00:00Z

# Review pod logs
kubectl logs -n smart-nav-prod deployment/backend --tail=1000

# Check for unauthorized changes
git log --oneline --since="24 hours ago"
```

### Communication (Ongoing)

- **1st hour**: Notify security team and ops lead
- **2nd hour**: Security assessment begins
- **4th hour**: Internal communication sent
- **24 hours**: Impacted customers notified (if sensitive data exposed)
- **72 hours**: Root cause analysis report

### Recovery Checklist

```
□ Secret revoked in Key Vault
□ New secret generated and stored
□ All systems updated with new secret
□ Services restarted successfully
□ Health checks passing
□ Logs reviewed for unauthorized access
□ Firewall rules updated (if network compromise)
□ Security audit completed
□ Incident documentation written
□ Team debriefing held
□ Process improvements identified
```

---

## Development Environment

### Local Secrets (Never Committed)

```bash
# Create local .env file
cat > backend/.env << EOF
NODE_ENV=development
DATABASE_URL=postgresql://user:password@localhost:5432/smart_nav_dev
JWT_SECRET=dev-secret-123
EOF

# Add to .gitignore
echo ".env" >> .gitignore
echo "*.env" >> .gitignore
echo ".env.*.local" >> .gitignore

# Use in local development
source backend/.env
npm start
```

### Testing with Fake Secrets

```bash
# Use test fixtures
export JWT_SECRET="test-secret-for-testing-only"
export DATABASE_URL="postgresql://test:test@localhost:5432/test_db"

# Run tests
npm test
```

---

## Quick Reference

| Secret Type | Storage | Rotation | Min Length |
|---|---|---|---|
| DB Password | Key Vault | Q | 32 char |
| JWT Secret | Key Vault | Semi-annually | 64 char |
| API Keys | Key Vault | On change | Varies |
| Tokens | Key Vault | Provider std | Varies |
| Dev .env | Local .env | Per session | N/A |

---

## Resources

- Azure Key Vault Docs: https://docs.microsoft.com/en-us/azure/key-vault/
- OWASP Secrets Management: https://owasp.org/www-project-api-security/
- HashiCorp Vault: https://www.vaultproject.io/

---

*Review and update this guide semi-annually. Last review: June 2026*
