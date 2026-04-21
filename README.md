# Flask Application Monitoring with Prometheus and Grafana on Kubernetes

## Project Overview

This project demonstrates the implementation of a comprehensive observability pipeline for a Flask application deployed on Kubernetes (Minikube). The solution integrates Prometheus for metrics collection and storage, and Grafana for visualization and dashboard creation.

### Objectives

- Deploy a containerized Flask application within a Kubernetes cluster
- Expose application metrics in Prometheus-compatible format
- Configure Prometheus to scrape metrics using Kubernetes service discovery
- Install and configure Grafana using Helm package manager
- Create custom dashboards to visualize application performance metrics

## Technology Stack

- **Flask**: Python-based web application framework
- **Docker**: Application containerization platform
- **Kubernetes (Minikube)**: Container orchestration and local cluster deployment
- **Prometheus**: Time-series database and monitoring system
- **Grafana**: Analytics and visualization platform
- **Helm**: Kubernetes package manager

## Architecture

The monitoring pipeline follows a standard observability pattern:

```
Flask Application (Pod)
    │
    ├─ Exposes /metrics endpoint
    │
    ▼
Kubernetes Service + Pod IP Discovery
    │
    ├─ Scraped by Prometheus
    │
    ▼
Prometheus (Metrics Storage)
    │
    ├─ Queried via PromQL
    │
    ▼
Grafana (Visualization Layer)
```

## Implementation Details

### 1. Flask Application Development

The Flask application was developed with the following endpoints:

- `/` - Primary API endpoint
- `/metrics` - Prometheus-formatted metrics exposure

**Implemented Metrics:**

- `total_api_requests_total` - Counter for total API requests
- `request_processing_latency_seconds` - Histogram for request latency
- `model_prediction_success_rate` - Gauge for prediction accuracy

### 2. Containerization

The application was containerized using Docker:

```bash
docker build -t flask-app:latest .
```

The image was then loaded into the Minikube cluster:

```bash
minikube image load flask-app:latest
```

### 3. Kubernetes Deployment

Kubernetes resources were defined to manage the application:

- **Deployment**: Manages pod replicas and application lifecycle
- **Service**: Provides stable networking endpoint (NodePort type)

Deployment command:

```bash
kubectl apply -f deployment.yaml
```

### 4. Prometheus Integration

Prometheus integration was achieved through Kubernetes service discovery rather than manual configuration. The following annotations were added to the Deployment specification:

```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "5000"
  prometheus.io/path: "/metrics"
```

These annotations enable automatic discovery and scraping of the Flask application metrics.

### 5. Prometheus Installation

Prometheus was deployed using the Helm package manager:

```bash
helm install prometheus prometheus-community/prometheus --namespace monitoring --create-namespace
```

Access to the Prometheus UI:

```bash
minikube service prometheus-server -n monitoring
```

### 6. Grafana Installation

Grafana was deployed in the monitoring namespace:

```bash
helm install grafana grafana/grafana -n monitoring --create-namespace
```

Port forwarding was used to access the Grafana interface:

```bash
kubectl port-forward svc/grafana -n monitoring 3000:80
```

### 7. Data Source Configuration

Grafana was configured to use Prometheus as a data source with the following settings:

- **Type**: Prometheus
- **URL**: `http://prometheus-server.monitoring.svc.cluster.local:80`

The connection was verified successfully through the Grafana interface.

### 8. Dashboard Creation

A custom dashboard was created to visualize the `total_api_requests_total` metric, successfully displaying real-time application metrics.

## Project Outcomes

The project successfully established a production-grade observability pipeline with the following characteristics:

- Flask application generating custom metrics
- Prometheus scraping and storing time-series data
- Grafana providing interactive visualization dashboards
- Complete end-to-end monitoring solution

## Key Concepts and Learning Outcomes

### Kubernetes Fundamentals

- **Pod**: The smallest deployable unit in Kubernetes, encapsulating one or more containers
- **Deployment**: A higher-level abstraction managing ReplicaSets and pod scaling
- **Service**: Provides stable networking endpoints for pod communication
- **ReplicaSet**: Ensures a specified number of pod replicas are running
- **Service Types**: ClusterIP (internal), NodePort (external access), LoadBalancer
- **Port Forwarding**: Local tunneling mechanism for accessing cluster services

### Kubernetes Networking

