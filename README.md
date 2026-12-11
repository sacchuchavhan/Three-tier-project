# 🚀 Three-Tier To-Do Application on AWS EKS

## 📌 Project Overview

This project demonstrates the deployment of a Full-Stack Three-Tier To-Do Application on Amazon EKS (Elastic Kubernetes Service).

The application uses React.js for the frontend, Node.js for the backend, and MongoDB for database management.

The application is containerized using Docker, images are stored in Amazon ECR, and Kubernetes is used to deploy and manage the application.

The application is exposed to users through AWS Application Load Balancer (ALB).

## 🛠️ Technologies Used
- AWS EC2
- Amazon EKS
- Amazon ECR
- Kubernetes
- Docker
- MongoDB
- Node.js
- React.js
- AWS Application Load Balancer
- Git & GitHub
## 📸 Project Screenshots

## 📸 Project Screenshots

### 1. Application Dashboard
![Application Dashboard](assets/Screenshot%202026-12-11%20153022.png)

### 2. Task Management
![Task Management](assets/Screenshot%202026-12-11%20153042.png)
 

## 🏗️ Project Architecture

The application follows a Three-Tier Architecture:

1. **Frontend:** React.js application that provides the user interface.
2. **Backend:** Node.js application that handles API requests and business logic.
3. **Database:** MongoDB stores the application tasks.

### Application Workflow

- Users access the application through the AWS Application Load Balancer.
- ALB routes frontend and backend API requests.
- Backend communicates with MongoDB.
- Kubernetes manages application containers through Deployments and Services.

## 📁 Repository Structure

```text
Three-tier-project/
│
├── backend/
├── frontend/
├── mongo/
├── k8s_manifests/
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── full_stack_lb.yaml
│   └── mongo/
│
├── assets/
└── README.md
```
## ☁️ AWS EC2 and EKS Cluster Setup

### Step 1: AWS EC2 Setup

An AWS EC2 Linux instance was used as the deployment and management server.

The following tools were used:

- AWS CLI
- kubectl
- eksctl
- Docker
- Git

### Step 2: Create EKS Cluster

AWS Region: `us-east-1`

Cluster Name: `three-tier-cluster`

```bash
eksctl create cluster \
  --name three-tier-cluster \
  --region us-east-1 \
  --node-type t2.medium \
  --nodes-min 2 \
  --nodes-max 2
```

### Step 3: Create EKS Node Group

A managed node group was configured with two worker nodes.

```bash
eksctl create nodegroup \
  --cluster three-tier-cluster \
  --region us-east-1 \
  --name three-tier-workers \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 2
```

### Step 4: Configure kubectl

Connect kubectl to the EKS cluster:

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name three-tier-cluster
```

### Step 5: Verify Cluster Nodes

```bash
kubectl get nodes
```

Expected result: Two worker nodes in Ready status.

## ☸️ Kubernetes Deployment

### Step 7: Create Kubernetes Namespace

Create a separate namespace for the application.

```bash
kubectl create namespace workshop
```

Verify namespace:

```bash
kubectl get namespaces
```

### Step 8: Deploy MongoDB

Apply MongoDB secrets, deployment, and service configurations.

```bash
kubectl apply -f k8s_manifests/mongo/secrets.yaml
kubectl apply -f k8s_manifests/mongo/deploy.yaml
kubectl apply -f k8s_manifests/mongo/service.yaml
```

Verify MongoDB:

```bash
kubectl get pods -n workshop
kubectl get svc -n workshop
```

### Step 9: Deploy Backend

Deploy the Node.js backend application.

```bash
kubectl apply -f k8s_manifests/backend-deployment.yaml
kubectl apply -f k8s_manifests/backend-service.yaml
```

Verify backend:

```bash
kubectl get pods -n workshop
kubectl get svc -n workshop
```

### Step 10: Deploy Frontend

Deploy the React.js frontend application.

```bash
kubectl apply -f k8s_manifests/frontend-deployment.yaml
kubectl apply -f k8s_manifests/frontend-service.yaml
```

Verify frontend:

```bash
kubectl get pods -n workshop
kubectl get svc -n workshop
```

## 🌐 AWS Application Load Balancer (ALB) Setup

### Step 11: Deploy ALB Ingress

Apply the Ingress configuration to expose the application through AWS Application Load Balancer.

```bash
kubectl apply -f k8s_manifests/full_stack_lb.yaml
```

Verify Ingress:

```bash
kubectl get ingress -n workshop
```

Check Ingress details:

```bash
kubectl describe ingress mainlb -n workshop
```

### Step 12: Get Application Load Balancer URL

```bash
kubectl get ingress -n workshop
```

Copy the ALB DNS address from the ADDRESS column.

Open the address in your browser using HTTP:

```text
http://YOUR-ALB-DNS
```

The application will be accessible through the AWS Application Load Balancer.

## 🔍 Verify Kubernetes Deployment

Check all application resources:

```bash
kubectl get all -n workshop
```

Check running pods:

```bash
kubectl get pods -n workshop
```

Check services:

```bash
kubectl get svc -n workshop
```

Check Ingress:

```bash
kubectl get ingress -n workshop
```

Expected result:
- MongoDB pod running
- Backend pod running
- Frontend pod running
- Kubernetes services available
- ALB Ingress created successfully

## ✨ Application Features

- Add new tasks
- View all tasks
- Mark tasks as completed
- Delete tasks
- Manage tasks through a web interface

## 📸 Project Screenshots

### Application Dashboard

![Application Dashboard](assets/Screenshot%202026-12-11%20153022.png)

### Task Management

![Task Management](assets/Screenshot%202026-12-11%20153042.png)

## 🛠️ Technologies Used in This Project

| Technology | Purpose |
|---|---|
| AWS EC2 | Deployment management server |
| Amazon EKS | Kubernetes cluster |
| Amazon ECR | Docker image registry |
| Docker | Containerization |
| Kubernetes | Container orchestration |
| MongoDB | Database |
| Node.js | Backend |
| React.js | Frontend |
| AWS ALB | Application access |
| GitHub | Source code management |

## 🎯 Conclusion

Successfully deployed a Full-Stack Three-Tier To-Do Application on Amazon EKS using Docker, Amazon ECR, Kubernetes, MongoDB, and AWS Application Load Balancer.

This project demonstrates practical hands-on experience with AWS Cloud, Containerization, Kubernetes Orchestration, and DevOps deployment practices.
