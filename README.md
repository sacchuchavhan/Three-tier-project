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
