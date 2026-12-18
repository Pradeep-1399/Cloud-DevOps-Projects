# Kubernetes deployment workflow

```mermaid
flowchart LR
    A[Application source] --> B[Docker build]
    B --> C[Container image]
    C --> D[Amazon ECR]
    D --> E[Amazon EKS cluster]
    E --> F[Kubernetes Deployment]
    F --> G[Pods]
    G --> H[Kubernetes Service]
    H --> I[Application access]
    J[kubectl] --> E
```
