# Infrastructure Automation Using Terraform & Ansible

## Project overview

Automated cloud infrastructure provisioning and Linux configuration by combining Terraform Infrastructure as Code (IaC) with Ansible configuration management.

## Workflow

See the [Terraform–Ansible workflow diagram](./diagrams/infrastructure-workflow.md).

## Repository evidence and reference files

- [Terraform AWS example](./main.tf.example)
- [Terraform variables](./variables.tf.example)
- [Terraform outputs](./outputs.tf.example)
- [Ansible Linux configuration playbook](./ansible/playbook.yml)

The Terraform example creates a VPC, subnet, and security group. The Ansible playbook installs and starts Apache on a managed Linux host.

> **Important:** These are reference configuration files prepared for documentation. Review AWS account settings, region, network ranges, SSH access, inventory, and security rules before applying. The example does not create an EC2 instance or an Internet Gateway/route, and is not a complete publicly reachable web deployment by itself. It is not a substitute for original execution logs or screenshots.

## Key skills demonstrated

Terraform provider configuration, resources, variables, outputs, infrastructure lifecycle commands, Ansible inventories, playbooks, Linux package management, and service configuration.
