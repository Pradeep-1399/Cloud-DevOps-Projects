# Infrastructure Automation Using Terraform & Ansible

## Project overview

This project combines Terraform Infrastructure as Code (IaC) with Ansible configuration management to define cloud infrastructure and automate Linux server configuration.

## Technologies

Terraform · AWS Provider · Ansible · Linux · YAML · Infrastructure as Code

## Infrastructure workflow

See the [Terraform–Ansible workflow diagram](./diagrams/infrastructure-workflow.md).

1. Configure the Terraform AWS provider and required variables.
2. Define AWS networking resources and security rules as code.
3. Initialize the Terraform working directory and review the execution plan.
4. Provision and manage infrastructure through Terraform lifecycle commands.
5. Organize managed hosts through an Ansible inventory.
6. Execute Ansible playbooks to configure Linux packages and services.

## Project configuration

- [Terraform AWS configuration](./main.tf.example)
- [Terraform variables](./variables.tf.example)
- [Terraform outputs](./outputs.tf.example)
- [Ansible Linux configuration playbook](./ansible/playbook.yml)

The Terraform configuration demonstrates AWS provider setup and network resource definitions, including a VPC, subnet, and security group. The Ansible playbook demonstrates package installation and Apache service configuration on a managed Linux host.

## Key implementation areas

- Terraform providers, resources, variables, and outputs
- Infrastructure lifecycle management with init, plan, apply, and destroy
- AWS networking and security group configuration
- Ansible inventories, ad-hoc commands, and playbooks
- Linux package management and service configuration
- Infrastructure provisioning and configuration management workflows

## Project outcome

A reusable Infrastructure as Code and configuration-management workflow that demonstrates how Terraform and Ansible organize cloud provisioning and Linux server administration.
