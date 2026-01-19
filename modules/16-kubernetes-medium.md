# Module 16: Kubernetes Deployments

**Difficulty:** Medium

## Purpose

- Learn and demonstrate the ability to deploy an application with kubectl
- Learn and demonstrate deployment with FQDN, DNS, and SSL
- Understand Kubernetes concepts: Deployment, Services, Ingress

**This task must be demonstrated with kubectl and CLI only**

## Tasks

### Task 1: Create a Deployment

Deploy the 2048 game application to an EKS cluster.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: game-2048
  namespace: default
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

```bash
# Apply the deployment
kubectl apply -f deployment.yaml

# Verify deployment
kubectl get deployments
kubectl get pods
```

### Task 2: Create a Service

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: game-2048-service
  namespace: default
spec:
  selector:
    app: game-2048
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
  type: ClusterIP
```

```bash
# Apply the service
kubectl apply -f service.yaml

# Verify service
kubectl get services
kubectl describe service game-2048-service
```

### Task 3: Create an Ingress

First, ensure you have an Ingress Controller installed (e.g., AWS ALB Ingress Controller).

```bash
# Install AWS Load Balancer Controller (if not already installed)
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=<cluster-name> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: game-2048-ingress
  namespace: default
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789012:certificate/abc123
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
spec:
  rules:
    - host: 2048.username.staff.adaptavist.com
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
# Apply the ingress
kubectl apply -f ingress.yaml

# Verify ingress
kubectl get ingress
kubectl describe ingress game-2048-ingress
```

### Task 4: Configure DNS

After the ALB is created, get its DNS name:

```bash
kubectl get ingress game-2048-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Create a CNAME record in your DNS provider:

- **Name:** `2048.username.staff.adaptavist.com`
- **Type:** CNAME
- **Value:** `<ALB-DNS-name>`

### Task 5: Verify Access

```bash
# Test HTTP (should redirect to HTTPS)
curl -I http://2048.username.staff.adaptavist.com/

# Test HTTPS
curl -I https://2048.username.staff.adaptavist.com/

# Or open in browser
open https://2048.username.staff.adaptavist.com/
```

### Task 6: Scale the Application

Scale the application up by one count:

```bash
# Scale using kubectl
kubectl scale deployment game-2048 --replicas=3

# Verify scaling
kubectl get pods -w

# Alternative: Edit the deployment
kubectl edit deployment game-2048
# Change replicas: 2 to replicas: 3
```

## Complete Deployment Script

```bash
#!/bin/bash
# deploy.sh

# Apply all resources
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml

# Wait for deployment
kubectl rollout status deployment/game-2048

# Get ingress URL
echo "Waiting for ALB to be provisioned..."
sleep 60
kubectl get ingress game-2048-ingress

echo "Application deployed successfully!"
```

## Troubleshooting

```bash
# Check pod logs
kubectl logs -l app=game-2048

# Check pod events
kubectl describe pod -l app=game-2048

# Check ingress events
kubectl describe ingress game-2048-ingress

# Check ALB Controller logs
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
```

## Success Criteria

- [ ] Deployment created with 2048 game image
- [ ] Service created and routing to pods
- [ ] Ingress created and accessible from outside cluster
- [ ] Application accessible via HTTPS at custom domain
- [ ] Successfully scaled application using kubectl
