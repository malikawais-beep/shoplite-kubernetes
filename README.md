# ShopLite Kubernetes Deployment

## 1. Project Overview

ShopLite is a microservices-based application deployed on a Kubernetes cluster using Kind.

The application consists of:

- **Frontend:** Web interface served by Nginx.
- **Catalog:** Manages product information.
- **Inventory:** Manages product stock.
- **Orders:** Handles customer orders.
- **PostgreSQL:** Stores application data.

## 2. Architecture

```text
                  User
                   |
                   v
              Frontend
                   |
          -------------------
          |        |        |
          v        v        v
       Catalog  Inventory  Orders
          |        |        |
          ---------+---------
                   |
                   v
              PostgreSQL
```

## 3. Technologies Used

- Kubernetes
- Kind
- Docker
- kubectl
- AWS Elastic Container Registry (ECR)
- PostgreSQL
- Nginx

## 4. Container Images

Application images are stored in AWS ECR.

**AWS Region:** `ap-southeast-2`

**Registry:**
`106360388194.dkr.ecr.ap-southeast-2.amazonaws.com`

Images:

- `shop-frontend:1.0.0`
- `shop-catalog:1.0.0`
- `shop-inventory:1.0.0`
- `shop-orders:1.0.0`

## 5. Repository Structure

```text
shoplite-kubernetes/
├── namespace/
├── config/
├── database/
├── catalog/
├── inventory/
├── orders/
├── frontend/
├── 50-network-policies.yaml
└── README.md
```

## 6. Prerequisites

Before deploying, ensure that the following tools are installed and working:

- Docker
- Kind
- kubectl

The Kubernetes cluster must be running.

The following resources must be configured before deploying the application:

- Namespace: `shoplite`
- Database Secret: `shoplite-db`
- ECR image pull Secret: `ecr-pull`

**Security:** Never commit real passwords, AWS credentials, access keys, or private keys to GitHub.

## 7. Deployment Instructions

Run the following commands from the repository root directory.

### Step 1: Create the namespace

```bash
kubectl apply -f namespace/
```

### Step 2: Apply application configuration

```bash
kubectl apply -f config/
```

### Step 3: Deploy PostgreSQL

```bash
kubectl apply -f database/
```

### Step 4: Deploy backend services

```bash
kubectl apply -f catalog/
kubectl apply -f inventory/
kubectl apply -f orders/
```

### Step 5: Deploy the frontend

```bash
kubectl apply -f frontend/
```

### Step 6: Apply NetworkPolicies

```bash
kubectl apply -f 50-network-policies.yaml
```

## 8. Verify the Deployment

Check cluster nodes:

```bash
kubectl get nodes
```

Check deployments:

```bash
kubectl get deployments -n shoplite
```

Check Pods:

```bash
kubectl get pods -n shoplite
```

Check Services:

```bash
kubectl get services -n shoplite
```

Check persistent storage:

```bash
kubectl get pvc -n shoplite
kubectl get pv
```

Check NetworkPolicies:

```bash
kubectl get networkpolicies -n shoplite
```

## 9. Access the Frontend

Forward the frontend Service to local port 8080:

```bash
kubectl port-forward -n shoplite service/frontend 8080:80
```

Keep this terminal running.

Open another terminal and test the frontend:

```bash
curl -I -H "Host: shoplite.test" http://localhost:8080
```

A successful response should return:

```text
HTTP/1.1 200 OK
```

## 10. Useful Kubernetes Commands

Describe a Pod:

```bash
kubectl describe pod <pod-name> -n shoplite
```

View Pod logs:

```bash
kubectl logs <pod-name> -n shoplite
```

Describe a Deployment:

```bash
kubectl describe deployment <deployment-name> -n shoplite
```

Check all resources in the namespace:

```bash
kubectl get all -n shoplite
```

## 11. Persistent Storage

PostgreSQL uses a PersistentVolumeClaim (PVC) to store database data.

This allows database data to remain available when the PostgreSQL Pod is restarted, provided the persistent volume is retained.

Check storage:

```bash
kubectl get pvc -n shoplite
kubectl get pv
```

## 12. Network Policies

NetworkPolicy manifests are included in:

`50-network-policies.yaml`

They define ingress and egress traffic rules for selected application components.

**Important limitation:** The current Kind cluster uses kindnet, which does not enforce Kubernetes NetworkPolicies. The policies can be created and inspected, but traffic isolation has not been verified in this environment.

## 13. Resource Configuration

Application workloads are configured with one replica each to fit the available resources in the local learning environment.

PostgreSQL runs as a single-replica StatefulSet.

## 14. Project Verification Checklist

- [ ] Kubernetes nodes are Ready.
- [ ] Application Deployments are available.
- [ ] Application Pods are Running and Ready.
- [ ] Kubernetes Services are created.
- [ ] PostgreSQL PVC is Bound.
- [ ] Frontend responds successfully.
- [ ] Backend API tests are completed.
- [ ] Database backup is created.
- [ ] NetworkPolicy manifests are applied.

## 15. Project Information

**Project:** ShopLite Kubernetes Deployment

**GitHub Repository:** `malikawais-beep/shoplite-kubernetes`

**AWS Region:** `ap-southeast-2`

**Container Registry:** AWS Elastic Container Registry (ECR)
