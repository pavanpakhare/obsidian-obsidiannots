### AWS CLI Cheatsheet

AWS CLI (Command Line Interface) lets you manage AWS services directly from your terminal.

Useful for DevOps, cloud engineering, Terraform, Kubernetes and AWS interviews.

### 1\. Installation and configuration

Install AWS CLI v2 on Fedora Linux

```bash
# Download installer
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
  -o "awscliv2.zip"

# Extract
unzip awscliv2.zip

# Install
sudo ./aws/install

# Verify
aws --version
```

Configure AWS credentials

```bash
aws configure
```

It asks for:

```text
AWS Access Key ID
AWS Secret Access Key
Default region name
Default output format
```

Example:

```text
Region: ap-south-1
Output: json
```

Useful configuration commands

```bash
aws configure list
aws configure get region
aws configure list-profiles
aws configure --profile dev
```

Use a profile:

```bash
aws s3 ls --profile dev
```

### 2\. IAM commands

```bash
# List IAM users
aws iam list-users

# Create user
aws iam create-user --user-name developer

# List roles
aws iam list-roles

# List policies
aws iam list-policies --scope Local

# Get user details
aws iam get-user --user-name developer

# List attached user policies
aws iam list-attached-user-policies \
  --user-name developer
```

### 3\. EC2 commands

