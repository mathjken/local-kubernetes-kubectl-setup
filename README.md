# Local Kubernetes Cluster and kubectl Setup

## Project Overview

This project demonstrates the deployment, management, scaling, networking, resource allocation and troubleshooting of containerised applications using Kubernetes.

A local Kubernetes cluster was established using Minikube, with Docker Desktop providing the container runtime and kubectl used to communicate with the Kubernetes API.

Nginx was deployed as a standalone Pod and as a three-replica Deployment. A NodePort Service was configured to expose the application, and CPU and memory requests and limits were applied.

The project also demonstrates troubleshooting an invalid container image that caused an `ImagePullBackOff` error.

## Technologies Used

- Kubernetes
- Minikube
- kubectl
- Docker Desktop
- Docker
- Nginx
- YAML

## Project Structure

```text
local-kubernetes-kubectl-setup/
├── README.md
├── manifests/
│   ├── pod.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── broken-pod.yaml
├── docs/
│   └── troubleshooting-log.md
└── screenshots/
```

## Kubernetes Architecture

The project contains:

- A standalone Nginx Pod.
- An Nginx Deployment managing three replicas.
- A ReplicaSet maintaining the desired number of Deployment Pods.
- A NodePort Service exposing Nginx on port 30080.
- CPU and memory resource requests and limits.

### Application Configuration

| Component | Configuration |
|---|---|
| Standalone Pod | nginx-pod |
| Deployment | nginx-deployment |
| Desired replicas | 3 |
| Container image | nginx:latest |
| Container port | 80 |
| Service | nginx-service |
| Service type | NodePort |
| NodePort | 30080 |
| CPU request | 100m |
| CPU limit | 500m |
| Memory request | 64Mi |
| Memory limit | 128Mi |

## Setup and Deployment

### 1. Start Minikube

```bash
minikube start --driver=docker
```

### 2. Verify the cluster

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

### 3. Deploy the standalone Pod

```bash
kubectl apply -f manifests/pod.yaml
kubectl get pods
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

### 4. Deploy the Nginx Deployment

```bash
kubectl apply -f manifests/deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

### 5. Test replica scaling

Scale to five replicas:

```bash
kubectl scale deployment nginx-deployment --replicas=5
kubectl get deployments
kubectl get pods
```

Restore three replicas:

```bash
kubectl scale deployment nginx-deployment --replicas=3
```

### 6. Create the NodePort Service

```bash
kubectl apply -f manifests/service.yaml
kubectl get services
kubectl describe service nginx-service
kubectl get endpoints nginx-service
```

### 7. Test application access

```bash
minikube service nginx-service --url
```

Use the returned URL to test Nginx:

```bash
curl -I http://127.0.0.1:<returned-port>
```

Expected response:

```text
HTTP/1.1 200 OK
Server: nginx
```

### 8. Verify resource requests and limits

```bash
kubectl describe deployment nginx-deployment
```

The Deployment configures:

- CPU request: 100m
- CPU limit: 500m
- Memory request: 64Mi
- Memory limit: 128Mi

### 9. Troubleshooting

A test Pod was deployed with an invalid image tag:

```text
nginx:invalid-version
```

The Pod entered `ErrImagePull` and subsequently `ImagePullBackOff`.

The issue was investigated using:

```bash
kubectl get pods
kubectl describe pod broken-nginx-pod
```

The Events section identified the root cause as:

```text
manifest unknown
```

The image was corrected to:

```text
nginx:latest
```

The updated manifest was applied:

```bash
kubectl apply -f manifests/broken-pod.yaml
```

The Pod subsequently reached `Running` with `Ready: True`.

Further details are available in `docs/troubleshooting-log.md`.

## Useful Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get deployments` | List Deployments |
| `kubectl get services` | List Services |
| `kubectl get all -A` | Inspect cluster resources |
| `kubectl describe pod <name>` | Inspect Pod details and events |
| `kubectl logs <name>` | View container logs |
| `kubectl apply -f <file>` | Apply a YAML manifest |
| `kubectl delete -f <file>` | Delete resources from a manifest |
| `kubectl scale deployment <name> --replicas=<number>` | Scale a Deployment |
| `kubectl rollout status deployment/<name>` | Check Deployment rollout |

## Key Learning Outcomes

Through this project, I gained practical experience in:

1. Establishing and inspecting a local Kubernetes cluster.
2. Deploying containerised applications using YAML manifests.
3. Understanding Pods, Deployments and ReplicaSets.
4. Scaling applications through Kubernetes Deployments.
5. Exposing applications using NodePort Services.
6. Understanding Kubernetes Service selectors and endpoints.
7. Configuring CPU and memory requests and limits.
8. Diagnosing container image-pull failures using Kubernetes events.
9. Applying configuration changes and verifying successful rollouts.

## Evidence

Project screenshots are stored in the `screenshots/` directory and document the environment setup, cluster status, Pod deployment, Deployment scaling, Service connectivity, resource configuration and troubleshooting process.

## Conclusion

This project demonstrates practical understanding of core Kubernetes workload management and networking concepts, including declarative configuration, replica management, Service discovery, resource allocation and troubleshooting within a local Minikube environment.
