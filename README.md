# Terraform EKS Project (Dev Environment)

## 🚀 Overview
This project demonstrates provisioning a Kubernetes cluster on AWS using Terraform with a modular and environment-based structure.

## 🏗️ Architecture
- VPC with public and private subnets (multi-AZ)
- Internet Gateway and routing
- Amazon EKS cluster
- Managed Node Group (EC2 instances)
- Nginx application deployed on Kubernetes

## 📁 Project Structure
terraform-project/
  modules/
    vpc/
  envs/
    dev/
  screenshots/

  
## ⚙️ Tools Used
- Terraform
- AWS (EKS, EC2, VPC, IAM)
- kubectl

## 🚀 Steps Performed
1. Created AWS infrastructure using Terraform
2. Provisioned EKS cluster and node group
3. Configured kubectl to connect to cluster
4. Deployed Nginx application
5. Exposed service using NodePort
6. Accessed application via browser

## 📸 Screenshots

### Terraform Apply
![Terraform Apply](screenshots/1-terraform-apply.png)

### EKS Cluster
![EKS Cluster](screenshots/2-eks-cluster.png)

### Node Group
![Node Group](screenshots/3-node-group.png)

### EC2 Instances
![EC2](screenshots/4-ec2-instances.png)

### Kubernetes Nodes
![Nodes](screenshots/5-kubectl-nodes.png)

### Pods
![Pods](screenshots/6-pods.png)

### Service
![Service](screenshots/7-service.png)

### Nginx Output
![Nginx](screenshots/8-nginx-browser.png)

## 💡 Improvements
- Use LoadBalancer instead of NodePort
- Use private subnets with NAT Gateway
- Enable autoscaling
- Use remote backend (S3 + DynamoDB)

## 💰 Note
All resources were destroyed after testing to avoid costs.
