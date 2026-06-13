# taskmate-ci-repo — CI Pipeline & Infrastructure

> **Repo Split:** This repo handles **CI** (build, test, push). The [taskmate-cd-repo](https://gitlab.com/devops8333701/taskmate-cd) handles **CD** (Kubernetes manifests + ArgoCD sync).

---

## Architecture Overview

```
Developer pushes code
        │
        ▼
┌──────────────────────┐
│   taskmate-ci-repo   │  ← YOU ARE HERE
│                      │
│  Jenkins Pipeline    │
│  1. Lint & Test      │
│  2. Build Docker img │
│  3. Push to DockerHub│
│  4. Update CD repo   │  ── git push → image tag ──►  taskmate-cd-repo
└──────────────────────┘                                       │
                                                               ▼
                                                    ┌──────────────────┐
                                                    │     ArgoCD       │
                                                    │  Detects change  │
                                                    │  Syncs cluster   │
                                                    └──────────────────┘
```

---

## Repository Structure

```
taskmate-ci-repo/
├── Jenkinsfile                          # Main CI pipeline
├── ansible.cfg                          # Ansible configuration
├── .yamllint                            # YAML linting rules
├── .gitignore
│
├── ansible/
│   ├── requirements.yml                 # Galaxy collections
│   ├── inventory/
│   │   ├── dev/hosts.yml
│   │   ├── staging/hosts.yml
│   │   └── prod/hosts.yml
│   ├── group_vars/
│   │   └── all/
│   │       ├── main.yml                 # Shared variables
│   │       └── vault.yml                # 🔒 Encrypted secrets
│   └── roles/
│       ├── common/                      # Base OS setup
│       ├── docker/                      # Docker CE install
│       ├── k8s-setup/                   # kubeadm/kubectl/kubelet
│       └── jenkins-setup/               # Jenkins controller
│
├── ansible/playbooks/
│   ├── site.yml                         # Master playbook
│   ├── docker-build.yml                 # Build & push image
│   └── notify.yml                       # Telegram notifications
│
└── docs/
    └── runbook.md
```

---

## Quick Start

### 1. Install dependencies

```bash
pip install ansible ansible-lint
ansible-galaxy collection install -r ansible/requirements.yml
```

### 2. Encrypt secrets with Vault

```bash
ansible-vault encrypt ansible/group_vars/all/vault.yml
```

### 3. Run infrastructure provisioning

```bash
# Provision all servers
ansible-playbook ansible/playbooks/site.yml \
  -i ansible/inventory/prod/hosts.yml \
  --ask-vault-pass

# Only Docker role
ansible-playbook ansible/playbooks/site.yml \
  -i ansible/inventory/prod/hosts.yml \
  --tags docker
```

### 4. Jenkins Pipeline

Configure these credentials in Jenkins:
| ID | Type | Description |
|----|------|-------------|
| `docker-hub-credentials` | Username/Password | DockerHub login |
| `github-ssh-key` | SSH Key | Access to CD repo |
| `ansible-ssh-key` | SSH Key | Server access |
| `telegram-bot-token` | Secret text | Bot token |
| `telegram-chat-id` | Secret text | Chat ID |

---

## Branch Strategy

| Branch       | Triggers        | Deploys To |
| ------------ | --------------- | ---------- |
| `feature/*`  | PR only         | —          |
| `develop`    | Auto            | dev        |
| `main`       | Auto            | staging    |
| `main` + tag | Manual approval | prod       |
