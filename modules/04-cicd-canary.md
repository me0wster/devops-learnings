# Module 04: CI/CD with Canary Deployment Pattern

**Difficulty:** Expert

## Purpose

- Not to learn how to write the app with the technology
- To learn the different deployment patterns:
  - **Rolling** - Gradually replace instances
  - **Blue/Green** - Two identical environments, switch traffic
  - **Canary** - Route small percentage of traffic to new version
  - **A/B** - Route traffic based on specific criteria

## Resources

- [Deployment Strategies Explained](https://harness.io/blog/continuous-verification/blue-green-canary-deployment-strategies/)

## Tasks

### Task 1: Create Containerized Web App

Create a web application (containerized) with any technology that returns:

1. The hostname where the application is running on
2. The version of the Docker image the application is running on

```javascript
// Example Node.js app
const express = require("express");
const os = require("os");
const app = express();

const VERSION = process.env.APP_VERSION || "1.0.0";

app.get("/", (req, res) => {
  res.json({
    hostname: os.hostname(),
    version: VERSION,
  });
});

app.listen(3000);
```

```dockerfile
# Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
ENV APP_VERSION=1.0.0
EXPOSE 3000
CMD ["node", "app.js"]
```

### Task 2: Create Multiple Versions

Create 2 versions of the app:

- Version 1.0.0
- Version 1.0.1

```bash
# Build version 1.0.0
docker build -t myapp:1.0.0 --build-arg APP_VERSION=1.0.0 .

# Build version 1.0.1
docker build -t myapp:1.0.1 --build-arg APP_VERSION=1.0.1 .
```

### Task 3: Demonstrate Canary Deployment

Show the following deployment steps:

```
┌─────────────────────────────────────────────────────────────┐
│                    Canary Deployment Steps                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Step 1: 100% traffic to v1.0.0                             │
│  ┌──────────────────────────────────────────┐               │
│  │ v1.0.0  v1.0.0  v1.0.0  v1.0.0  v1.0.0  │               │
│  └──────────────────────────────────────────┘               │
│                                                              │
│  Step 2: Deploy canary (10% traffic to v1.0.1)              │
│  ┌──────────────────────────────────────────┐               │
│  │ v1.0.0  v1.0.0  v1.0.0  v1.0.0  │v1.0.1│               │
│  └──────────────────────────────────────────┘               │
│                                                              │
│  Step 3: Increase canary (50% traffic to v1.0.1)            │
│  ┌──────────────────────────────────────────┐               │
│  │ v1.0.0  v1.0.0  │v1.0.1  v1.0.1  v1.0.1│               │
│  └──────────────────────────────────────────┘               │
│                                                              │
│  Step 4: Full rollout (100% traffic to v1.0.1)              │
│  ┌──────────────────────────────────────────┐               │
│  │ v1.0.1  v1.0.1  v1.0.1  v1.0.1  v1.0.1  │               │
│  └──────────────────────────────────────────┘               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Example Kubernetes Canary Configuration

```yaml
# deployment-stable.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: myapp
      version: stable
  template:
    metadata:
      labels:
        app: myapp
        version: stable
    spec:
      containers:
        - name: myapp
          image: myapp:1.0.0
---
# deployment-canary.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
      version: canary
  template:
    metadata:
      labels:
        app: myapp
        version: canary
    spec:
      containers:
        - name: myapp
          image: myapp:1.0.1
---
# service.yaml (routes to both)
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp # Selects both stable and canary
  ports:
    - port: 80
      targetPort: 3000
```

## Success Criteria

- [ ] Web app returns hostname and version
- [ ] Two versions of the app are created (1.0.0 and 1.0.1)
- [ ] Canary deployment demonstrated with gradual traffic shift
- [ ] Understand differences between Rolling, Blue/Green, Canary, and A/B deployments