![Stopping EC2’s with Python Boto3. A Beginner’s Guide to Creating a Python… | by Melissa (Mel) Foster | Women in Technology | Medium](https://images.openai.com/static-rsc-4/TBp4uMTkgMmndoDJbBM0bBm-5KmUXDbIbqKeTgDww5FGPEyewDX5thjD_jf9wDszZQ0ETfXdcHvvoVuAdchNq-G0ArOAQhkASWznNIngZ-5S1V5DHTrkr6s8wUA2z4ehKAj93KP3UTGp_7oQOfRxvyfoYHMwt-s6RzaTOuSdcHaBmMysXz66JMvpNPbYQiV9?purpose=fullsize)

```bash
# List EC2 instances
aws ec2 describe-instances

# List instance IDs and states
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId,State.Name]" \
  --output table

# Launch EC2 instance
aws ec2 run-instances \
  --image-id ami-xxxxxxxx \
  --instance-type t2.micro \
  --key-name my-key \
  --security-group-ids sg-xxxxxxxx \
  --subnet-id subnet-xxxxxxxx \
  --min-count 1 \
  --max-count 1

# Stop instance
aws ec2 stop-instances --instance-ids i-xxxxxxxx

# Start instance
aws ec2 start-instances --instance-ids i-xxxxxxxx

# Reboot instance
aws ec2 reboot-instances --instance-ids i-xxxxxxxx

# Terminate instance
aws ec2 terminate-instances --instance-ids i-xxxxxxxx

# Describe security groups
aws ec2 describe-security-groups

# List key pairs
aws ec2 describe-key-pairs
```

### 4\. S3 commands

![Understanding Amazon S3: Scalable Object Storage in AWS | by RITIKA GAURKHEDE | Medium](https://images.openai.com/static-rsc-4/m_bxXrgRipGXF8HW-gjO9o11gk0tVDhACtGmIaT-M91ZfpbKyMfF6qEBhv_GAIafZsg2ZjIvWCaeHiCcOk8XcW8uEwlPww46lHVn3Zzlf_e7xcGofovpEFm3fyoe-Ja1LZnX67Uv4EoM4SlIirLUJBHyQMbbOIGC_SiZBDGzp2OftRjG5D1wnL66ZdDqJkNL?purpose=fullsize)

```bash
# List buckets
aws s3 ls

# Create bucket (example region)
aws s3 mb s3://my-demo-bucket-12345 \
  --region ap-south-1

# Upload file
aws s3 cp file.txt s3://my-demo-bucket-12345/

# Download file
aws s3 cp s3://my-demo-bucket-12345/file.txt .

# Upload directory
aws s3 cp ./project s3://my-demo-bucket-12345/project/ \
  --recursive

# Synchronize directory
aws s3 sync ./project s3://my-demo-bucket-12345/project/

# List bucket contents
aws s3 ls s3://my-demo-bucket-12345/

# Delete file
aws s3 rm s3://my-demo-bucket-12345/file.txt

# Delete bucket contents
aws s3 rm s3://my-demo-bucket-12345 --recursive

# Delete empty bucket
aws s3 rb s3://my-demo-bucket-12345
```

### 5\. VPC and networking commands

```bash
# List VPCs
aws ec2 describe-vpcs

# List subnets
aws ec2 describe-subnets

# List route tables
aws ec2 describe-route-tables

# List internet gateways
aws ec2 describe-internet-gateways

# List NAT gateways
aws ec2 describe-nat-gateways

# List security groups
aws ec2 describe-security-groups

# List network interfaces
aws ec2 describe-network-interfaces
```

### 6\. RDS database commands

```bash
# List databases
aws rds describe-db-instances

# Get database details
aws rds describe-db-instances \
  --db-instance-identifier my-database

# Start database
aws rds start-db-instance \
  --db-instance-identifier my-database

# Stop database
aws rds stop-db-instance \
  --db-instance-identifier my-database

# Create database snapshot
aws rds create-db-snapshot \
  --db-instance-identifier my-database \
  --db-snapshot-identifier my-db-backup
```

### 7\. ECR – Container registry

Useful when deploying Spring Boot or microservices using Docker and Kubernetes.

```bash
# List repositories
aws ecr describe-repositories

# Create repository
aws ecr create-repository \
  --repository-name springboot-app

# Login to ECR
aws ecr get-login-password --region ap-south-1 |
docker login --username AWS --password-stdin \
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com

# Build image
docker build -t springboot-app .

# Tag image
docker tag springboot-app:latest \
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/springboot-app:latest

# Push image
docker push \
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/springboot-app:latest

# List images
aws ecr list-images --repository-name springboot-app
```

### 8\. EKS – Kubernetes commands

```bash
# List EKS clusters
aws eks list-clusters

# Create kubeconfig entry
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name my-cluster

# List clusters with details
aws eks describe-cluster \
  --name my-cluster \
  --region ap-south-1

# List node groups
aws eks list-nodegroups --cluster-name my-cluster

# Describe node group
aws eks describe-nodegroup \
  --cluster-name my-cluster \
  --nodegroup-name my-nodegroup
```

After connecting:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get services -A
kubectl get deployments -A
```

### 9\. CloudWatch commands

```bash
# List log groups
aws logs describe-log-groups

# List log streams
aws logs describe-log-streams \
  --log-group-name /aws/lambda/my-function

# Read log events
aws logs get-log-events \
  --log-group-name /aws/lambda/my-function \
  --log-stream-name STREAM_NAME

# List alarms
aws cloudwatch describe-alarms

# Get CPU utilization metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxxxxxxx \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z \
  --period 3600 \
  --statistics Average
```

### 10\. Lambda commands

```bash
# List functions
aws lambda list-functions

# Get function details
aws lambda get-function \
  --function-name my-function

# Invoke function
aws lambda invoke \
  --function-name my-function \
  output.json

# Update function code
aws lambda update-function-code \
  --function-name my-function \
  --zip-file fileb://function.zip
```

### 11\. Useful global AWS CLI options

These options work with most AWS CLI commands.

| Option         | Purpose                                     |
| -------------- | ------------------------------------------- |
| --region       | Specify AWS region                          |
| --profile      | Select credentials profile                  |
| --output json  | JSON output                                 |
| --output table | Table output                                |
| --output text  | Text output                                 |
| --query        | Filter response using JMESPath              |
| --dry-run      | Check supported operation without executing |
| --help         | Show command help                           |

Example:

```bash
aws ec2 describe-instances \
  --region ap-south-1 \
  --output table
```

