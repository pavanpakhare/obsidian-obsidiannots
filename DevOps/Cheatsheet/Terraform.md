### Terraform Cheatsheet

A practical Terraform command and syntax reference for DevOps, AWS, Kubernetes, and infrastructure automation.

### 1\. Terraform basics

Terraform is an Infrastructure as Code (IaC) tool used to create and manage infrastructure using configuration files (`.tf`).

| Concept     | Meaning                                   |
| ----------- | ----------------------------------------- |
| Provider    | AWS, Azure, GCP, Kubernetes               |
| Resource    | Infrastructure to create                  |
| Data source | Fetch existing infrastructure information |
| Variable    | Input value                               |
| Output      | Display resource information              |
| State       | Tracks managed infrastructure             |
| Module      | Reusable Terraform configuration          |
| Backend     | Stores Terraform state                    |

### 2\. Installation and version

```bash
# Check version
terraform version

# Check installed providers
terraform providers

# Format files
terraform fmt

# Validate configuration
terraform validate

# Initialize project
terraform init
```

### 3\. Essential Terraform commands

Must know for interviews

| Command             | Purpose                       |
| ------------------- | ----------------------------- |
| terraform init      | Initialize project            |
| terraform fmt       | Format .tf files              |
| terraform validate  | Validate configuration        |
| terraform plan      | Preview changes               |
| terraform apply     | Create/update infrastructure  |
| terraform destroy   | Delete managed infrastructure |
| terraform show      | Show current state            |
| terraform output    | Display outputs               |
| terraform providers | List providers                |
| terraform graph     | Generate dependency graph     |

### Common workflow

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

Use `terraform apply -auto-approve` to skip the interactive approval prompt. Use carefully.

### 4\. Terraform project structure

```text
terraform-project/
│
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── versions.tf
└── modules/
    └── ec2/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### 5\. Provider configuration

Example: AWS provider.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

Use AWS credentials through environment variables, AWS CLI profiles, or IAM roles instead of hardcoding credentials.

### 6\. Resource syntax

Basic syntax:

```hcl
resource "PROVIDER_RESOURCE" "LOCAL_NAME" {
  argument = "value"
}
```

Example: Create AWS EC2 instance.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

### 7\. Variables

`variables.tf`

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

`main.tf`

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = var.instance_type
}
```

`terraform.tfvars`

```hcl
instance_type = "t3.small"
```

Variable types:

```hcl
variable "name" {
  type = string
}

variable "count" {
  type = number
}

variable "enabled" {
  type = bool
}

variable "ports" {
  type = list(number)
}

variable "tags" {
  type = map(string)
}
```

### 8\. Outputs

```hcl
output "instance_id" {
  value = aws_instance.web.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

Commands:

```bash
terraform output
terraform output public_ip
terraform output -json
```

### 9\. Locals

Locals are reusable expressions within a configuration.

```hcl
locals {
  project_name = "my-app"
  environment  = "dev"
  common_tags = {
    Project = "my-app"
    Env     = "dev"
  }
}

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"
  tags          = local.common_tags
}
```

### 10\. Count and for_each

Count: Create multiple identical or similar resources.

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

for_each: Create resources from a map or set.

```hcl
variable "instances" {
  default = {
    dev  = "t3.micro"
    test = "t3.small"
    prod = "t3.medium"
  }
}

resource "aws_instance" "web" {
  for_each      = var.instances
  ami           = "ami-xxxxxxxx"
  instance_type = each.value

  tags = {
    Name = each.key
  }
}
```

| count                                | for_each                                     |
| ------------------------------------ | -------------------------------------------- |
| Uses numeric index                   | Uses keys                                    |
| Good for fixed copies                | Good for named resources                     |
| Index changes can cause replacements | Stable keys help avoid unwanted replacements |

You cannot use both in the same resource block. HashiCorp Developer +1

### 11\. Data sources

Fetch information about existing AWS infrastructure.

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true

  owners = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-*"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

Difference:

* `resource` → Creates or manages infrastructure.

* `data` → Reads existing infrastructure.

### 12\. Dependencies

Terraform automatically detects dependencies when one resource references another.

```hcl
resource "aws_security_group" "web" {
  name = "web-sg"
}

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  vpc_security_group_ids = [
    aws_security_group.web.id
  ]
}
```

Explicit dependency:

```hcl
depends_on = [
  aws_security_group.web
]
```

### 13\. Lifecycle rules

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
    ignore_changes        = [tags]
  }
}
```

| Rule                  | Purpose                                           |
| --------------------- | ------------------------------------------------- |
| create_before_destroy | Create replacement before deleting old resource   |
| prevent_destroy       | Prevent destruction through Terraform             |
| ignore_changes        | Ignore changes to selected attributes             |
| replace_triggered_by  | Trigger replacement when another resource changes |

HashiCorp Developer +1

### 14\. Modules

Modules help reuse Terraform code.

```hcl
module "ec2" {
  source = "./modules/ec2"

  instance_type = "t3.micro"
}
```

Module directory:

```text
modules/
└── ec2/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

Remote module example:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.21.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```

