# Kubernetes Application Deployment on Amazon EKS

## Project overview

Containerized a sample application and documented its deployment workflow to Kubernetes on Amazon EKS.

## Deployment architecture

See the [EKS deployment diagram](./diagrams/eks-deployment.md).

## Repository evidence and reference files

- [Kubernetes Deployment manifest](./deployment.yaml) – sample Deployment with two replicas and HTTP health probes.
- [Kubernetes Service manifest](./service.yaml) – LoadBalancer service exposing the application.

> **Important:** Replace the sample ECR image URI with the image built and pushed for your AWS account. Confirm the EKS cluster, IAM permissions, networking, and load-balancer prerequisites before applying. These are reference manifests, not screenshots or proof of a particular cluster execution.

## Validation commands

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl rollout status deployment/sample-web
kubectl describe deployment sample-web
```

## Outcome

Documents a container-to-EKS deployment workflow using Docker, ECR, Kubernetes Deployments, Services, probes, and kubectl validation.
