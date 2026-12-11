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
