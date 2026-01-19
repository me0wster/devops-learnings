# Module 21: GitOps with ArgoCD

**Difficulty:** Hard

## Purpose

- Introduce the concept of GitOps
- Understand Push vs Pull deployment models
- Learn to create and configure ArgoCD

## Resources

- [Push vs Pull in GitOps](https://thenewstack.io/push-vs-pull-in-gitops-is-there-really-a-difference/)
- [Awesome GitOps](https://github.com/weaveworks/awesome-gitops)
- [GitOps Resources](https://github.com/microtica/gitops-resources)

## GitOps Concepts

### Push vs Pull

```
PUSH Model (Traditional CI/CD)
┌─────────┐    ┌─────────┐    ┌─────────┐
│   Git   │───▶│   CI    │───▶│   K8s   │
│  Repo   │    │ Server  │    │ Cluster │
└─────────┘    └─────────┘    └─────────┘
               CI pushes to cluster

PULL Model (GitOps)
┌─────────┐    ┌─────────┐    ┌─────────┐
│   Git   │◀───│  ArgoCD │───▶│   K8s   │
│  Repo   │    │  (Pull) │    │ Cluster │
└─────────┘    └─────────┘    └─────────┘
               ArgoCD pulls from Git
```

### GitOps Principles

1. **Declarative** - System state is described declaratively
2. **Versioned** - Desired state is stored in Git
3. **Automated** - Changes are automatically applied
4. **Auditable** - Git provides full audit trail

## Tasks

### Task 1: Prepare Git Repository

Create a Git repository with Kubernetes manifests:

```
gitops-demo/
├── apps/
│   └── game-2048/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
└── README.md
```

```yaml
# apps/game-2048/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: game-2048
spec:
  replicas: 2
  selector:
    matchLabels:
      app: game-2048
  template:
    metadata:
      labels:
        app: game-2048
    spec:
      containers:
        - name: game-2048
          image: alexwhen/docker-2048:latest
          ports:
            - containerPort: 80
```

```yaml
# apps/game-2048/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: game-2048-service
spec:
  selector:
    app: game-2048
  ports:
    - port: 80
      targetPort: 80
```

```yaml
# apps/game-2048/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: game-2048-ingress
spec:
  rules:
    - host: 2048.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: game-2048-service
                port:
                  number: 80
```

```bash
# Initialize and push to Git
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/gitops-demo.git
git push -u origin main
```

### Task 2: Create Kubernetes Cluster

```bash
# Create cluster with kind
kind create cluster --name argocd-demo

# Or use existing EKS cluster
aws eks update-kubeconfig --name my-cluster
```

### Task 3: Install ArgoCD

```bash
# Create namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s

# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Port forward to access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Access ArgoCD at https://localhost:8080 (username: admin)

### Task 4: Configure ArgoCD

#### Install ArgoCD CLI

```bash
# macOS
brew install argocd

# Linux
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/
```

#### Login and Configure

```bash
# Login to ArgoCD
argocd login localhost:8080

# Add Git repository
argocd repo add https://github.com/username/gitops-demo.git

# For private repos
argocd repo add https://github.com/username/gitops-demo.git \
  --username git \
  --password $GITHUB_TOKEN
```

#### Create Application

```yaml
# argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: game-2048
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/username/gitops-demo.git
    targetRevision: HEAD
    path: apps/game-2048
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```bash
# Apply application
kubectl apply -f argocd-application.yaml

# Or use CLI
argocd app create game-2048 \
  --repo https://github.com/username/gitops-demo.git \
  --path apps/game-2048 \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated
```

### Task 5: Demonstrate GitOps Workflow

```bash
# Check application status
argocd app get game-2048

# Make a change in Git
# Edit apps/game-2048/deployment.yaml - change replicas to 3

git add .
git commit -m "Scale to 3 replicas"
git push

# Watch ArgoCD sync
argocd app get game-2048 --refresh
kubectl get pods -w
```

## Extra Option: Multi-Environment Setup

### Create Second Cluster

```bash
kind create cluster --name production
```

### Repository Structure for Multi-Env

```
gitops-demo/
├── apps/
│   └── game-2048/
│       └── base/
│           ├── deployment.yaml
│           ├── service.yaml
│           └── kustomization.yaml
├── environments/
│   ├── dev/
│   │   └── kustomization.yaml
│   └── prod/
│       └── kustomization.yaml
└── argocd/
    ├── dev-app.yaml
    └── prod-app.yaml
```

### Environment Kustomizations

```yaml
# environments/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../apps/game-2048/base
namePrefix: dev-
patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 1
    target:
      kind: Deployment
```

```yaml
# environments/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../apps/game-2048/base
namePrefix: prod-
patches:
  - patch: |-
      - op: replace
        path: /spec/replicas
        value: 5
    target:
      kind: Deployment
```

### ArgoCD Applications for Each Environment

```yaml
# argocd/dev-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: game-2048-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/username/gitops-demo.git
    targetRevision: HEAD
    path: environments/dev
  destination:
    server: https://dev-cluster-api-server
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```bash
# Add clusters to ArgoCD
argocd cluster add kind-development
argocd cluster add kind-production

# Apply both applications
kubectl apply -f argocd/dev-app.yaml
kubectl apply -f argocd/prod-app.yaml
```

## Success Criteria

- [ ] Git repository with Kubernetes manifests created
- [ ] Kubernetes cluster created
- [ ] ArgoCD installed and accessible
- [ ] ArgoCD configured to watch Git repository
- [ ] Changes in Git automatically applied to cluster
- [ ] (Extra) Multi-environment setup with dev and prod clusters
