# Kubernetes Multi-Tier Platform (Kind)

This repository defines a local Kubernetes platform running on Kind with three application tiers:

- Frontend web application
- Backend API service
- PostgreSQL data service

A gateway (Nginx) exposes the stack through a single NodePort endpoint.

## Repository Layout

```text
.
|-- cluster.yaml
|-- app/
|   |-- namespace.yaml
|   |-- frontend.yaml
|   |-- backend.yaml
|   `-- proxy.yaml
`-- metrics/
    `-- metrics.yaml
```

## Prerequisites

- Docker
- Kind
- kubectl

## 1) Create cluster

```bash
kind create cluster --config cluster.yaml
```

`cluster.yaml` maps Kind node port `30080` to host port `8080`.

## 2) Deploy metrics server (for HPA)

```bash
kubectl apply -f metrics/metrics.yaml
```

## 3) Create namespace and registry secret

```bash
kubectl apply -f app/namespace.yaml
kubectl create secret docker-registry gavinc-registry \
  --docker-server=registry.gavinc.be \
  --docker-username=<username> \
  --docker-password=<password> \
  -n platform
```

## 4) Deploy the application stack

```bash
kubectl apply -f app/backend.yaml
kubectl apply -f app/frontend.yaml
kubectl apply -f app/proxy.yaml
```

## 5) Validate

```bash
kubectl get pods -n platform
kubectl get svc -n platform
kubectl get hpa -n platform
```

Access the gateway at:

`http://localhost:8080`

## Cleanup

```bash
kind delete cluster --name platform-multi-node
```