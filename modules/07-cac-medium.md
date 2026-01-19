# Module 07: Configuration as Code (Medium)

**Difficulty:** Medium

## Purpose

- To introduce the concept of Configuration as Code
- To learn Ansible basics
- To create basic Ansible playbook with best practice structure

## Resources

- [Ansible Sample Setup](https://docs.ansible.com/ansible/latest/user_guide/sample_setup.html)

## Tasks

### Task 1: Create EC2 Instances

Create 4x EC2 t3.micro instances in AWS.

```bash
# Using AWS CLI
for i in {1..4}; do
  aws ec2 run-instances \
    --image-id ami-0abcdef1234567890 \
    --instance-type t3.micro \
    --key-name my-key \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ansible-node-$i}]"
done
```

### Task 2: Create Ansible Project Structure

Set up the recommended Ansible directory structure:

```
ansible-project/
├── ansible.cfg
├── inventory/
│   ├── dev/
│   │   └── hosts
│   └── prod/
│       └── hosts
├── group_vars/
│   ├── dev.yml
│   └── prod.yml
├── roles/
│   └── java/
│       ├── tasks/
│       │   └── main.yml
│       └── vars/
│           └── main.yml
└── playbooks/
    └── setup.yml
```

### Task 3: Create Inventory Files

Create an inventory file that connects to all 4 EC2s.

```ini
# inventory/dev/hosts
[dev_servers]
dev-node-1 ansible_host=10.0.1.10
dev-node-2 ansible_host=10.0.1.11

[dev_servers:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

```ini
# inventory/prod/hosts
[prod_servers]
prod-node-1 ansible_host=10.0.2.10
prod-node-2 ansible_host=10.0.2.11

[prod_servers:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

### Task 4: Print Hostnames

SSH into the machines via Ansible and print out the hostname for each EC2.

```yaml
# playbooks/hostname.yml
---
- name: Print hostname for all servers
  hosts: all
  gather_facts: yes

  tasks:
    - name: Print hostname
      debug:
        msg: "Hostname: {{ ansible_hostname }}"
```

```bash
# Run against all hosts
ansible-playbook -i inventory/dev/hosts -i inventory/prod/hosts playbooks/hostname.yml
```

### Task 5: Environment-Specific Java Installation

Divide the inventory into two environments and install different Java versions.

#### Group Variables

```yaml
# group_vars/dev.yml
java_version: "java-1.8.0-openjdk"
environment_name: "development"
```

```yaml
# group_vars/prod.yml
java_version: "java-11-openjdk"
environment_name: "production"
```

#### Java Role

```yaml
# roles/java/tasks/main.yml
---
- name: Install Java
  yum:
    name: "{{ java_version }}"
    state: latest
  become: yes

- name: Verify Java installation
  command: java -version
  register: java_output
  changed_when: false

- name: Display Java version
  debug:
    msg: "{{ java_output.stderr_lines }}"
```

#### Main Playbook

```yaml
# playbooks/setup.yml
---
- name: Setup Development Environment
  hosts: dev_servers
  vars_files:
    - ../group_vars/dev.yml
  roles:
    - java

- name: Setup Production Environment
  hosts: prod_servers
  vars_files:
    - ../group_vars/prod.yml
  roles:
    - java
```

```bash
# Run the playbook
ansible-playbook -i inventory/dev/hosts playbooks/setup.yml --limit dev_servers
ansible-playbook -i inventory/prod/hosts playbooks/setup.yml --limit prod_servers
```

## Extra Option: Test Ansible in Docker

Implement testing Ansible playbooks in a Docker container.

### Reference

- [Testing Ansible Playbook in Docker](https://ayeshasilvia.medium.com/testing-ansible-playbook-in-a-docker-container-21628e9ee256)

### Docker Setup for Testing

```dockerfile
# Dockerfile.ansible-test
FROM amazonlinux:2

RUN yum install -y python3 openssh-server sudo
RUN useradd -m testuser && echo "testuser:testuser" | chpasswd
RUN echo "testuser ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

RUN ssh-keygen -A
EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]
```

```yaml
# docker-compose.test.yml
version: "3.8"

services:
  ansible-controller:
    build:
      context: .
      dockerfile: Dockerfile.controller
    volumes:
      - ./ansible-project:/ansible
    networks:
      - ansible-test

  target-1:
    build:
      context: .
      dockerfile: Dockerfile.ansible-test
    networks:
      - ansible-test

  target-2:
    build:
      context: .
      dockerfile: Dockerfile.ansible-test
    networks:
      - ansible-test

networks:
  ansible-test:
    driver: bridge
```

## Success Criteria

- [ ] 4 EC2 instances created
- [ ] Ansible project structure follows best practices
- [ ] Inventory file connects to all EC2 instances
- [ ] Hostnames printed for each EC2 via Ansible
- [ ] Dev environment has JDK 8 installed
- [ ] Prod environment has JDK 11 installed
- [ ] (Extra) Ansible tested in Docker containers
