# Module 14: AWS AMI with Packer

**Difficulty:** Hard

## Purpose

- Learn to create and manage AWS AMIs
- Use Packer for image building
- Provision the AMI using Ansible

## Tasks

### Task 1: Install Packer

```bash
# macOS
brew install packer

# Linux
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt-get update && sudo apt-get install packer

# Verify installation
packer version
```

### Task 2: Create Packer Template

```hcl
# aws-ami.pkr.hcl
packer {
  required_plugins {
    amazon = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/amazon"
    }
    ansible = {
      version = ">= 1.1.0"
      source  = "github.com/hashicorp/ansible"
    }
  }
}

variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "ami_name" {
  type    = string
  default = "my-custom-ami"
}

source "amazon-ebs" "base" {
  ami_name      = "${var.ami_name}-{{timestamp}}"
  instance_type = var.instance_type
  region        = var.aws_region

  source_ami_filter {
    filters = {
      name                = "amzn2-ami-hvm-*-x86_64-gp2"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["amazon"]
  }

  ssh_username = "ec2-user"

  tags = {
    Name        = var.ami_name
    Environment = "dev"
    Built-By    = "Packer"
  }
}

build {
  sources = ["source.amazon-ebs.base"]

  provisioner "ansible" {
    playbook_file = "./ansible/playbook.yml"
    user          = "ec2-user"
    extra_arguments = [
      "--extra-vars", "ansible_python_interpreter=/usr/bin/python3"
    ]
  }
}
```

### Task 3: Create Ansible Playbook

```yaml
# ansible/playbook.yml
---
- name: Configure AMI
  hosts: all
  become: yes

  vars:
    packages:
      - docker
      - git
      - htop
      - vim

  tasks:
    - name: Update all packages
      yum:
        name: "*"
        state: latest

    - name: Install required packages
      yum:
        name: "{{ packages }}"
        state: present

    - name: Start and enable Docker
      systemd:
        name: docker
        state: started
        enabled: yes

    - name: Add ec2-user to docker group
      user:
        name: ec2-user
        groups: docker
        append: yes

    - name: Install AWS CLI v2
      block:
        - name: Download AWS CLI
          get_url:
            url: https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip
            dest: /tmp/awscliv2.zip

        - name: Unzip AWS CLI
          unarchive:
            src: /tmp/awscliv2.zip
            dest: /tmp
            remote_src: yes

        - name: Install AWS CLI
          command: /tmp/aws/install
          args:
            creates: /usr/local/bin/aws

    - name: Configure system settings
      sysctl:
        name: "{{ item.name }}"
        value: "{{ item.value }}"
        state: present
        reload: yes
      loop:
        - { name: "vm.swappiness", value: "10" }
        - { name: "net.core.somaxconn", value: "65535" }

    - name: Clean up
      file:
        path: "{{ item }}"
        state: absent
      loop:
        - /tmp/awscliv2.zip
        - /tmp/aws
```

### Task 4: Build the AMI

```bash
# Initialize Packer plugins
packer init aws-ami.pkr.hcl

# Validate the template
packer validate aws-ami.pkr.hcl

# Build the AMI
packer build aws-ami.pkr.hcl

# Build with variables
packer build \
  -var 'aws_region=us-west-2' \
  -var 'ami_name=production-ami' \
  aws-ami.pkr.hcl
```

### Task 5: Verify the AMI

```bash
# List your AMIs
aws ec2 describe-images \
  --owners self \
  --query 'Images[*].[ImageId,Name,CreationDate]' \
  --output table

# Launch an instance from the AMI
aws ec2 run-instances \
  --image-id ami-0abc123def456 \
  --instance-type t3.micro \
  --key-name my-key
```

## Project Structure

```
packer-ami/
├── aws-ami.pkr.hcl
├── variables.pkrvars.hcl
└── ansible/
    ├── playbook.yml
    ├── roles/
    │   ├── common/
    │   │   └── tasks/
    │   │       └── main.yml
    │   └── docker/
    │       └── tasks/
    │           └── main.yml
    └── inventory/
```

## Success Criteria

- [ ] Packer installed and configured
- [ ] Packer template created with Ansible provisioner
- [ ] Ansible playbook provisions required software
- [ ] AMI built successfully
- [ ] Instance launched from AMI works correctly
