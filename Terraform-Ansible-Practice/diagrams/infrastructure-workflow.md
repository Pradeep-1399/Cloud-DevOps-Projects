# Terraform and Ansible workflow

```mermaid
flowchart TD
    A[Terraform configuration] --> B[terraform init]
    B --> C[terraform plan]
    C --> D[terraform apply]
    D --> E[AWS infrastructure]
    E --> F[Ansible inventory]
    F --> G[Ansible playbooks]
    G --> H[Configured Linux host]
    H --> I[Validation]
    I --> J[terraform destroy when lab is complete]
```
