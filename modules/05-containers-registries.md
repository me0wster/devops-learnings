# Module 05: Containers & Registries

**Difficulty:** Medium

## Purpose

- To learn how to use a registry
- To learn how to install & setup a basic Artifactory / Nexus 3 / Harbor instance
- To learn how to proxy the registry

## Tasks

### Task 1: Create Registry Instance

Create an Artifactory OSS / Nexus 3 OSS / Harbor instance via Docker.

#### Option A: Nexus 3

```bash
docker run -d \
  --name nexus \
  -p 8081:8081 \
  -p 5001:5001 \
  -p 5002:5002 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3
```

#### Option B: Harbor

```bash
# Download Harbor installer
wget https://github.com/goharbor/harbor/releases/download/v2.9.0/harbor-offline-installer-v2.9.0.tgz
tar xvf harbor-offline-installer-v2.9.0.tgz
cd harbor

# Configure harbor.yml and install
./install.sh
```

### Task 2: Create Docker Registries

Create 2 Docker registries:

1. **docker-releases** @ port 5001
2. **docker-snapshots** @ port 5002

#### Nexus Configuration

1. Navigate to Administration → Repositories → Create Repository
2. Select "docker (hosted)"
3. Configure:
   - Name: `docker-releases`
   - HTTP Port: `5001`
   - Deployment Policy: Release
4. Repeat for `docker-snapshots` on port `5002`

### Task 3: Create Nginx Proxy

Create an Nginx instance via Docker to act as a proxy for the registry.

```nginx
# nginx.conf
upstream docker-releases {
    server nexus:5001;
}

upstream docker-snapshots {
    server nexus:5002;
}

server {
    listen 80;
    server_name releases.registry.local;

    location / {
        proxy_pass http://docker-releases;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 80;
    server_name snapshots.registry.local;

    location / {
        proxy_pass http://docker-snapshots;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Task 4: Push Image to Registry

Demonstrate pushing a built image to the registry.

```bash
# Tag the image
docker tag myapp:1.0.0 localhost:5001/myapp:1.0.0

# Login to registry
docker login localhost:5001

# Push the image
docker push localhost:5001/myapp:1.0.0
```

### Task 5: Pull Image from Registry

Demonstrate pulling an image from the registry.

```bash
# Pull the image
docker pull localhost:5001/myapp:1.0.0

# Verify
docker images | grep myapp
```

### Task 6: Docker Compose Setup

Combine all containers into a docker-compose file.

```yaml
# docker-compose.yml
version: "3.8"

services:
  nexus:
    image: sonatype/nexus3
    ports:
      - "8081:8081"
      - "5001:5001"
      - "5002:5002"
    volumes:
      - nexus-data:/nexus-data
    networks:
      - registry-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - nexus
    networks:
      - registry-network

volumes:
  nexus-data:

networks:
  registry-network:
    driver: bridge
```

## Success Criteria

- [ ] Registry instance (Artifactory/Nexus/Harbor) running via Docker
- [ ] Two Docker registries created (releases and snapshots)
- [ ] Nginx proxy configured for the registries
- [ ] Successfully pushed an image to the registry
- [ ] Successfully pulled an image from the registry
- [ ] All services combined in docker-compose
