### kubectl Tutorial – Complete Kubernetes CLI Guide

kubectl (Kubernetes Control) is the command-line tool used to communicate with and manage Kubernetes clusters.

You can use kubectl with:

* Minikube – Local Kubernetes.

* K3s – Lightweight Kubernetes.

* Amazon EKS – AWS Kubernetes.

* Google GKE – Google Kubernetes.

* Azure AKS – Azure Kubernetes.

Since you've been learning Minikube and eksctl, this tutorial will teach you kubectl from beginner to advanced, using practical examples.

![How Organizations are Streamlining Kubeconfig Management: Insights and Strategies | by Mr.PlanB | Medium](https://images.openai.com/static-rsc-4/xJlYUxtLq6juvHaFCdaAtlm34g-LF6Sxhdh9sIW2s0jxnDKK7oLYmvUFEQbxmnx1k80S6hq-3DgRsI7st4F9qZwEdKWQ9nBlCr_loLRJyFIAe1bOfcrI7ACJ3CZ6O2WrJdhgVNO_wgpjXhu4nEFHPo8ah-r-yuZd0wOZ_iyBmnrzkhT7cjKpwyHt2_2RVK0C?purpose=fullsize)

### 1\. How kubectl works

When you execute:

```bash
kubectl get pods
```

The request follows this path:

```text
Your Terminal
     |
     v
   kubectl
     |
     v
Kubernetes API Server
     |
     v
etcd Database
     |
     v
Kubernetes Resources
     |
     v
Pods / Services / Deployments
```

Important components:

| Component          | Responsibility                  |
| ------------------ | ------------------------------- |
| kubectl            | Sends commands                  |
| API Server         | Receives and processes requests |
| etcd               | Stores cluster state            |
| Scheduler          | Assigns Pods to nodes           |
| Controller Manager | Maintains desired state         |
| Kubelet            | Manages Pods on nodes           |

Remember: kubectl does not directly communicate with Pods. It communicates with the Kubernetes API Server.

### 2\. Install kubectl on Fedora

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Install:

```bash
sudo install -m 0755 kubectl /usr/local/bin/kubectl
```

Check:

```bash
kubectl version --client
```

Check configuration:

```bash
kubectl config view
```

### 3\. Connect to a Kubernetes cluster

If you're using Minikube:

```bash
minikube start
kubectl get nodes
```

If you're using Amazon EKS:

```bash
aws eks update-kubeconfig \
  --name learning-cluster \
  --region ap-south-1
```

Check connection:

```bash
kubectl cluster-info
```

List nodes:

```bash
kubectl get nodes
```

Example:

```text
NAME       STATUS   ROLES
minikube   Ready    control-plane
```

### 4\. Understand kubectl command structure

Most kubectl commands follow this structure:

```bash
kubectl <command> <resource> <name> <flags>
```

Examples:

```bash
kubectl get pods

kubectl describe pod nginx

kubectl delete pod nginx

kubectl get deployments -o yaml
```

Common commands:

| Command      | Purpose                       |
| ------------ | ----------------------------- |
| get          | List resources                |
| describe     | Detailed resource information |
| create       | Create resources              |
| apply        | Apply configuration           |
| delete       | Delete resources              |
| edit         | Edit resources                |
| logs         | View container logs           |
| exec         | Execute inside container      |
| port-forward | Forward local port            |
| explain      | Explain resource fields       |

### 5\. Pods

A Pod is the smallest deployable unit in Kubernetes.

![Kubernetes Pods vs Nodes: What Sets Them Apart | Last9](https://images.openai.com/static-rsc-4/DAIzB3M2WJ1SD05EOAb_N9p61iZLxPxOBMI-OB77c3AGeBW2fEA48zKlyImSCfta1_rMOcbFyKJppDUj1a7PPRcH5evN9l_adSnLHNZNVZEJ_Moaavhxia6Wedy0xtVLCz6ZEPo0WzIi00KKbQO8k0mo1IN9uWC-UUcvMhkQ64Fo4zUZzrn8Z5SiJgprQzSZ?purpose=fullsize)

Create an Nginx Pod:

```bash
kubectl run nginx \
  --image=nginx \
  --port=80
```

List Pods:

```bash
kubectl get pods
```

Detailed information:

```bash
kubectl describe pod nginx
```

Delete:

```bash
kubectl delete pod nginx
```

Create another Pod with YAML.

`pod.yaml`:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx

spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

Apply:

```bash
kubectl apply -f pod.yaml
```

Check:

```bash
kubectl get pods -o wide
```

### 6\. Deployments

In real applications, you generally use Deployments instead of creating standalone Pods.

A Deployment manages ReplicaSets, which maintain the desired number of Pods.

![SDC#25 - Practical Intro to Kubernetes - by Saurabh Dashora](https://images.openai.com/static-rsc-4/X8ixSOaBSPQqDaT3AYKyaXkoiS-C_aujFGxcHrmaHvC9MNYTkMGAO2H5_tR9640CWris4mRk5hdHv8LmG7r8Oj1kbEtfkZeQrgog1jzbaTiVXy-NRM26baSlzABMIQ0vvJg0YrdmSxEqY6UphGoRGYIe8uZNyVcIx0mO8n3RHyj7Sm5-to83ObpxFYz1mwTp?purpose=fullsize)

Create a Deployment:

```bash
kubectl create deployment nginx \
  --image=nginx
```

List:

```bash
kubectl get deployments
```

Scale to three replicas:

```bash
kubectl scale deployment nginx \
  --replicas=3
```

Check Pods:

```bash
kubectl get pods
```

Update image:

```bash
kubectl set image deployment/nginx \
  nginx=nginx:1.27
```

Check rollout:

```bash
kubectl rollout status deployment/nginx
```

Rollback:

```bash
kubectl rollout undo deployment/nginx
```

Delete:

```bash
kubectl delete deployment nginx
```

### 7\. Services

Services provide stable networking for Pods.

![ClusterIP vs NodePort vs LoadBalancer vs Ingress - Red Hat Learning Community](https://images.openai.com/static-rsc-4/jyXwQdezrLnbRvbjAv1QwVuj_v4OJ79QIwpRIq0E8XwnBxanVcZKXnSaXzxyNY-MPhbWlCDG9itisa_B5V4b63a83jBYJcAkWV4hSexx3kXyyEa2iITEbVaViJz8A1fHbD2f8AppwLj8zonpOoIX0OuMZRe-SAr2Juk6c4bnmpgwXu0VwEpLvJLlsbvGbAf9?purpose=fullsize)

Create a Service:

```bash
kubectl expose deployment nginx \
  --name=nginx-service \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

Check:

```bash
kubectl get services
```

Get detailed information:

```bash
kubectl describe service nginx-service
```

Access using Minikube:

```bash
minikube service nginx-service
```

### Service types

| Type         | Purpose                      |
| ------------ | ---------------------------- |
| ClusterIP    | Internal communication       |
| NodePort     | Exposes service on node port |
| LoadBalancer | External load balancer       |

### 8\. Namespaces

Namespaces logically separate resources inside a Kubernetes cluster.

Example:

```text
Kubernetes Cluster
       |
       +---- development
       |        |
       |        +---- user-service
       |        +---- product-service
       |
       +---- staging
       |        |
       |        +---- user-service
       |
       +---- production
                |
                +---- user-service
```

List namespaces:

```bash
kubectl get namespaces
```

Create namespace:

```bash
kubectl create namespace development
```

Deploy application inside namespace:

```bash
kubectl create deployment nginx \
  --image=nginx \
  -n development
```

List Pods:

```bash
kubectl get pods -n development
```

List resources across all namespaces:

```bash
kubectl get pods -A
```

Set default namespace for current context:

```bash
kubectl config set-context \
  --current \
  --namespace=development
```

### 9\. ConfigMaps

ConfigMaps store non-sensitive configuration.

Create:

```bash
kubectl create configmap app-config \
  --from-literal=APP_NAME=UserService \
  --from-literal=APP_ENV=development
```

Check:

```bash
kubectl get configmaps
kubectl describe configmap app-config
```

Use in Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: user-app

spec:
  replicas: 1

  selector:
    matchLabels:
      app: user-app

  template:
    metadata:
      labels:
        app: user-app

    spec:
      containers:
        - name: user-app
          image: nginx

          env:
            - name: APP_NAME
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: APP_NAME
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

### 10\. Secrets

Secrets store sensitive configuration such as passwords and tokens.

Create:

```bash
kubectl create secret generic db-secret \
  --from-literal=DB_USERNAME=postgres \
  --from-literal=DB_PASSWORD=mysecret
```

Check:

```bash
kubectl get secrets
```

Use in Deployment:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: DB_PASSWORD
```

Remember: Kubernetes Secrets are base64-encoded by default, not encrypted automatically. Configure encryption at rest and restrict RBAC access in production.

### 11\. Logs and debugging

These are some of the most important kubectl commands for developers and DevOps engineers.

View logs:

```bash
kubectl logs nginx
```

Follow logs:

```bash
kubectl logs -f nginx
```

For a Deployment:

```bash
kubectl logs deployment/nginx
```

Enter a container:

```bash
kubectl exec -it nginx -- /bin/bash
```

If Bash is unavailable:

```bash
kubectl exec -it nginx -- /bin/sh
```

Copy files:

```bash
kubectl cp nginx:/etc/nginx/nginx.conf ./nginx.conf
```

Describe Pod:

```bash
kubectl describe pod nginx
```

View events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

View resource usage:

```bash
kubectl top nodes
kubectl top pods
```

The last two commands require Metrics Server to be installed and working.

### 12\. StatefulSets, DaemonSets and Jobs

Kubernetes has different workload controllers for different requirements.

Deployment

![Editing Kubernetes Pods and Deployments: A Practical Guide | by Jiadong Chen | Medium](https://images.openai.com/static-rsc-4/-VxR3p6ZdCnji2KiXiEpqgLM5OBFN5K4z9beOqtwCZ2AHITaPkExuGeye8dd4cxBykGhU2QdlP7ery_nQx5Kd3d-0ZdtuMKcmO0e_jV2WlDen-KIMbtYnZ2wcZ2iRbSl-kQ6ygQ49KN9koohye3nyM1WAK-3sd60OuAjx5xjsSNmXuSGL4zOzlbx-ev8nZ35?purpose=fullsize)

Used for stateless applications such as Spring Boot APIs and frontend servers.

```bash
kubectl create deployment user-service \
  --image=nginx --replicas=3
```

StatefulSet

![Coding Holy Grail | Blog](https://images.openai.com/static-rsc-4/-B-Hz8rPdb1QLCwdvwAp5s7vpSe85zuHRgZvuz0plmMcJ5w3JXJGsXLJRthe5sN4N51dvXTUQhXOJ5bOn31REStZby8--L7Zy1HcOZeqM65h2h0wLHCgOkNDZw-ayDDXDehFWDmQZVlNRTcSvtLly_cD8F8hoLcp7w1gIeu0SczMMxs5lV13mjEqajnlktsk?purpose=fullsize)

Used for stateful applications such as databases that need stable identities and storage.

```bash
kubectl get statefulsets
```

DaemonSet

![Mastering Kubernetes DaemonSet: A Must-Know for Cluster Management! 🚀](https://images.openai.com/static-rsc-4/WCfMnCZSN6aHtRf4PACd24vQ15w1VzHpqfWVmf-WXcQ9MkWllNMmaIb1JBC-K4hSe9vXTS_gx0Vm3gvDyhJJ94OkM4zlmidS_TI_b2YJezZwAtYVdNXqbOHrdmevuGYxWr3OFWPec7uRjj1YoKjLKXyX1P1Mjg6tQC8vNPotXVY27Wr3vF2qjxqNmc7zFPX-?purpose=fullsize)

Runs a Pod on every eligible node. Common for monitoring and logging agents.

```bash
kubectl get daemonsets -A
```

Job and CronJob

Used for tasks that run to completion and scheduled tasks.

```bash
kubectl get jobs
kubectl get cronjobs
```

### 13\. Rolling updates and rollbacks

Suppose you have a Spring Boot application running with three replicas.

You want to deploy a new version without stopping the application.

Update:

```bash
kubectl set image deployment/user-service \
  user-service=myuser/user-service:v2
```

Monitor:

```bash
kubectl rollout status deployment/user-service
```

View deployment history:

```bash
kubectl rollout history deployment/user-service
```

Rollback:

```bash
kubectl rollout undo deployment/user-service
```

Rollback to a specific revision:

```bash
kubectl rollout undo deployment/user-service --to-revision=1
```

### 14\. Health checks and probes

Kubernetes uses probes to monitor containers.

| Probe     | Purpose                         |
| --------- | ------------------------------- |
| Liveness  | Is the application still alive? |
| Readiness | Can it receive traffic?         |
| Startup   | Has it finished starting?       |

Example for Spring Boot Actuator:

```yaml
containers:
  - name: user-service
    image: myuser/user-service:v1

    ports:
      - containerPort: 8080

    livenessProbe:
      httpGet:
        path: /actuator/health/liveness
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10

    readinessProbe:
      httpGet:
        path: /actuator/health/readiness
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 5
```

Your Spring Boot application must expose these Actuator health endpoints.

### 15\. Resource limits and requests

Suppose your laptop or AWS worker has limited RAM.

You can define how much CPU and memory your application needs.

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"

  limits:
    memory: "512Mi"
    cpu: "500m"
```

Meaning:

| Value | Meaning                  |
| ----- | ------------------------ |
| 128Mi | 128 MiB memory requested |
| 100m  | 0.1 CPU requested        |
| 512Mi | Maximum 512 MiB memory   |
| 500m  | Maximum 0.5 CPU          |

Useful commands:

```bash
kubectl top nodes
kubectl top pods
kubectl describe pod POD_NAME
```

### 16\. Node management

Kubernetes allows you to control which nodes can receive new workloads.

List nodes:

```bash
kubectl get nodes -o wide
```

Prevent scheduling new Pods:

```bash
kubectl cordon NODE_NAME
```

Move eligible workloads away for maintenance:

```bash
kubectl drain NODE_NAME \
  --ignore-daemonsets
```

Make the node schedulable again:

```bash
kubectl uncordon NODE_NAME
```

Be careful with `drain`: it evicts eligible Pods and may require additional flags or preparation for workloads using local storage or restrictive disruption budgets.

### 17\. Labels and selectors

Labels help Kubernetes identify and group resources.

Create a Pod:

```bash
kubectl run nginx \
  --image=nginx \
  --labels="app=frontend,env=dev"
```

List using labels:

```bash
kubectl get pods -l app=frontend
```

Add a label:

```bash
kubectl label pod nginx team=backend
```

Remove a label:

```bash
kubectl label pod nginx team-
```

Selectors are especially important for connecting Deployments and Services.

Example:

```yaml
selector:
  app: user-service
```

This selects Pods having:

```yaml
labels:
  app: user-service
```

### 18\. Contexts – Managing multiple clusters

This is particularly important when working with Minikube and EKS.

Your kubeconfig can store multiple cluster connections.

Example:

```text
Kubeconfig
    |
    +---- minikube
    |
    +---- learning-cluster (EKS)
    |
    +---- production-cluster
```

List contexts:

```bash
kubectl config get-contexts
```

Current context:

```bash
kubectl config current-context
```

Switch to Minikube:

```bash
kubectl config use-context minikube
```

Switch to EKS:

```bash
kubectl config use-context learning-cluster
```

Check active cluster:

```bash
kubectl cluster-info
```

Important: Always check the current context before running destructive commands such as `kubectl delete`.

### 19\. RBAC – Role-Based Access Control

RBAC controls what users and service accounts can do in Kubernetes.

Four important concepts:

| Resource           | Purpose                          |
| ------------------ | -------------------------------- |
| Role               | Permissions inside a namespace   |
| ClusterRole        | Cluster-wide permissions         |
| RoleBinding        | Assigns a Role or ClusterRole    |
| ClusterRoleBinding | Assigns cluster-wide permissions |

Example Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-reader
  namespace: development

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Apply:

```bash
kubectl apply -f role.yaml
```

Check permissions:

```bash
kubectl auth can-i get pods \
  --namespace=development
```

This is useful when you have different teams managing development, staging and production environments.

### 20\. HPA – Horizontal Pod Autoscaler

HPA automatically increases or decreases the number of Pods based on resource usage or other metrics.

Example:

```text
Normal Traffic
     |
     v
3 User Service Pods

High Traffic
     |
     v
HPA detects CPU increase
     |
     v
5 User Service Pods
```

Create HPA:

```bash
kubectl autoscale deployment user-service \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

Check:

```bash
kubectl get hpa
```

For CPU-based autoscaling, configure resource requests and install Metrics Server.

### 21\. Important kubectl command cheat sheet

| Task                  | Command                                    |
| --------------------- | ------------------------------------------ |
| List Pods             | kubectl get pods                           |
| All namespaces        | kubectl get pods -A                        |
| List deployments      | kubectl get deployments                    |
| List services         | kubectl get svc                            |
| List nodes            | kubectl get nodes                          |
| List everything       | kubectl get all                            |
| Pod details           | kubectl describe pod NAME                  |
| Pod logs              | kubectl logs POD                           |
| Follow logs           | kubectl logs -f POD                        |
| Execute command       | kubectl exec -it POD -- sh                 |
| Apply YAML            | kubectl apply -f file.yaml                 |
| Delete YAML resources | kubectl delete -f file.yaml                |
| Scale deployment      | kubectl scale deployment NAME --replicas=3 |
| Port forwarding       | kubectl port-forward svc/NAME 8080:80      |
| View events           | kubectl get events                         |
| Explain resource      | kubectl explain deployment                 |
| View YAML             | kubectl get deployment NAME -o yaml        |
| View JSON             | kubectl get pods -o json                   |

### 22\. Useful advanced commands

Generate YAML without creating a resource:

```bash
kubectl create deployment nginx \
  --image=nginx \
  --dry-run=client \
  -o yaml > nginx.yaml
```

Validate a manifest against the API server without persisting it:

```bash
kubectl apply --dry-run=server -f nginx.yaml
```

Compare configuration changes:

```bash
kubectl diff -f nginx.yaml
```

Watch Pods:

```bash
kubectl get pods -w
```

Get available resource types:

```bash
kubectl api-resources
```

Explore YAML properties:

```bash
kubectl explain deployment --recursive
```

Set aliases for faster commands:

```bash
alias k=kubectl

k get pods
k get svc
k get nodes
```

For your Fish shell, you can add:

```fish
alias k kubectl
```

### 23\. Practical project: Spring Boot microservices on Kubernetes

This is the project I recommend building after learning these commands.

![Let’s build Microservices -Part III - Building NGINX API gateway | The Startup](https://images.openai.com/static-rsc-4/8TEgCUYCajeMfJ-Ws-2U8cv7-olGMfHnDM3n1bcSFiuFPwTQiimuJSJmcE7k7Obz94NCAqvHJ5HzFOiVuMuGYc2P5CdXAeR7zJBPEe7tlLhbXvp3psoZQiCJXQEZkrTSgigXEk_LpGX8RCF351exSmwunfGCLN0f-_dl1MSL1li1phhpG3uJl_MLH77M_nsz?purpose=fullsize)

Architecture:

```text
                 Browser
                    |
                    v
                  Ingress
                    |
                    v
              Angular Frontend
                    |
              +-----+-----+
              |           |
              v           v
         User Service  Product Service
              |           |
              +-----+-----+
                    |
                    v
                PostgreSQL
```

Create these Kubernetes resources:

| Resource    | Application                    |
| ----------- | ------------------------------ |
| Deployment  | Angular                        |
| Deployment  | User Service                   |
| Deployment  | Product Service                |
| StatefulSet | PostgreSQL (optional approach) |
| Service     | User Service                   |
| Service     | Product Service                |
| Service     | PostgreSQL                     |
| Ingress     | External routing               |
| ConfigMap   | Application configuration      |
| Secret      | Database credentials           |
| PVC         | Database storage               |
| HPA         | Backend autoscaling            |

### Practice checklist

Your Kubernetes progress

### 0/12

Install kubectl and connect Minikube

Create an Nginx Pod

Create a Deployment with 3 replicas

Expose Deployment using a Service

Create development and production namespaces

Deploy using YAML manifests

Configure ConfigMaps and Secrets

Practice logs and debugging

Perform rolling updates and rollback

Deploy two Spring Boot microservices

Configure Ingress and PostgreSQL storage

Practice HPA and resource limits

Reset progress

### 24\. Official documentation

* [kubectl command reference](https://kubernetes.io/docs/reference/kubectl/?utm_source=chatgpt.com)

* [Introduction to kubectl](https://kubernetes.io/docs/reference/kubectl/introduction/?utm_source=chatgpt.com)

* [kubectl quick reference and cheat sheet](https://kubernetes.io/docs/reference/kubectl/quick-reference/?utm_source=chatgpt.com)

* [Kubernetes kubeconfig guide](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/?utm_source=chatgpt.com)

My suggested learning sequence:

* kubectl

* Kubernetes YAML

* Minikube

* Deploy Spring Boot microservices

* Helm

* Terraform

* AWS EKS

* Argo CD

This sequence will help you build practical Kubernetes and DevOps skills.
