# AWS Infrastructure Project (EC2 + ALB + Auto Scaling) using Terraform

This project demonstrates building a **highly available web infrastructure** on **AWS** using **Terraform** — all in a single configuration file, with no variables.  
Everything was provisioned from scratch: networking, compute, load balancing, scaling, and security.

---

## 🎯 Project Objective

The goal is to deploy a simple web application (Nginx) running on multiple **EC2 instances** behind an **Application Load Balancer (ALB)**,  
with an **Auto Scaling Group (ASG)** that automatically increases or decreases instance count based on **CPU utilization**.  
The network is fully isolated, consisting of a **public layer** (for the ALB) and a **private layer** (for EC2 instances).

---

## 🧱 Key Components

- **Custom VPC** (CIDR: 10.0.0.0/16)  
- **2 Public Subnets** for the Application Load Balancer  
- **2 Private Subnets** for EC2 instances  
- **NAT Gateway per Availability Zone** for secure outbound access  
- **Application Load Balancer** (HTTP :80) with health checks on `/`  
- **Target Group** that routes traffic to the EC2 instances  
- **Auto Scaling Group**  
  - `min = 2`, `desired = 2`, `max = 4`  
  - Target tracking policy on average CPU (60%)  
- **IAM Role + SSM** for management without SSH  
- **CloudWatch** monitoring and metrics collection  

---

## 🖼️ Screenshots (Proof of Work)



1. **Application Load Balancer Overview**  
   Shows ALB type, subnets, and DNS name confirming deployment.  
   ![ALB Overview](images/01-alb-overview.png)

2. **Healthy Target Group**  
   Shows two EC2 targets in different Availability Zones marked as *Healthy*.  
   ![Target Group Healthy](images/02-target-group-healthy.png)

3. **Auto Scaling Group Instances**  
   Shows ASG running two instances across two AZs (Desired=2, Min=2, Max=4).  
   ![ASG Instances](images/03-asg-2x.png)

---

## ⚙️ How to Deploy

```bash
terraform init
terraform apply 
# terraform-ec2-alb-autoscaling
# terraform-ec2-alb-autoscaling
# terraform-ec2-alb-autoscaling
