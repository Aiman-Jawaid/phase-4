# Data Model: Local Kubernetes Deployment for Todo Chatbot

## Overview
This document outlines the data models and entities relevant to the containerized Todo Dashboard with AI chatbot deployment. Note that this feature focuses primarily on infrastructure deployment rather than data model changes, so the existing data models remain unchanged.

## Key Entities

### 1. Frontend Service
**Description**: The Next.js dashboard application that provides the user interface for Todo operations and chatbot interaction
**Fields**:
- service_id: Unique identifier for the service
- name: Name of the service (e.g., "frontend")
- image: Docker image reference
- replicas: Number of pod replicas to maintain
- ports: Port mappings for the service
- environment: Environment variables for the service
- resources: CPU and memory resource requests/limits

### 2. Backend Service
**Description**: The API service that handles Todo CRUD operations, authentication, and connects to the AI chatbot
**Fields**:
- service_id: Unique identifier for the service
- name: Name of the service (e.g., "backend")
- image: Docker image reference
- replicas: Number of pod replicas to maintain
- ports: Port mappings for the service
- environment: Environment variables for the service
- resources: CPU and memory resource requests/limits
- health_check_path: Path for health check endpoints

### 3. AI Chatbot Service
**Description**: The Cohere-powered chatbot service that provides intelligent responses to user queries
**Fields**:
- service_id: Unique identifier for the service
- name: Name of the service (e.g., "chatbot")
- image: Docker image reference (if containerized separately)
- api_endpoint: Endpoint for AI service communication
- api_key_secret: Reference to Kubernetes secret containing API key

### 4. Configuration
**Description**: Application settings stored in Kubernetes ConfigMaps for non-sensitive data
**Fields**:
- config_map_name: Name of the ConfigMap
- data: Key-value pairs of configuration settings
- namespace: Namespace where ConfigMap is deployed

### 5. Secrets
**Description**: Sensitive information like API keys stored in Kubernetes Secrets
**Fields**:
- secret_name: Name of the Secret
- data: Base64-encoded key-value pairs of sensitive data
- namespace: Namespace where Secret is deployed
- type: Type of secret (generic, TLS, etc.)

### 6. Deployment
**Description**: Kubernetes resource defining how containers should be deployed and managed
**Fields**:
- deployment_name: Name of the deployment
- replicas: Desired number of pod replicas
- selector: Label selector for identifying pods
- template: Pod template specification
- strategy: Update strategy (rolling update, recreate)

### 7. Service
**Description**: Kubernetes resource providing network access to deployed pods
**Fields**:
- service_name: Name of the service
- type: Service type (ClusterIP, NodePort, LoadBalancer)
- selector: Label selector for pods
- ports: Port mappings for the service

### 8. Helm Chart Values
**Description**: Configuration parameters for the Helm chart
**Fields**:
- frontend.image.repository: Docker image repository for frontend
- frontend.image.tag: Docker image tag for frontend
- frontend.replicaCount: Number of frontend replicas
- frontend.service.port: Port for frontend service
- backend.image.repository: Docker image repository for backend
- backend.image.tag: Docker image tag for backend
- backend.replicaCount: Number of backend replicas
- backend.service.port: Port for backend service
- backend.healthCheck.path: Health check path for backend
- resources.requests.cpu: CPU request for containers
- resources.requests.memory: Memory request for containers
- resources.limits.cpu: CPU limit for containers
- resources.limits.memory: Memory limit for containers

## Relationships
- Frontend Service communicates with Backend Service via HTTP/HTTPS
- Backend Service communicates with AI Chatbot Service via API calls
- Both Frontend and Backend Services reference Configuration and Secrets
- Deployments manage the lifecycle of Pods
- Services provide network access to Pods managed by Deployments

## Validation Rules
- Service names must follow DNS-1123 label standard
- Image references must be valid Docker image paths
- Resource requests must be less than or equal to resource limits
- Environment variables must not contain sensitive information
- Secrets must be referenced securely and not logged

## State Transitions (for Deployment)
- Pending → Running: When pods are scheduled and containers start
- Running → Failed: When containers crash repeatedly
- Running → Updating: During rolling updates
- Updating → Running: After successful update
- Running → Terminating: When deployment is scaled down or deleted