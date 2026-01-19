# DevOps Mentorship Program

A comprehensive DevOps learning program covering containerization, CI/CD, cloud infrastructure, Kubernetes, and more.

## Introduction

DevOps is made out of **People, Process, and Products**.

- **Agile** addresses gaps in Customer and Developer communications
- **DevOps** addresses gaps in Developer and IT Operations communications

### Recommended Resources

- [DevOps Podcast Episode](https://www.podbean.com/ew/pb-9i2t9-109677b) - What is DevOps?
- [DevOps Roadmap](https://roadmap.sh/devops) - Complete learning path

## How to Use This Program

1. The mentor and mentee will determine which learning path/option to execute
2. The mentor should be able to speak to (and expand on) the Purpose in each option
3. Set expectations together at the very beginning
4. Dedicate minimum 30 mins to 1 hr for one-to-one sessions

### Session Guidelines

- Some mentees respond better to shorter, more frequent meetings
- A great mentoring session requires commitment from both mentor and mentee
- Mentors need to follow up on agreed actions and review objectives
- **Communicate Honestly** - Open, transparent, and honest discussions are essential

## Program Overview

This program introduces mentees to:

- Complete CI/CD experience
- Different methodologies and best practices (Agile, GitOps)
- Containerization concepts
- Issue tracking tools (Epic - Issue relationship)
- Source Control Management (Git)
- Repositories (Nexus / Artifactory) and registries (Harbor)
- Build tools and processes (Jenkins / GitLab / Bitbucket)
- Infrastructure as Code (Terraform) and Configuration as Code (Ansible)
- Cloud platforms (AWS / GCP)

## Learning Modules

### Foundational

| Module                                              | Difficulty | Description                          |
| --------------------------------------------------- | ---------- | ------------------------------------ |
| [Docker Basics](modules/01-docker-basics.md)        | Beginner   | Docker containers and docker-compose |
| [HTTP, HTTPS, SSL, TLS](modules/02-http-ssl-tls.md) | Beginner   | Certificates and secure connections  |

### CI/CD

| Module                                          | Difficulty | Description                  |
| ----------------------------------------------- | ---------- | ---------------------------- |
| [CI/CD Fundamentals](modules/03-cicd-medium.md) | Medium     | Jenkins and GitLab pipelines |
| [Canary Deployments](modules/04-cicd-canary.md) | Expert     | Advanced deployment patterns |

### Containers & Registries

| Module                                                         | Difficulty | Description                |
| -------------------------------------------------------------- | ---------- | -------------------------- |
| [Containers & Registries](modules/05-containers-registries.md) | Medium     | Artifactory, Nexus, Harbor |
| [Repository Manager](modules/06-repository-manager.md)         | Medium     | Local caching and proxying |

### Configuration as Code

| Module                                     | Difficulty | Description                     |
| ------------------------------------------ | ---------- | ------------------------------- |
| [Ansible Basics](modules/07-cac-medium.md) | Medium     | Ansible playbooks and inventory |
| [Ansible AWX](modules/08-cac-hard.md)      | Hard       | Ansible AWX/Tower               |

### AWS

| Module                                                    | Difficulty | Description                        |
| --------------------------------------------------------- | ---------- | ---------------------------------- |
| [AWS CLI Basics](modules/09-aws-easy.md)                  | Easy       | AWS CLI fundamentals               |
| [Docker to ECR](modules/10-docker-ecr.md)                 | Medium     | Push images to ECR                 |
| [Docker Compose to ECS](modules/11-docker-compose-ecs.md) | Medium     | Deploy to ECS                      |
| [AWS CloudFormation](modules/12-aws-medium.md)            | Medium     | Infrastructure with CloudFormation |
| [AWS Terraform/Pulumi](modules/13-aws-hard.md)            | Hard       | Advanced IaC with Terraform        |
| [AWS AMI with Packer](modules/14-aws-ami-packer.md)       | Hard       | Create AMIs with Packer            |

### Kubernetes

| Module                                                             | Difficulty | Description                    |
| ------------------------------------------------------------------ | ---------- | ------------------------------ |
| [Kubernetes Initial](modules/15-kubernetes-initial.md)             | Beginner   | Cluster creation methods       |
| [Kubernetes Deployments](modules/16-kubernetes-medium.md)          | Medium     | Deployments, Services, Ingress |
| [Kubernetes with Helm](modules/17-kubernetes-helm.md)              | Medium     | Helm package management        |
| [Kubernetes with Kustomize](modules/18-kubernetes-kustomize.md)    | Medium     | Kustomize configuration        |
| [Init & Sidecar Containers](modules/19-kubernetes-init-sidecar.md) | Hard       | Multi-container patterns       |
| [EKS with Jira DC](modules/20-kubernetes-helm-expert.md)           | Expert     | Full EKS deployment            |

### Advanced Topics

| Module                                         | Difficulty | Description                  |
| ---------------------------------------------- | ---------- | ---------------------------- |
| [GitOps with ArgoCD](modules/21-gitops.md)     | Hard       | GitOps principles and ArgoCD |
| [DevSecOps](modules/22-devsecops.md)           | Hard       | Security in the pipeline     |
| [Log Management](modules/23-log-management.md) | Medium     | Elastic Stack / Loki Grafana |

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
