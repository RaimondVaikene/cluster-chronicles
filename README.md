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

📂 backend/

Description: Node.js backend source code & Dockerfile.

Role: Handles the business logic and API layer.

📂 frontend/

Description: React frontend source code, Nginx config & Dockerfile.

Role: The User Interface that communicates with the backend via Ingress.

📂 cicd/

Description: Jenkins pipelines and configuration.

Role: Automates the build, test, and deployment process (CI/CD).

📂 k8s-app/

Description: Application Manifests (Deployment, Service, Ingress).

Role: Defines how the apps run in the cluster and are exposed to the internet.

📂 k8s-infra/

Description: Infrastructure Manifests (Namespaces, Storage, RBAC).

Role: The cluster foundation; handles namespaces, data persistence, and permissions.

📂 k8s-monitoring/

Description: Observability Manifests (Prometheus Rules, Fluent Bit Config).

Role: The "eyes and ears" of the system; handles metric-based alerts and log collection.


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