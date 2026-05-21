# Hello World on AWS EKS

A simple nginx deployment on AWS EKS cluster.

## Live Demo

http://af7ed36f3754243109d11d7cf4f75956-1384700731.us-east-1.elb.amazonaws.com

## Infrastructure

- **Cluster:** AWS EKS
- **Nodes:** 2 x t3.micro
- **Deployment:** nginx:latest
- **Service:** LoadBalancer

## Files

- `deployment.yaml` - Kubernetes deployment
- `service.yaml` - LoadBalancer service

## Deploy Yourself

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```
