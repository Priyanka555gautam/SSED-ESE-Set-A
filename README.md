# Online Bookstore — Full-Stack Kubernetes Deployment & Monitoring (Set A — AI316B)

A full-stack Online Bookstore application (React/Vite frontend, Node.js/Express backend, PostgreSQL database) containerized with Docker, deployed on a local Kubernetes (Kind) cluster, and monitored using Prometheus and Grafana.

## Architecture & Images
- **Frontend:** React + Vite + Nginx (`priyanka555gautam/bookstore-frontend:1.0`, port `80`, NodePort `30080`)
- **Backend:** Node.js + Express + `prom-client` (`priyanka555gautam/bookstore-backend:1.0`, port `3000`, `/metrics` endpoint)
- **Database:** PostgreSQL (`postgres:15-alpine`, port `5432`) with persistent storage (`postgres-pvc`, `1Gi`)
- **Kubernetes Namespace:** `bookstore` (application) and `monitoring` (Prometheus & Grafana)

## Q1: Kubernetes Deployment
All manifests are located under `k8s/`:
- `01-namespace.yaml` — `bookstore` namespace
- `02-configmap-secret.yaml` — ConfigMap (`bookstore-config`) and Secret (`bookstore-secret`)
- `03-pvc.yaml` — PersistentVolumeClaim (`postgres-pvc`, `1Gi`, `RWO`)
- `04-database.yaml` — PostgreSQL Deployment (1 replica) & ClusterIP Service
- `05-backend.yaml` — Backend Deployment (2 replicas, readiness/liveness probes, Prometheus annotations) & ClusterIP Service
- `06-frontend.yaml` — Frontend Deployment (2 replicas) & NodePort Service (`30080`)

### Deploy & Verify
```powershell
kubectl apply -f k8s/
kubectl get all -n bookstore
kubectl get pvc -n bookstore
kubectl port-forward svc/frontend -n bookstore 8080:80
