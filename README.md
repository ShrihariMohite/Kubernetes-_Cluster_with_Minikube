# Kubernetes Cluster Deployment with Minikube

## Objective
Deploy and manage applications in Kubernetes locally using Minikube, kubectl, and Docker.

## Tools
- Minikube
- kubectl
- Docker

## Steps Performed

### 1. Setup
- Launched Ubuntu EC2 instance.
- Installed Docker, kubectl, and Minikube.

### 2. Start Minikube
```bash
minikube start --driver=docker
kubectl get nodes

