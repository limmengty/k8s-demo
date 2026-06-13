# k8s-demo — Kubernetes Automation Deployment

> Production-grade Kubernetes deployment pipeline with CI/CD automation using Jenkins, Ansible, Kustomize, and ArgoCD.

---

## Architecture Overview

```
Developer pushes code
        │
        ▼
┌──────────────────────┐       ┌──────────────────────┐
│    taskmate-ci/      │       │    taskmate-cd/        │
│                      │       │                       │
│  Jenkins Pipeline    │  git  │  Kustomize overlays    │
│  • Lint & Test       │ push  │  • dev                │
│  • Build Docker img   │──────►│  • staging            │
│  • Push to DockerHub │       │  • prod               │
│  • Update CD repo    │       │                       │
└──────────────────────┘       └───────────┬───────────┘
                                            │
                                            ▼
                                 ┌──────────────────────┐
                                 │      ArgoCD          │
                                 │  Detects changes     │
                                 │  Syncs cluster       │
                                 └──────────────────────┘
```

---

## Repository Structure

```
k8s-demo/
├── README.md
├── .gitignore
│
├── taskmate-ci/                    # CI Pipeline & Infrastructure
│   ├── Jenkinsfile                 # Main CI pipeline
│   ├── ansible.cfg                  # Ansible configuration
│   ├── .yamllint                   # YAML linting rules
│   ├── .gitignore
│   │
│   ├── ansible/
│   │   ├── requirements.yml         # Galaxy collections
│   │   ├── inventory/
│   │   │   └── prod/hosts.yml
│   │   ├── group_vars/
│   │   │   └── all/
│   │   │       ├── main.yml         # Shared variables
│   │   │       └── vault.yml        # Encrypted secrets
│   │   ├── playbooks/
│   │   │   ├── site.yml             # Master playbook
│   │   │   ├── docker-build.yml     # Build & push image
│   │   │   └── notify.yml           # Telegram notifications
│   │   └── roles/
│   │       ├── common/             # Base OS setup
│   │       ├── docker/             # Docker CE install
│   │       └── jenkins-setup/      # Jenkins controller
│   │
│   └── README.md
│
├── taskmate-cd/                    # GitOps / CD Manifests
│   ├── .gitignore
│   │
│   ├── apps/
│   │   └── taskmate/
│   │       ├── base/               # Shared K8s manifests
│   │       │   ├── kustomization.yaml
│   │       │   ├── namespace.yaml
│   │       │   ├── deployment.yaml
│   │       │   ├── service.yaml
│   │       │   ├── ingress.yaml
│   │       │   ├── configmap.yaml
│   │       │   ├── hpa.yaml
│   │       │   ├── pdb.yaml
│   │       │   ├── serviceaccount.yaml
│   │       │   ├── networkpolicy.yaml
│   │       │   ├── postgres-deployment.yaml
│   │       │   └── postgres-service.yaml
│   │       └── overlays/
│   │           ├── dev/kustomization.yaml
│   │           ├── staging/kustomization.yaml
│   │           └── prod/kustomization.yaml
│   │
│   ├── argocd/
│   │   ├── apps/
│   │   │   ├── taskmate-dev.yaml
│   │   │   ├── taskmate-staging.yaml
│   │   │   └── taskmate-prod.yaml
│   │   ├── projects/
│   │   │   └── taskmate-project.yaml
│   │   └── applicationsets/
│   │       └── taskmate-appset.yaml
│   │
│   ├── cluster-issuer.yaml
│   └── README.md
│
└── commandline.md
```

---

## Components

### taskmate-ci — CI Pipeline

| Component | Technology | Purpose |
|-----------|------------|---------|
| Build | Jenkins | Orchestrates CI pipeline |
| Provisioning | Ansible | Server setup & configuration |
| Container Build | Docker | Build and push images |
| Registry | DockerHub | Image storage |
| Notifications | Telegram Bot | Build status alerts |

### taskmate-cd — CD / GitOps

| Component | Technology | Purpose |
|-----------|------------|---------|
| Manifests | Kustomize | Environment-specific overlays |
| GitOps | ArgoCD | Automated cluster sync |
| TLS | cert-manager | Certificate management |
| Ingress | ingress-nginx | External access |
| Autoscaling | HPA | Horizontal pod autoscaling |

---

## Environments

| Environment | Replicas | Autoscaling | Sync | Image Tag |
|-------------|----------|-------------|------|-----------|
| dev | 1 | Off | Auto | `dev-latest` |
| staging | 2 | 2-5 pods | Auto | `staging-<sha>` |
| prod | 3 | 5-20 pods | Manual | `<sha>` |

---

## Quick Start

### Prerequisites

- Kubernetes cluster (1.24+)
- kubectl configured
- Docker / Podman
- Ansible 2.15+
- Jenkins (for CI)

### 1. Setup CI Infrastructure

```bash
cd taskmate-ci
ansible-galaxy collection install -r ansible/requirements.yml
ansible-playbook ansible/playbooks/site.yml \
  -i ansible/inventory/prod/hosts.yml \
  --ask-vault-pass
```

### 2. Setup ArgoCD

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Apply CD manifests
kubectl apply -f taskmate-cd/argocd/projects/ -n argocd
kubectl apply -f taskmate-cd/argocd/apps/ -n argocd
```

### 3. Configure Image Repository

```bash
# Set image in overlay
cd taskmate-cd/apps/taskmate/overlays/dev
kustomize edit set image taskmate=<your-dockerhub>/taskmate:<tag>
```

---

## Branch Strategy

| Branch | Trigger | Deploys To |
|--------|---------|------------|
| `feature/*` | PR only | — |
| `develop` | Auto | dev |
| `main` | Auto | staging |
| `main` + tag | Manual | prod |

---

## Secrets Management

**Never commit raw secrets.** Use one of:

- **Sealed Secrets** — for self-hosted clusters
  ```bash
  kubeseal --format yaml < secret.yaml > secret-sealed.yaml
  ```
- **External Secrets Operator** — for AWS/GCP/Vault integration
- **Ansible Vault** — for CI secrets in `taskmate-ci/ansible/group_vars/all/vault.yml`

---

## How Image Updates Flow

1. Developer pushes code → Jenkins CI triggers
2. Jenkins builds `sothy/taskmate:<commit-sha>`
3. Jenkins runs `kustomize edit set image` on target overlay
4. Jenkins commits and pushes to `taskmate-cd` repo
5. ArgoCD detects drift (polls every 3 min or via webhook)
6. ArgoCD syncs manifests to Kubernetes cluster
7. Kubernetes performs rolling update (zero downtime)

---

## License

MIT