# 🚀 AWS Capstone Project
## Troubleshooting Website Reachability Behind an Application Load Balancer (ALB)

---

## 📌 Project Overview

This project demonstrates real-world troubleshooting of a website hosted on Amazon EC2 instances behind an AWS Application Load Balancer (ALB).  
The goal is to identify misconfigurations, restore website access, and ensure high availability.

---

## 🎯 Objectives

- Diagnose website reachability issues
- Fix ALB listener and security group misconfigurations
- Configure target groups for high availability
- Validate failover and load balancing

---

## 🏗️ Architecture Overview

**Traffic Flow:**  
Internet → Application Load Balancer → EC2 Instances (Private Subnets)

**AWS Services Used:**
- Amazon VPC
- Public & Private Subnets
- Application Load Balancer
- Amazon EC2
- Security Groups
- Target Groups
- Internet Gateway
- NAT Gateway

---

## 🧪 Step-by-Step Implementation

---

## 🔹 Task 1: Test Website Reachability

### Step 1
Copy the **ALB DNS Name** and paste it into a web browser.

### Step 2
Observe that the website does **not load**, confirming a reachability issue.

### Step 3
Close the browser tab.

✅ **Result:** Website is not reachable from the internet.

---

## 🔹 Task 2: Troubleshoot & Fix Reachability Issues

### Step 4
Navigate to **EC2 → Load Balancers** in the AWS Console.

### Step 5
Select the Application Load Balancer.

### Step 6
Go to the **Listeners** tab.

### Step 7
Identify that the listener is configured on **HTTP : 8080**.

### Step 8
Edit the listener and change the port from **8080 to 80**.

### Step 9
Save the changes.

✅ **Result:** ALB listener corrected.

---

### Step 10
Open the **Security** tab of the Load Balancer.

### Step 11
Verify ALB Security Group inbound rules allow:
- HTTP (Port 80)
- Source: 0.0.0.0/0

### Step 12
Confirm outbound rules allow traffic to the WebServer security group.

---

### Step 13
Navigate to **EC2 → Instances**.

### Step 14
Select **WebServer-1** and open the **Security** tab.

### Step 15
Observe that no inbound rules are configured for the WebServer security group.

---

### Step 16
Navigate to **EC2 → Security Groups**.

### Step 17
Select **WebServer-SG**.

### Step 18
Edit inbound rules and add:
- Type: HTTP
- Port: 80
- Source: ALB Security Group

### Step 19
Save the inbound rules.

✅ **Result:** EC2 instances now allow traffic from ALB.

---

### Step 20
Access the **ALB DNS Name** again in a browser.

### Step 21
Verify the website loads successfully and displays the EC2 instance details.

---

## 🔹 Task 3: Ensure High Availability

### Step 22
Navigate to **EC2 → Instances**.

### Step 23
Stop **WebServer-1** to simulate failure.

### Step 24
Attempt to access the website using the ALB DNS name.

❌ Website is not reachable.

---

### Step 25
Navigate to **EC2 → Target Groups**.

### Step 26
Select the target group attached to the ALB.

### Step 27
Observe that only **WebServer-1** is registered.

---

### Step 28
Register **WebServer-2** to the target group.

### Step 29
Wait until the target health status becomes **Healthy**.

---

### Step 30
Access the ALB DNS name again.

✅ Website loads successfully from **WebServer-2**.

---

### Step 31
Start **WebServer-1**.

### Step 32
Refresh the browser multiple times.

✅ Load balancing between both instances confirmed.

---

## 🧾 Final Outcome

- Website access restored
- Secure ALB-to-EC2 communication
- High availability enabled
- Load balancing validated

---

## 📁 Repository Structure

```text
aws-alb-troubleshooting-capstone/
│
├── README.md
├── architecture/
│   └── architecture-diagram 1,2,3,4.png
│
├── screenshots/
│   ├── website-output-webserver1.png
│   ├── website-output-webserver2.png

---

## 🧑‍💼 Skills Demonstrated

- AWS Application Load Balancer
- EC2 in Private Subnets
- Security Group Best Practices
- Target Groups & Health Checks
- High Availability Design
- Real-world AWS Troubleshooting
