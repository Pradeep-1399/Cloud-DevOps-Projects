# AWS highly available web application architecture

```mermaid
flowchart TB
    U[Users] --> ALB[Application Load Balancer]
    subgraph VPC[Custom VPC across Availability Zones]
      subgraph AZ1[Availability Zone A]
        P1[Public subnet]
        S1[Private subnet]
        EC1[EC2 web instance]
      end
      subgraph AZ2[Availability Zone B]
        P2[Public subnet]
        S2[Private subnet]
        EC2[EC2 web instance]
      end
      ALB --- P1
      ALB --- P2
      ASG[Auto Scaling Group] --> EC1
      ASG --> EC2
    end
    EC1 --> CW[CloudWatch]
    EC2 --> CW
    EC1 --> S3[S3 storage]
    EC2 --> S3
    IAM[IAM roles and policies] -. access control .-> EC1
    IAM -. access control .-> EC2
```

Conceptual diagram of the architecture described in this project. Adapt subnet routing and resource placement to match the actual AWS lab.
