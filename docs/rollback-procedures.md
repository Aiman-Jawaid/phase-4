# Rollback Procedures

## Overview
This document outlines the procedures for rolling back the Todo Dashboard with AI chatbot deployment to a previous version in case of issues with the current deployment.

## Helm Rollback Capabilities

Helm provides built-in rollback functionality that allows you to revert to a previous release revision.

### Check Release History
To view the history of releases for your deployment:
```bash
helm history todo-chatbot
```

### Rollback to Previous Version
To rollback to a specific revision (e.g., revision 2):
```bash
helm rollback todo-chatbot 2
```

By default, Helm will rollback to the most recent previous release if no revision number is specified:
```bash
helm rollback todo-chatbot
```

### Verify Rollback
After performing a rollback, verify that the deployment was successful:
```bash
helm status todo-chatbot
kubectl get pods
kubectl get services
```

## Configuration for Rollbacks

### Helm Chart Configuration
The Helm charts are configured with the following settings to support rollbacks:

1. **Revision History Limit**: The charts are configured to keep a history of previous releases to enable rollbacks.

2. **Immutable Resources**: Certain resources like ConfigMaps and Secrets are designed to be updated rather than replaced to prevent disruption during rollbacks.

### Deployment Strategy
The deployment uses a rolling update strategy which allows for smooth rollbacks:
- `maxUnavailable: 1` - Ensures at least some pods are available during updates
- `maxSurge: 1` - Limits the number of additional pods during updates

## Manual Rollback Process

If Helm rollback is not sufficient, you can perform a manual rollback:

### 1. Identify the Working Version
Determine which Docker image tags were working previously:
```bash
kubectl get deployments -o yaml | grep image:
```

### 2. Update Deployments Manually
Manually update the deployments to use the previous image versions:
```bash
kubectl set image deployment/todo-chatbot-backend-chart backend=todo-backend:<previous-tag>
kubectl set image deployment/todo-chatbot-frontend-chart frontend=todo-frontend:<previous-tag>
```

### 3. Verify the Manual Rollback
Check that the pods are running with the correct images:
```bash
kubectl get pods -o yaml | grep image
```

## Rollback Considerations

### Data Persistence
- Database migrations should be designed to be backward compatible
- If using persistent volumes, ensure data compatibility between versions
- Consider taking snapshots before performing updates

### Configuration Changes
- Configuration changes in ConfigMaps/Secrets may need to be rolled back separately
- Environment-specific configurations should be versioned alongside application code

### Service Availability
- The rolling update strategy minimizes downtime during rollbacks
- Health checks ensure that only healthy pods receive traffic
- Monitor service availability during the rollback process

## Best Practices

1. **Test Rollback Procedures**: Regularly test your rollback procedures in a non-production environment.

2. **Monitor Rollbacks**: Closely monitor the application after a rollback to ensure it's functioning correctly.

3. **Communicate Rollbacks**: Inform stakeholders when a rollback is performed and document the reason.

4. **Post-Rollback Actions**: After a successful rollback, investigate the cause of the issue that necessitated the rollback.

## Troubleshooting Rollbacks

### Rollback Failure
If a rollback fails:
1. Check the status: `helm status todo-chatbot`
2. Review the logs: `kubectl logs <problematic-pod-name>`
3. Examine the deployment: `kubectl describe deployment <deployment-name>`

### Partial Rollback
If only part of the system rolled back successfully:
1. Identify which components failed to rollback
2. Perform manual interventions where necessary
3. Consider using `helm rollback --force` to force the rollback

## Automation

Consider implementing automated rollback triggers based on:
- Health check failures
- Performance degradation
- Error rate thresholds
- Manual intervention requirements after a certain time period