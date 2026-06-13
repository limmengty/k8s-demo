# Kubernetes Command Line Guide & Deployment Runbook

This document contains a summary of the most common and best-practice Kubernetes (`kubectl`) commands, as well as the specific commands used to deploy and configure the infrastructure for the Taskmate project (NGINX Ingress and ArgoCD).

## 1. Taskmate Specific Deployment Commands

These are the commands used to set up the infrastructure on your Google Kubernetes Engine (GKE) cluster. run these in the **Google Cloud Shell**.

### Authenticate with GKE Cluster

Connect your Cloud Shell to your cluster before running any other commands:

```bash
gcloud container clusters get-credentials taskmate-cluster --zone <your-cluster-zone>
```

### Install NGINX Ingress Controller

This installs the true Kubernetes NGINX Ingress Controller to route traffic from your domains to your pods.

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

**Check Load Balancer IP:**
Wait for the `EXTERNAL-IP` to be assigned. This is the IP you put in Cloudflare.

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

### Install ArgoCD

ArgoCD is our GitOps engine that automatically synchronizes our Kubernetes manifests from the `taskmate-cd` repository.

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Configure ArgoCD (Insecure Mode & Ingress)

To avoid HTTPS conflicts with our NGINX Ingress Controller, we configure ArgoCD to run insecurely internally, and let NGINX handle the SSL termination.

**Disable internal HTTPS for ArgoCD:**

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cmd-params-cm
  namespace: argocd
data:
  server.insecure: "true"
EOF
```

**Restart the ArgoCD server to apply changes:**

```bash
kubectl rollout restart deployment argocd-server -n argocd
```

**Expose ArgoCD via Ingress to `agocd-taskmate.limmengty.icu`:**

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server-ingress
  namespace: argocd
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
spec:
  ingressClassName: nginx
  rules:
    - host: agocd-taskmate.limmengty.icu
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  name: http
EOF
```

### Get Initial ArgoCD Admin Password

Execute this to retrieve the auto-generated default password for the `admin` user:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

---

## 2. Common Kubernetes Commands & Best Practices

### Applying & Installing Manifests

- **`kubectl apply -f filename.yaml`**
  - **What it does:** The most common command in Kubernetes. It tells the cluster to create or update resources based on the YAML file you provided. It is declarative (meaning "make the cluster look like this file").
  - **Best Practice:** Always use `apply` instead of `create`. If you use `create`, and the resource already exists, it will throw an error. `apply` gracefully updates existing resources without errors.
- **`kubectl apply --server-side -f filename.yaml`**
  - **What it does:** Similar to the above, but offloads the processing to the Kubernetes server instead of your local machine.
  - **When to use it:** Use this when installing massive applications with huge files (like ArgoCD or Custom Resource Definitions) to prevent "metadata too long" or out-of-memory errors on your local terminal.

### Managing Namespaces

- **`kubectl create namespace <name>`**
  - **What it does:** Creates an isolated environment (like a folder) inside your cluster.
  - **Best Practice:** Never put everything in the `default` namespace. Always group applications logically (e.g., `taskmate`, `argocd`, `ingress-nginx`).
- **`-n <name>` or `--namespace <name>`**
  - **What it does:** Appending this to the end of _any_ `kubectl` command forces the command to only act inside that specific namespace. If you forget it, Kubernetes looks in `default`.

### Restarting & Updating Pods

- **`kubectl rollout restart deployment <deployment-name>`**
  - **What it does:** Safely restarts all the pods in a deployment one-by-one with zero downtime.
  - **Best Practice:** Use this when you update a `ConfigMap` or a `Secret`. Pods don't automatically read new configurations if they are already running, so a rolling restart forces them to spin up fresh and securely grab the new data.

### Viewing & Diagnosing Resources

- **`kubectl get svc` (or pods, ingress, etc.)**
  - **What it does:** Lists the resources in the current namespace.
  - **Common Flags:**
    - `-A` or `--all-namespaces`: Shows resources across the entire cluster.
    - `-o wide`: Shows extra details (like the internal IP of a pod or the Node it's running on).
- **`kubectl describe <resource> <name>`**
  - **What it does:** Prints a detailed history and event log of a specific resource.
  - **Best Practice:** This is your #1 debugging tool. If a pod says `CrashLoopBackOff` or `Pending`, running `kubectl describe pod <name>` will tell you exactly why it crashed at the bottom of the output.

### Extracting Secrets & Information

- **`kubectl get secret <secret-name> -n <namespace> -o jsonpath="{.data.<key>}" | base64 -d`**
  - **What it does:** Safely extracts a specific value from a Kubernetes Secret.
  - **Why it's used:** Kubernetes stores secrets in Base64 encoding. `jsonpath="{.data.password}"` grabs just the password field, and `| base64 -d` decodes it into readable text. This is much safer than printing the whole file to your screen.

### Passing YAML straight into Kubectl (The "cat <<EOF" trick)

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
...
EOF
```

- **What it does:** Allows you to paste a YAML block directly into the terminal without having to create, edit, and save a file (like `nano config.yaml`) first. This is a massive time saver for quick configurations or applying snippets from internet tutorials.
