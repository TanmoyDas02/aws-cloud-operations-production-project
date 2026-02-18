AWS Cloud Operations & Incident Management for Production Workloads
📌 Project Overview

This project simulates real-world AWS production support operations focusing on:

High availability
Incident response
Monitoring & alerting
Auto-healing architecture
Root cause analysis

🏗 Architecture

Application Load Balancer
→ Target Group
→ Auto Scaling Group
→ EC2 (Linux – Nginx)

⚙ Technologies Used

AWS EC2
Application Load Balancer (ALB)
Auto Scaling Group (ASG)
CloudWatch (Metrics, Logs, Alarms)
IAM (Least Privilege)
Linux (Amazon Linux 2)
Nginx

🚨 Incident Scenarios Simulated

High CPU utilization
Disk space exhaustion
Service failure (Nginx stopped)
Network connectivity issues

🔍 Monitoring & Alerting

Configured CloudWatch Agent
Created CPU & Disk alarms
Configured Auto Scaling policies
Integrated health checks with ALB

🔄 Self-Healing Mechanism

ALB health checks detect failure
ASG terminates unhealthy instance
New instance launched automatically
Traffic rerouted to healthy instances

🛡 IAM & Security

IAM role attached to EC2
Least privilege access to CloudWatch
Proper security group configuration

📈 Outcome

Successfully implemented a self-healing, production-ready AWS infrastructure with monitoring and automated recovery.