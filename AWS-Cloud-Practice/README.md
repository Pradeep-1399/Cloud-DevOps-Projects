# AWS – Highly Available Web Application Architecture

## Project overview

Designed a highly available web application infrastructure on Amazon Web Services using a custom VPC, multi-AZ subnet architecture, EC2 instances, an Application Load Balancer, and Auto Scaling. Supporting services provide identity and access management, object storage, and infrastructure monitoring.

## Architecture

See the [AWS web application architecture](./diagrams/aws-web-architecture.md).

## AWS services

VPC · Public and private subnets · EC2 · Application Load Balancer · Auto Scaling Group · IAM · Security Groups · S3 · CloudWatch

## Solution design

- A custom VPC provides an isolated network environment.
- Public and private subnets organize resources across multiple Availability Zones.
- EC2 instances provide the application compute layer.
- An Application Load Balancer distributes incoming application traffic.
- An Auto Scaling Group manages application capacity based on configured scaling policies.
- IAM roles and security groups define access permissions and network traffic controls.
- S3 provides object storage, while CloudWatch supports metrics and monitoring.

## Implementation components

1. VPC and subnet design across Availability Zones.
2. Route table and security group configuration.
3. EC2 compute configuration for the web application.
4. Application Load Balancer and target group design.
5. Auto Scaling Group configuration for application capacity.
6. IAM permissions and S3 storage integration.
7. CloudWatch metrics and infrastructure monitoring.
8. Application access validation through the load balancer endpoint.

## Project outcome

A scalable AWS web application architecture demonstrating cloud networking, compute, load balancing, automatic scaling, identity management, storage, and monitoring.
