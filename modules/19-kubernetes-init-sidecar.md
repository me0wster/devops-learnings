# Module 19: Kubernetes Init & Sidecar Containers

**Difficulty:** Hard

## Purpose

- Learn different multiple container patterns
  - Init containers
  - Sidecar containers

## Container Patterns Overview

```
┌──────────────────────────────────────────────────────────────┐
│                          Pod                                 │
│  ┌─────────────┐                                             │
│  │    Init     │ ──▶ Runs first, must complete successfully  │
│  │  Container  │                                             │
│  └─────────────┘                                             │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐    ┌─────────────┐                          │
│  │    Main     │    │   Sidecar   │ ◀── Runs alongside main  │
│  │  Container  │◀──▶│  Container  │                          │
│  └─────────────┘    └─────────────┘                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## Tasks

### Task 1: Create Kubernetes Cluster

Use any method from [Module 15](15-kubernetes-initial.md) to create a cluster.

```bash
# Example with kind
kind create cluster --name init-sidecar-demo
```

## Task 2: Init Container Pattern

### Scenario: Launch Jira with Seeded Data

The Jira container needs to be seeded with data using an init container.

```yaml
# jira-with-init.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: jira-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: jira-seed-data
data:
  seed.sql: |
    -- Sample seed data for Jira
    INSERT INTO app_config (key, value) VALUES ('initialized', 'true');
    INSERT INTO app_config (key, value) VALUES ('version', '1.0.0');
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jira
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jira
  template:
    metadata:
      labels:
        app: jira
    spec:
      initContainers:
        # Init container 1: Wait for database
        - name: wait-for-db
          image: busybox:1.35
          command: ["sh", "-c"]
          args:
            - |
              echo "Waiting for database..."
              until nc -z postgres-service 5432; do
                echo "Database not ready, sleeping..."
                sleep 2
              done
              echo "Database is ready!"

        # Init container 2: Seed data
        - name: seed-data
          image: postgres:14-alpine
          command: ["sh", "-c"]
          args:
            - |
              echo "Seeding database..."
              PGPASSWORD=$DB_PASSWORD psql -h postgres-service -U $DB_USER -d jira -f /seed/seed.sql
              echo "Seeding complete!"
          env:
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: username
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
          volumeMounts:
            - name: seed-data
              mountPath: /seed

        # Init container 3: Setup directories
        - name: setup-directories
          image: busybox:1.35
          command: ["sh", "-c"]
          args:
            - |
              mkdir -p /var/atlassian/application-data/jira
              chown -R 2001:2001 /var/atlassian/application-data/jira
          volumeMounts:
            - name: jira-data
              mountPath: /var/atlassian/application-data/jira

      containers:
        - name: jira
          image: atlassian/jira-software:latest
          ports:
            - containerPort: 8080
          env:
            - name: JVM_MINIMUM_MEMORY
              value: "1024m"
            - name: JVM_MAXIMUM_MEMORY
              value: "2048m"
          volumeMounts:
            - name: jira-data
              mountPath: /var/atlassian/application-data/jira

      volumes:
        - name: jira-data
          persistentVolumeClaim:
            claimName: jira-data
        - name: seed-data
          configMap:
            name: jira-seed-data
```

### Verify Init Containers

```bash
# Apply the deployment
kubectl apply -f jira-with-init.yaml

# Watch init containers
kubectl get pods -w

# Check init container logs
kubectl logs jira-xxx -c wait-for-db
kubectl logs jira-xxx -c seed-data
kubectl logs jira-xxx -c setup-directories
```

## Task 3: Sidecar Container Pattern

### Scenario: Stream Logs to Elasticsearch

#### Step 1: Deploy Elasticsearch

```yaml
# elasticsearch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elasticsearch
spec:
  replicas: 1
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
        - name: elasticsearch
          image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
          env:
            - name: discovery.type
              value: single-node
            - name: xpack.security.enabled
              value: "false"
            - name: ES_JAVA_OPTS
              value: "-Xms512m -Xmx512m"
          ports:
            - containerPort: 9200
            - containerPort: 9300
---
apiVersion: v1
kind: Service
metadata:
  name: elasticsearch
spec:
  selector:
    app: elasticsearch
  ports:
    - port: 9200
      targetPort: 9200
```

#### Step 2: Create App with Fluentd Sidecar

```yaml
# app-with-sidecar.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
data:
  fluent.conf: |
    <source>
      @type tail
      path /var/log/app/*.log
      pos_file /var/log/fluentd/app.log.pos
      tag app.logs
      <parse>
        @type json
        time_key time
        time_format %Y-%m-%dT%H:%M:%S.%NZ
      </parse>
    </source>

    <match app.logs>
      @type elasticsearch
      host elasticsearch
      port 9200
      logstash_format true
      logstash_prefix app-logs
      <buffer>
        @type file
        path /var/log/fluentd/buffer
        flush_interval 5s
      </buffer>
    </match>
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-logging
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        # Main application container
        - name: app
          image: nginx:alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: logs
              mountPath: /var/log/nginx
          # Generate JSON logs
          command: ["/bin/sh", "-c"]
          args:
            - |
              # Configure nginx to output JSON logs
              cat > /etc/nginx/nginx.conf << 'EOF'
              events { worker_connections 1024; }
              http {
                log_format json_combined escape=json '{"time":"$time_iso8601",'
                  '"remote_addr":"$remote_addr",'
                  '"request":"$request",'
                  '"status":$status,'
                  '"body_bytes_sent":$body_bytes_sent}';
                
                access_log /var/log/nginx/access.log json_combined;
                error_log /var/log/nginx/error.log;
                
                server {
                  listen 80;
                  location / {
                    return 200 'Hello World\n';
                  }
                }
              }
              EOF
              nginx -g 'daemon off;'

        # Sidecar: Fluentd for log shipping
        - name: fluentd
          image: fluent/fluentd:v1.16-1
          volumeMounts:
            - name: logs
              mountPath: /var/log/app
              readOnly: true
            - name: fluentd-config
              mountPath: /fluentd/etc
            - name: fluentd-buffer
              mountPath: /var/log/fluentd

      volumes:
        - name: logs
          emptyDir: {}
        - name: fluentd-config
          configMap:
            name: fluentd-config
        - name: fluentd-buffer
          emptyDir: {}
```

### Verify Sidecar Pattern

```bash
# Deploy Elasticsearch
kubectl apply -f elasticsearch.yaml

# Wait for Elasticsearch
kubectl wait --for=condition=ready pod -l app=elasticsearch --timeout=120s

# Deploy app with sidecar
kubectl apply -f app-with-sidecar.yaml

# Generate some logs
kubectl exec -it deploy/app-with-logging -c app -- curl localhost

# Check Fluentd sidecar logs
kubectl logs deploy/app-with-logging -c fluentd

# Verify logs in Elasticsearch
kubectl exec -it deploy/elasticsearch -- curl 'localhost:9200/app-logs-*/_search?pretty'
```

## Success Criteria

- [ ] Kubernetes cluster created
- [ ] Init container pattern implemented for Jira seeding
- [ ] Init containers run in sequence before main container
- [ ] Sidecar pattern implemented with Fluentd
- [ ] Logs streamed to Elasticsearch via sidecar
- [ ] Understand the difference between init and sidecar patterns
