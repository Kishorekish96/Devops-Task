# 🚀 DevOps Take-Home Task: Automated Kubernetes Deployment on AWS

## 📌 Overview

This project demonstrates a complete DevOps workflow where a simple Python application is automatically built, containerized, and deployed to a Kubernetes cluster on AWS.

The goal of this implementation is to show how modern DevOps practices can be used to automate application delivery using Infrastructure as Code, containerization, and CI/CD.

---

## 🧰 Tech Stack

* AWS (EKS, ECR)
* Terraform (Infrastructure as Code)
* Docker (Containerization)
* Kubernetes (Deployment)
* GitHub Actions (CI/CD)
* Python (Flask)

---

## 🏗️ Architecture

The workflow is as follows:

Developer pushes code → GitHub Actions pipeline runs → Docker image is built → Image is pushed to AWS ECR → Application is deployed to AWS EKS → Application is exposed via LoadBalancer

---

## 📁 Project Structure

```
devops-k8s-app/
│
├── app/
│   ├── app.py
│   └── requirements.txt
│
├── docker/
│   └── Dockerfile
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── terraform/
│   ├── main.tf
│   └── outputs.tf
│
├── .github/workflows/
│   └── ci-cd.yaml
│
└── README.md
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```
git clone <your-repo-url>
cd devops-k8s-app
```

---

### 2. Run the application locally

```
cd app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open browser:

```
http://localhost:5000
```

---

### 3. Build and run Docker image

From project root:

```
docker build -t hello-k8s-app -f docker/Dockerfile .
docker run -p 5000:5000 hello-k8s-app
```

---

### 4. Push Docker image to AWS ECR

Create repository:

```
aws ecr create-repository --repository-name hello-k8s-app --region ap-south-1
```

Login:

```
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 112384380054.dkr.ecr.ap-south-1.amazonaws.com
```

Tag image:

```
docker tag hello-k8s-app:latest 112384380054.dkr.ecr.ap-south-1.amazonaws.com/hello-k8s-app:latest
```

Push image:

```
docker push 112384380054.dkr.ecr.ap-south-1.amazonaws.com/hello-k8s-app:latest
```

---

### 5. Provision EKS cluster using Terraform

```
cd terraform
terraform init
terraform plan
terraform apply
```

---

### 6. Configure kubectl

```
aws eks --region ap-south-1 update-kubeconfig --name hello-eks-cluster
kubectl get nodes
```

---

### 7. Deploy application to Kubernetes

Update the image in `k8s/deployment.yaml`:

```
image: 112384380054.dkr.ecr.ap-south-1.amazonaws.com/hello-k8s-app:latest
```

Deploy:

```
kubectl apply -f k8s/
```

Verify:

```
kubectl get pods
kubectl get svc
```

---

### 8. Access the application

```
kubectl get svc hello-k8s-service
```

Open the external IP in browser.

---

## 🔄 CI/CD Pipeline (GitHub Actions)

The CI/CD pipeline is implemented using GitHub Actions and is triggered automatically on every push to the `main` branch.

### Pipeline Workflow

1. Checkout the source code
2. Configure AWS credentials from GitHub Secrets
3. Authenticate with AWS ECR
4. Build Docker image using Dockerfile
5. Push image to ECR
6. Update kubeconfig for EKS cluster
7. Deploy application using kubectl

### GitHub Actions File

Location:

```
.github/workflows/ci-cd.yaml
```

### Required GitHub Secrets

Add the following secrets in your repository:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

---

## 🧠 Design Decisions

* Used Flask for simplicity and quick setup
* Used multi-stage Docker build to reduce image size
* Used Terraform modules for reliable infrastructure provisioning
* Used EKS to avoid managing Kubernetes control plane
* Used GitHub Actions for simple CI/CD integration

---

## 🌍 Live Application

```
http://<load-balancer-url>
```

---