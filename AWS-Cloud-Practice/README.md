# AWS – Highly Available Web Application Deployment

## Architecture diagram

See the [AWS web application architecture](./diagrams/aws-web-architecture.md).

## Project overview

Designed and implemented a highly available web application infrastructure on AWS using a custom VPC, multi-AZ subnet architecture, EC2 instances, an Application Load Balancer, and Auto Scaling. Supporting services provide access control, storage, and monitoring.

## AWS services

VPC · Public and private subnets · EC2 · Application Load Balancer · Auto Scaling Group · IAM · Security Groups · S3 · CloudWatch

## Architecture

- A custom VPC provides an isolated network environment.
- Public and private subnets organize resources across multiple Availability Zones.
- EC2 instances host the sample web application.
- An Application Load Balancer distributes incoming application traffic.
- An Auto Scaling Group manages the EC2 fleet based on configured capacity and scaling policies.
- IAM roles and security groups control access to AWS resources and network traffic.
- S3 provides object storage, while CloudWatch supports metrics and monitoring.

## Implementation

1. Created the VPC and configured subnet networking across Availability Zones.
2. Configured route tables and security groups for the required traffic paths.
3. Provisioned EC2 instances and prepared the sample web application.
4. Configured the Application Load Balancer and target group.
5. Set up the Auto Scaling Group to manage application instances.
6. Applied IAM permissions and connected S3 storage where required.
7. Used CloudWatch to review infrastructure and application metrics.
8. Validated application access through the load balancer endpoint.

## Outcome

Implemented an AWS web application architecture using core networking, compute, load balancing, scaling, identity, storage, and monitoring services.

