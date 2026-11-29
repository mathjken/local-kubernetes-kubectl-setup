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
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── pod.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── hpa.yaml
│   └── broken-pod.yaml
├── docs/
│   ├── troubleshooting-log.md
│   └── kubectl-output-evidence.md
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
## Advanced Kubernetes Implementation

The project was extended to implement additional Kubernetes capabilities in a dedicated namespace named `kubernetes-lab`. This improved workload isolation, application configuration, health monitoring, resource observability and automated scaling.

### 10. Namespace Isolation

Created a dedicated namespace to separate the upgraded Nginx application from resources deployed in the default namespace.

Manifest: `manifests/namespace.yaml`

```bash
kubectl apply -f manifests/namespace.yaml
kubectl get namespaces
kubectl get all -n kubernetes-lab
```

The namespace includes project and environment labels to support resource organisation.

### 11. ConfigMaps and Secrets

Created a ConfigMap to manage non-sensitive application configuration independently of the container image.

Manifest: `manifests/configmap.yaml`

Configuration values include:

- `APP_ENV=development`
- `APP_NAME=local-kubernetes-lab`

Created a Kubernetes Secret to demonstrate injecting sensitive configuration into a container through a Secret reference.

Manifest: `manifests/secret.yaml`

The Deployment consumes ConfigMap values through `envFrom` and the Secret through `secretKeyRef`.

Verification:

```bash
kubectl get configmaps -n kubernetes-lab
kubectl get secrets -n kubernetes-lab
kubectl exec -n kubernetes-lab <pod-name> -- printenv APP_ENV APP_NAME
```

The Secret environment variable was verified without printing its value.

**Security note:** The demonstration Secret contains a fictional token, not a production credential. Kubernetes Secrets require appropriate RBAC and encryption-at-rest configuration; storing a Secret manifest in a public repository does not make its contents secure.

### 12. Readiness and Liveness Probes

Enhanced the Nginx Deployment with HTTP health probes.

Manifest: `manifests/deployment.yaml`

- Readiness probe: checks the HTTP endpoint on port 80 to determine whether a container can receive traffic.
- Liveness probe: checks the HTTP endpoint to determine whether a container should be restarted.

Both probes use the named container port `http`.

Verification:

```bash
kubectl describe deployment nginx-deployment -n kubernetes-lab
kubectl get pods -n kubernetes-lab
```

The Deployment rollout completed successfully, with all application Pods reporting Ready.

### 13. Metrics Server and Resource Observability

Enabled the Minikube Metrics Server addon to expose resource utilisation metrics through the Kubernetes Metrics API.

```bash
minikube addons enable metrics-server

kubectl rollout status deployment/metrics-server -n kube-system

kubectl top nodes
kubectl top pods -n kubernetes-lab
```

This provided visibility into CPU and memory consumption at node and Pod level.

### 14. Horizontal Pod Autoscaling

Created a Horizontal Pod Autoscaler using the `autoscaling/v2` API.

Manifest: `manifests/hpa.yaml`

Configuration:

| Setting | Value |
|---|---|
| Target Deployment | nginx-deployment |
| Minimum replicas | 2 |
| Maximum replicas | 6 |
| CPU utilisation target | 50% |

Applied and inspected the autoscaler:

```bash
kubectl apply -f manifests/hpa.yaml
kubectl get hpa -n kubernetes-lab
kubectl describe hpa nginx-hpa -n kubernetes-lab
```

**Practical autoscaling test**

Generated temporary CPU load inside an Nginx Deployment Pod and monitored the HPA:

```bash
kubectl get hpa -n kubernetes-lab --watch
```

Observed results:

- Initial Deployment size: 3 replicas.
- Under high CPU load: scaled up to 6 replicas.
- CPU utilisation subsequently returned to approximately 1%.
- After the scale-down stabilisation period: reduced to 2 replicas.

Verified the final Deployment:

```bash
kubectl get deployment nginx-deployment -n kubernetes-lab
kubectl get hpa -n kubernetes-lab
```

This demonstrated both automatic scale-up and scale-down based on measured CPU utilisation.

### 15. Namespaced Service Connectivity

Configured the upgraded Nginx application with a NodePort Service in `kubernetes-lab`.

Manifest: `manifests/service.yaml`

The Service uses:

- Service port: 80
- Target port: named container port `http`
- NodePort: 30081
- Selector: `app=nginx-deployment`

NodePort 30081 was selected because 30080 was already allocated by the original Service in the default namespace.

Verified the Service endpoints and HTTP response:

```bash
kubectl get services -n kubernetes-lab
kubectl get endpoints nginx-service -n kubernetes-lab
curl -I http://127.0.0.1:<tunnel-port>
```

The application returned `HTTP/1.1 200 OK`.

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
| `kubectl get hpa -n kubernetes-lab` | Inspect horizontal autoscaling |
| `kubectl top nodes` | Monitor node resource utilisation |
| `kubectl top pods -n kubernetes-lab` | Monitor Pod resource utilisation |
| `kubectl get events -n kubernetes-lab --sort-by=.lastTimestamp` | Inspect namespace events | 

## Key Learning Outcomes

Through this project, I gained practical experience in:

1. Establishing and managing a local Kubernetes cluster using Minikube.
2. Deploying containerised applications using declarative YAML manifests.
3. Managing Pods, Deployments, ReplicaSets and Services.
4. Scaling workloads manually and automatically.
5. Implementing namespace isolation.
6. Managing application configuration using ConfigMaps and Secrets.
7. Configuring readiness and liveness probes.
8. Defining CPU and memory requests and limits.
9. Enabling Metrics Server and monitoring resource utilisation.
10. Configuring Horizontal Pod Autoscaling using CPU utilisation targets.
11. Demonstrating automatic scale-up and scale-down under changing workloads.
12. Troubleshooting image-pull failures using Pod descriptions and Kubernetes events.
13. Verifying application availability through Service endpoints and HTTP responses.
14. Managing project changes through Git commits and GitHub.

## Evidence

Project screenshots are stored in the `screenshots/` directory. Actual Kubernetes command outputs are recorded in `docs/kubectl-output-evidence.md`.

The evidence covers:

- Local Kubernetes environment verification.
- Namespace, ConfigMap and Secret creation.
- Pod and Deployment status.
- Service configuration, endpoints and HTTP connectivity.
- Resource requests and limits.
- Readiness and liveness probes.
- Metrics Server and CPU/memory utilisation.
- HPA configuration and current scaling status.
- HPA scale-up under CPU load and scale-down after the load was removed.
- Image-pull troubleshooting and recovery.

The command-output evidence complements the screenshots and documents the observed state of the running Minikube cluster.

## Conclusion

This project demonstrates practical Kubernetes workload management using Minikube and kubectl, progressing from basic Pod deployment to more advanced application management.

The implementation covers declarative configuration, workload isolation, configuration management, health checks, resource allocation, monitoring and horizontal autoscaling.

The successful HPA demonstration, which scaled the Nginx Deployment from 3 to 6 replicas under CPU load and subsequently reduced it to 2 replicas, provides practical evidence of Kubernetes automated workload management.
