# Monitoring Project: Install Prometheus Stack in Kubernetes

## Project Overview

This project follows the **TechWorld with Nana** DevOps Bootcamp lesson on installing the Prometheus monitoring stack in Kubernetes. The objective was to provision an AWS EKS cluster, deploy a sample microservices application, and set up the Prometheus stack (Prometheus, Grafana, Alertmanager) using Helm.

### Technologies Used

- **AWS EKS** (Elastic Kubernetes Service)
- **eksctl** (for cluster creation)
- **Kubernetes**
- **Helm**
- **Prometheus**
- **Grafana**
- **Alertmanager**
- **Linux / CLI**

---

## Steps Performed

### 1. Create EKS Cluster

```bash
❯ eksctl create cluster
```

Verify nodes:

```bash
❯ kubectl get node
NAME                                          STATUS   ROLES    AGE   VERSION
ip-192-168-0-20.us-east-2.compute.internal    Ready    <none>   17h   v1.32.9-eks-113cf36
ip-192-168-79-97.us-east-2.compute.internal   Ready    <none>   17h   v1.32.9-eks-113cf36
```

### 2. Deploy Microservices Demo Application

```bash
❯ kubectl apply -f ./k8s-configuration/microservices-demo/microservices-demo/config.yaml
```

Pods created:

```bash
❯ kubectl get pod
NAME                                     READY   STATUS    RESTARTS   AGE
adservice-ffb5476d7-9bd6m                1/1     Running   0          5m
cartservice-5b96996955-74z9k             1/1     Running   0          5m
checkoutservice-5588d9dfb6-9jwhc         1/1     Running   0          5m
currencyservice-fd85bf654-ql2p8          1/1     Running   0          5m
emailservice-6cb8754495-xr8mm            1/1     Running   0          5m
frontend-75fd6c4dd-kdcbr                 1/1     Running   0          5m
paymentservice-95bf75c66-46n6r           1/1     Running   0          5m
productcatalogservice-5895885cd4-4h462   1/1     Running   0          5m
recommendationservice-69b6f8cc4d-6r82h   1/1     Running   0          5m
redis-cart-f6787f68b-4r899               1/1     Running   0          5m
shippingservice-6cfb4b7676-ktdxj         1/1     Running   0          5m
```

### 3. Add Helm Repository & Update

```bash
❯ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
❯ helm repo update
```

### 4. Create Monitoring Namespace

```bash
❯ kubectl create namespace monitoring
namespace/monitoring created
```

### 5. Install Prometheus Stack

```bash
❯ helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
```

Verify pods:

```bash
❯ kubectl get all -n monitoring
NAME                                                         READY   STATUS    RESTARTS   AGE
pod/alertmanager-monitoring-kube-prometheus-alertmanager-0   2/2     Running   0          5m
pod/monitoring-grafana-577868b7c8-4j5rf                      3/3     Running   0          5m
pod/monitoring-kube-prometheus-operator-66b9b9c54f-k8lps     1/1     Running   0          5m
pod/monitoring-kube-state-metrics-7fc7c7469d-qz78v           1/1     Running   0          5m
pod/monitoring-prometheus-node-exporter-7bxcq                1/1     Running   0          5m
pod/prometheus-monitoring-kube-prometheus-prometheus-0       2/2     Running   0          5m
```

### 6. Key Observations

- **Deployments**:

  - Prometheus Operator → manages Prometheus & Alertmanager StatefulSets
  - Grafana → dashboards
  - Kube State Metrics → scrapes Kubernetes components

- **DaemonSet**:

  - Node Exporter runs on every worker node
  - Collects CPU, memory, disk, load metrics
  - Exposes metrics in Prometheus format for scraping

- **StatefulSets**:

  - Prometheus (TSDB)
  - Alertmanager (alert routing)

- **Secrets & ConfigMaps**:

  - Store credentials, TLS certs, and Prometheus/Grafana/Alertmanager configuration

- **CRDs**:

  - Extend Kubernetes API with monitoring-specific resources (PodMonitors, ServiceMonitors, PrometheusRules, etc.)

### 7. Artifacts Generated

- `prom.yaml` → Prometheus StatefulSet details
- `alert.yaml` → Alertmanager StatefulSet details
- `oper.yaml` → Operator Deployment details
- `secret.yaml` → Prometheus secrets
- `confg.yaml` → Prometheus ConfigMaps

---

## Nana’s Final Remarks

- The **Prometheus Operator** orchestrates the entire stack.
- Key skills to focus on:

  1. Adjusting **alert rules** and Alertmanager configuration.
  2. Modifying **Prometheus configuration** to add new scrape endpoints.

- Other components are interconnected but not required for deep understanding at this stage.
- Out-of-the-box, the stack already monitors Kubernetes nodes, pods, deployments, replica sets, and stateful sets.

---

## How to Access Grafana

Retrieve admin password:

```bash
kubectl --namespace monitoring get secrets monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo
```

Port-forward to Grafana pod:

```bash
export POD_NAME=$(kubectl --namespace monitoring get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=monitoring" -o name)
kubectl --namespace monitoring port-forward $POD_NAME 3000
```

Then access Grafana at: **[http://localhost:3000](http://localhost:3000)**

---

## Project Summary

This project demonstrated how to:

1. Provision an **EKS cluster** using `eksctl`.
2. Deploy a **sample microservices app**.
3. Install the **Prometheus monitoring stack** using Helm.
4. Verify Prometheus, Grafana, and Alertmanager components.
5. Understand CRDs, ConfigMaps, Secrets, and the role of the Prometheus Operator.
