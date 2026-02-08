# Monitoring and Logging Configuration

## Overview
This document outlines the monitoring and logging configurations for the Todo Dashboard with AI chatbot deployed on Kubernetes.

## Logging Configuration

### Application Logging
Both frontend and backend applications are configured to log to stdout/stderr, which Kubernetes collects automatically.

#### Backend Logging
The backend application uses Python's logging module with the following configuration:
- Log level: INFO (configurable via environment variable)
- Format: JSON for easier parsing
- Output: stdout

#### Frontend Logging
The frontend application uses Next.js logging capabilities:
- Log level: INFO
- Format: Standard output
- Output: stdout

### Kubernetes Logging
Kubernetes automatically collects logs from all containers. To view logs:

```bash
# View logs for backend
kubectl logs -l app=backend

# View logs for frontend
kubectl logs -l app=frontend

# View logs for a specific pod
kubectl logs <pod-name>

# Follow logs in real-time
kubectl logs -l app=backend -f
```

## Monitoring Configuration

### Resource Monitoring
Resource monitoring is configured through resource limits and requests in the deployment manifests:

#### Backend Resources
```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "200m"
```

#### Frontend Resources
```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "50m"
  limits:
    memory: "128Mi"
    cpu: "100m"
```

### Health Checks
Health checks are implemented for both applications:

#### Backend Health Check
- Endpoint: `/health`
- Liveness probe: Checks every 10 seconds after initial 30-second delay
- Readiness probe: Checks every 5 seconds after initial 5-second delay

#### Frontend Health Check
- Endpoint: `/` (root path)
- Liveness probe: Checks every 10 seconds after initial 30-second delay
- Readiness probe: Checks every 5 seconds after initial 5-second delay

## Metrics Collection

### Horizontal Pod Autoscaler (HPA)
HPAs are configured to monitor CPU utilization and scale pods accordingly:

#### Backend HPA
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend-deployment
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

#### Frontend HPA
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend-deployment
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

## Kubernetes Built-in Monitoring Commands

### Resource Usage
```bash
# View resource usage of pods
kubectl top pods

# View resource usage of nodes
kubectl top nodes

# View resource usage of a specific pod
kubectl top pod <pod-name>
```

### Deployment Status
```bash
# Check deployment status
kubectl get deployments

# Check replica sets
kubectl get replicasets

# Check services
kubectl get services

# Check pods
kubectl get pods
```

### Event Monitoring
```bash
# View cluster events
kubectl get events

# View events for a specific namespace
kubectl get events -n <namespace>

# Watch events in real-time
kubectl get events --watch
```

## Monitoring Best Practices

### Alerting
Set up alerts for:
- High error rates
- Increased response times
- Resource exhaustion
- Pod crashes
- Service unavailability

### Dashboards
Consider implementing dashboards using tools like:
- Grafana with Prometheus
- Kibana with Elasticsearch
- Built-in Kubernetes dashboard

### Log Aggregation
For production environments, consider implementing centralized log aggregation using:
- ELK Stack (Elasticsearch, Logstash, Kibana)
- Fluentd with Elasticsearch
- Cloud-based solutions

## Troubleshooting

### Common Monitoring Issues
1. **High CPU/Memory Usage**: Check application logs for performance issues
2. **Pod Restarts**: Investigate logs for errors causing crashes
3. **Failed Health Checks**: Verify application health endpoints and dependencies
4. **Scaling Issues**: Check HPA configuration and metrics server availability

### Diagnostic Commands
```bash
# Describe a pod for detailed information
kubectl describe pod <pod-name>

# Check deployment conditions
kubectl describe deployment <deployment-name>

# Get detailed resource usage
kubectl describe nodes
```

## Security Considerations
- Ensure monitoring endpoints are secured
- Protect access to logs and metrics
- Regularly audit monitoring configurations
- Encrypt monitoring data transmission