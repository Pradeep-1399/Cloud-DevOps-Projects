# Infrastructure Automation Using Terraform & Ansible

## Project overview

Automated cloud infrastructure provisioning and Linux configuration by combining Terraform Infrastructure as Code (IaC) with Ansible configuration management. Terraform defines the infrastructure resources, while Ansible handles host configuration and application setup.

## Technologies

Terraform · AWS Provider · Ansible · Linux · Git

## Terraform implementation

- Installed and configured Terraform and defined the AWS provider.
- Created reusable configuration using resources, variables, and outputs.
- Defined AWS infrastructure components, including networking, EC2 instances, and security groups.
- Executed the infrastructure lifecycle with terraform init, terraform plan, terraform apply, and terraform destroy.
- Reviewed outputs and validated provisioned resources.

## Ansible implementation

- Configured Ansible and prepared inventory files for managed hosts.
- Used ad-hoc commands to perform administration tasks.
- Created playbooks with variables and reusable roles.
- Automated Linux package installation and service configuration.
- Connected Ansible configuration tasks with the provisioned Linux environment.

## Workflow

1. Define infrastructure in Terraform configuration files.
2. Initialize the working directory and review the execution plan.
3. Provision the required AWS resources.
4. Configure managed hosts through Ansible inventories and playbooks.
5. Validate the configuration and clean up resources when required.

## Outcome

Applied Infrastructure as Code and configuration management to reduce repetitive manual setup and make infrastructure provisioning and Linux configuration repeatable.

