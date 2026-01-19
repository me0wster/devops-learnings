# Module 06: Repository Manager & Local Caching

**Difficulty:** Medium

## Purpose

- To learn how to use a repository manager
- To learn how to install & setup a basic Artifactory / Nexus 3 instance
- To learn how to proxy the registry

## Tasks

### Task 1: Create Artifactory Instance

Create an Artifactory instance via Docker.

```bash
docker run -d \
  --name artifactory \
  -p 8082:8082 \
  -p 8081:8081 \
  -v artifactory-data:/var/opt/jfrog/artifactory \
  releases-docker.jfrog.io/jfrog/artifactory-oss:latest
```

### Task 2: Create Nginx Proxy

Create an Nginx instance via Docker to act as a proxy for Artifactory.

```nginx
# nginx.conf
upstream artifactory {
    server artifactory:8082;
}

server {
    listen 80;
    server_name artifactory.local;

    client_max_body_size 100M;

    location / {
        proxy_pass http://artifactory;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Task 3: Mirror Remote Repositories

Mirror remote repositories into the Artifactory instance.

#### Configure Remote Repository

1. Navigate to Administration → Repositories → Remote
2. Create a new remote repository:
   - Package Type: Maven
   - Repository Key: `maven-central-remote`
   - URL: `https://repo1.maven.org/maven2/`

#### Configure Virtual Repository

1. Create a virtual repository that aggregates local and remote:
   - Repository Key: `maven-virtual`
   - Include: `maven-local`, `maven-central-remote`

### Task 4: Create Maven Application

Create a Maven app that uses a dependency that pulls from Artifactory.

#### Configure Maven Settings

```xml
<!-- ~/.m2/settings.xml -->
<settings>
  <mirrors>
    <mirror>
      <id>artifactory</id>
      <name>Artifactory Mirror</name>
      <url>http://localhost:8082/artifactory/maven-virtual/</url>
      <mirrorOf>*</mirrorOf>
    </mirror>
  </mirrors>

  <servers>
    <server>
      <id>artifactory</id>
      <username>admin</username>
      <password>password</password>
    </server>
  </servers>
</settings>
```

#### Sample Maven Project

```xml
<!-- pom.xml -->
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>demo-app</artifactId>
  <version>1.0.0</version>

  <dependencies>
    <dependency>
      <groupId>org.apache.commons</groupId>
      <artifactId>commons-lang3</artifactId>
      <version>3.12.0</version>
    </dependency>
  </dependencies>

  <repositories>
    <repository>
      <id>artifactory</id>
      <url>http://localhost:8082/artifactory/maven-virtual/</url>
    </repository>
  </repositories>
</project>
```

#### Build and Verify Caching

```bash
# Build the project
mvn clean install

# Check Artifactory UI to verify dependencies are cached
# Navigate to Artifacts → maven-central-remote-cache
```

## Docker Compose Setup

```yaml
# docker-compose.yml
version: "3.8"

services:
  artifactory:
    image: releases-docker.jfrog.io/jfrog/artifactory-oss:latest
    ports:
      - "8081:8081"
      - "8082:8082"
    volumes:
      - artifactory-data:/var/opt/jfrog/artifactory
    networks:
      - repo-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - artifactory
    networks:
      - repo-network

volumes:
  artifactory-data:

networks:
  repo-network:
    driver: bridge
```

## Success Criteria

- [ ] Artifactory instance running via Docker
- [ ] Nginx proxy configured for Artifactory
- [ ] Remote repository mirrored (e.g., Maven Central)
- [ ] Virtual repository configured
- [ ] Maven application successfully pulls dependencies through Artifactory
- [ ] Dependencies are cached in Artifactory
