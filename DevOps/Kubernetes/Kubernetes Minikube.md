### Minikube Tutorial – Kubernetes on Your Local Machine

Minikube is a tool that lets you run a Kubernetes cluster locally on your laptop. You can use it to learn Kubernetes, deploy microservices, test deployments, services, networking, Ingress, ConfigMaps, Secrets, and more.

Since you're using Fedora Linux, I'll use Fedora commands throughout this tutorial.

![Minikube | ✨ Super Guides ✨](https://images.openai.com/static-rsc-4/aYcYI3DF1fHA9MOooz3Cxv-7s2X5e8w9H-AafgkSNXkhjzq-oJIeIejNA1OstZJljtz7AADZBrp5l6YgddILQCLdG8IWXpUX4Av2yqzcRNGBc1C-SpvGyQqOBwjz9br0TsxK1uVl51pNVKXu0DaZizo7kzPXiQy2bpSM_fmasnoSd1Wtaj0bJmfja5LdyxUW?purpose=fullsize)

![Kubernetes: Primeros pasos con Minikube – blog.ichasco.com](https://images.openai.com/static-rsc-4/7DWRN_Ic46W4dQz8n2AfYXXOlVFIlPu3Mst8i8e16OWpL45enltC9wwDWWZNHjo3450sbPpTGZNxMkRslCZqCTbxHhXGunh-ICAvlfXwdtRzasbY-EsLPWaykfIOfHqNXh2KWrMN08NNmKVZRxYxmp8kvJcJKSVvi75MShuVa_J6vnfPzLmXC4c22FHDJs42?purpose=fullsize)

![The Basics of Kubernetes](https://images.openai.com/static-rsc-4/7GaWWZxQDZPWgQASSiIPa9nPNiiy22OQ_3mxBk2oy6E8Nay507agTUvRUPWdY1ftPSUgyig60jbfezD7SBrIuxUHOOkiSkCrSMjalZsQBnxkaHv39-Kb40fhVIzpLYMM2TQaanlVA3q3VnzlYq748hbuVjkcZzIiTuQHI2rONhrPaveScxS084myxOgKtcxr?purpose=fullsize)

![上置信界算法UCB Algorithm - 靈芝 LING-ZHI - Medium](https://images.openai.com/static-rsc-4/ge1GXw4KZDvNXqIxBWLrPJdq89TvjxzcFUAk6JbefbQyWlVSkgOf64SPWEdCD-y5IKXPVbFadW7ozhCZEQPsJYBZ3vkvwoAGUyC_zzGXbKAyFl12SgjM1wcwNCPtGICNGMAIeHpDdgTTTq73Flt762o4iHPX-kLGGghll4rKMksRhEnjPEAIktwacLm0oTgU?purpose=fullsize)

### 1\. What is Minikube?

Normally, Kubernetes runs on a cluster consisting of multiple machines.

Minikube creates a local Kubernetes cluster, usually with one node.

| Tool       | Purpose                          |
| ---------- | -------------------------------- |
| Kubernetes | Container orchestration          |
| Minikube   | Runs Kubernetes locally          |
| kubectl    | Communicates with Kubernetes     |
| Docker     | Builds and runs containers       |
| Helm       | Installs Kubernetes applications |

Example architecture:

```text
Your Fedora Laptop
       |
       v
    Minikube
       |
       v
 Kubernetes Node
       |
       +---- Pod: User Service
       |
       +---- Pod: Product Service
       |
       +---- Pod: Frontend
       |
       +---- Pod: PostgreSQL
```

You can run multiple Pods and microservices on the same Minikube node.

### 2\. Install Minikube on Fedora

First, install Docker:

```bash
sudo dnf install docker -y
```

Start Docker:

```bash
sudo systemctl enable --now docker
```

Add your user to the Docker group:

```bash
sudo usermod -aG docker $USER
```

Log out and log back in.

Install kubectl:

```bash
sudo dnf install kubectl -y
```

Install Minikube:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Check installation:

```bash
minikube version
kubectl version --client
docker --version
```

Important for your laptop: Minikube's documented starting requirements are 2 CPUs, 2 GB free memory and 20 GB free disk. With your 8 GB RAM and i3, use the Docker driver and limit resources rather than running several heavy services simultaneously. minikube +1

### 3\. Start your Kubernetes cluster

Set Docker as the default driver:

```bash
minikube config set driver docker
```

Start Minikube:

```bash
minikube start --driver=docker
```

For your laptop, try limiting resources:

```bash
minikube start \
  --driver=docker \
  --cpus=2 \
  --memory=2500mb \
  --disk-size=15g
```

Check cluster status:

```bash
minikube status
```

Check nodes:

```bash
kubectl get nodes
```

Expected output:

```text
NAME       STATUS   ROLES           AGE
minikube   Ready    control-plane   2m
```

Check all system Pods:

```bash
kubectl get pods -A
```

### 4\. Understand Minikube commands

| Command               | Purpose        |
| --------------------- | -------------- |
| minikube start        | Start cluster  |
| minikube stop         | Stop cluster   |
| minikube status       | Check status   |
| minikube delete       | Delete cluster |
| minikube dashboard    | Open dashboard |
| minikube ip           | Get cluster IP |
| minikube addons list  | List addons    |
| minikube profile list | List clusters  |

### 5\. Deploy your first application

Let's deploy an Nginx web server.

![Kubernetes Deployments, Replica Sets, and Replication Controllers Explained. (Article 08) | by Aman Kumar Pandey | Medium](https://images.openai.com/static-rsc-4/c48Vj0xqwMsCcnm9sVXBT7UaltWdX6iwjtrb-opViOPEWWPCQ4HpwED-n6WwEs99JNeOVRfD8O6afuns1qnnYFPrm1d2FL8Dd1OcNYU-zywDEwEagQlQjT0sYqP64wgAz9PIWlyEinkC-HtRfeBTW3klIptfUk0GfyTbopdpGoMnpocNYQMLk-QsD-EtbbxK?purpose=fullsize)

Create deployment:

```bash
kubectl create deployment nginx \
  --image=nginx:latest
```

Check deployment:

```bash
kubectl get deployments
```

Check Pods:

```bash
kubectl get pods
```

Expected:

```text
NAME                     READY
nginx-xxxxxxxxxx-xxxxx   1/1
```

What happened?

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pod
    |
    v
Nginx Container
```

* Deployment manages the desired number of replicas.

* ReplicaSet maintains the desired number of Pods.

* Pod runs your container.

### 6\. Scale your application

Suppose you want three Nginx instances.

```bash
kubectl scale deployment nginx --replicas=3
```

Check:

```bash
kubectl get pods
```

You should see three Pods.

```text
nginx-abc   Running
nginx-def   Running
nginx-ghi   Running
```

If one Pod crashes, ReplicaSet creates another Pod to maintain three replicas.

Important: A ReplicaSet does not itself perform load balancing. Kubernetes Services distribute traffic across matching Pods.

### 7\. Create a Kubernetes Service

Pods have internal IP addresses that can change when Pods are recreated.

Instead of connecting directly to Pod IPs, use a Kubernetes Service.

Expose Nginx:

```bash
kubectl expose deployment nginx \
  --type=NodePort \
  --port=80
```

Check service:

```bash
kubectl get services
```

Access the application:

```bash
minikube service nginx
```

Alternatively:

```bash
kubectl port-forward service/nginx 8080:80
```

Open:

```text
http://localhost:8080
```

The Service distributes traffic between the three Nginx Pods.

### 8\. Understand Kubernetes Service types

There are three commonly used Service types:

ClusterIP

Default

Internal communication between services.

```yaml
type: ClusterIP
```

NodePort

Exposes an application through a port on the node.

```yaml
type: NodePort
```

LoadBalancer

Exposes an application through an external load balancer.

```yaml
type: LoadBalancer
```

In Minikube, LoadBalancer services generally require a tunnel:

```bash
minikube tunnel
```

Keep this command running in another terminal.

### 9\. Deploy using YAML files

In real projects, you generally define Kubernetes resources using YAML instead of creating everything through commands.

Create a file:

```bash
mkdir kubernetes-demo
cd kubernetes-demo

nano nginx-deployment.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f nginx-deployment.yaml
```

Check:

```bash
kubectl get deployments
kubectl get pods
```

Delete:

```bash
kubectl delete -f nginx-deployment.yaml
```

### Understand the YAML structure

| Property   | Meaning                  |
| ---------- | ------------------------ |
| apiVersion | Kubernetes API version   |
| kind       | Resource type            |
| metadata   | Resource name and labels |
| spec       | Desired configuration    |
| replicas   | Number of Pods           |
| selector   | Selects matching Pods    |
| template   | Pod configuration        |
| containers | Container configuration  |

### 10\. Create Service YAML

Create `nginx-service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: NodePort

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

Apply:

```bash
kubectl apply -f nginx-service.yaml
```

Check:

```bash
kubectl get services
```

Here is how traffic flows:

Client / Browser

NodePort Service

Pod 1

Nginx

Pod 2

Nginx

Pod 3

Nginx

The Service selects Pods using their labels.

### 11\. Deploy two microservices

Let's consider a real-world example:

* User Service – Spring Boot application.

* Product Service – Spring Boot application.

* Frontend – Angular application.

![GitArchitecture — a better way to capture Architectural decisions | by Kyle Gene Brown | Medium](https://images.openai.com/static-rsc-4/-Z3AZYW_zT9woz4l1TJmDUuRkXzXOZmtrQ8v9EO1E8V4JH7b1xSs-LhTa95sibgtxxuX1Or1PgW6fHjFUBXvJzuh6ZGIT_UP9q5I0q6dPiqTFY8wodkQs6PC2YoIhddPO9Qi-SV135goD0EDXF4T1Wn0C032scxyv58sBy395HJIkNAmHBoAFcbGH31OkXib?purpose=fullsize)

You do not need to manually configure Pod IP addresses.

Create a Service for User Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
    - port: 8080
      targetPort: 8080
```

Create a Service for Product Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector:
    app: product-service
  ports:
    - port: 8080
      targetPort: 8080
```

Now your User Service can communicate with Product Service using:

```text
http://product-service:8080
```

Why does this work?

Kubernetes provides DNS service discovery.

```text
User Service Pod
       |
       | HTTP Request
       v
product-service
       |
       v
Kubernetes DNS
       |
       v
Product Service
       |
       v
Product Service Pods
```

Kubernetes resolves the Service name to its internal ClusterIP. You don't need to hardcode Pod IP addresses.

### 12\. Useful kubectl commands

Inspect resources

```bash
kubectl get all
kubectl get pods -o wide
kubectl get deployments
kubectl get services
kubectl get nodes
```

View logs

```bash
kubectl logs <pod-name>
```

Enter a container

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

For Alpine-based containers:

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

Describe a Pod

```bash
kubectl describe pod <pod-name>
```

Delete a Pod

```bash
kubectl delete pod <pod-name>
```

Update deployment image

```bash
kubectl set image deployment/nginx nginx=nginx:1.27
```

Check rollout

```bash
kubectl rollout status deployment/nginx
```

Rollback

```bash
kubectl rollout undo deployment/nginx
```

### 13\. ConfigMap and Secrets

These allow you to separate configuration from application images.

### ConfigMap

Create:

```bash
kubectl create configmap app-config \
  --from-literal=APP_NAME=MyApplication
```

View:

```bash
kubectl get configmap
kubectl describe configmap app-config
```

Use it in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: app
      image: nginx
      env:
        - name: APP_NAME
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_NAME
```

### Secret

Create a Secret:

```bash
kubectl create secret generic db-secret \
  --from-literal=DB_PASSWORD=mysecret
```

Use it in your application:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: DB_PASSWORD
```

Note: Kubernetes Secrets are base64-encoded by default, not automatically encrypted. Configure encryption at rest and appropriate access controls for production.

### 14\. Ingress

Ingress allows you to route external HTTP traffic to different services using hostnames or URL paths.

Example:

```text
http://myapp.local/users
             |
             v
          Ingress
          /     \
         /       \
 User Service  Product Service
```

Enable Ingress:

```bash
minikube addons enable ingress
```

Check:

```bash
kubectl get pods -n ingress-nginx
```

Example Ingress YAML:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: app-ingress

spec:
  rules:
    - host: myapp.local
      http:
        paths:
          - path: /users
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 8080
```

You can add another path for Product Service.

### 15\. Persistent Volumes

What happens if your PostgreSQL Pod crashes?

The Pod can be recreated, but data stored only inside its container filesystem may be lost.

Kubernetes provides persistent storage.

Important concepts:

| Resource     | Purpose                              |
| ------------ | ------------------------------------ |
| PV           | Persistent Volume                    |
| PVC          | Persistent Volume Claim              |
| StorageClass | Defines dynamic storage provisioning |

Example PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: postgres-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f postgres-pvc.yaml
```

Check:

```bash
kubectl get pvc
kubectl get pv
```

Minikube includes a storage provisioner that can dynamically create local storage for claims.

### 16\. Multi-node Minikube

Minikube also supports multiple Kubernetes nodes.

Example:

```bash
minikube start \
  --driver=docker \
  --nodes=2 \
  --cpus=2 \
  --memory=2500mb
```

Check:

```bash
kubectl get nodes
```

Example:

```text
NAME           STATUS
minikube       Ready
minikube-m02   Ready
```

Important: These are multiple Kubernetes nodes running on your same physical laptop. They are not separate physical servers.

With your 8 GB RAM laptop, I recommend starting with a single node.

### 17\. Kubernetes Dashboard

Minikube provides a dashboard to visualize your cluster.

```bash
minikube dashboard
```

![Follow this Minikube tutorial to brew up a Kubernetes home lab | TechTarget](https://images.openai.com/static-rsc-4/qq8RcAZ-eWkK6qBScb5ARWJthrQL03q2EyuCjUePykdQUTpI4nDMrzEy8cWJkHbmo2FGJG0Mb_vNwgaJZoLaahkQ982Ta363UDzu31Vpp8tVqY7tjlRljxZCtrPY9EUEapef7FX1KFwmdN6iboVvZ1aIlhEeOka5WbX20hS-gdG8vm72FqNyW25j02vZFmeR?purpose=fullsize)

You can inspect:

* Deployments

* Pods

* Services

* ConfigMaps

* Secrets

* Nodes

* Resource usage

### 18\. Minikube troubleshooting

| Problem              | Command                         |
| -------------------- | ------------------------------- |
| Cluster not starting | minikube start                  |
| Docker unavailable   | sudo systemctl start docker     |
| Pod not starting     | kubectl describe pod POD_NAME   |
| Container errors     | kubectl logs POD_NAME           |
| Cluster status       | minikube status                 |
| Restart cluster      | minikube stop && minikube start |
| Inspect cluster      | minikube logs                   |

To delete your cluster:

```bash
minikube delete
```

### 19\. Practical projects to learn Minikube

Here is a suggested learning path:

Beginner

Start here

* Deploy Nginx with three replicas.

* Create ClusterIP and NodePort Services.

* Practice scaling and rolling updates.

    Intermediate

* Deploy Spring Boot User Service.

* Deploy Spring Boot Product Service.

* Connect services using Kubernetes DNS.

* Configure ConfigMaps and Secrets.

* Deploy PostgreSQL with persistent storage.

    Advanced

* Configure Ingress.

![Secure Actuator Endpoints in Springboot | by Kalaivani Mohan | Medium](https://images.openai.com/static-rsc-4/vIbfFtDzb6CA41uxChzIAZpB9DAFVobQ7VPA0tVDVuovi1cymth4P1mNdagsu8-PBey1Ty3JGugPQtg8n5Eb3VuRzfgX8kUev_sRxzHVedGRS4hS7LkX6uEPvuN2DZ5lYIdork7jduK7eoVgdidGnJxW389CK6J8iEHDzlnliGL7258JEhXrErGa5PHBfSGJ?purpose=fullsize)

Real-world Spring Boot microservices on Minikube

Build a complete project containing:

* Angular frontend

* Spring Boot User Service

* Spring Boot Product Service

* PostgreSQL database

* Kubernetes Deployments and Services

* Ingress for external access

* ConfigMaps and Secrets

* Persistent Volumes

This project will teach you how Kubernetes actually manages a microservices application.
