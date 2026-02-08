# Quickstart Guide: Local Kubernetes Deployment for Todo Chatbot

## Prerequisites

Before getting started, ensure you have the following tools installed:

- Docker Desktop (with Kubernetes enabled) or Docker Engine
- Minikube
- kubectl
- Helm 3
- Git

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Start Minikube Cluster
```bash
minikube start
```

### 3. Verify Kubernetes Connection
```bash
kubectl cluster-info
kubectl get nodes
```

## Deployment Steps

### 1. Build Docker Images
First, build the Docker images for the frontend and backend services:

For the frontend:
```bash
cd frontend
docker build -t todo-frontend:latest .
cd ..
```

For the backend:
```bash
cd backend
docker build -t todo-backend:latest .
cd ..
```

### 2. Load Images into Minikube
```bash
minikube image load todo-frontend:latest
minikube image load todo-backend:latest
```

### 3. Deploy Using Helm
Navigate to the Helm charts directory and install the main chart:

```bash
cd helm/todo-chatbot-main-chart
helm install todo-chatbot . --set frontend.image.tag=latest --set backend.image.tag=latest
```

### 4. Verify Deployment
Check that all pods are running:

```bash
kubectl get pods
```

Check that services are available:

```bash
kubectl get services
```

### 5. Access the Application
Get the frontend service URL:

```bash
minikube service todo-frontend-service --url
```

Or use the tunnel command to access the service:

```bash
minikube tunnel
```

Then access the frontend at the NodePort displayed in the services list.

## Configuration

### Environment Variables
The application can be configured using the following values in the Helm chart:

- `frontend.replicaCount`: Number of frontend replicas
- `backend.replicaCount`: Number of backend replicas
- `frontend.service.port`: Port for frontend service
- `backend.service.port`: Port for backend service
- `backend.healthCheck.path`: Health check path for backend

### Secrets
Sensitive information like API keys should be stored in Kubernetes secrets:

```bash
kubectl create secret generic chatbot-secrets \
  --from-literal=COHERE_API_KEY=<your-api-key>
```

## Scaling the Application

To scale the frontend or backend services:

```bash
# Scale frontend to 3 replicas
kubectl scale deployment todo-frontend --replicas=3

# Scale backend to 2 replicas
kubectl scale deployment todo-backend --replicas=2
```

## Troubleshooting

### Common Issues

1. **Images not found**: Ensure images are loaded into Minikube using `minikube image load`

2. **Services not accessible**: Check if Minikube tunnel is running with `minikube tunnel`

3. **Pods stuck in Pending state**: Check if there are sufficient resources in Minikube

### Useful Commands

- View pod logs: `kubectl logs <pod-name>`
- Get detailed pod info: `kubectl describe pod <pod-name>`
- Check service endpoints: `kubectl get endpoints`
- List Helm releases: `helm list`

## Cleanup

To remove the deployment:

```bash
helm uninstall todo-chatbot
```

To stop Minikube:

```bash
minikube stop
```

To delete the Minikube cluster:

```bash
minikube delete
```

## AI-Assisted DevOps Commands

### Using kubectl-ai
```bash
# Get all pods (AI-assisted)
kubectl ai get pods

# Describe a problematic pod (AI-assisted)
kubectl ai describe pod <pod-name>
```

### Using Gordon Docker AI
```bash
# Optimize Dockerfile with AI assistance
gordon suggest optimize Dockerfile
```

### Using kagent
```bash
# Analyze cluster health
kagent analyze cluster
```