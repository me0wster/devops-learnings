# Module 17: Kubernetes with Helm

**Difficulty:** Medium

## Purpose

- Learn and demonstrate the ability to deploy an application with kubectl and Helm
- Understand Kubernetes concepts: Deployment, Services, Ingress
- Package deployments into Helm charts

**This task must be demonstrated with kubectl and CLI only**

## Tasks

### Tasks 1-3: Deploy Application

Complete Tasks 1-3 from [Module 16: Kubernetes Deployments](16-kubernetes-medium.md).

### Task 4: Package Deployment into Helm Chart

#### Create Helm Chart Structure

```bash
# Create a new Helm chart
helm create game-2048

# This creates:
game-2048/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl
│   └── NOTES.txt
└── charts/
```

#### Chart.yaml

```yaml
# game-2048/Chart.yaml
apiVersion: v2
name: game-2048
description: A Helm chart for the 2048 game
type: application
version: 0.1.0
appVersion: "1.0.0"
```

#### values.yaml

```yaml
# game-2048/values.yaml
replicaCount: 2

image:
  repository: alexwhen/docker-2048
  pullPolicy: IfNotPresent
  tag: "latest"

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  className: alb
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
  hosts:
    - host: 2048.username.staff.adaptavist.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    enabled: true
    certificateArn: ""

resources:
  limits:
    cpu: 200m
    memory: 128Mi
  requests:
    cpu: 100m
    memory: 64Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

#### templates/deployment.yaml

```yaml
# game-2048/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: { { include "game-2048.fullname" . } }
  labels: { { - include "game-2048.labels" . | nindent 4 } }
spec:
  replicas: { { .Values.replicaCount } }
  selector:
    matchLabels: { { - include "game-2048.selectorLabels" . | nindent 6 } }
  template:
    metadata:
      labels: { { - include "game-2048.selectorLabels" . | nindent 8 } }
    spec:
      containers:
        - name: { { .Chart.Name } }
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: { { .Values.image.pullPolicy } }
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          resources: { { - toYaml .Values.resources | nindent 12 } }
```

#### templates/ingress.yaml with if/else

```yaml
# game-2048/templates/ingress.yaml
{{- if .Values.ingress.enabled -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "game-2048.fullname" . }}
  labels:
    {{- include "game-2048.labels" . | nindent 4 }}
  {{- with .Values.ingress.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
    {{- if $.Values.ingress.tls.enabled }}
    alb.ingress.kubernetes.io/certificate-arn: {{ $.Values.ingress.tls.certificateArn }}
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    {{- else }}
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
    {{- end }}
  {{- end }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  {{- if .Values.ingress.tls.enabled }}
  tls:
    - hosts:
        {{- range .Values.ingress.hosts }}
        - {{ .host | quote }}
        {{- end }}
  {{- end }}
  rules:
    {{- range .Values.ingress.hosts }}
    - host: {{ .host | quote }}
      http:
        paths:
          {{- range .paths }}
          - path: {{ .path }}
            pathType: {{ .pathType }}
            backend:
              service:
                name: {{ include "game-2048.fullname" $ }}
                port:
                  number: {{ $.Values.service.port }}
          {{- end }}
    {{- end }}
{{- end }}
```

### Task 5: Demonstrate values.yaml Functionality

```bash
# Install with default values
helm install game-2048 ./game-2048

# Install with custom values file
helm install game-2048 ./game-2048 -f custom-values.yaml

# Install with inline value overrides
helm install game-2048 ./game-2048 \
  --set replicaCount=3 \
  --set ingress.hosts[0].host=my-game.example.com

# Dry run to see generated manifests
helm install game-2048 ./game-2048 --dry-run --debug
```

#### Environment-specific values

```yaml
# values-dev.yaml
replicaCount: 1
ingress:
  hosts:
    - host: 2048-dev.example.com

# values-prod.yaml
replicaCount: 5
ingress:
  hosts:
    - host: 2048.example.com
resources:
  limits:
    cpu: 500m
    memory: 256Mi
```

```bash
# Deploy to dev
helm install game-2048-dev ./game-2048 -f values-dev.yaml

# Deploy to prod
helm install game-2048-prod ./game-2048 -f values-prod.yaml
```

### Task 6: Demonstrate if/else Statements

The ingress template above demonstrates if/else. Here's another example:

```yaml
# templates/hpa.yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "game-2048.fullname" . }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "game-2048.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
{{- end }}
```

### Scale Application

```bash
# Scale using Helm upgrade
helm upgrade game-2048 ./game-2048 --set replicaCount=3

# Or update values.yaml and upgrade
helm upgrade game-2048 ./game-2048 -f values.yaml
```

## Helm Commands Reference

```bash
# List releases
helm list

# Get release status
helm status game-2048

# Get release history
helm history game-2048

# Rollback to previous version
helm rollback game-2048 1

# Uninstall
helm uninstall game-2048
```

## Success Criteria

- [ ] Application deployed using kubectl (Tasks 1-3)
- [ ] Helm chart created from deployment
- [ ] values.yaml functionality demonstrated
- [ ] if/else statements demonstrated in templates
- [ ] Application scaled using Helm upgrade
