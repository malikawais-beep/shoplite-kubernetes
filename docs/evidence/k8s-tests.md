# ShopLite Kubernetes Test Evidence

## 1. Kubernetes Cluster

**Result: PASSED**

The Kind Kubernetes cluster was checked successfully.

- Kubernetes nodes reported `Ready`.
- Cluster contains one control-plane node and five worker nodes.
- Kubernetes version: v1.37.0.

Verification command:

```bash
kubectl get nodes
```

## 2. Application Deployments and Pods

**Result: PASSED**

The ShopLite application was deployed in the `shoplite` namespace.

The following Deployments were available:

- catalog
- frontend
- inventory
- orders

Each application Deployment was running one ready replica. PostgreSQL was running as a StatefulSet with one ready Pod.

Verification commands:

```bash
kubectl get deployments -n shoplite
kubectl get pods -n shoplite
```

## 3. Kubernetes Services

**Result: PASSED**

The application Services were created:

- frontend
- catalog
- inventory
- orders
- postgres

The frontend is exposed through a NodePort Service. Backend Services use internal ClusterIP communication.

Verification command:

```bash
kubectl get services -n shoplite
```

## 4. Frontend Connectivity

**Result: PASSED**

The frontend Service was accessed using Kubernetes port-forwarding.

Command:

```bash
kubectl port-forward -n shoplite service/frontend 8080:80
```

Test command:

```bash
curl -I -H "Host: shoplite.test" http://localhost:8080
```

Observed result:

```text
HTTP/1.1 200 OK
```

This confirmed that the frontend responded successfully.

## 5. Backend API Tests

**Result: PASSED**

The Catalog, Inventory, and Orders API health checks returned HTTP 200.

The Catalog products endpoint returned product data successfully.

An order creation request was also tested:

- Product ID: 1
- Quantity: 2
- Order creation response: HTTP 201
- Order total: 9000.00

The inventory quantity decreased from 20 to 18 after the order was created.

This confirmed that the order and inventory operations worked together.

## 6. Persistent Storage

**Result: PASSED**

PostgreSQL uses a PersistentVolumeClaim.

Observed storage status:

- PVC: `postgres-data-postgres-0`
- Status: `Bound`
- Capacity: 1Gi
- Access mode: ReadWriteOnce

Verification commands:

```bash
kubectl get pvc -n shoplite
kubectl get pv
```

A database backup was also created at:

```text
~/shoplite-db-backup.dump
```

The backup was inspected using `pg_restore -l` and contained database objects including orders, products, and stock.

## 7. Network Policies

**Result: MANIFESTS APPLIED — ENFORCEMENT NOT VERIFIED**

The following NetworkPolicy resources were created:

- default-deny-ingress
- allow-frontend-ingress
- allow-orders-ingress
- allow-catalog-ingress
- allow-inventory-ingress
- allow-postgres-ingress
- deny-postgres-egress

Verification command:

```bash
kubectl get networkpolicies -n shoplite
```

**Environment limitation:** The current Kind cluster uses kindnet, which does not enforce Kubernetes NetworkPolicies. Therefore, traffic isolation has not been verified. The presence of these policies does not prove that traffic is blocked or allowed as intended.

## 8. Overall Results

| Test | Result |
|---|---|
