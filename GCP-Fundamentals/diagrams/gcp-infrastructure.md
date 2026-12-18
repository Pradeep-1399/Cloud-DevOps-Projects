# Google Cloud infrastructure and GKE workflow

```mermaid
flowchart TB
    PROJ[Google Cloud Project] --> IAM[IAM roles and permissions]
    PROJ --> VPC[VPC network]
    VPC --> FW[Firewall rules]
    VPC --> GCE[Compute Engine VM]
    PROJ --> GCS[Cloud Storage]
    PROJ --> GKE[Google Kubernetes Engine]
    GKE --> POD[Application workloads]
    PROJ --> OPS[Cloud Logging and Monitoring]
    GCE --> OPS
    GKE --> OPS
```

Conceptual diagram of the Google Cloud services covered in this project. Update it to match the resources used in the actual lab.