- Pod IP addresses are ephemeral and assigned from the cluster's internal network
- Services provide stable networking through ClusterIP addresses
- Kubernetes DNS automatically resolves service names to IP addresses
- Internal communication uses the cluster DNS format: `service-name.namespace.svc.cluster.local`
- External access requires port forwarding, NodePort, or LoadBalancer services

### Prometheus Architecture

- **Pull-based Model**: Prometheus scrapes metrics from targets rather than receiving pushed data
- **Time-Series Database**: Stores metrics as time-stamped data points
- **Scrape Intervals**: Configurable intervals determine data collection frequency
- **PromQL**: Query language for extracting and manipulating time-series data
- **Service Discovery**: Automatic target discovery through Kubernetes API integration

### Grafana Concepts

- **Data Sources**: External systems that Grafana queries for metric data
- **Dashboards**: Collections of panels displaying visualizations
- **PromQL Integration**: Queries are executed against Prometheus, not the source application
- **Refresh Intervals**: Configurable dashboard update frequency
- **DNS Resolution**: Internal cluster DNS enables reliable service communication

### Helm Package Management

- **Charts**: Pre-configured Kubernetes resource templates
- **Releases**: Installed instances of Helm charts
- **Namespaces**: Logical isolation of cluster resources
- **Automated Deployment**: Charts automatically create all required Kubernetes objects

### Observability Principles

- **Metrics Pipeline**: Application → Prometheus → Grafana
- **Scrape-based Collection**: Periodic polling rather than continuous streaming
- **Service Discovery**: Annotations and labels enable automatic target detection
- **Data Retention**: Historical data stored in Prometheus for trend analysis

## Common Issues and Resolutions

### Networking Misunderstandings

**Issue**: Attempted to access Pod IP directly from external browser
**Resolution**: Pod IPs are internal to the cluster; use Services or port-forward for external access

**Issue**: Confusion between Service ClusterIP and Pod IPs
**Resolution**: Services provide stable endpoints; Prometheus scrapes Pod IPs directly for metrics

### Prometheus Configuration

**Issue**: Expected manual configuration file editing
**Resolution**: Kubernetes annotations enable automatic service discovery without manual intervention

**Issue**: Metrics not appearing immediately in Grafana
**Resolution**: Scrape intervals introduce latency; data is not streamed in real-time

### Service Exposure

**Issue**: Misunderstanding between port-forward and Service exposure
**Resolution**: Port-forward creates local tunnel (`127.0.0.1`); Services operate within cluster network

## Frequently Asked Questions

### Why does Prometheus use Pod IPs (10.244.x.x) instead of Service IPs?

Prometheus scrapes individual pods directly to collect metrics from each instance. Service IPs perform load balancing and would mask individual pod metrics.

### Why does Grafana use Kubernetes DNS instead of IP addresses?

Service DNS names (`service.namespace.svc.cluster.local`) are stable and automatically resolve to the correct pod endpoints, even when pods are rescheduled or IP addresses change.

### Why does the browser show 127.0.0.1 while Prometheus shows cluster IPs?

Port-forward creates a local tunnel on `127.0.0.1`, while Prometheus operates entirely within the cluster network using internal IP addresses.

### Why do metrics differ between Grafana and direct endpoint queries?

Grafana displays data from Prometheus's time-series database, which contains periodic snapshots. Direct queries return current values. The scrape interval determines the maximum difference.

### How does Prometheus discover the Flask application automatically?

The Kubernetes service discovery mechanism continuously queries the Kubernetes API for pods with the `prometheus.io/scrape: "true"` annotation, automatically adding them as scrape targets.

### Is Prometheus restart required after deployment changes?

No. Prometheus continuously monitors the Kubernetes API for changes and automatically updates its scrape target list.

### Why does Grafana require the Prometheus service URL?

Both services run within the Kubernetes cluster and communicate using internal cluster DNS. This provides stable, reliable connectivity independent of pod IP changes.

## Project Status

- [x] Flask application deployed successfully
- [x] Prometheus scraping configured and operational
- [x] Grafana installed via Helm
- [x] Metrics visualization implemented
- [x] End-to-end monitoring pipeline functional

## Conclusion

This project successfully demonstrates the implementation of a cloud-native observability stack using industry-standard tools and best practices. The solution provides real-time visibility into application performance and establishes a foundation for comprehensive monitoring and alerting capabilities.
