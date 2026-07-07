# Vaultwarden on Kubernetes

A production-style Kubernetes deployment of Vaultwarden using Minikube.

## Project Overview

This project demonstrates how to deploy a containerized application on Kubernetes using:

- Kubernetes Deployment
- Namespace
- Persistent Volume Claim
- Service (NodePort)
- Docker
- Minikube
- kubectl

The project was built to practice Kubernetes fundamentals and simulate a real DevOps deployment workflow.

---

## Architecture

```
                Browser
                    │
             NodePort Service
                    │
              Vaultwarden Pod
                    │
               Deployment
                    │
      Persistent Volume Claim
                    │
           Kubernetes Cluster
                (Minikube)
```

---

## Technologies Used

- Ubuntu 24.04
- Docker
- Kubernetes
- Minikube
- kubectl
- Git
- GitHub

---

## Kubernetes Resources

| Resource | Purpose |
|----------|---------|
| Namespace | Resource isolation |
| Deployment | Manages Pods |
| Pod | Runs Vaultwarden container |
| Service | Exposes application |
| PVC | Persistent storage |

---

## Deployment

```bash
kubectl apply -f namespace.yaml
kubectl apply -f pvc.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

---

## Verification

```bash
kubectl get all -n vaultwarden

kubectl get pvc -n vaultwarden
```

---

## Access

```bash
minikube service vaultwarden-service -n vaultwarden
```

---

## Useful Commands

View Pods

```bash
kubectl get pods -n vaultwarden
```

Logs

```bash
kubectl logs <pod-name> -n vaultwarden
```

Describe Pod

```bash
kubectl describe pod <pod-name> -n vaultwarden
```

---

## Future Improvements

- Deploy on AWS EC2 using K3s
- Deploy on Amazon EKS
- Add Ingress
- Configure HTTPS with cert-manager
- GitHub Actions CI/CD
- Prometheus Monitoring
- Grafana Dashboards

---

## Author

Samriddhi Kasaju
