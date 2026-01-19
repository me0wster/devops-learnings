# Module 08: Configuration as Code (Hard)

**Difficulty:** Hard

## Purpose

- To introduce the concept of Configuration as Code
- To learn Ansible AWX
  - Ansible AWX is the downstream-developmental branch of Ansible Tower

## What is AWX?

AWX provides a web-based user interface, REST API, and task engine built on top of Ansible. It is the upstream project for Ansible Tower.

### Key Features

- **Web UI** - Visual dashboard for managing playbooks
- **REST API** - Programmatic access to all features
- **RBAC** - Role-Based Access Control
- **Inventories** - Dynamic and static inventory management
- **Credentials** - Secure credential storage
- **Job Templates** - Reusable playbook configurations
- **Workflows** - Chain multiple playbooks together
- **Scheduling** - Schedule playbook runs

## Tasks

### Task 1: Setup AWX Instance

Install AWX using Docker Compose or Kubernetes.

#### Option A: Docker Compose Installation

```bash
# Clone AWX repository
git clone https://github.com/ansible/awx.git
cd awx

# Install using docker-compose
cd tools/docker-compose
make docker-compose-build
docker-compose up -d
```

#### Option B: Kubernetes Installation (Recommended)

```bash
# Install AWX Operator
kubectl apply -f https://raw.githubusercontent.com/ansible/awx-operator/main/deploy/awx-operator.yaml

# Create AWX instance
cat <<EOF | kubectl apply -f -
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx-demo
spec:
  service_type: NodePort
EOF
```

### Task 2: Explore Main Features

Explore and document the main features of AWX:

#### 2.1 Projects

Projects are collections of Ansible playbooks stored in a source control repository.

```yaml
# Example: Creating a project via API
POST /api/v2/projects/
{
  "name": "Demo Project",
  "scm_type": "git",
  "scm_url": "https://github.com/example/ansible-playbooks.git",
  "scm_branch": "main"
}
```

#### 2.2 Inventories

Inventories define the hosts that playbooks will run against.

#### 2.3 Credentials

Secure storage for:

- Machine credentials (SSH keys)
- Cloud credentials (AWS, GCP, Azure)
- Source control credentials
- Vault passwords

#### 2.4 Job Templates

Job templates combine a project, inventory, and credentials to run a playbook.

#### 2.5 Workflows

Workflows allow chaining multiple job templates with conditional logic.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Deploy    │────▶│    Test     │────▶│   Notify    │
│   to Dev    │     │  Dev Env    │     │   Slack     │
└─────────────┘     └─────────────┘     └─────────────┘
                          │
                          │ On Failure
                          ▼
                    ┌─────────────┐
                    │  Rollback   │
                    └─────────────┘
```

### Task 3: Demonstration

Prepare and deliver a demo of AWX covering the following:

#### Demo Outline

1. **Dashboard Overview** (5 mins)

   - Show job activity
   - Recent job templates
   - Inventory statistics

2. **Project Setup** (10 mins)

   - Create a new project from Git
   - Sync the project
   - View playbooks

3. **Inventory Management** (10 mins)

   - Create a static inventory
   - Add hosts and groups
   - Show dynamic inventory options

4. **Credentials** (5 mins)

   - Create machine credentials
   - Explain credential types

5. **Job Templates** (10 mins)

   - Create a job template
   - Configure survey (user input)
   - Launch a job
   - View job output in real-time

6. **Workflows** (10 mins)

   - Create a workflow template
   - Chain multiple job templates
   - Add conditional branching
   - Execute workflow

7. **RBAC & Teams** (5 mins)

   - Create a team
   - Assign permissions
   - Show user restrictions

8. **API & CLI** (5 mins)
   - Show REST API endpoints
   - Demonstrate awx CLI

### Demo Script Example

```bash
# AWX CLI examples
pip install awxkit

# Configure AWX CLI
export TOWER_HOST=https://awx.example.com
export TOWER_USERNAME=admin
export TOWER_PASSWORD=password

# List job templates
awx job_templates list

# Launch a job
awx job_templates launch "Deploy Application" --extra_vars '{"version": "1.0.0"}'

# Check job status
awx jobs get 123
```

## Success Criteria

- [ ] AWX instance is set up and running
- [ ] Understand and can explain Projects, Inventories, Credentials, Job Templates
- [ ] Understand and can explain Workflows and RBAC
- [ ] Successfully delivered a comprehensive demo of AWX features
- [ ] Can interact with AWX via UI and API/CLI
