# aws-bootcamp-week7-grafana-ecs-fargate
“Grafana deployed on AWS ECS Fargate with CloudWatch monitoring | AWS Bootcamp Week 7”

# AWS Bootcamp Week 7 — Deploying Grafana on ECS with Fargate

This project demonstrates the deployment of **Grafana**, an open-source monitoring and visualization platform, on **Amazon ECS using Fargate**.  
The task focused on applying practical skills in **container orchestration**, **networking setup**, and **monitoring with Amazon CloudWatch**.

---

## 🎯 Objective
To deploy a containerized Grafana application on AWS using ECS Fargate, configure secure networking, and visualize performance metrics via CloudWatch.

---

## ⚙️ Steps Completed

1. **Created a Custom VPC**
   - Configured two **public subnets** within the VPC.  
   - Attached an **Internet Gateway** and updated **Route Tables** for internet access.

2. **Configured a Security Group**
   - Allowed inbound traffic on port **3000 (HTTP)** for Grafana access.  
   - Added temporary testing rules as needed for verification.

3. **Created an ECS Cluster**
   - Set up an **ECS Cluster** using the **“Networking only”** option for Fargate tasks.

4. **Defined a Task Definition**
   - Used the **official Grafana Docker image** (`grafana/grafana`).  
   - Allocated specific **CPU** and **memory** resources.  
   - Configured container port **3000**.

5. **Deployed the ECS Service**
   - Launched the Grafana container in the configured VPC and subnets.  
   - Associated it with the correct **security group**.

6. **Verified Deployment**
   - Accessed Grafana via the **public IP address** and port `:3000`.  
   - Confirmed that the Grafana login page was reachable and functional.

7. **Created a CloudWatch Dashboard**
   - Monitored **CPUUtilization** and **MemoryUtilization** for the ECS Task.  
   - Observed performance metrics in real-time.

8. **(Optional) Simulated Load**
   - Used browser refreshes and **curl requests** to simulate load and visualize dynamic metric updates.

---

## 🎓 Academic Relevance
This project integrates essential AWS skills:
- **Cloud-based containerization** with ECS & Fargate  
- **Networking & Security** configuration (VPC, subnets, route tables, security groups)  
- **Monitoring & Observability** with Amazon CloudWatch  

By deploying Grafana, a professional monitoring platform, this exercise bridges classroom concepts with real-world **DevOps and cloud engineering practices**.

---

## 📸 Screenshots
Included in the [`/screenshots`](./screenshots) folder:
- VPC architecture setup  
- ECS cluster with running task  
- Grafana web interface (port 3000)  
- CloudWatch dashboard metrics view  

---

## ✅ Outcome
Grafana was successfully deployed and integrated with AWS monitoring tools.  
This setup demonstrates **end-to-end container orchestration** and **performance monitoring** on a cloud-native architecture using AWS ECS and Fargate.

---

## 🧠 Skills Demonstrated
- AWS ECS & Fargate Deployment  
- Docker Container Management  
- VPC & Security Configuration  
- CloudWatch Monitoring & Dashboards  
- Infrastructure as a Service (IaaS) Concepts  

---

**LinkedIn:** [www.linkedin.com/in/mpendulo-mabaso-50a1b8315](https://www.linkedin.com/in/mpendulo-mabaso-50a1b8315)  
**GitHub:** [https://github.com/zibonelemabaso-jpg](https://github.com/zibonelemabaso-jpg)
