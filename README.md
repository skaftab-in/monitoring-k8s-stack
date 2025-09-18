# Prometheus and Grafana Setup Guide

A comprehensive guide for deploying Prometheus and Grafana monitoring stack on Kubernetes (Minikube & EKS).

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Minikube Setup](#minikube-setup)
  - [Initial Cleanup](#initial-cleanup)
  - [Prometheus Installation](#prometheus-installation)
  - [Grafana Installation](#grafana-installation)
  - [Service Exposure and Access](#service-exposure-and-access)
- [EKS Setup](#eks-setup)
  - [EKS Prerequisites](#eks-prerequisites)
  - [Creating EKS Cluster](#creating-eks-cluster)
  - [Installing Prometheus on EKS](#installing-prometheus-on-eks)
  - [Installing Grafana on EKS](#installing-grafana-on-eks)
  - [Accessing Services on EKS](#accessing-services-on-eks)
- [Grafana Configuration](#grafana-configuration)
- [Troubleshooting](#troubleshooting)
- [Key Concepts](#key-concepts)

---

## Overview

This guide demonstrates how to deploy a complete monitoring solution using:
- **Prometheus**: Open-source monitoring and alerting toolkit
- **Grafana**: Analytics and interactive visualization platform
- **Kubernetes**: Container orchestration platform
- **Helm**: Package manager for Kubernetes

## Prerequisites

- **kubectl**: Kubernetes command-line tool
- **Helm**: Kubernetes package manager
- **Minikube**: Local Kubernetes cluster (for local development)
- **Docker**: Container runtime
- Basic understanding of Kubernetes concepts

---

## Minikube Setup

### Initial Cleanup

First, let's check existing services and clean up any previous installations:

```bash
kubectl get svc -n prometheus
```

**Output:**
```
NAME                                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
my-prometheus-alertmanager               ClusterIP   10.97.42.233     <none>        9093/TCP       13h
my-prometheus-alertmanager-headless      ClusterIP   None             <none>        9093/TCP       13h
my-prometheus-kube-state-metrics         ClusterIP   10.107.141.241   <none>        8080/TCP       13h
my-prometheus-prometheus-node-exporter   ClusterIP   10.99.107.216    <none>        9100/TCP       13h
my-prometheus-prometheus-pushgateway     ClusterIP   10.109.132.119   <none>        9091/TCP       13h
my-prometheus-server                     NodePort    10.98.113.131    <none>        80:32162/TCP   13h
```

> ℹ️ **Explanation**: This command lists all services in the `prometheus` namespace to check what's currently deployed.

#### List All Helm Releases

```bash
helm list -A
```

**Output:**
```
NAME         	NAMESPACE 	REVISION	UPDATED                                	STATUS  	CHART             	APP VERSION
my-argo-cd   	argocd    	1       	2025-09-17 04:43:17.708856908 -0400 EDT	deployed	argo-cd-8.5.0     	v3.1.5     
my-grafana   	grafana   	1       	2025-09-17 16:42:37.38338567 -0400 EDT 	deployed	grafana-10.0.0    	12.1.1     
my-prometheus	prometheus	1       	2025-09-17 16:25:59.002849318 -0400 EDT	deployed	prometheus-27.37.0	v3.5.0     
```

> ℹ️ **Explanation**: The `-A` flag lists Helm releases across all namespaces, showing their deployment status and versions.

#### Uninstall Previous Releases

```bash
helm uninstall my-prometheus -n prometheus
```

**Output:**
```
release "my-prometheus" uninstalled
```

```bash
helm uninstall my-grafana -n grafana 
```

**Output:**
```
release "my-grafana" uninstalled
```

> ℹ️ **Explanation**: These commands remove the existing Helm releases to ensure a clean installation.

#### Verify Cleanup

```bash
kubectl get all -n prometheus
kubectl get all -n grafana
```

**Output:**
```
No resources found in prometheus namespace.
No resources found in grafana namespace.
```

> ℹ️ **Explanation**: Confirms that all resources have been successfully removed from both namespaces.

#### Remove and Re-add Helm Repositories

```bash
helm repo remove prometheus-community
helm repo remove grafana
```

**Output:**
```
"prometheus-community" has been removed from your repositories
"grafana" has been removed from your repositories
```

```bash
helm repo list
```

**Output:**
```
NAME	URL                                 
argo	https://argoproj.github.io/argo-helm
```

> ℹ️ **Explanation**: Clean up old repositories to avoid any potential conflicts or outdated chart information.

### Prometheus Installation

#### Add Prometheus Community Helm Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

**Output:**
```
"prometheus-community" has been added to your repositories
```

> ℹ️ **Explanation**: Adds the official Prometheus community Helm repository which contains the Prometheus chart.

#### Verify Namespaces

```bash
kubectl get ns
```

**Output:**
```
NAME              STATUS   AGE
argocd            Active   25h
book-app          Active   24h
default           Active   25h
grafana           Active   13h
kube-node-lease   Active   25h
kube-public       Active   25h
kube-system       Active   25h
prometheus        Active   13h
```

> ℹ️ **Explanation**: Lists all Kubernetes namespaces. The `prometheus` and `grafana` namespaces already exist from previous installations.

#### Install Prometheus

```bash
helm install my-prometheus prometheus-community/prometheus --version 27.37.0 -n prometheus
```

**Output:**
```
I0918 05:42:57.732470   18463 warnings.go:110] "Warning: spec.SessionAffinity is ignored for headless services"
NAME: my-prometheus
LAST DEPLOYED: Thu Sep 18 05:42:57 2025
NAMESPACE: prometheus
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
The Prometheus server can be accessed via port 80 on the following DNS name from within your cluster:
my-prometheus-server.prometheus.svc.cluster.local

Get the Prometheus server URL by running these commands in the same shell:
  export POD_NAME=$(kubectl get pods --namespace prometheus -l "app.kubernetes.io/name=prometheus,app.kubernetes.io/instance=my-prometheus" -o jsonpath="{.items[0].metadata.name}")
  kubectl --namespace prometheus port-forward $POD_NAME 9090

The Prometheus alertmanager can be accessed via port 9093 on the following DNS name from within your cluster:
my-prometheus-alertmanager.prometheus.svc.cluster.local

Get the Alertmanager URL by running these commands in the same shell:
  export POD_NAME=$(kubectl get pods --namespace prometheus -l "app.kubernetes.io/name=alertmanager,app.kubernetes.io/instance=my-prometheus" -o jsonpath="{.items[0].metadata.name}")
  kubectl --namespace prometheus port-forward $POD_NAME 9093

The Prometheus PushGateway can be accessed via port 9091 on the following DNS name from within your cluster:
my-prometheus-prometheus-pushgateway.prometheus.svc.cluster.local

Get the PushGateway URL by running these commands in the same shell:
  export POD_NAME=$(kubectl get pods --namespace prometheus -l "app=prometheus-pushgateway,component=pushgateway" -o jsonpath="{.items[0].metadata.name}")
  kubectl --namespace prometheus port-forward $POD_NAME 9091

For more information on running Prometheus, visit:
https://prometheus.io/
```

> ℹ️ **Explanation**: Installs Prometheus version 27.37.0 using Helm. The output shows access instructions and important DNS names for internal cluster communication.

#### Monitor Pod Status

```bash
kubectl get pods -n prometheus
```

**Multiple checks showing pod startup progression:**

*Initial state:*
```
NAME                                                    READY   STATUS    RESTARTS   AGE
my-prometheus-alertmanager-0                            1/1     Running   0          20s
my-prometheus-kube-state-metrics-5c4c778cc9-dvkrz       1/1     Running   0          20s
my-prometheus-prometheus-node-exporter-h465c            1/1     Running   0          20s
my-prometheus-prometheus-pushgateway-7fdf4bf646-zr5b5   1/1     Running   0          20s
my-prometheus-server-d94f9bf7c-schw6                    1/2     Running   0          20s
```

*Final state (after ~37 seconds):*
```
NAME                                                    READY   STATUS    RESTARTS   AGE
my-prometheus-alertmanager-0                            1/1     Running   0          37s
my-prometheus-kube-state-metrics-5c4c778cc9-dvkrz       1/1     Running   0          37s
my-prometheus-prometheus-node-exporter-h465c            1/1     Running   0          37s
my-prometheus-prometheus-pushgateway-7fdf4bf646-zr5b5   1/1     Running   0          37s
my-prometheus-server-d94f9bf7c-schw6                    2/2     Running   0          37s
```

> ℹ️ **Explanation**: The Prometheus server pod initially shows 1/2 ready because it has two containers. Once both containers are ready, it shows 2/2.

### Grafana Installation

#### Add Grafana Helm Repository

```bash
helm repo add grafana https://grafana.github.io/helm-charts
```

**Output:**
```
"grafana" has been added to your repositories
```

#### Install Grafana

```bash
helm install my-grafana grafana/grafana --version 10.0.0 -n grafana
```

**Output:**
```
NAME: my-grafana
LAST DEPLOYED: Thu Sep 18 05:44:57 2025
NAMESPACE: grafana
STATUS: deployed
REVISION: 1
NOTES:
1. Get your 'admin' user password by running:

   kubectl get secret --namespace grafana my-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

2. The Grafana server can be accessed via port 80 on the following DNS name from within your cluster:

   my-grafana.grafana.svc.cluster.local

   Get the Grafana URL to visit by running these commands in the same shell:
     export POD_NAME=$(kubectl get pods --namespace grafana -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=my-grafana" -o jsonpath="{.items[0].metadata.name}")
     kubectl --namespace grafana port-forward $POD_NAME 3000

3. Login with the password from step 1 and the username: admin
```

> ⚠️ **Important**: The warning shows that persistence is disabled, meaning data will be lost when the pod restarts. For production, enable persistence.

#### Verify Grafana Pod

```bash
kubectl get pods -n grafana
```

**Output:**
```
NAME                          READY   STATUS    RESTARTS   AGE
my-grafana-6cdcb876bf-2wksx   1/1     Running   0          36s
```

### Service Exposure and Access

#### Check All Prometheus Resources

```bash
kubectl get all -n prometheus
```

**Output:**
```
NAME                                                        READY   STATUS    RESTARTS   AGE
pod/my-prometheus-alertmanager-0                            1/1     Running   0          26m
pod/my-prometheus-kube-state-metrics-5c4c778cc9-dvkrz       1/1     Running   0          26m
pod/my-prometheus-prometheus-node-exporter-h465c            1/1     Running   0          26m
pod/my-prometheus-prometheus-pushgateway-7fdf4bf646-zr5b5   1/1     Running   0          26m
pod/my-prometheus-server-d94f9bf7c-schw6                    2/2     Running   0          26m

NAME                                             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
service/my-prometheus-alertmanager               ClusterIP   10.108.226.18    <none>        9093/TCP   26m
service/my-prometheus-alertmanager-headless      ClusterIP   None             <none>        9093/TCP   26m
service/my-prometheus-kube-state-metrics         ClusterIP   10.97.76.86      <none>        8080/TCP   26m
service/my-prometheus-prometheus-node-exporter   ClusterIP   10.103.117.248   <none>        9100/TCP   26m
service/my-prometheus-prometheus-pushgateway     ClusterIP   10.104.40.121    <none>        9091/TCP   26m
service/my-prometheus-server                     ClusterIP   10.105.112.90    <none>        80/TCP     26m

NAME                                                    DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/my-prometheus-prometheus-node-exporter   1         1         1       1            1           kubernetes.io/os=linux   26m

NAME                                                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-prometheus-kube-state-metrics       1/1     1            1           26m
deployment.apps/my-prometheus-prometheus-pushgateway   1/1     1            1           26m
deployment.apps/my-prometheus-server                   1/1     1            1           26m

NAME                                                              DESIRED   CURRENT   READY   AGE
replicaset.apps/my-prometheus-kube-state-metrics-5c4c778cc9       1         1         1       26m
replicaset.apps/my-prometheus-prometheus-pushgateway-7fdf4bf646   1         1         1       26m
replicaset.apps/my-prometheus-server-d94f9bf7c                    1         1         1       26m

NAME                                          READY   AGE
statefulset.apps/my-prometheus-alertmanager   1/1     26m
```

> ℹ️ **Explanation**: Shows all Kubernetes resources created by the Prometheus Helm chart, including pods, services, deployments, and statefulsets.

#### Expose Prometheus Server as NodePort

```bash
kubectl expose service my-prometheus-server --type=NodePort --target-port=9090 --name=prometheus-server-e-acces -n prometheus
```

**Output:**
```
service/prometheus-server-e-acces exposed
```

> ℹ️ **Explanation**: Creates a NodePort service to expose Prometheus externally. NodePort allows access from outside the cluster.

#### Check Prometheus Services

```bash
kubectl get svc -n prometheus
```

**Output:**
```
NAME                                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
my-prometheus-alertmanager               ClusterIP   10.108.226.18    <none>        9093/TCP       29m
my-prometheus-alertmanager-headless      ClusterIP   None             <none>        9093/TCP       29m
my-prometheus-kube-state-metrics         ClusterIP   10.97.76.86      <none>        8080/TCP       29m
my-prometheus-prometheus-node-exporter   ClusterIP   10.103.117.248   <none>        9100/TCP       29m
my-prometheus-prometheus-pushgateway     ClusterIP   10.104.40.121    <none>        9091/TCP       29m
my-prometheus-server                     ClusterIP   10.105.112.90    <none>        80/TCP         29m
prometheus-server-e-acces                NodePort    10.99.227.171    <none>        80:31631/TCP   22s
```

#### Get Minikube IP

```bash
minikube ip
```

**Output:**
```
192.168.49.2
```

> ℹ️ **Explanation**: Gets the IP address of the Minikube cluster. Prometheus is now accessible at `192.168.49.2:31631`.

#### Expose Grafana as NodePort

```bash
kubectl expose service my-grafana --type=NodePort --target-port=3000 --name=grafana-e-access -n grafana
```

**Output:**
```
service/grafana-e-access exposed
```

#### Check Grafana Services

```bash
kubectl get svc -n grafana
```

**Output:**
```
NAME               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
grafana-e-access   NodePort    10.106.6.183     <none>        80:31273/TCP   5s
my-grafana         ClusterIP   10.104.235.144   <none>        80/TCP         35m
```

> ℹ️ **Explanation**: Grafana is now accessible at `192.168.49.2:31273`.

#### Get Grafana Admin Password

```bash
kubectl get secret --namespace grafana my-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

**Output:**
```
KO3pQdq1Y1v3GGYF91LmWGaevS15fSkxe59V5Q1c
```

> ℹ️ **Explanation**: Retrieves the auto-generated admin password for Grafana. Username is `admin`.

#### Expose Additional Prometheus Components

```bash
kubectl expose service my-prometheus-kube-state-metrics --type=NodePort --target-port=8080 --name=kube-state-metrics-e-access -n prometheus
```

**Output:**
```
service/kube-state-metrics-e-access exposed
```

#### Final Services Check

```bash
kubectl get svc -n prometheus
```

**Output:**
```
NAME                                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
kube-state-metrics-e-access              NodePort    10.107.186.142   <none>        8080:31192/TCP   4s
my-prometheus-alertmanager               ClusterIP   10.108.226.18    <none>        9093/TCP         60m
my-prometheus-alertmanager-headless      ClusterIP   None             <none>        9093/TCP         60m
my-prometheus-kube-state-metrics         ClusterIP   10.97.76.86      <none>        8080/TCP         60m
my-prometheus-prometheus-node-exporter   ClusterIP   10.103.117.248   <none>        9100/TCP         60m
my-prometheus-prometheus-pushgateway     ClusterIP   10.104.40.121    <none>        9091/TCP         60m
my-prometheus-server                     ClusterIP   10.105.112.90    <none>        80/TCP           60m
prometheus-server-e-acces                NodePort    10.99.227.171    <none>        80:31631/TCP     31m
```

---

## EKS Setup

### EKS Prerequisites

Before setting up Prometheus and Grafana on EKS, ensure you have:

- **AWS CLI**: Configured with appropriate permissions
- **eksctl**: EKS cluster creation tool
- **kubectl**: Kubernetes command-line tool
- **Helm**: Kubernetes package manager

#### Install Required Tools

```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Install kubectl
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.21.2/2021-07-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin

# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

#### Configure AWS CLI

```bash
aws configure
```

Enter your AWS credentials:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `us-west-2`)
- Default output format (e.g., `json`)

### Creating EKS Cluster

#### Create EKS Cluster

```bash
eksctl create cluster \
  --name prometheus-grafana-cluster \
  --version 1.21 \
  --region us-west-2 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 1 \
  --nodes-max 4 \
  --managed
```

> ℹ️ **Explanation**: Creates an EKS cluster with managed node group. This process takes 10-15 minutes.

#### Update kubeconfig

```bash
aws eks update-kubeconfig --region us-west-2 --name prometheus-grafana-cluster
```

**Expected Output:**
```
Added new context arn:aws:eks:us-west-2:123456789012:cluster/prometheus-grafana-cluster to /home/user/.kube/config
```

#### Verify Cluster Connection

```bash
kubectl get nodes
```

**Expected Output:**
```
NAME                                           STATUS   ROLES    AGE     VERSION
ip-192-168-12-34.us-west-2.compute.internal   Ready    <none>   5m32s   v1.21.14-eks-fb459a0
ip-192-168-45-67.us-west-2.compute.internal   Ready    <none>   5m35s   v1.21.14-eks-fb459a0
ip-192-168-78-90.us-west-2.compute.internal   Ready    <none>   5m33s   v1.21.14-eks-fb459a0
```

### Installing Prometheus on EKS

#### Create Namespaces

```bash
kubectl create namespace prometheus
kubectl create namespace grafana
```

#### Add Helm Repositories

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

#### Install Prometheus

```bash
helm install prometheus prometheus-community/prometheus \
  --namespace prometheus \
  --set server.persistentVolume.storageClass="gp2" \
  --set server.persistentVolume.size="10Gi" \
  --set alertmanager.persistentVolume.storageClass="gp2" \
  --set alertmanager.persistentVolume.size="5Gi"
```

> ℹ️ **Explanation**: Installs Prometheus with persistent storage using EBS volumes (`gp2` storage class).

#### Verify Prometheus Installation

```bash
kubectl get pods -n prometheus
```

**Expected Output:**
```
NAME                                                    READY   STATUS    RESTARTS   AGE
prometheus-alertmanager-0                               1/1     Running   0          2m
prometheus-kube-state-metrics-5c4c778cc9-abc123        1/1     Running   0          2m
prometheus-prometheus-node-exporter-def456             1/1     Running   0          2m
prometheus-prometheus-pushgateway-7fdf4bf646-ghi789    1/1     Running   0          2m
prometheus-server-d94f9bf7c-jkl012                     2/2     Running   0          2m
```

### Installing Grafana on EKS

#### Install Grafana

```bash
helm install grafana grafana/grafana \
  --namespace grafana \
  --set persistence.enabled=true \
  --set persistence.storageClassName="gp2" \
  --set persistence.size="10Gi" \
  --set service.type=LoadBalancer
```

> ℹ️ **Explanation**: Installs Grafana with persistent storage and LoadBalancer service for external access.

#### Verify Grafana Installation

```bash
kubectl get pods -n grafana
```

**Expected Output:**
```
NAME                       READY   STATUS    RESTARTS   AGE
grafana-5d7c7b4d8f-abc123  1/1     Running   0          2m
```

### Accessing Services on EKS

#### Expose Prometheus via LoadBalancer

```bash
kubectl expose service prometheus-server \
  --type=LoadBalancer \
  --name=prometheus-loadbalancer \
  --namespace prometheus
```

#### Get Service URLs

```bash
kubectl get services -n prometheus
kubectl get services -n grafana
```

**Expected Output:**
```
# Prometheus services
NAME                          TYPE           CLUSTER-IP      EXTERNAL-IP                                                              PORT(S)        AGE
prometheus-loadbalancer       LoadBalancer   10.100.123.45   a1b2c3d4e5f6-123456789.us-west-2.elb.amazonaws.com                     80:32000/TCP   2m
prometheus-server             ClusterIP      10.100.67.89    <none>                                                                   80/TCP         5m

# Grafana services  
NAME      TYPE           CLUSTER-IP      EXTERNAL-IP                                                              PORT(S)        AGE
grafana   LoadBalancer   10.100.12.34    a7b8c9d0e1f2-987654321.us-west-2.elb.amazonaws.com                     80:31000/TCP   3m
```

#### Get Grafana Admin Password

```bash
kubectl get secret --namespace grafana grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

#### Access Applications

- **Prometheus**: `http://a1b2c3d4e5f6-123456789.us-west-2.elb.amazonaws.com`
- **Grafana**: `http://a7b8c9d0e1f2-987654321.us-west-2.elb.amazonaws.com`

> ⚠️ **Security Note**: LoadBalancer services expose applications to the internet. Consider using AWS ALB Ingress Controller with authentication for production.

---

## Grafana Configuration

### Adding Prometheus as Data Source

1. **Access Grafana**: Open Grafana in your browser
2. **Login**: Use `admin` as username and the retrieved password
3. **Add Data Source**:
   - Go to Configuration → Data Sources
   - Click "Add data source"
   - Select "Prometheus"
4. **Configure Connection**:
   - **For Minikube**: `http://my-prometheus-server.prometheus.svc.cluster.local`
   - **For EKS**: `http://prometheus-server.prometheus.svc.cluster.local`
   - Port: `80`
5. **Test & Save**: Click "Save & Test"

### Import Dashboards

Popular Prometheus + Kubernetes dashboards:
- **Kubernetes Cluster Monitoring**: Dashboard ID `7249`
- **Node Exporter Full**: Dashboard ID `1860`
- **Kubernetes Pod Monitoring**: Dashboard ID `6417`

---

## Troubleshooting

### Common Issues

#### Pod Not Starting
```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
```

#### Service Not Accessible
```bash
kubectl get endpoints -n <namespace>
kubectl describe service <service-name> -n <namespace>
```

#### Storage Issues (EKS)
```bash
kubectl get pv
kubectl get pvc -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>
```

#### Port Forward for Debugging
```bash
# Prometheus
kubectl port-forward -n prometheus svc/prometheus-server 9090:80

# Grafana  
kubectl port-forward -n grafana svc/grafana 3000:80
```

### Resource Monitoring

#### Check Resource Usage
```bash
kubectl top nodes
kubectl top pods -n prometheus
kubectl top pods -n grafana
```

#### Check Cluster Resources
```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
```

---

## Key Concepts

### Kubernetes Components

- **Pod**: Smallest deployable unit containing one or more containers
- **Service**: Exposes pods to network traffic (ClusterIP, NodePort, LoadBalancer)
- **Deployment**: Manages pod replicas and updates
- **StatefulSet**: Manages stateful applications (like databases)
- **Namespace**: Virtual cluster for resource isolation

### Service Types

- **ClusterIP**: Internal cluster access only (default)
- **NodePort**: Exposes service on each node's IP at a static port
- **LoadBalancer**: Creates external load balancer (cloud provider)

### Helm Concepts

- **Chart**: Package of Kubernetes resources
- **Release**: Instance of a chart deployed to cluster
- **Repository**: Collection of charts
- **Values**: Configuration parameters for charts

### Monitoring Stack Components

- **Prometheus Server**: Core monitoring server that scrapes and stores metrics
- **Alertmanager**: Handles alerts from Prometheus
- **Node Exporter**: Collects hardware and OS metrics
- **Kube-State-Metrics**: Generates metrics about Kubernetes objects
- **Pushgateway**: Allows short-lived jobs to push metrics
- **Grafana**: Visualization and dashboard platform

---

## Access URLs Summary

### Minikube Access

| Service | URL | Credentials |
|---------|-----|-------------|
| Prometheus | `http://192.168.49.2:31631` | No authentication |
| Grafana | `http://192.168.49.2:31273` | admin / `<retrieved-password>` |
| Kube-State-Metrics | `http://192.168.49.2:31192` | No authentication |

### EKS Access

| Service | URL | Credentials |
|---------|-----|-------------|
| Prometheus | `http://<prometheus-lb-url>` | No authentication |
| Grafana | `http://<grafana-lb-url>` | admin / `<retrieved-password>` |

---

## Cleanup Commands

### Minikube Cleanup
```bash
helm uninstall my-prometheus -n prometheus
helm uninstall my-grafana -n grafana
kubectl delete namespace prometheus
kubectl delete namespace grafana
```

### EKS Cleanup
```bash
helm uninstall prometheus -n prometheus
helm uninstall grafana -n grafana
kubectl delete namespace prometheus
kubectl delete namespace grafana
eksctl delete cluster --name prometheus-grafana-cluster --region us-west-2
```

> ⚠️ **Note**: EKS cluster deletion will remove all resources and stop billing.

---

*This documentation provides a complete setup guide for Prometheus and Grafana on both Minikube and EKS. For production deployments, consider additional security measures, monitoring, and backup strategies.*
