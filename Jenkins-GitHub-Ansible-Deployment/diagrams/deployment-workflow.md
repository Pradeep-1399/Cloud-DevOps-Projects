# Jenkins–GitHub–Ansible deployment workflow

> Architecture diagram for the documented project workflow.

```mermaid
flowchart LR
    A[Developer updates webpage] --> B[GitHub repository]
    B -->|Source checkout / webhook trigger| C[Jenkins pipeline]
    C --> D[Groovy stages]
    D --> E[Ansible playbook]
    E --> F[Target Linux web server]
    F --> G[Deployed webpage]
    C --> H[Build logs and status]
    G --> I[Browser validation]
```

The diagram describes the workflow. Replace labels or stages if your actual lab used a different trigger or deployment target.
