# Production ArgoCD GitOps Template

A production-ready Kubernetes GitOps starting template using Argo CD to manage application deployments through declarative Kubernetes manifests stored in GitHub.

## 🚀 Features Included

This repository includes the following Kubernetes production-readiness configurations:

| Component | Description |
|---|---|
| Namespace | Isolates application resources |
| ResourceQuota | Controls namespace resource consumption |
| LimitRange | Defines default CPU and memory limits |
| NetworkPolicy | Controls pod-to-pod network communication |
| ConfigMap | Manages application configuration |
| Secret Template | Provides a template for sensitive configuration |
| ServiceAccount | Provides application-level Kubernetes identity |
| RBAC | Controls role-based access permissions |
| Deployment | Manages application pods and replicas |
| Service | Exposes applications inside the cluster |
| Ingress | Manages external HTTP/HTTPS access |
| HPA | Automatically scales pods based on resource utilization |
| PodDisruptionBudget | Maintains application availability during disruptions |
| Argo CD Application | Enables GitOps-based continuous deployment |
| Prometheus ServiceMonitor | Configures application metrics scraping by Prometheus |

## 📁 Repository Structure

```text
project-app/
│
├── apps/
│   └── backend/
│       ├── namespace.yaml
│       ├── resourcequota.yaml
│       ├── limitrange.yaml
│       ├── networkpolicy.yaml
│       ├── configmap.yaml
│       ├── secret-template.yaml
│       ├── serviceaccount.yaml
│       ├── rbac.yaml
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       ├── hpa.yaml
│       ├── pdb.yaml
│       └── servicemonitor.yaml
│
├── argocd/
│   └── application.yaml
│
├── docs/
│   └── PRODUCTION_CHECKLIST.md
│
└── README.md
```

## 🛠️ Technologies Used

- Kubernetes
- AWS EKS
- Argo CD
- GitHub
- Prometheus
- YAML
- GitOps

## ⚙️ GitOps Workflow

1. Developer updates Kubernetes manifests in GitHub.
2. Changes are committed and pushed to the repository.
3. Argo CD monitors the configured Git repository.
4. Argo CD detects configuration changes.
5. Argo CD synchronizes the desired state with the Kubernetes cluster.
6. Kubernetes applies the updated configuration.
7. Application health and synchronization status are monitored through Argo CD.

## 🔄 Deployment Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Kubernetes YAML Manifests
    |
    v
Argo CD
    |
    v
AWS EKS Cluster
    |
    v
Kubernetes Application
    |
    v
Prometheus Monitoring
```

## 📋 Production Readiness

The template provides configurations for:

- Application availability
- Resource management
- Network security
- Access control
- Automatic scaling
- GitOps deployment
- Monitoring integration

Refer to [Production Checklist](docs/PRODUCTION_CHECKLIST.md) for deployment validation.

## 🎯 Project Objective

The objective of this project is to demonstrate how Kubernetes production configurations can be managed using GitOps principles and Argo CD.

It provides a reusable starting point for deploying and managing containerized applications on Kubernetes.

## 👨‍💻 Author

**Raheem Shaik**

GitHub: https://github.com/shaikr4873-alt

---

**Note:** This repository is a production-oriented starting template. Actual production readiness depends on environment-specific configuration, security validation, testing, monitoring, and operational procedures.
