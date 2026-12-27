### kubectl Cheatsheet – Kubernetes

`kubectl` is the command-line tool used to communicate with the Kubernetes API server and manage cluster resources.

This cheatsheet covers beginner to advanced commands useful for DevOps projects and interviews.

### 1\. Cluster information

| Command                        | Purpose                          |
| ------------------------------ | -------------------------------- |
| kubectl version                | Kubernetes client/server version |
| kubectl cluster-info           | Cluster information              |
| kubectl get nodes              | List worker nodes                |
| kubectl describe node NODE     | Node details                     |
| kubectl get namespaces         | List namespaces                  |
| kubectl config view            | View kubeconfig                  |
| kubectl config current-context | Current cluster context          |
| kubectl get componentstatuses  | Legacy component health command  |

```bash
# Check cluster
kubectl cluster-info

# List nodes
kubectl get nodes

# More node details
kubectl get nodes -o wide

# Describe a node
kubectl describe node minikube
```

### 2\. Pods

![Mastering Kubernetes Pods: The Essential Building Block for CKAD | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/9xyta0-522UaBm4-RRBJC1JGiOBpv9ZRCCWP3fqfPmMBky0DrbZ03AqaHiVzm_V4lsFkVLdCBZDzczK2OLkDxcEGyh6tvxbUchUV6AsC5izcgZZ3PDp94-jY9ntBa--6cbbr8XUhEjQ5pkTguVz-KyG1_4rRICaciGxSwxg3BD19qsAXS4zKp2L_SojlSB3U?purpose=fullsize)

```bash
# List pods
kubectl get pods

# List pods across all namespaces
kubectl get pods -A

# Detailed pod information
kubectl get pods -o wide

# Describe pod
kubectl describe pod my-pod

# Create pod from YAML
kubectl apply -f pod.yaml

# Delete pod
kubectl delete pod my-pod

# Delete pod using YAML
kubectl delete -f pod.yaml

# Execute command inside pod
kubectl exec -it my-pod -- bash

# View pod logs
kubectl logs my-pod

# Follow logs
kubectl logs -f my-pod

# Previous container logs (after restart)
kubectl logs my-pod --previous

# Copy file from pod
kubectl cp my-pod:/app/log.txt ./log.txt
```

### 3\. Deployments

