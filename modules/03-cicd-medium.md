# Module 03: CI/CD Fundamentals

**Difficulty:** Medium

## Purpose

- Not to learn how to write the app with the technology
- To learn how to compile the app with the technology
- To learn how to containerize the app with Docker
- To learn how to use Jenkins and/or GitLab for CI/CD

## Option 1: Jenkins

### Tasks

#### 1.1 Setup Jenkins

Set up a Jenkins instance (or use an existing Jenkins instance).

```bash
# Quick start with Docker
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

#### 1.2 Build Web Application

Build the web application using Jenkins' Jenkinsfile (specifically using the Declarative Pipeline syntax).

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }
}
```

#### 1.3 Build Docker Image

Build the Docker image using Jenkins' Jenkinsfile.

```groovy
// Jenkinsfile with Docker
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'myapp'
        DOCKER_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${DOCKER_TAG}")
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://registry.example.com', 'docker-credentials') {
                        docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push()
                    }
                }
            }
        }
    }
}
```

## Option 2: GitLab

### Tasks

#### 2.1 Setup GitLab

Set up a GitLab instance (or use an existing GitLab instance).

#### 2.2 Build Web Application

Build the web application using GitLab's `.gitlab-ci.yml`.

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - package

build:
  stage: build
  image: node:18
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/

test:
  stage: test
  image: node:18
  script:
    - npm install
    - npm test
```

#### 2.3 Build Docker Image

Build the Docker image using GitLab's `.gitlab-ci.yml`.

```yaml
# .gitlab-ci.yml with Docker
stages:
  - build
  - package
  - deploy

variables:
  DOCKER_IMAGE: $CI_REGISTRY_IMAGE
  DOCKER_TAG: $CI_COMMIT_SHORT_SHA

build-docker:
  stage: package
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $DOCKER_IMAGE:$DOCKER_TAG .
    - docker push $DOCKER_IMAGE:$DOCKER_TAG
```

## Success Criteria

- [ ] CI/CD tool (Jenkins or GitLab) is set up and running
- [ ] Web application builds successfully via pipeline
- [ ] Docker image builds successfully via pipeline
- [ ] Pipeline uses declarative syntax (Jenkinsfile) or `.gitlab-ci.yml`
