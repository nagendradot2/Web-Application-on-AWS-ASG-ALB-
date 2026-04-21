# 🚀 Highly Available Web Application on AWS (ASG + ALB)

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![EC2](https://img.shields.io/badge/EC2-Compute-blue)
![AutoScaling](https://img.shields.io/badge/Auto%20Scaling-Dynamic-green)
![ALB](https://img.shields.io/badge/Load%20Balancer-ALB-yellow)
![Nginx](https://img.shields.io/badge/Web%20Server-Nginx-brightgreen)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview

This project demonstrates how to build a **highly available, fault-tolerant, and auto-scalable web application** using AWS services.

### 🔥 Key Highlights

* Auto scaling based on CPU utilization
* Load balancing across EC2 instances
* Automated Nginx setup using User Data
* Health checks to ensure reliability

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    A[User] --> B[Application Load Balancer]
    B --> C[Target Group]
    C --> D[EC2 Instance 1 - Nginx]
    C --> E[EC2 Instance 2 - Nginx]
    D --> F[Auto Scaling Group]
    E --> F
```

---

## ⚙️ Tech Stack

* **Cloud:** AWS
* **Compute:** EC2
* **Scaling:** Auto Scaling Group
* **Load Balancer:** Application Load Balancer
* **Web Server:** Nginx
* **OS:** Amazon Linux 2

---

## 📂 Project Components

### 🧩 1. Launch Template

* **Name:** `nautilus-launch-template`
* AMI: Amazon Linux 2
* Instance Type: t2.micro
* Security Group: يسمح HTTP (Port 80)

#### 📜 User Data Script

```bash
#!/bin/bash
yum update -y
yum install nginx -y
systemctl start nginx
systemctl enable nginx
```

---

### 🔄 2. Auto Scaling Group (ASG)

* **Name:** `nautilus-asg`
* Min: 1 instance
* Desired: 1 instance
* Max: 2 instances

#### 📈 Scaling Policy

* Type: Target Tracking
* Metric: CPU Utilization
* Target: **50%**

---

### 🎯 3. Target Group

* **Name:** `nautilus-tg`
* Protocol: HTTP
* Port: 80

#### ❤️ Health Checks

* Path: `/`
* Ensures only healthy instances receive traffic

---

### 🌐 4. Application Load Balancer (ALB)

* **Name:** `nautilus-alb`
* Type: Internet-facing
* Listener: HTTP (Port 80)
* Connected to Target Group

---

## 🔄 Workflow

1. User sends request → ALB
2. ALB forwards request → Target Group
3. Target Group routes → Healthy EC2 instances
4. EC2 serves response via **Nginx**
5. ASG adjusts capacity based on CPU usage

---

## 📸 Screenshots

> 
<img width="1240" height="487" alt="image" src="https://github.com/user-attachments/assets/411958b2-b4e6-415f-a61f-e7e9fc1ba07a" />

### 🔹 ALB DNS Output

```
http://<your-alb-dns>
```

➡️ Shows Nginx Welcome Page

---

### 🔹 Auto Scaling Group

* Instances scaling based on CPU

---

### 🔹 Target Group Health Check

* Instances marked as **Healthy**

---

### 🔹 EC2 Instances

* Nginx running on port 80

---

## 🧪 Verification Steps

```bash
# Open ALB DNS in browser
http://<ALB-DNS-NAME>
```

✅ Expected Output:

* Nginx Default Welcome Page

---

## 📈 Features

* ✅ High Availability
* ✅ Auto Scaling
* ✅ Load Balancing
* ✅ Fault Tolerance
* ✅ Zero manual server setup

---

## 🧠 Learning Outcomes

* Launch Templates in AWS
* Auto Scaling configuration
* ALB + Target Group integration
* Health Check mechanisms
* Infrastructure automation using User Data

---

## 🚀 Future Improvements

* Add HTTPS using ACM
* Use Route 53 for custom domain
* Deploy a real Node.js app instead of Nginx
* Add CloudWatch alarms & monitoring

---

## 🔚 Conclusion

This project simulates a **real-world production architecture** where applications:

* Automatically scale under load
* Stay highly available
* Serve traffic reliably

---

## 👨‍💻 Author

**Nagendra BS**

> DevOps Enthusiast | AWS | Docker | Linux

---
