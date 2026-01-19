# Module 11: Docker Compose to ECS

**Difficulty:** Medium

## Purpose

- To learn how to use the Docker Compose CLI
- To learn how to use AWS ECS
- To learn how to simplify multi-container application development on AWS using Compose files

## Resources

- [Docker Compose ECS Integration](https://docs.docker.com/cloud/ecs-integration/)

## Tasks

### Task 1: Create Docker Compose Setup

Create a Docker Compose setup with multiple services.

```yaml
# docker-compose.yml
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api
    networks:
      - app-network

  api:
    build: ./api
    environment:
      - DATABASE_URL=postgres://postgres:password@db:5432/myapp
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache
    networks:
      - app-network

  db:
    image: postgres:14-alpine
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network

  cache:
    image: redis:alpine
    networks:
      - app-network

volumes:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

### Task 2: Install Docker Compose ECS Plugin

```bash
# The ECS integration is built into Docker Desktop
# For Linux, install the plugin:
mkdir -p ~/.docker/cli-plugins
curl -SL https://github.com/docker/compose-cli/releases/latest/download/docker-linux-amd64 \
  -o ~/.docker/cli-plugins/docker-compose
chmod +x ~/.docker/cli-plugins/docker-compose
```

### Task 3: Create ECS Context

```bash
# Create an ECS context
docker context create ecs myecscontext

# This will prompt you to:
# 1. Select AWS credentials (profile or access keys)
# 2. Select a region
# 3. Optionally create or select a VPC

# List contexts
docker context ls

# Switch to ECS context
docker context use myecscontext
```

### Task 4: Deploy to ECS

```bash
# Convert and deploy docker-compose to ECS
docker compose up

# This will:
# 1. Create a CloudFormation stack
# 2. Create an ECS cluster
# 3. Create task definitions
# 4. Create services
# 5. Create load balancer (if ports are exposed)
# 6. Create security groups
```

### Task 5: Verify Deployment

```bash
# List running services
docker compose ps

# View logs
docker compose logs

# View logs for specific service
docker compose logs api
```

### Understanding the ECS Conversion

When you run `docker compose up` with an ECS context, Docker creates:

| Docker Compose | AWS ECS                   |
| -------------- | ------------------------- |
| Service        | ECS Service               |
| Container      | ECS Task                  |
| Network        | Security Group + VPC      |
| Volume         | EFS (Elastic File System) |
| Port mapping   | Application Load Balancer |

### ECS-Specific Compose Extensions

```yaml
# docker-compose.yml with ECS extensions
version: "3.8"

services:
  api:
    image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
    ports:
      - "3000:3000"
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
    x-aws-role:
      Statement:
        - Effect: "Allow"
          Action:
            - "s3:GetObject"
          Resource: "arn:aws:s3:::my-bucket/*"
    x-aws-logs_retention: 7

x-aws-vpc: vpc-0abc123def456789

x-aws-cloudformation:
  Resources:
    ApiService:
      Properties:
        HealthCheckGracePeriodSeconds: 60
```

### Task 6: Scale and Update

```bash
# Scale a service
docker compose up --scale api=3

# Update a service (after changing image)
docker compose up

# View CloudFormation stack
aws cloudformation describe-stacks --stack-name myapp
```

### Task 7: Clean Up

```bash
# Remove all resources
docker compose down

# Switch back to default context
docker context use default
```

### Alternative: Using docker-compose convert

```bash
# Generate CloudFormation template without deploying
docker compose convert > cloudformation.yml

# Review the generated template
cat cloudformation.yml

# Deploy manually with CloudFormation
aws cloudformation create-stack \
  --stack-name myapp \
  --template-body file://cloudformation.yml \
  --capabilities CAPABILITY_IAM
```

## Success Criteria

- [ ] Multi-service docker-compose.yml created
- [ ] ECS context created and configured
- [ ] Application deployed to ECS using Docker Compose
- [ ] Services running and accessible
- [ ] Understand the mapping between Compose and ECS concepts
- [ ] Successfully cleaned up resources