![How to Use Kubernetes Deployments and Services to Manage Pods](https://images.openai.com/static-rsc-4/0wSSME1K1XJDH8kC4pHN8pFbu7Nz8YWPxuaqqyoqO3Bd130Kmacm5IZrs8EBZSrOWkLoZ4FoMT_8NV7XIrgEJfYWxTQWC9uV1U6yGfAovkW6mMs3N6eE1HHY0dTSdCY_yZC1dade_cTQiJpEeQ2wog4x1csXLwTrVWB9XJPfsTLEqO_L74_ViX_iRio7Aqpe?purpose=fullsize)

```bash
# List deployments
kubectl get deployments

# Create deployment
kubectl create deployment user-service \
  --image=nginx

# Describe deployment
kubectl describe deployment user-service

# Scale deployment
kubectl scale deployment user-service --replicas=3

# Update image
kubectl set image deployment/user-service \
  nginx=nginx:1.27

# Check rollout status
kubectl rollout status deployment/user-service

# Deployment history
kubectl rollout history deployment/user-service

# Rollback deployment
kubectl rollout undo deployment/user-service

# Restart deployment
kubectl rollout restart deployment/user-service

# Delete deployment
kubectl delete deployment user-service
```

### 4\. Services and networking

![Kubernetes Networking Explained. Master Kubernetes networking in one… | by DevOps voice | Write A Catalyst | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/9SrO4eBXU7gVxfe6NO4EOgjLqPR3dSqYtAC6W1pr_6mfHyQ6V2H_0WCnvNMMjEyGxlgzQU5UZ5NscYp1Sui0fx4W5NpHkYG5SdGfBDIv2yB4Q_HoeuKB648OT1_yV5sHUT3OHB7vfRWytTOd2EG8BLjWVniUqy3Pn4UN8JSqvYwiCkWbBPRUatZlIpxtfYcy?purpose=fullsize)

| Service      | Purpose                       |
| ------------ | ----------------------------- |
| ClusterIP    | Internal cluster access       |
| NodePort     | Expose service on node port   |
| LoadBalancer | External load balancer        |
| ExternalName | DNS alias to external service |

```bash
# List services
kubectl get services

# Create ClusterIP service
kubectl expose deployment user-service \
  --port=8080 \
  --target-port=8080

# Create NodePort service
kubectl expose deployment user-service \
  --type=NodePort \
  --port=8080

# Create LoadBalancer service
kubectl expose deployment user-service \
  --type=LoadBalancer \
  --port=8080

# Describe service
kubectl describe service user-service

# List endpoints
kubectl get endpoints

# List EndpointSlices
kubectl get endpointslices

# Port forwarding
kubectl port-forward service/user-service 8080:8080
```

### 5\. YAML and resource management

```bash
# Apply configuration
kubectl apply -f deployment.yaml

# Apply all YAML files in folder
kubectl apply -f ./k8s/

# Delete resources from YAML
kubectl delete -f deployment.yaml

# Generate YAML without creating resource
kubectl create deployment nginx \
  --image=nginx --dry-run=client -o yaml

# Export resource YAML
kubectl get deployment user-service -o yaml

# Edit resource directly
kubectl edit deployment user-service

# Get resource as JSON
kubectl get pods -o json

# Validate YAML without applying
kubectl apply --dry-run=server -f deployment.yaml
```

### 6\. ConfigMaps and Secrets

```bash
# Create ConfigMap
kubectl create configmap app-config \
  --from-literal=APP_ENV=production

# List ConfigMaps
kubectl get configmaps

# Describe ConfigMap
kubectl describe configmap app-config

# Create Secret
kubectl create secret generic db-secret \
  --from-literal=DB_PASSWORD=my-password

# List Secrets
kubectl get secrets

# Describe Secret
kubectl describe secret db-secret

# Decode secret value
kubectl get secret db-secret \
  -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

Never commit real secrets or passwords to Git. Kubernetes Secrets are base64-encoded by default, not automatically encrypted at rest.

### 7\. Namespaces

```bash
# List namespaces
kubectl get namespaces

# Create namespace
kubectl create namespace development

# Delete namespace
kubectl delete namespace development

# Get pods in namespace
kubectl get pods -n development

# Apply YAML in namespace
kubectl apply -f deployment.yaml -n development

# Set default namespace
kubectl config set-context --current \
  --namespace=development
```

### 8\. Storage – PV and PVC

![Kubernetes Storage. In Kubernetes, each container can read… | by Pratyush Mathur | Medium](https://images.openai.com/static-rsc-4/1Qm0W1OBeRTVqscHjzJ0R8CGTjxwxIjEf0ChsiwK2Rlce0UgPjvWlxypUR8CaXYnbT2X-YDNYCiVG1-b9I_BlsTBB7JqmuSDj0CHCH7VGat8jeul4umw6wxtXLH-tMeFwVWDHEuPs4bzUoMSOq8kfZzARSoD5KtwibYNvn__PXSU2BTjP8tQrFqrkrcvWxGz?purpose=fullsize)

```bash
# List persistent volumes
kubectl get pv

# List persistent volume claims
kubectl get pvc

# Describe PV
kubectl describe pv my-pv

# Describe PVC
kubectl describe pvc my-pvc

# List storage classes
kubectl get storageclass

# Describe storage class
kubectl describe storageclass standard
```

### 9\. StatefulSets and DaemonSets

```bash
# StatefulSets
kubectl get statefulsets
kubectl describe statefulset postgres
kubectl scale statefulset postgres --replicas=3

# DaemonSets
kubectl get daemonsets
kubectl describe daemonset fluentbit

# Jobs
kubectl get jobs

# CronJobs
kubectl get cronjobs
kubectl create job my-job --image=busybox -- echo hello
```

### 10\. Debugging and troubleshooting

Very important for interviews

```bash
# Check all resources
kubectl get all

# Describe pod
kubectl describe pod my-pod

# Check logs
kubectl logs my-pod

# Stream logs
kubectl logs -f my-pod

# Previous container logs
kubectl logs my-pod --previous

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# Execute shell inside container
kubectl exec -it my-pod -- sh

# Check resource usage
kubectl top nodes
kubectl top pods

# Check pod status and IP
kubectl get pods -o wide

# Check pod YAML
kubectl get pod my-pod -o yaml

# Debug a pod with an ephemeral container
kubectl debug -it my-pod --image=busybox
```

Common pod states:

| Status           | Meaning                          |
| ---------------- | -------------------------------- |
| Pending          | Waiting for scheduling/resources |
| Running          | Pod is running                   |
| CrashLoopBackOff | Container repeatedly crashes     |
| ImagePullBackOff | Image download failing           |
| ErrImagePull     | Image pull error                 |
| OOMKilled        | Container exceeded memory limit  |
| Completed        | Container finished successfully  |

### 11\. Labels and selectors

```bash
# List labels
kubectl get pods --show-labels

# Filter by label
kubectl get pods -l app=user-service

# Add label
kubectl label pod my-pod environment=dev

# Update label
kubectl label pod my-pod environment=prod --overwrite

# Remove label
kubectl label pod my-pod environment-

# Select multiple labels
kubectl get pods -l 'app=user-service,environment=prod'
```

### 12\. Ingress

```bash
# List ingress
kubectl get ingress

# Describe ingress
kubectl describe ingress my-ingress

# Create ingress from YAML
kubectl apply -f ingress.yaml

# Delete ingress
kubectl delete ingress my-ingress

# Check ingress controller pods
kubectl get pods -A
```

Note: An Ingress resource needs an Ingress Controller to actually handle traffic.

### 13\. Helm commands

```bash
# Add repository
helm repo add bitnami https://charts.bitnami.com/bitnami

# Update repositories
helm repo update

# List repositories
helm repo list

# Search charts
helm search repo nginx

# Install chart
helm install my-nginx bitnami/nginx

# List releases
helm list -A

# Upgrade release
helm upgrade my-nginx bitnami/nginx

# Uninstall
helm uninstall my-nginx
```

### 14\. Context switching – multiple clusters

Useful when working with Minikube, EKS, and production clusters.

```bash
# List contexts
kubectl config get-contexts

# Current context
kubectl config current-context

# Switch context
kubectl config use-context minikube

# Set context namespace
kubectl config set-context --current \
  --namespace=production

# Delete context
kubectl config delete-context old-cluster
```

### 15\. Output formatting and filtering

```bash
# Table output
kubectl get pods -o wide

# YAML output
kubectl get pods -o yaml

# JSON output
kubectl get pods -o json

# Get only pod names
kubectl get pods -o name

# JSONPath: get pod names
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# Watch resource changes
kubectl get pods -w

# Sort by creation time
kubectl get pods --sort-by=.metadata.creationTimestamp

# Explain resource fields
kubectl explain deployment.spec
```

### 16\. Real-world microservices example

Suppose you have three applications:

* Frontend – Angular

* User Service – Spring Boot

* Product Service – Spring Boot

![Exposing Kubernetes services to the internet | Scaleway Documentation](https://images.openai.com/static-rsc-4/wS3BI60nv8RiyVTxjPqoRYNEpR1oUqTSdkUqel2sC-3nyGW-6yuH6Sw21qS1GlqF7Bad3cat1x4fn49iV65tIaIcnpPLyV-6gtlZvrkkmgHGDipeKVxCMsfPEQsgFFlEpDh3StXCjBeXL7dENr6wOD6E8F4X-uS5eAo5OlW8lbNjGe6mcIr3N97H3hvWXNPp?purpose=fullsize)

Useful commands:

```bash
# Create namespace
kubectl create namespace ecommerce

# Deploy applications
kubectl apply -f frontend.yaml -n ecommerce
kubectl apply -f user-service.yaml -n ecommerce
kubectl apply -f product-service.yaml -n ecommerce

# Check deployments
kubectl get deployments -n ecommerce

# Check pods
kubectl get pods -n ecommerce -o wide

# Check services
kubectl get services -n ecommerce

# Scale user service
kubectl scale deployment user-service \
  --replicas=3 -n ecommerce

# Check logs
kubectl logs deployment/user-service -n ecommerce

# Watch pods
kubectl get pods -n ecommerce -w
```

Your User Service can communicate with Product Service using Kubernetes DNS:

```text
http://product-service:8080
```

No need to manually configure Pod IP addresses.

### 17\. Quick revision – commands to memorize

| Command              | Remember                    |
| -------------------- | --------------------------- |
| kubectl get          | View resources              |
| kubectl describe     | Detailed information        |
| kubectl apply        | Create/update resources     |
| kubectl delete       | Delete resources            |
| kubectl logs         | Application logs            |
| kubectl exec         | Execute inside container    |
| kubectl scale        | Change replicas             |
| kubectl rollout      | Deployment updates/rollback |
| kubectl expose       | Create service              |
| kubectl port-forward | Local access                |
| kubectl top          | Resource usage              |
| kubectl get events   | Troubleshooting events      |
| kubectl explain      | YAML field documentation    |

### 18\. Hands-on practice checklist

Kubernetes practice

0/14

Create a namespace

Deploy an Nginx application

Scale deployment to 3 replicas

Expose application using ClusterIP

Access application using port-forward

Create ConfigMap and inject into Pod

Create Kubernetes Secret

Create PersistentVolumeClaim

Deploy two Spring Boot microservices

Configure service-to-service communication

Create Ingress

Perform rolling update and rollback

Debug a CrashLoopBackOff pod

Install an application using Helm

My recommendation: Practise these commands using Minikube or K3s on your Fedora laptop. Focus on `get`, `describe`, `apply`, `logs`, `exec`, `scale` and `rollout` first. These are particularly important for entry-level DevOps and Kubernetes interviews.
