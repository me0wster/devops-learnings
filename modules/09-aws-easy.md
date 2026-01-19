# Module 09: AWS CLI Basics

**Difficulty:** Easy

## Purpose

- Learn and demonstrate the ability to use the CLI to create resources in AWS

## Tasks

### Task 1: Install AWS CLI

Install the AWS CLI on your machine.

#### macOS

```bash
# Using Homebrew
brew install awscli

# Or using the official installer
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

#### Linux

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

#### Windows

```powershell
# Download and run the MSI installer
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

#### Verify Installation

```bash
aws --version
# aws-cli/2.x.x Python/3.x.x ...
```

### Task 2: Configure AWS CLI with Security Best Practices

Set up your AWS CLI in accordance with security requirements using aws-vault.

#### Install aws-vault

```bash
# macOS
brew install aws-vault

# Linux
sudo curl -L -o /usr/local/bin/aws-vault \
  https://github.com/99designs/aws-vault/releases/latest/download/aws-vault-linux-amd64
sudo chmod +x /usr/local/bin/aws-vault
```

#### Configure aws-vault

```bash
# Add a profile
aws-vault add my-profile
# Enter Access Key ID and Secret Access Key when prompted

# Configure MFA (recommended)
# Edit ~/.aws/config
[profile my-profile]
region = us-east-1
mfa_serial = arn:aws:iam::123456789012:mfa/myuser
```

#### Using aws-vault

```bash
# Execute commands with temporary credentials
aws-vault exec my-profile -- aws s3 ls

# Start a subshell with credentials
aws-vault exec my-profile

# Login to AWS Console
aws-vault login my-profile
```

### Task 3: AWS CLI Demonstrations

#### 3.1 List All EC2 Instances in us-east-1

```bash
# Using aws-vault
aws-vault exec my-profile -- \
  aws ec2 describe-instances \
    --region us-east-1 \
    --query 'Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name,Tags[?Key==`Name`].Value|[0]]' \
    --output table
```

Example output:

```
-----------------------------------------------------------
|                    DescribeInstances                     |
+----------------------+----------+---------+--------------+
|  i-0abc123def456789  | t3.micro | running | web-server-1 |
|  i-0def789abc123456  | t3.small | stopped | db-server-1  |
+----------------------+----------+---------+--------------+
```

#### 3.2 List All Subnets in a Specific VPC

```bash
# First, list VPCs to get the VPC ID
aws-vault exec my-profile -- \
  aws ec2 describe-vpcs \
    --region us-east-1 \
    --query 'Vpcs[*].[VpcId,Tags[?Key==`Name`].Value|[0],CidrBlock]' \
    --output table

# Then list subnets for a specific VPC
aws-vault exec my-profile -- \
  aws ec2 describe-subnets \
    --region us-east-1 \
    --filters "Name=vpc-id,Values=vpc-0abc123def456789" \
    --query 'Subnets[*].[SubnetId,AvailabilityZone,CidrBlock,Tags[?Key==`Name`].Value|[0]]' \
    --output table
```

Example output:

```
--------------------------------------------------------------
|                      DescribeSubnets                        |
+---------------------------+-------------+---------------+----+
|  subnet-0abc123456789def0 | us-east-1a  | 10.0.1.0/24  | public-1a  |
|  subnet-0def789012345abc6 | us-east-1b  | 10.0.2.0/24  | public-1b  |
|  subnet-0123456789abcdef0 | us-east-1a  | 10.0.10.0/24 | private-1a |
+---------------------------+-------------+---------------+----+
```

#### 3.3 Find EC2 Instances with Tag env:dev

```bash
aws-vault exec my-profile -- \
  aws ec2 describe-instances \
    --region us-east-1 \
    --filters "Name=tag:env,Values=dev" \
    --query 'Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name,Tags[?Key==`Name`].Value|[0],Tags[?Key==`env`].Value|[0]]' \
    --output table
```

Example output:

```
-----------------------------------------------------------------------
|                         DescribeInstances                            |
+----------------------+----------+---------+----------------+-----+
|  i-0abc123def456789  | t3.micro | running | dev-web-server | dev |
|  i-0def789abc123456  | t3.micro | running | dev-api-server | dev |
+----------------------+----------+---------+----------------+-----+
```

### Bonus: Useful AWS CLI Commands

```bash
# Get current caller identity
aws-vault exec my-profile -- aws sts get-caller-identity

# List S3 buckets
aws-vault exec my-profile -- aws s3 ls

# Get EC2 instance details as JSON
aws-vault exec my-profile -- \
  aws ec2 describe-instances \
    --instance-ids i-0abc123def456789 \
    --output json
```

## Success Criteria

- [ ] AWS CLI installed and working
- [ ] aws-vault configured with MFA
- [ ] Successfully listed EC2 instances in us-east-1
- [ ] Successfully listed subnets in a specific VPC
- [ ] Successfully found EC2 instances with tag `env:dev`
