# taskmate-cd-repo — GitOps / CD Manifests

> **Repo Split:** This repo holds Kubernetes manifests and ArgoCD configuration. It is the **single source of truth** for what runs in the cluster. The [taskmate-ci-repo](https://github.com/your-org/taskmate-ci-repo) builds and pushes images, then updates the image tag here.

---

## Architecture Overview

```
taskmate-ci-repo pushes new image tag
        │
        ▼
taskmate-cd-repo (this repo)
├── apps/taskmate/overlays/dev/kustomization.yaml   ← image tag updated
├── apps/taskmate/overlays/staging/kustomization.yaml
└── apps/taskmate/overlays/prod/kustomization.yaml
        │
        ▼
ArgoCD polls this repo every 3 min (or webhook)
        │
        ▼
Kubernetes cluster synced ✅
```

---

## Repository Structure

```
taskmate-cd-repo/
├── .gitignore
├── README.md
│
├── apps/
│   └── taskmate/
│       ├── base/                        # Shared K8s manifests
│       │   ├── kustomization.yaml
│       │   ├── namespace.yaml
│       │   ├── deployment.yaml          # Production-grade: probes, secCtx, PDB
│       │   ├── service.yaml
│       │   ├── ingress.yaml             # TLS via cert-manager
│       │   ├── configmap.yaml
│       │   ├── hpa.yaml                 # CPU/Memory autoscaling
│       │   ├── pdb.yaml                 # Min 1 pod available always
│       │   ├── serviceaccount.yaml      # Least-privilege SA
│       │   └── networkpolicy.yaml       # Restrict traffic
│       │
│       └── overlays/
│           ├── dev/kustomization.yaml   # 1 replica, debug on
│           ├── staging/kustomization.yaml
│           └── prod/kustomization.yaml  # 3+ replicas, HPA 20 max
│
├── argocd/
│   ├── apps/
│   │   ├── taskmate-dev.yaml            # Auto-sync enabled
│   │   ├── taskmate-staging.yaml        # Auto-sync enabled
│   │   └── taskmate-prod.yaml           # ⚠️ Manual sync only
│   ├── projects/
│   │   └── taskmate-project.yaml        # RBAC + resource whitelist
│   └── applicationsets/
│       └── taskmate-appset.yaml         # Generate apps from list
│
└── infrastructure/
    ├── cert-manager/                    # TLS certificates
    ├── ingress-nginx/                   # Ingress controller
    └── monitoring/                      # Prometheus/Grafana
```

---

## Quick Start — Bootstrap ArgoCD

### 1. Install ArgoCD
```bash
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 2. Connect CD repo to ArgoCD
```bash
argocd repo add https://github.com/your-org/taskmate-cd-repo.git \
  --ssh-private-key-path ~/.ssh/argocd_rsa
```

### 3. Create AppProject
```bash
kubectl apply -f argocd/projects/taskmate-project.yaml -n argocd
```

### 4. Create Applications
```bash
# Option A: Individual apps
kubectl apply -f argocd/apps/ -n argocd

# Option B: ApplicationSet (creates all envs at once)
kubectl apply -f argocd/applicationsets/taskmate-appset.yaml -n argocd
```

### 5. Sync dev/staging (automated)
ArgoCD will detect the CD repo and sync automatically every 3 minutes.

### 6. Sync prod (manual)
```bash
# Via CLI
argocd app sync taskmate-prod

# Or approve via ArgoCD UI
```

---

## Secrets Management

**Never commit raw secrets.** Use one of:

- **Sealed Secrets** (recommended for self-hosted):
  ```bash
  kubeseal --format yaml < secret.yaml > secret-sealed.yaml
  git add secret-sealed.yaml
  ```
- **External Secrets Operator** (for AWS/GCP/Vault integration)

---

## How Image Updates Flow

1. Jenkins CI builds `sothy/taskmate:<commit-sha>`
2. Jenkins runs: `kustomize edit set image taskmate=sothy/taskmate:<sha>`
3. Jenkins commits and pushes `overlays/<env>/kustomization.yaml`
4. ArgoCD detects drift and syncs the cluster
5. Kubernetes performs rolling update (zero downtime)
