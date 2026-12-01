# Terraform Azure Infrastructure Lab

## Project Overview

This project demonstrates practical experience with Terraform and Infrastructure as Code (IaC) using Microsoft Azure.

The objective was to provision and manage basic Azure infrastructure resources through declarative Terraform configuration files.

## Technology Stack

- Terraform CLI
- Microsoft Azure
- Azure Resource Manager (AzureRM) Provider
- Azure CLI
- Windows PowerShell
- HCL (HashiCorp Configuration Language)

## Infrastructure Provisioned

The Terraform configuration defines:

- An Azure Resource Group.
- An Azure Virtual Network.
- A virtual network address space of `10.0.0.0/16`.
- Resource tags for environment and team identification.

## Project Structure

```text
.
├── main.tf
├── variables.tf
├── outputs.tf
├── .gitignore
└── .terraform.lock.hcl
```

## Terraform Operations Practised

The project involved:

- `terraform init` – Initialize the working directory and download providers.
- `terraform fmt` – Format Terraform configuration files.
- `terraform validate` – Validate configuration syntax.
- `terraform apply` – Provision Azure infrastructure.
- `terraform state list` – Inspect managed infrastructure resources.
- `terraform destroy` – Remove provisioned infrastructure.

## Configuration Management

Input variables were used to configure the resource group name.

Terraform outputs were configured to expose the resource group ID.

The AzureRM provider was configured using Azure CLI authentication.

## Infrastructure Lifecycle

The project included provisioning, inspecting, modifying and destroying Azure resources.

The infrastructure was managed locally through Terraform CLI and Windows PowerShell.

## HCP Terraform

HCP Terraform organization and workspace integration was explored but not successfully completed. The published configuration therefore uses local Terraform execution.

## Security Considerations

- Azure authentication was handled through Azure CLI.
- Terraform state files are excluded from version control.
- Local variable files and sensitive configuration files are excluded through `.gitignore`.
- Credentials and secrets must never be committed to the repository.

## Learning Outcomes

This project provided practical exposure to:

- Infrastructure as Code principles.
- Terraform configuration and provider management.
- Azure resource provisioning.
- Input variables and outputs.
- Terraform state inspection.
- Infrastructure lifecycle management.
- Cloud resource cleanup.

## Disclaimer

This is an educational project using Microsoft Azure resources. It is not a production infrastructure deployment.
