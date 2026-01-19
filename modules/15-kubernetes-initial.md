# Module 15: Kubernetes Initial

**Difficulty:** Beginner

## Purpose

- To learn how to create a Kubernetes cluster manually using different methods
- To understand the differences between the 3 methods

## Methods Overview

| Method   | Use Case               | Resources Needed |
| -------- | ---------------------- | ---------------- |
| minikube | Local development      | Single machine   |
| k3s      | Lightweight production | Multiple EC2s    |
| kind/k3d | CI/CD, Testing         | Docker           |

## Method 1: minikube

### Installation

```bash
# macOS
brew install minikube

# Linux
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Create Cluster

```bash
# Start minikube
minikube start

# Start with specific resources
minikube start --cpus=4 --memory=8192 --driver=docker

# Verify cluster
kubectl get nodes
minikube status
```

## Method 2: k3s

### Task: Create Multi-Node Cluster

Create 3x EC2 instances (t3.medium or current generation).

```bash
# On Master Node
curl -sfL https://get.k3s.io | sh -

# Get the node token
sudo cat /var/lib/rancher/k3s/server/node-token

# Get the master IP
hostname -I | awk '{print $1}'
```

```bash
# On Worker Nodes (run on each)
curl -sfL https://get.k3s.io | K3S_URL=https://<MASTER_IP>:6443 K3S_TOKEN=<NODE_TOKEN> sh -
```

### Verify Cluster

```bash
# On master node
sudo kubectl get nodes

# Expected output:
# NAME      STATUS   ROLES                  AGE   VERSION
# master    Ready    control-plane,master   5m    v1.28.x
# worker1   Ready    <none>                 3m    v1.28.x
# worker2   Ready    <none>                 3m    v1.28.x
```

## Method 3: kind (Kubernetes in Docker)

### Installation

```bash
# macOS
brew install kind

# Linux
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Create Cluster

```bash
# Simple cluster
kind create cluster

# Multi-node cluster
cat <<EOF | kind create cluster --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF

# Verify
kubectl get nodes
```

## Method 3b: k3d (k3s in Docker)

### Installation

```bash
# macOS
brew install k3d

# Linux
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

### Create Cluster

```bash
# Simple cluster
k3d cluster create mycluster

# Multi-node cluster with load balancer
k3d cluster create mycluster \
  --servers 1 \
  --agents 3 \
  --port "8080:80@loadbalancer"

# Verify
kubectl get nodes
```

## Comparison

### Pros and Cons

| Aspect         | minikube | k3s    | kind    | k3d   |
| -------------- | -------- | ------ | ------- | ----- |
| **Setup**      | Easy     | Medium | Easy    | Easy  |
| **Resources**  | Medium   | Low    | Low     | Low   |
| **Production** | No       | Yes    | No      | No    |
| **Multi-node** | Limited  | Yes    | Yes     | Yes   |
| **Speed**      | Slow     | Fast   | Fast    | Fast  |
| **Networking** | Simple   | Full   | Limited | Full  |
| **Storage**    | Basic    | Full   | Basic   | Basic |

### Detailed Comparison

#### minikube

**Pros:**

- Easy to install and use
- Built-in addons (dashboard, ingress, etc.)
- Multiple driver support (docker, virtualbox, etc.)

**Cons:**

- Resource heavy
- Single node by default
- Not suitable for production testing

#### k3s

**Pros:**

- Lightweight (~100MB binary)
- Production ready
- Full Kubernetes API compatibility
- Built-in load balancer (Traefik)

**Cons:**

- Requires real VMs/servers for multi-node
- Some components replaced (etcd → SQLite by default)

#### kind

**Pros:**

- Perfect for CI/CD pipelines
- Multi-node clusters easily
- Uses containerd
- Fast startup

**Cons:**

- Not for production
- Limited networking options
- No built-in ingress

#### k3d

**Pros:**

- Combines benefits of k3s and kind
- Very fast startup
- Built-in load balancer
- Easy multi-node setup

**Cons:**

- Requires Docker
- Not for production
- Less mature than kind

## Success Criteria

- [ ] minikube cluster created and running
- [ ] k3s cluster created with 1 master + 2 workers
- [ ] kind or k3d cluster created with multiple nodes
- [ ] Can explain differences, pros, and cons of each method
- [ ] kubectl configured and working with each cluster
