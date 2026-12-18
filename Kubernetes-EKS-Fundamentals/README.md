# Kubernetes Application Deployment on Amazon EKS

## Project overview

Containerized a sample application and deployed it to Kubernetes on Amazon EKS. The project covers the container image workflow, Kubernetes workload resources, service exposure, application management, and deployment validation.

## Technologies

Docker · Amazon ECR · Amazon EKS · Kubernetes · kubectl · YAML

## Implementation

1. Prepared the sample application and built a Docker image.
2. Tagged the image and pushed it to Amazon Elastic Container Registry (ECR).
3. Created and accessed the Amazon EKS cluster.
4. Defined Kubernetes Deployment manifests to manage application Pods and replicas.
5. Configured Kubernetes Services to provide application connectivity.
6. Used ConfigMaps and Secrets for application configuration where required.
7. Exposed the application using the configured service access method.
8. Used kubectl to inspect resources, check rollout status, and troubleshoot deployment issues.
9. Practised scaling and rolling updates and reviewed application health.

## Kubernetes resources and concepts

Pods · ReplicaSets · Deployments · Services · ConfigMaps · Secrets · Health Probes · Scaling · Rolling Updates

## Outcome

Deployed a containerized application to a managed Kubernetes environment and applied core container orchestration and application management concepts.

