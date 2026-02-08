# Troubleshooting Guide

## Overview
This guide provides solutions to common issues encountered when deploying and running the Todo Dashboard with AI chatbot on Kubernetes.

## Common Issues and Solutions

### 1. Images not found
**Problem**: Pods fail to start with "ErrImagePull" or "ImagePullBackOff" errors.
**Solution**: 
- Ensure images are built and loaded into Minikube:
  ```bash
  minikube image load todo-frontend:latest
  minikube image load todo-backend:latest
  ```
- Verify image names match those in deployment manifests
- Check that image tags are correct in Helm values

### 2. Services not accessible
**Problem**: Cannot access the application through browser or API calls.
**Solutions**:
- Check if Minikube tunnel is running:
  ```bash
  minikube tunnel
  ```
- Verify service exposure:
  ```bash
  kubectl get services
  minikube service todo-chatbot-frontend-chart-service --url
  ```
- Ensure ingress controller is running if using ingress

### 3. Pods stuck in Pending state
**Problem**: Pods remain in "Pending" state for extended periods.
**Solutions**:
- Check if there are sufficient resources in Minikube:
  ```bash
  kubectl describe nodes
  ```
- Increase Minikube resources:
  ```bash
  minikube stop
  minikube start --memory=4096 --cpus=4
  ```
- Check resource requests in deployment manifests

### 4. Pods stuck in ContainerCreating state
**Problem**: Pods remain in "ContainerCreating" state.
**Solutions**:
- Check for persistent volume issues:
  ```bash
  kubectl describe pods
  ```
- Verify storage class availability
- Check for image pull secrets if using private registries

### 5. Health checks failing
**Problem**: Pods are restarted repeatedly due to failed health checks.
**Solutions**:
- Check application logs:
  ```bash
  kubectl logs <pod-name>
  ```
- Verify health check endpoints are accessible:
  ```bash
  kubectl exec <pod-name> -- curl localhost:<port>/<health-path>
  ```
- Adjust health check parameters (initial delay, timeout, etc.)

### 6. Database connection issues
**Problem**: Backend fails to connect to database.
**Solutions**:
- Verify database URL in ConfigMap:
  ```bash
  kubectl get configmap backend-config -o yaml
  ```
- Check if database service is running (if using external database)
- Verify database credentials in Secrets

### 7. API key issues
**Problem**: AI chatbot or other external services are not working.
**Solutions**:
- Verify API keys in Secrets:
  ```bash
  kubectl get secrets chatbot-secrets -o yaml
  ```
- Ensure Secrets are properly mounted in pods
- Check that API keys are correctly base64 encoded

### 8. Frontend-backend communication issues
**Problem**: Frontend cannot communicate with backend services.
**Solutions**:
- Verify service names and ports:
  ```bash
  kubectl get services
  ```
- Test connectivity from frontend pod:
  ```bash
  kubectl exec <frontend-pod> -- curl http://backend-service:8000/health
  ```
- Check network policies that might block communication

## Diagnostic Commands

### Check Overall System Status
```bash
kubectl get nodes
kubectl get pods
kubectl get services
kubectl get deployments
kubectl get replicaset
```

### Detailed Pod Information
```bash
# Get detailed information about a pod
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>

# View previous container logs (if container restarted)
kubectl logs <pod-name> --previous

# Follow logs in real-time
kubectl logs <pod-name> -f
```

### Service and Network Diagnostics
```bash
# Check service endpoints
kubectl get endpoints

# Test connectivity between services
kubectl run test-pod --image=curlimages/curl -it --rm --restart=Never -- curl -v http://<service-name>:<port>

# Check network policies
kubectl get networkpolicy
```

### Resource Diagnostics
```bash
# Check resource usage
kubectl top nodes
kubectl top pods

# Check resource limits and requests
kubectl describe pod <pod-name>
```

### Helm Diagnostics
```bash
# Check Helm release status
helm status todo-chatbot

# Get all Helm release information
helm get all todo-chatbot

# Check Helm history
helm history todo-chatbot
```

## Advanced Troubleshooting

### Debugging Inside Containers
```bash
# Execute commands inside a running container
kubectl exec -it <pod-name> -- /bin/sh

# Copy files from pod
kubectl cp <namespace>/<pod-name>:<path> <local-path>

# Port forward to access services locally
kubectl port-forward <pod-name> <local-port>:<container-port>
```

### Log Analysis
```bash
# Filter logs by time range
kubectl logs <pod-name> --since=1h

# Filter logs by content
kubectl logs <pod-name> | grep "ERROR"

# Tail logs with timestamps
kubectl logs <pod-name> -f --timestamps
```

## Prevention Strategies

### Before Deployment
- Validate Kubernetes manifests: `kubectl apply --dry-run=client -f <manifest-file>`
- Check Helm templates: `helm template .`
- Verify image availability
- Test locally before deploying to Kubernetes

### During Deployment
- Monitor deployment progress: `kubectl get pods -w`
- Check events: `kubectl get events --sort-by='.lastTimestamp'`
- Verify service endpoints are populated

### After Deployment
- Verify all pods are running
- Test application functionality
- Check resource utilization
- Monitor logs for errors

## When to Seek Help

Contact the development team if you encounter:
- Issues with application logic
- Problems with third-party integrations
- Complex networking configurations
- Performance problems requiring code changes