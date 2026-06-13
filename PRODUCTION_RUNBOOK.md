# Production Deployment Runbook

**Last Updated**: June 2026  
**Version**: 1.0  
**Audience**: DevOps Engineers, System Administrators

---

## Table of Contents
1. [Pre-Deployment Checklist](#pre-deployment-checklist)
2. [Azure Container Instances Deployment](#azure-container-instances-deployment)
3. [Kubernetes Deployment](#kubernetes-deployment)
4. [Health Checks & Monitoring](#health-checks--monitoring)
5. [Rollback Procedures](#rollback-procedures)
6. [Troubleshooting](#troubleshooting)
7. [Post-Deployment Verification](#post-deployment-verification)

---

## Pre-Deployment Checklist

### 1. Environment Preparation

```bash
# Run deployment verification script
./scripts/deployment-checklist.sh  # or .ps1 on Windows
```

**Required items**:
- ✅ Node.js 20.x installed
- ✅ Docker and Docker Compose available
- ✅ All source files present
- ✅ Database migrations ready
- ✅ Test suite passes

### 2. Create Production Configuration

```bash
# Backend configuration
cp backend/.env.example backend/.env.production
# Edit backend/.env.production with production values:
# - DATABASE_URL: Production PostgreSQL connection
# - JWT_SECRET: Strong random secret
# - CORS_ORIGIN: Production domain
# - AI_SERVICE_URL: AI service endpoint

# Frontend configuration
cp frontend/.env.example frontend/.env.production
# Edit frontend/.env.production:
# - VITE_API_BASE_URL: Production API endpoint
# - VITE_MAPBOX_ACCESS_TOKEN: Your Mapbox token
# - VITE_SOCKET_IO_URL: Production backend URL

# AI service configuration
cp ai/.env.example ai/.env.production
# Edit ai/.env.production:
# - MODEL_PATH: Path to trained models
# - ENVIRONMENT: production
```

### 3. Secrets Management

**Using Azure Key Vault** (recommended):

```bash
# Store secrets in Azure Key Vault
az keyvault secret set --vault-name "<KeyVaultName>" \
  --name "jwt-secret" \
  --value "your-secure-jwt-secret"

az keyvault secret set --vault-name "<KeyVaultName>" \
  --name "db-password" \
  --value "your-secure-db-password"

# Reference in deployment via managed identity
```

**Using Local .env Files** (for Docker Compose):

```bash
# Create secure .env files (600 permissions)
chmod 600 backend/.env.production
chmod 600 frontend/.env.production
chmod 600 ai/.env.production
```

---

## Azure Container Instances Deployment

### Step 1: Build & Push Docker Images

```bash
# Login to Azure Container Registry
az acr login --name <registryName>

# Build images
docker build -t <registry>.azurecr.io/smart-nav/backend:latest \
  ./backend
docker build -t <registry>.azurecr.io/smart-nav/frontend:latest \
  ./frontend
docker build -t <registry>.azurecr.io/smart-nav/ai:latest \
  ./ai

# Push to registry
docker push <registry>.azurecr.io/smart-nav/backend:latest
docker push <registry>.azurecr.io/smart-nav/frontend:latest
docker push <registry>.azurecr.io/smart-nav/ai:latest
```

### Step 2: Provision Azure Resources

```bash
# Create resource group
az group create --name smart-nav-prod \
  --location eastus

# Create Azure Database for PostgreSQL
az postgres server create \
  --resource-group smart-nav-prod \
  --name smart-nav-db \
  --admin-user dbadmin \
  --admin-password <SecurePassword> \
  --sku-name B_Gen5_2 \
  --storage-size 51200

# Create database
az postgres db create \
  --resource-group smart-nav-prod \
  --server-name smart-nav-db \
  --name smart_navigation

# Enable PostGIS extension
az postgres server configuration set \
  --resource-group smart-nav-prod \
  --server-name smart-nav-db \
  --name azure.extensions \
  --value POSTGIS
```

### Step 3: Deploy Backend Service

```bash
# Create container instance for backend
az container create \
  --resource-group smart-nav-prod \
  --name smart-nav-backend \
  --image <registry>.azurecr.io/smart-nav/backend:latest \
  --cpu 2 --memory 4 \
  --registry-login-server <registry>.azurecr.io \
  --registry-username <username> \
  --registry-password <password> \
  --restart-policy OnFailure \
  --environment-variables \
    NODE_ENV=production \
    PORT=3000 \
    DATABASE_URL="postgresql://..." \
    JWT_SECRET="..." \
  --ports 3000 \
  --dns-name-label smart-nav-backend
```

### Step 4: Deploy Frontend Service

```bash
# Create container instance for frontend
az container create \
  --resource-group smart-nav-prod \
  --name smart-nav-frontend \
  --image <registry>.azurecr.io/smart-nav/frontend:latest \
  --cpu 1 --memory 2 \
  --registry-login-server <registry>.azurecr.io \
  --registry-username <username> \
  --registry-password <password> \
  --restart-policy OnFailure \
  --environment-variables \
    VITE_API_BASE_URL="https://smart-nav-backend.eastus.azurecontainers.io/api" \
    VITE_SOCKET_IO_URL="https://smart-nav-backend.eastus.azurecontainers.io" \
  --ports 80 \
  --dns-name-label smart-nav-frontend
```

### Step 5: Setup Application Gateway (Optional)

```bash
# Create public IP
az network public-ip create \
  --resource-group smart-nav-prod \
  --name smart-nav-pip \
  --sku Standard

# Create Application Gateway for load balancing and SSL
az network application-gateway create \
  --resource-group smart-nav-prod \
  --name smart-nav-gateway \
  --capacity 2 \
  --sku Standard_v2 \
  --public-ip-address smart-nav-pip
```

---

## Kubernetes Deployment

### Step 1: Create Kubernetes Manifests

**File**: `k8s/namespace.yaml`
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: smart-nav-prod
  labels:
    environment: production
```

**File**: `k8s/backend-deployment.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: smart-nav-prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: <registry>.azurecr.io/smart-nav/backend:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secrets
              key: connection-string
        resources:
          requests:
            memory: "500Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /healthz
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
```

### Step 2: Deploy to Kubernetes

```bash
# Create namespace
kubectl apply -f k8s/namespace.yaml

# Create secrets
kubectl create secret generic db-secrets \
  --from-literal=connection-string="postgresql://..." \
  -n smart-nav-prod

# Deploy services
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/ai-deployment.yaml

# Deploy ingress
kubectl apply -f k8s/ingress.yaml

# Verify deployment
kubectl get deployments -n smart-nav-prod
kubectl get services -n smart-nav-prod
```

---

## Health Checks & Monitoring

### Backend Health Check Endpoint

```bash
# Check backend health
curl https://api.yourdomain.com/healthz

# Expected response:
{
  "status": "ok",
  "version": "0.1.0",
  "uptime": 3600,
  "database": "connected",
  "redis": "connected",
  "timestamp": "2026-06-13T10:00:00Z"
}
```

### Setup Monitoring

```bash
# Install Prometheus and Grafana
kubectl apply -f monitoring/prometheus-deployment.yaml
kubectl apply -f monitoring/grafana-deployment.yaml

# Setup alerts for:
# - High error rate (>5%)
# - Response time >1000ms
# - Database connection failures
# - Service restarts >5 per hour
```

### Log Aggregation

```bash
# Using Azure Log Analytics
az monitor log-analytics workspace create \
  --resource-group smart-nav-prod \
  --workspace-name smart-nav-logs

# Configure container instances to send logs
# All container logs will be available in Log Analytics workspace
```

---

## Rollback Procedures

### Immediate Rollback (Last Deployment)

```bash
# Kubernetes rollback
kubectl rollout history deployment/backend -n smart-nav-prod
kubectl rollout undo deployment/backend \
  --to-revision=1 -n smart-nav-prod

# Verify rollback
kubectl rollout status deployment/backend -n smart-nav-prod
```

### Database Rollback

```bash
# List backups
az postgres server backup list \
  --resource-group smart-nav-prod \
  --server-name smart-nav-db

# Restore from backup (creates new server)
az postgres server restore \
  --resource-group smart-nav-prod \
  --source-server-name smart-nav-db \
  --name smart-nav-db-restored \
  --restore-point-in-time 2026-06-13T09:00:00

# Verify data and switch DNS
```

---

## Troubleshooting

### Pod/Container Won't Start

```bash
# Check logs
kubectl logs -f deployment/backend -n smart-nav-prod

# Check events
kubectl describe deployment backend -n smart-nav-prod

# Common issues:
# - Image not found: Verify registry and image tag
# - Insufficient resources: Scale down replicas or request fewer resources
# - Database connection: Verify DATABASE_URL and network connectivity
```

### High Latency

```bash
# Check metrics
kubectl top pods -n smart-nav-prod
kubectl top nodes

# Check network policies
kubectl get networkpolicies -n smart-nav-prod

# Horizontal Pod Autoscaling
kubectl get hpa -n smart-nav-prod
kubectl describe hpa backend -n smart-nav-prod
```

### Database Issues

```bash
# Connect to PostgreSQL
psql postgresql://user:pass@smart-nav-db.postgres.database.azure.com/smart_navigation

# Check locks
SELECT * FROM pg_locks;

# Check slow queries
SELECT * FROM pg_stat_statements ORDER BY total_time DESC;

# Restart database
az postgres server restart \
  --resource-group smart-nav-prod \
  --name smart-nav-db
```

---

## Post-Deployment Verification

### 1. Verify All Services Running

```bash
# Check Kubernetes resources
kubectl get all -n smart-nav-prod

# Expected output:
# - 3 backend pod replicas (Ready 3/3)
# - 2 frontend pod replicas (Ready 2/2)
# - 1 ai pod replica (Ready 1/1)
# - All services with ClusterIP assigned
```

### 2. Run Smoke Tests

```bash
# Health check
curl -I https://api.yourdomain.com/healthz

# API connectivity test
curl https://api.yourdomain.com/api/traffic

# Frontend accessibility
curl -I https://app.yourdomain.com

# WebSocket connectivity (from frontend)
# Check browser console for Socket.io connection messages
```

### 3. Database Verification

```bash
# Check data integrity
psql -h smart-nav-db.postgres.database.azure.com \
     -U dbadmin@smart-nav-db \
     -d smart_navigation \
     -c "SELECT COUNT(*) FROM users;"

# Verify PostGIS
psql -h smart-nav-db.postgres.database.azure.com \
     -U dbadmin@smart-nav-db \
     -d smart_navigation \
     -c "SELECT PostGIS_Version();"
```

### 4. Load Testing (Optional)

```bash
# Using Apache Bench
ab -n 1000 -c 10 https://api.yourdomain.com/api/traffic

# Expected: <500ms response time, <5% errors
```

### 5. Monitoring Setup Verification

```bash
# In Grafana (https://monitoring.yourdomain.com):
# - Dashboard shows all container metrics
# - Logs visible in Log Analytics
# - Alerts configured and active
```

---

## Maintenance & Updates

### Regular Backups

```bash
# Configure automated backups (Azure)
az postgres server backup show \
  --resource-group smart-nav-prod \
  --server-name smart-nav-db

# Backup retention: 35 days (default)
# Geo-redundant backup: enabled (recommended)
```

### Security Patching

```bash
# Update base images monthly
docker build --no-cache -t backend:latest ./backend

# Scan for vulnerabilities
az acr scan --registry <registryName> \
  --image smart-nav/backend:latest
```

### Version Updates

```bash
# Plan maintenance window
# Notify users: System maintenance 2026-06-15 22:00-23:00 UTC

# Blue-Green Deployment
kubectl apply -f k8s/backend-deployment-v2.yaml
kubectl patch service backend -p '{"spec":{"selector":{"version":"v2"}}}'

# Monitor rollout
kubectl rollout status deployment/backend -n smart-nav-prod
```

---

## Emergency Contacts

- **Ops Lead**: ops@yourdomain.com
- **Database Admin**: dba@yourdomain.com
- **Security Team**: security@yourdomain.com
- **Azure Support**: Premium support ticket

---

## Appendix: Useful Commands

```bash
# View all resources in namespace
kubectl get all -n smart-nav-prod

# Stream logs from all pods
kubectl logs -f deployment/backend --all-containers \
  -n smart-nav-prod --tail=50

# Execute command in pod
kubectl exec -it pod/backend-xyz -n smart-nav-prod -- bash

# Scale deployment
kubectl scale deployment backend --replicas=5 -n smart-nav-prod

# Update deployment image
kubectl set image deployment/backend \
  backend=<registry>.azurecr.io/smart-nav/backend:v1.1 \
  -n smart-nav-prod

# View resource usage
kubectl top pods --sort-by=cpu -n smart-nav-prod
```

---

*This runbook should be reviewed and updated quarterly. Last review: June 2026*
