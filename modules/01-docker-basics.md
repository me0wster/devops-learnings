# Module 01: Docker Basics

**Difficulty:** Beginner

## Purpose

- Not to learn how to write the app with the technology
- To learn how to compile the app with the technology
- To learn how to containerize the app with Docker

## Resources

- [docker-compose v3 Documentation](https://docs.docker.com/compose/compose-file/compose-file-v3/)
- [Official httpd Docker Image](https://hub.docker.com/_/httpd)
- [Dockerizing a Node.js App](https://nodejs.org/en/docs/guides/nodejs-docker-webapp/)

## Tasks

### Task 1: Apache Web Server Container

Create a Docker container for Apache web server that shows the default Apache "It Works" landing page.

```dockerfile
# Example Dockerfile for Apache
FROM httpd:latest
COPY ./public-html/ /usr/local/apache2/htdocs/
```

### Task 2: Node.js Application

Create a simple Node.js application.

### Task 3: Containerize Node.js App

Wrap the Node.js app with Docker.

```dockerfile
# Example Dockerfile for Node.js
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

### Task 4: Proxy Configuration

Configure the containerized Apache web server to proxy requests to the Node.js application using its FQDN.

### Task 5: Docker Compose

Build and run both containers using docker-compose.

```yaml
# docker-compose.yml
version: "3.8"
services:
  web:
    build: ./apache
    ports:
      - "80:80"
    depends_on:
      - app

  app:
    build: ./node-app
    expose:
      - "3000"
```

## Success Criteria

- [ ] Apache container displays "It Works" page
- [ ] Node.js application runs successfully
- [ ] Node.js app is containerized
- [ ] Apache proxies requests to Node.js app
- [ ] Both services run together via docker-compose
