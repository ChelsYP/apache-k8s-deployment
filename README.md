# Apache Web Server on Kubernetes

Deploying Apache HTTP Server on a Kubernetes single-node cluster using manifest files.

## Prerequisites

- Kubernetes cluster (single node)
- `kubectl` configured and running
- Git

## Project Structure

```
apache-k8s-deployment/
├── configmap.yaml      # Web content (index.html)
├── deployment.yaml     # Apache deployment configuration
├── service.yaml        # NodePort service to expose the web server
└── README.md
```

## Deployment Steps

**1. Clone this repository**
```bash
git clone https://github.com/ChelsYP/apache-k8s-deployment.git
cd apache-k8s-deployment
```

**2. Apply the configurations**
```bash
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

**3. Verify the deployment**
```bash
kubectl get pods
kubectl get service apache-service
```

Wait until the pod status shows `Running`.

**4. Access the web server**
```
http://<VPS_IP>:30080
```

## Deleting the Deployment

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete -f configmap.yaml
```

## Tech Stack

- Kubernetes v1.29
- Apache HTTPD 2.4
- Ubuntu Server 22.04
