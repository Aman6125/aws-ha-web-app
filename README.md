# 🚀 Highly Available Web Application on AWS

## 📌 Project Overview

This project demonstrates a highly available and scalable web application deployed on AWS using a custom VPC architecture.

---

## 🧱 Architecture

* Custom VPC with public & private subnets
* Internet Gateway & NAT Gateway
* Bastion Host for secure access
* EC2 instances in private subnet
* Application Load Balancer (ALB)
* Auto Scaling Group
* CloudWatch Monitoring

---

## 🔁 Architecture Flow

User → ALB → Auto Scaling EC2 (Private)
Admin → Bastion → Private EC2

---

## 🔐 Security

* SSH access restricted to my IP
* Private EC2 has no public IP
* Security Groups used for controlled access

---

## 📈 Features

* High Availability (Multi-AZ)
* Auto Scaling (CPU-based)
* Load Balancing (ALB)
* Monitoring (CloudWatch alarms)

---

## 🛠️ Tech Stack

* AWS (EC2, VPC, ALB, ASG, CloudWatch)
* Linux (Amazon Linux)
* Nginx

---

## 🎯 Outcome

Built a production-level architecture ensuring scalability, fault tolerance, and security.

---

## 👨‍💻 Author

Aman Singh

# aws-ha-web-app
