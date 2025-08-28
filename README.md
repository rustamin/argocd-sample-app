# ArgoCD Sample Applications

This repository contains sample applications for demonstrating ArgoCD GitOps workflows with multiple applications.

## Applications

### 1. Nginx Demo App (`demo-app/`)
- **Technology**: Nginx web server
- **Purpose**: Static HTML demo page
- **Port**: 80
- **Replicas**: 3
- **Features**: Custom HTML content via ConfigMap

### 2. Flask Demo App (`flask-app/`)
- **Technology**: Python Flask
- **Purpose**: Dynamic web application
- **Port**: 5000 (exposed as 80 via service)
- **Replicas**: 2
- **Features**: Health check endpoint, Python application

## Directory Structure

```
argocd-sample-app/
├── demo-app/                 # Nginx application
│   ├── configmap.yaml       # HTML content configuration
│   ├── deployment.yaml      # Nginx deployment
│   └── service.yaml         # Service definition
├── flask-app/               # Flask application  
│   ├── configmap.yaml       # Python app code configuration
│   ├── deployment.yaml      # Flask deployment
│   └── service.yaml         # Service definition
├── argocd-apps/             # ArgoCD Application definitions
│   └── applications.yaml    # Both app configurations
├── namespace.yaml           # Target namespace
└── README.md               # This file
```

## Deployment with ArgoCD

### Prerequisites
- ArgoCD installed in your cluster
- Access to create applications in ArgoCD namespace

### Deploy Applications

1. **Create the namespace** (if not using auto-creation):
   ```bash
   kubectl apply -f namespace.yaml
   ```

2. **Deploy ArgoCD Applications**:
   ```bash
   kubectl apply -f argocd-apps/applications.yaml
   ```

3. **Access the ArgoCD UI** to monitor deployments:
   - Check application sync status
   - View resource health
   - Monitor deployment progress

### Application URLs
After deployment, access the applications through their services:
- **Nginx Demo**: `http://nginx-demo-service.demo-apps.svc.cluster.local`
- **Flask Demo**: `http://flask-app-service.demo-apps.svc.cluster.local`

### Testing Changes
Make changes to any of the YAML files and commit to trigger ArgoCD sync:
```bash
git add .
git commit -m "Update application configuration"
git push origin main
```

ArgoCD will automatically detect changes and sync the applications according to the configured sync policies.

## Features Demonstrated

- **Multi-application management**: Two different apps in one repo
- **Automated sync**: Applications sync automatically on git changes
- **Self-healing**: Applications restore to desired state if modified
- **Health monitoring**: Built-in health checks for applications
- **Resource management**: CPU/memory limits and requests
- **ConfigMap usage**: External configuration for both apps
