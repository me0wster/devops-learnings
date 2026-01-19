# Module 18: Kubernetes with Kustomize

**Difficulty:** Medium

## Purpose

- Learn and demonstrate the ability to deploy an application with kubectl
- Learn and demonstrate the ability to deploy an application with Kustomize
- Understand Kubernetes concepts: Deployment, Services, Ingress

**This task must be demonstrated with kubectl and CLI only**

## Tasks

### Tasks 1-3: Deploy Application

Complete Tasks 1-3 from [Module 16: Kubernetes Deployments](16-kubernetes-medium.md).

### Task 4: Package Deployment into Kustomize

#### Create Kustomize Structure

```
game-2048/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── replica-patch.yaml
    └── prod/
        ├── kustomization.yaml
        ├── replica-patch.yaml
        └── ingress-patch.yaml
```

#### Base Configuration

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
  - ingress.yaml

commonLabels:
  app: game-2048

commonAnnotations:
  managed-by: kustomize
```

```yaml
# base/deployment.yaml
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
          image: alexwhen/docker-2048
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "200m"
```

```yaml
# base/service.yaml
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
  type: ClusterIP
```

```yaml
# base/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: game-2048-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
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

### Task 5: Demonstrate Environment Overlays

#### Dev Overlay

```yaml
# overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namePrefix: dev-
nameSuffix: ""

commonLabels:
  environment: dev

patches:
  - path: replica-patch.yaml

images:
  - name: alexwhen/docker-2048
    newTag: latest
```

```yaml
# overlays/dev/replica-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: game-2048
spec:
  replicas: 1
```

#### Prod Overlay

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namePrefix: prod-

commonLabels:
  environment: prod

patches:
  - path: replica-patch.yaml
  - path: ingress-patch.yaml

images:
  - name: alexwhen/docker-2048
    newTag: stable
```

```yaml
# overlays/prod/replica-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: game-2048
spec:
  replicas: 5
  template:
    spec:
      containers:
        - name: game-2048
          resources:
            requests:
              memory: "128Mi"
              cpu: "200m"
            limits:
              memory: "256Mi"
              cpu: "500m"
```

```yaml
# overlays/prod/ingress-patch.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: game-2048-ingress
  annotations:
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789012:certificate/abc123
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
spec:
  rules:
    - host: 2048.username.staff.adaptavist.com
```

### Task 6: Deploy with Kustomize

```bash
# Preview dev configuration
kubectl kustomize overlays/dev

# Deploy to dev
kubectl apply -k overlays/dev

# Preview prod configuration
kubectl kustomize overlays/prod

# Deploy to prod
kubectl apply -k overlays/prod

# Verify deployments
kubectl get all -l environment=dev
kubectl get all -l environment=prod
```

### Demonstrate Conditional Configuration

Kustomize uses patches and overlays rather than if/else. Here's how to achieve similar functionality:

#### Strategic Merge Patch

```yaml
# overlays/prod/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: game-2048-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: prod-game-2048
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 80
```

```yaml
# overlays/prod/kustomization.yaml (updated)
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base
  - hpa.yaml # Only added in prod

# ... rest of config
```

### Scale Application

```bash
# Update replica count in overlay
# Edit overlays/dev/replica-patch.yaml

# Apply changes
kubectl apply -k overlays/dev

# Verify
kubectl get deployment -l environment=dev
```

## Kustomize vs Helm

| Feature            | Kustomize    | Helm                 |
| ------------------ | ------------ | -------------------- |
| Templating         | No (patches) | Yes (Go templates)   |
| Learning Curve     | Lower        | Higher               |
| Built into kubectl | Yes          | No (separate tool)   |
| Package Management | No           | Yes                  |
| Rollback           | Manual       | Built-in             |
| Conditionals       | Via overlays | if/else in templates |

## Success Criteria

- [ ] Application deployed using kubectl (Tasks 1-3)
- [ ] Kustomize base configuration created
- [ ] Dev and Prod overlays created
- [ ] Environment-specific configurations demonstrated
- [ ] Application scaled using Kustomize overlay updates
