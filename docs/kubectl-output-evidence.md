# Kubernetes kubectl Output Evidence

This document records actual command outputs from the local Minikube cluster.

Evidence captured: 2026-11-29 23:46 UTC

## 1. Namespace
```text
NAME             STATUS   AGE
kubernetes-lab   Active   89m
```

## 2. ConfigMap and Secret
```text
NAME                         DATA   AGE
configmap/kube-root-ca.crt   1      89m
configmap/nginx-config       2      86m

NAME                  TYPE     DATA   AGE
secret/nginx-secret   Opaque   1      86m
```

## 3. Deployment and Pods
```text
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           81m
NAME                                READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
nginx-deployment-6fcf5d65b7-xtg6g   1/1     Running   0          81m   10.244.0.14   minikube   <none>           <none>
nginx-deployment-6fcf5d65b7-zwxzg   1/1     Running   0          81m   10.244.0.16   minikube   <none>           <none>
```

## 4. Service and Endpoints
```text
NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-service   NodePort   10.108.37.253   <none>        80:30081/TCP   75m
NAME            ENDPOINTS                       AGE
nginx-service   10.244.0.14:80,10.244.0.16:80   75m
```

## 5. Health Probes and Resource Configuration
```text
Name:                   nginx-deployment
Namespace:              kubernetes-lab
CreationTimestamp:      Sun, 29 Nov 2026 22:24:40 +0000
Labels:                 app=nginx-deployment
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=nginx-deployment
Replicas:               2 desired | 2 updated | 2 total | 2 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx-deployment
  Containers:
   nginx:
    Image:      nginx:latest
    Port:       80/TCP (http)
    Host Port:  0/TCP (http)
    Limits:
      cpu:     500m
      memory:  128Mi
    Requests:
      cpu:      100m
      memory:   64Mi
    Liveness:   http-get http://:http/ delay=10s timeout=1s period=10s #success=1 #failure=3
    Readiness:  http-get http://:http/ delay=5s timeout=1s period=5s #success=1 #failure=3
    Environment Variables from:
      nginx-config  ConfigMap  Optional: false
    Environment:
      APP_DEMO_TOKEN:  <set to the key 'APP_DEMO_TOKEN' in secret 'nginx-secret'>  Optional: false
    Mounts:            <none>
  Volumes:             <none>
  Node-Selectors:      <none>
  Tolerations:         <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Progressing    True    NewReplicaSetAvailable
  Available      True    MinimumReplicasAvailable
OldReplicaSets:  <none>
NewReplicaSet:   nginx-deployment-6fcf5d65b7 (2/2 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  42m   deployment-controller  Scaled down replica set nginx-deployment-6fcf5d65b7 from 6 to 3
  Normal  ScalingReplicaSet  39m   deployment-controller  Scaled down replica set nginx-deployment-6fcf5d65b7 from 3 to 2
```

## 6. Metrics Server
```text
NAME                     SERVICE                      AVAILABLE   AGE
v1beta1.metrics.k8s.io   kube-system/metrics-server   True        70m
NAME       CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)   
minikube   567m         14%      1335Mi          34%         
NAME                                CPU(cores)   MEMORY(bytes)   
nginx-deployment-6fcf5d65b7-xtg6g   1m           5Mi             
nginx-deployment-6fcf5d65b7-zwxzg   1m           4Mi             
```

## 7. Horizontal Pod Autoscaler
```text
NAME        REFERENCE                     TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
nginx-hpa   Deployment/nginx-deployment   cpu: 1%/50%   2         6         2          65m
Name:                                                  nginx-hpa
Namespace:                                             kubernetes-lab
Labels:                                                <none>
Annotations:                                           <none>
CreationTimestamp:                                     Sun, 29 Nov 2026 22:40:48 +0000
Reference:                                             Deployment/nginx-deployment
Metrics:                                               ( current / target )
  resource cpu on pods  (as a percentage of request):  1% (1m) / 50%
Min replicas:                                          2
Max replicas:                                          6
Deployment pods:                                       2 current / 2 desired
Conditions:
  Type            Status  Reason            Message
  ----            ------  ------            -------
  AbleToScale     True    ReadyForNewScale  recommended size matches current size
  ScalingActive   True    ValidMetricFound  the HPA was able to successfully calculate a replica count from cpu resource utilization (percentage of request)
  ScalingLimited  True    TooFewReplicas    the desired replica count is less than the minimum replica count
Events:
  Type    Reason             Age   From                       Message
  ----    ------             ----  ----                       -------
  Normal  SuccessfulRescale  42m   horizontal-pod-autoscaler  New size: 3; reason: All metrics below target
  Normal  SuccessfulRescale  39m   horizontal-pod-autoscaler  New size: 2; reason: All metrics below target
```
## 8. HPA Scale-up During CPU Load

The following observations were recorded while CPU load was generated in an Nginx container:

```text
cpu: 1%/50%   replicas: 3
cpu: 87%/50%  replicas: 3
cpu: 87%/50%  replicas: 6
cpu: 181%/50% replicas: 6
cpu: 89%/50%  replicas: 6
cpu: 87%/50%  replicas: 6
cpu: 91%/50%  replicas: 6


The HPA increased the Deployment from 3 to 6 replicas when CPU utilisation exceeded the 50% target.
9. HPA Scale-down After CPU Load
After the CPU load was stopped, utilisation returned to approximately 1% and the HPA reduced the replica count:
cpu: 1%/50% replicas: 3
cpu: 1%/50% replicas: 3
cpu: 1%/50% replicas: 2


The Deployment returned to its configured minimum of 2 replicas.
EOF

These are historical observations from the test, while Section 7 records the later live cluster snapshot.


