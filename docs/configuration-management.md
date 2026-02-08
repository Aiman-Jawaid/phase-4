# Configuration Management Procedures

## Overview
This document outlines the procedures for managing configuration and secrets in the Todo Chatbot application deployed on Kubernetes.

## Configuration Management

### ConfigMaps
Non-sensitive configuration parameters are managed using Kubernetes ConfigMaps:

- **Backend ConfigMap**: `backend-config`
  - Contains database URL, environment settings, and log levels
  - Located in `backend/k8s/configmap.yaml`

- **Frontend ConfigMap**: `frontend-config`
  - Contains environment variables for the frontend application
  - Located in `frontend/k8s/configmap.yaml`

### Updating ConfigMaps
To update configuration values:

1. Modify the appropriate ConfigMap file
2. Apply the changes to the cluster:
   ```bash
   kubectl apply -f path/to/configmap.yaml
   ```
3. For many applications, you'll need to restart the pods to pick up the new configuration:
   ```bash
   kubectl rollout restart deployment/<deployment-name>
   ```

## Secret Management

### Kubernetes Secrets
Sensitive information like API keys are stored in Kubernetes Secrets:

- **Chatbot Secrets**: `chatbot-secrets`
  - Contains the Cohere API key
  - Located in `backend/k8s/secrets.yaml`

### Updating Secrets
To update secret values:

1. Encode the new value in base64:
   ```bash
   echo -n 'your-secret-value' | base64
   ```
2. Update the secret file with the new base64-encoded value
3. Apply the changes to the cluster:
   ```bash
   kubectl apply -f path/to/secrets.yaml
   ```
4. Restart the pods to pick up the new secret values:
   ```bash
   kubectl rollout restart deployment/<deployment-name>
   ```

## Helm-Based Configuration

### Using Helm Values
Configuration can also be managed through Helm values files:

- **Main Chart Values**: `helm/todo-chatbot-main-chart/values.yaml`
- **Backend Chart Values**: `backend/helm/backend-chart/values.yaml`
- **Frontend Chart Values**: `frontend/helm/frontend-chart/values.yaml`

### Installing/Upgrading with Custom Values
To deploy with custom configuration values:
```bash
helm install todo-chatbot ./helm/todo-chatbot-main-chart -f custom-values.yaml
```

Or to upgrade an existing deployment:
```bash
helm upgrade todo-chatbot ./helm/todo-chatbot-main-chart -f custom-values.yaml
```

## Best Practices

1. **Never hardcode sensitive information** in source code or configuration files
2. **Use environment-specific values files** for different environments (dev, staging, prod)
3. **Regularly rotate secrets** and update them in the Kubernetes Secrets
4. **Test configuration changes** in a non-production environment before applying to production
5. **Keep backups** of important configuration and secret values
6. **Use appropriate RBAC** to restrict access to ConfigMaps and Secrets