# Terraform Basics for DevOps / SRE / Platform Engineers 

Terraform is an open-source Infrastructure as Code (IaC) tool used to provision and manage cloud and on-prem infrastructure using declarative configuration files.

---

## Table of Contents

- What is Terraform
- Key Concepts
- Installation
- Basic Commands
- Project Structure
- Example Configuration
- Terraform Workflow
- Best Practices
- Common Commands Cheat Sheet

---

# What is Terraform

Terraform allows you to:

- Define infrastructure using code
- Automate provisioning
- Manage infrastructure lifecycle
- Maintain consistency across environments

---

# Key Concepts

## Provider

A provider is responsible for managing resources in a specific platform.

Examples:

- AWS
- Azure
- Google Cloud

```hcl
provider "aws" {
  region = "us-east-1"
}
```

---

## Resource

A resource defines a piece of infrastructure.

```hcl
resource "aws_instance" "example" {
  ami           = "ami-123456"
  instance_type = "t2.micro"
}
```

---

## Variables

Used to make configurations reusable.

```hcl
variable "instance_type" {
  default = "t2.micro"
}
```

---

## Output

Displays useful information after execution.

```hcl
output "instance_id" {
  value = aws_instance.example.id
}
```

---

## State

Terraform keeps track of infrastructure in a **state file**.

```
terraform.tfstate
```

---

# Installation

Download Terraform from:

https://developer.hashicorp.com/terraform/downloads

Verify installation:

```bash
terraform version
```

---

# Basic Commands

## Initialize Terraform

```bash
terraform init
```

## Validate Configuration

```bash
terraform validate
```

## Format Code

```bash
terraform fmt
```

## Plan Changes

```bash
terraform plan
```

## Apply Changes

```bash
terraform apply
```

## Destroy Infrastructure

```bash
terraform destroy
```

---

# Project Structure

Example structure:

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
└── terraform.tfvars
```

---

# Example Configuration

## provider.tf

```hcl
provider "aws" {
  region = "us-east-1"
}
```

## main.tf

```hcl
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t2.micro"
}
```

## variables.tf

```hcl
variable "instance_type" {
  default = "t2.micro"
}
```

## outputs.tf

```hcl
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

---

# Terraform Workflow

Typical workflow:

```bash
terraform init
terraform plan
terraform apply
```

Destroy when no longer needed:

```bash
terraform destroy
```

---

# Best Practices

- Use version control (Git)
- Avoid hardcoding values
- Use variables and outputs
- Use modules for reuse
- Store state remotely (S3, etc.)
- Use `terraform fmt` regularly

---

# Common Commands Cheat Sheet

| Command | Description |
|--------|-------------|
| terraform init | Initialize project |
| terraform plan | Preview changes |
| terraform apply | Apply changes |
| terraform destroy | Remove resources |
| terraform validate | Validate config |
| terraform fmt | Format code |

---

# Conclusion

Terraform simplifies infrastructure management by enabling:

- Automation
- Consistency
- Scalability

It is a core tool for modern DevOps, SRE, and Platform Engineering workflows. 

# Author

- Eknatha Reddy Puli
