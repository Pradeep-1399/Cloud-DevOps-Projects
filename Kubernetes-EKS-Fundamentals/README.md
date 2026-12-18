# Kubernetes Application Deployment on Amazon EKS

## Project overview

This project documents a containerized application deployment architecture for Amazon Elastic Kubernetes Service (EKS), using Amazon ECR for image storage and Kubernetes resources to manage application workloads.

## Technologies

Docker · Amazon ECR · Amazon EKS · Kubernetes · YAML · kubectl

## Deployment architecture

See the [EKS deployment diagram](./diagrams/eks-deployment.md).

## Deployment configuration

- [Kubernetes Deployment manifest](./deployment.yaml) – defines the application workload, replica count, and HTTP health probes.
- [Kubernetes Service manifest](./service.yaml) – defines application networking and external service exposure.

The manifests use a configurable container image reference and Kubernetes resource definitions to describe the application deployment.

## Implementation areas

1. Build and tag a container image for the application.
2. Store and manage the container image in Amazon ECR.
3. Connect the Kubernetes environment to the required container image.
4. Define application workloads using Kubernetes Deployments.
5. Configure application networking through Kubernetes Services.
6. Apply health probes and replica settings for workload management.
7. Manage resources and inspect deployment status using kubectl.

## Validation commands

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl rollout status deployment/sample-web
kubectl describe deployment sample-web
```

## Project outcome

A documented container-to-EKS deployment workflow covering image management, Kubernetes Deployments and Services, application health configuration, and cluster resource management.
