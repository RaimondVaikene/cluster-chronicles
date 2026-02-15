# Cluster Chronicles 

This project documents the successful migration of a legacy infrastructure (Frontend/Backend on VMs) to a modern, containerized Kubernetes environment. The solution implements a full DevOps lifecycle, including CI/CD automation, persistent storage, and a comprehensive observability stack (Monitoring, Logging, and Alerting).

##  Architecture Overview

* **Frontend:** React application served via Nginx.
* **Backend:** Node.js API connecting to the database.
* **Orchestration:** Kubernetes (Minikube).
* **CI/CD:** Jenkins pipeline for automated build, test, and deployment.
* **Monitoring:** Prometheus Operator (Metrics) & Grafana (Visualization).
* **Logging (EFK):** Elasticsearch, Fluent Bit, and Kibana.
* **Alerting:** Custom Prometheus rules for infrastructure health checks.

##  Project Structure

1. The Application Layer (/frontend, /backend)

- The User Experience: A React-based frontend served via Nginx, optimized for high performance and low footprint.

- The Logic Engine: A Node.js API that manages data processing and serves as the gateway to the cluster's internal services.

- Containerization: Both are fully "Dockerized," ensuring the app runs exactly the same on a developer's laptop as it does in the production cluster.

2. The Automation Engine (/cicd)

- The Pipeline: Powered by Jenkins, this layer implements "Continuous Integration." It monitors the source code repository (Gitea), automatically runs builds and tests, and updates the Kubernetes cluster whenever a change is approved.

- Benefit: Eliminates "human error" during deployments and speeds up the delivery of new features.

3. The Infrastructure Foundation (/k8s-infra, /k8s-app)

- Orchestration: Kubernetes (Minikube) manages the lifecycle of the containers—if a pod crashes, the infrastructure automatically restarts it (Self-Healing).

- Persistence: Uses Persistent Volumes (PVs) to ensure that logs, database files, and Jenkins data are never lost, even if the cluster is rebooted.

- Traffic Management: An Ingress Controller acts as the cluster's "Front Door," routing external web traffic to the correct internal services.

4. The Observability Suite (/k8s-monitoring)

- This is the "Control Room" of the project, divided into three critical areas:

- Metrics (Prometheus & Grafana): Provides real-time visual heatmaps and graphs of CPU, RAM, and network health.

- Logging (EFK Stack): A centralized system (Elasticsearch, Fluent Bit, Kibana) that captures every line of text printed by every container, making troubleshooting near-instant.

- Alerting: A proactive system that notifies administrators via Alertmanager if a node is running out of space or a service becomes unreachable.

#### Key Technical Achievements

- Zero-Downtime Migration: Moved a legacy VM-based workflow into a modern, declarative "Infrastructure as Code" (IaC) model.

- Proactive Health Checks: Implemented custom Prometheus rules to catch "Silent Failures" before they affect the user.

- Resource Optimization: Configured memory/CPU limits and requests to ensure the cluster remains stable under heavy stress tests.

##  Quick Start Guide

### Prerequisites
* Docker Desktop
* Minikube
* kubectl
* Helm (Optional, for stack management)

### 1. Initialize Cluster
Start Minikube with sufficient resources:

    minikube start --driver=docker --memory=8192 --cpus=4
    minikube addons enable ingress
    minikube addons enable storage-provisioner

2. Setup Infrastructure

Create necessary namespaces and permissions:

    kubectl apply -f k8s-infra/
3. Deploy Observability Stack

Deploy the monitoring and logging configurations:

    kubectl apply -f k8s-monitoring/


4. Deploy Application

Deploy the Frontend and Backend services:

    kubectl apply -f k8s-app/
### Observability & Maintenance
1. Monitoring (Grafana & Prometheus)

Real-time metrics for Nodes, Pods, and API Server.

Access Grafana:

    kubectl port-forward svc/mon-grafana 3001:80 -n monitoring
URL: http://localhost:3001

Access Prometheus (Alerts):

    kubectl port-forward svc/mon-kube-prometheus-stack-prometheus 9090:9090 -n monitoring
URL: http://localhost:9090/alerts

2. Logging (EFK Stack)

Centralized logging provided by Fluent Bit (collector), Elasticsearch (storage), and Kibana (view).

Access Kibana:

    kubectl port-forward svc/kibana-kibana 5601:5601 -n monitoring
URL: http://localhost:5601

3. Alerting Rules 

Custom alerts have been implemented in k8s-monitoring/prometheus-rules.yaml

 
## CI/CD Pipeline (Jenkins)
The project utilizes a Jenkins pipeline running within the cluster (app-space).

Trigger: Commits to the Gitea repository.

Stages: Checkout -> Build -> Test -> Build Image -> Deploy.

 Application Access
Once deployed, the application is accessible via Ingress or direct port-forwarding:

Frontend:

    kubectl port-forward svc/frontend-service 3001:80 -n app-space
Access: http://localhost:3002