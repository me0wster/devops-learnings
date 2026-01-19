# Module 20: Kubernetes & Helm Expert

**Difficulty:** Expert

## Purpose

- Learn and demonstrate deployment with FQDN, DNS, and SSL
- Master Kubernetes concepts: Deployment, Networking, Storage, ConfigMap, Secrets
- Work with third-party Kubernetes platforms (EKS)
- Deploy complex applications using Helm

## Tasks

### Task 1: Create EKS Cluster with Terraform

Use the Terraform configuration from [Module 13](13-aws-hard.md) to create an EKS cluster.

```bash
cd terraform-eks
terraform init
terraform apply

# Configure kubectl
aws eks update-kubeconfig --name my-eks-cluster --region us-east-1
```

### Task 2: Deploy Jira Software Data Center

#### Prerequisites

```bash
# Add Atlassian Helm repository
helm repo add atlassian-data-center https://atlassian.github.io/data-center-helm-charts
helm repo update

# Create namespace
kubectl create namespace jira
```

#### Install Required Components

```bash
# Install ingress-nginx
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.type=LoadBalancer

# Install cert-manager for SSL
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

#### Create Persistent Storage

```yaml
# storage-class.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  fsType: ext4
---
# shared-home-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: jira-shared-home
  namespace: jira
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: efs-sc
  resources:
    requests:
      storage: 50Gi
```

#### Create Secrets

```bash
# Database credentials
kubectl create secret generic jira-db-creds \
  --namespace jira \
  --from-literal=username=jirauser \
  --from-literal=password=secretpassword

# License
kubectl create secret generic jira-license \
  --namespace jira \
  --from-literal=license-key="YOUR_LICENSE_KEY"
```

#### Custom Values File

```yaml
# jira-values.yaml
replicaCount: 2

image:
  repository: atlassian/jira-software
  tag: "9.12.0"

database:
  type: postgresql
  url: jdbc:postgresql://postgres-service:5432/jira
  credentials:
    secretName: jira-db-creds
    usernameSecretKey: username
    passwordSecretKey: password

volumes:
  localHome:
    persistentVolumeClaim:
      create: true
      storageClassName: ebs-sc
      resources:
        requests:
          storage: 10Gi

  sharedHome:
    persistentVolumeClaim:
      create: false
      claimName: jira-shared-home

ingress:
  create: true
  className: nginx
  nginx: true
  maxBodySize: 250m
  host: jira-dc.username.staff.adaptavist.com
  path: /
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  https: true
  tlsSecretName: jira-tls

jira:
  clustering:
    enabled: true

  resources:
    jvm:
      maxHeap: "2g"
      minHeap: "1g"
    container:
      requests:
        cpu: "2"
        memory: "4G"
      limits:
        cpu: "4"
        memory: "8G"

  additionalEnvironmentVariables:
    - name: ATL_PROXY_NAME
      value: jira-dc.username.staff.adaptavist.com
    - name: ATL_PROXY_PORT
      value: "443"
    - name: ATL_TOMCAT_SCHEME
      value: https
    - name: ATL_TOMCAT_SECURE
      value: "true"
```

#### Deploy Jira DC

```bash
# Install Jira DC
helm install jira atlassian-data-center/jira \
  --namespace jira \
  --values jira-values.yaml \
  --wait

# Monitor deployment
kubectl get pods -n jira -w

# Check logs
kubectl logs -n jira -l app.kubernetes.io/name=jira -f
```

### Task 3: Dissect the Helm Chart

#### Chart Structure Analysis

```bash
# Download chart for analysis
helm pull atlassian-data-center/jira --untar
cd jira
```

#### Key Components

| Component                  | File                            | Purpose             |
| -------------------------- | ------------------------------- | ------------------- |
| **Deployment/StatefulSet** | `templates/statefulset.yaml`    | Manages Jira pods   |
| **Service**                | `templates/service.yaml`        | Internal networking |
| **Ingress**                | `templates/ingress.yaml`        | External access     |
| **ConfigMap**              | `templates/configmap.yaml`      | Configuration data  |
| **PVC**                    | `templates/pvc.yaml`            | Persistent storage  |
| **ServiceAccount**         | `templates/serviceaccount.yaml` | Pod identity        |

#### StatefulSet Explanation

```yaml
# Key sections of statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: { { include "jira.fullname" . } }
spec:
  serviceName: { { include "jira.fullname" . } }
  replicas: { { .Values.replicaCount } }

  # Pod management for Data Center
  podManagementPolicy: OrderedReady

  volumeClaimTemplates:
    - metadata:
        name: local-home
      spec:
        # Each pod gets its own PVC
        accessModes: ["ReadWriteOnce"]
        storageClassName:
          {
            {
              .Values.volumes.localHome.persistentVolumeClaim.storageClassName,
            },
          }
        resources:
          requests:
            storage:
              {
                {
                  .Values.volumes.localHome.persistentVolumeClaim.resources.requests.storage,
                },
              }
```

#### Clustering Configuration

```yaml
# How clustering is configured
containers:
- name: jira
  env:
  {{- if .Values.jira.clustering.enabled }}
  - name: CLUSTERED
    value: "true"
  - name: JIRA_NODE_ID
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: EHCACHE_LISTENER_HOSTNAME
    valueFrom:
      fieldRef:
        fieldPath: status.podIP
  {{- end }}
```

### Verify Deployment

```bash
# Check all resources
kubectl get all -n jira

# Check persistent volumes
kubectl get pvc -n jira

# Check ingress
kubectl get ingress -n jira

# Test access
curl -I https://jira-dc.username.staff.adaptavist.com/

# Check clustering status
kubectl exec -n jira jira-0 -- curl -s localhost:8080/rest/api/2/cluster/nodes
```

## Success Criteria

- [ ] EKS cluster created with Terraform
- [ ] Jira Software Data Center deployed with Helm
- [ ] Data is persistent (survives pod restarts)
- [ ] Clustering is enabled and working
- [ ] Application accessible via HTTPS at custom domain
- [ ] Can explain all Helm chart components