HashiCorp Developer +1

### 15\. State management

Terraform state tracks the relationship between configuration and real infrastructure.

Default state file:

```text
terraform.tfstate
```

Useful commands:

```bash
# List resources
terraform state list

# Show resource details
terraform state show aws_instance.web

# Move resource address
terraform state mv OLD NEW

# Remove resource from state tracking
terraform state rm aws_instance.web

# Pull current state
terraform state pull

# Push state
terraform state push terraform.tfstate
```

Important: `terraform state rm` does not delete the actual AWS resource. It only removes Terraform's tracking of it.

### 16\. Import existing resources

Import an existing AWS EC2 instance:

```bash
terraform import aws_instance.web i-123456789
```

Modern configuration-based import:

```hcl
import {
  to = aws_instance.web
  id = "i-123456789"
}
```

Then:

```bash
terraform plan
terraform apply
```

HashiCorp Developer

### 17\. Workspaces

Workspaces maintain separate state instances for the same configuration.

```bash
# List workspaces
terraform workspace list

# Create workspace
terraform workspace new dev

# Select workspace
terraform workspace select dev

# Show current workspace
terraform workspace show

# Delete workspace
terraform workspace delete dev
```

Useful for simple environment separation, but separate root configurations or repositories may be better for strongly isolated production environments.

### 18\. Backend configuration

Example: AWS S3 remote backend.

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Initialize:

```bash
terraform init
```

Benefits:

* Shared state across team members.

* Centralized state storage.

* State locking to avoid concurrent modifications.

* Better collaboration.

Never commit state files or credentials to GitHub.

### 19\. Terraform expressions

| Expression           | Example                               |
| -------------------- | ------------------------------------- |
| Variable             | var.name                              |
| Local                | local.name                            |
| Resource reference   | aws_instance.web.id                   |
| Data reference       | data.aws_ami.ubuntu.id                |
| Conditional          | var.env == "prod" ? "large" : "small" |
| String interpolation | "app-${var.env}"                      |
| List index           | var.names[0]                          |
| Map lookup           | var.tags["Env"]                       |
| Length               | length(var.names)                     |
| Merge                | merge(local.tags, var.tags)           |
| For expression       | [for x in var.names : upper(x)]       |

### 20\. Useful command flags

```bash
# Save execution plan
terraform plan -out=tfplan

# Apply saved plan
terraform apply tfplan

# Use custom variable file
terraform plan -var-file="prod.tfvars"

# Auto approve
terraform apply -auto-approve

# Destroy specific resource (careful)
terraform destroy -target=aws_instance.web

# Upgrade providers
terraform init -upgrade

# Detailed logging
TF_LOG=DEBUG terraform plan

# Generate JSON plan
terraform show -json tfplan
```

See the official [Terraform CLI command reference](https://docs.hashicorp.com/terraform/cli/commands?utm_source=chatgpt.com).

### 21\. Terraform with AWS and Kubernetes

Common resources you should recognize:

| AWS resource   | Terraform resource |
| -------------- | ------------------ |
| EC2            | aws_instance       |
| S3             | aws_s3_bucket      |
| VPC            | aws_vpc            |
| Subnet         | aws_subnet         |
| Security Group | aws_security_group |
| IAM Role       | aws_iam_role       |
| Load Balancer  | aws_lb             |
| EKS            | aws_eks_cluster    |
| RDS            | aws_db_instance    |

Kubernetes provider resources:

| Kubernetes object | Terraform resource       |
| ----------------- | ------------------------ |
| Namespace         | kubernetes_namespace_v1  |
| Deployment        | kubernetes_deployment_v1 |
| Service           | kubernetes_service_v1    |
| ConfigMap         | kubernetes_config_map_v1 |
| Secret            | kubernetes_secret_v1     |

### 22\. Terraform interview quick revision

| Interview question        | Short answer                                                        |
| ------------------------- | ------------------------------------------------------------------- |
| What is Terraform?        | Infrastructure as Code tool                                         |
| What is a provider?       | Plugin connecting Terraform to an API                               |
| What is a resource?       | Infrastructure managed by Terraform                                 |
| What is state?            | Mapping of configuration to real resources                          |
| What is terraform init?   | Initializes working directory                                       |
| What is terraform plan?   | Previews infrastructure changes                                     |
| What is terraform apply?  | Applies infrastructure changes                                      |
| What is a module?         | Reusable Terraform configuration                                    |
| What is a backend?        | Stores Terraform state                                              |
| What is drift?            | Difference between actual infrastructure and expected configuration |
| What is depends_on?       | Explicit dependency declaration                                     |
| What is for_each?         | Creates multiple named resource instances                           |
| What is count?            | Creates multiple indexed resource instances                         |
| What is terraform import? | Brings existing resources under Terraform management                |
| What is locking?          | Prevents conflicting state modifications                            |

### 23\. Most important commands to memorize

### Terraform command revision

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy

terraform state list
terraform state show RESOURCE
terraform output
terraform import ADDRESS ID

terraform workspace list
terraform workspace new dev
terraform workspace select dev
```

 