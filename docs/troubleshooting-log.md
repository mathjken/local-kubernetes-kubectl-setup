# Kubernetes Troubleshooting Log

## Incident: Nginx Pod ImagePullBackOff

### 1. Problem
A test Pod named `broken-nginx-pod` failed to start because
the container image referenced a non-existent image tag.

### 2. Initial configuration
- Pod: broken-nginx-pod
- Initial image: nginx:invalid-version
- Observed statuses: ErrImagePull and ImagePullBackOff

### 3. Investigation
Commands used:

```bash
kubectl get pods
kubectl describe pod broken-nginx-pod

The Events section reported:
- Failed to pull image nginx:invalid-version
- manifest unknown
- ErrImagePull
- ImagePullBackOff
4. Root cause
The specified image tag did not exist in the container
image registry. Kubernetes could not retrieve the image.
5. Resolution
Updated the image reference in
manifests/broken-pod.yaml:

From: nginx:invalid-version
To: nginx:latest

Reapplied the manifest:
kubectl apply -f manifests/broken-pod.yaml


6. Verification
Commands used:
kubectl get pods
kubectl describe pod broken-nginx-pod


Result:
- Pod status: Running
- Container ready: True
- Restart count: 0
- Image: nginx:latest
7. Lessons learned
- Verify container image names and tags before deployment.
- Use kubectl get pods to identify unhealthy workloads.
- Use kubectl describe pod to investigate scheduling,
  container and image-pull failures.
- Read the Events section to identify the underlying cause.
- Correct the manifest and reapply the configuration.

Save and exit Nano.

Then verify the file:

```bash
cat docs/troubleshooting-log.md
