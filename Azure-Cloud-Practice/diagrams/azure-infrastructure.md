# Azure infrastructure and application hosting

```mermaid
flowchart TB
    RG[Azure Resource Group] --> VNET[Virtual Network]
    VNET --> SUB[Subnet]
    NSG[Network Security Group] --> SUB
    SUB --> VM[Azure Virtual Machine]
    VM --> WEB[Hosted web application]
    RG --> ST[Storage Account / Blob Storage]
    RG --> MON[Azure Monitor]
    VM --> MON
```

Conceptual diagram of the Azure resources covered by the project. Adjust it to the exact resources used in your deployment.
