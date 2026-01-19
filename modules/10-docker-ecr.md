# Module 10: Docker to ECR

**Difficulty:** Medium

## Purpose

- To learn how to use Docker and AWS CLI
- To learn how to use AWS ECR (Elastic Container Registry)

## Tasks

### Task 1: Create or Pull a Docker Image

#### Option A: Pull an existing image

```bash
docker pull nginx:alpine
```

#### Option B: Create your own image

```dockerfile
# Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

```bash
docker build -t myapp:1.0.0 .
```

### Task 2: Create ECR Repository

```bash
# Create ECR repository
aws-vault exec my-profile -- \
  aws ecr create-repository \
    --repository-name myapp \
    --region us-east-1 \
    --image-scanning-configuration scanOnPush=true
```

Example output:

```json
{
  "repository": {
    "repositoryArn": "arn:aws:ecr:us-east-1:123456789012:repository/myapp",
    "registryId": "123456789012",
    "repositoryName": "myapp",
    "repositoryUri": "123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp"
  }
}
```

### Task 3: Push Image to ECR

#### Authenticate Docker to ECR

```bash
# Get login password and pipe to docker login
aws-vault exec my-profile -- \
  aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

#### Tag the Image

```bash
# Tag for ECR
docker tag myapp:1.0.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
docker tag myapp:1.0.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
```

#### Push to ECR

```bash
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
```

### Task 4: Verify No Security Issues

#### Check Scan Results

```bash
# Wait for scan to complete, then check results
aws-vault exec my-profile -- \
  aws ecr describe-image-scan-findings \
    --repository-name myapp \
    --image-id imageTag=1.0.0 \
    --region us-east-1
```

#### Review Vulnerabilities

```bash
# Get summary of findings
aws-vault exec my-profile -- \
  aws ecr describe-image-scan-findings \
    --repository-name myapp \
    --image-id imageTag=1.0.0 \
    --query 'imageScanFindings.findingSeverityCounts' \
    --region us-east-1
```

Example output:

```json
{
  "CRITICAL": 0,
  "HIGH": 2,
  "MEDIUM": 5,
  "LOW": 10,
  "INFORMATIONAL": 3
}
```

#### Get Detailed Findings

```bash
aws-vault exec my-profile -- \
  aws ecr describe-image-scan-findings \
    --repository-name myapp \
    --image-id imageTag=1.0.0 \
    --query 'imageScanFindings.findings[?severity==`CRITICAL` || severity==`HIGH`]' \
    --region us-east-1
```

### Task 5: Fix Security Issues

If vulnerabilities are found:

1. **Update base image** - Use a more recent base image
2. **Update dependencies** - Update packages in your application
3. **Use minimal images** - Consider using distroless or Alpine variants
4. **Rebuild and rescan**

```dockerfile
# Example: Using a more secure base image
FROM node:18-alpine3.18
# ... rest of Dockerfile
```

### Bonus: ECR Lifecycle Policy

Set up a lifecycle policy to clean up old images:

```bash
aws-vault exec my-profile -- \
  aws ecr put-lifecycle-policy \
    --repository-name myapp \
    --lifecycle-policy-text '{
      "rules": [
        {
          "rulePriority": 1,
          "description": "Keep last 10 images",
          "selection": {
            "tagStatus": "any",
            "countType": "imageCountMoreThan",
            "countNumber": 10
          },
          "action": {
            "type": "expire"
          }
        }
      ]
    }' \
    --region us-east-1
```

## Success Criteria

- [ ] Docker image created or pulled
- [ ] ECR repository created with scan-on-push enabled
- [ ] Image pushed to ECR
- [ ] Scan results reviewed
- [ ] No CRITICAL vulnerabilities (or documented and addressed)
