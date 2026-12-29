# AWS EC2 & Cloud Fundamentals

[![AWS](https://img.shields.io/badge/AWS-EC2%20%26%20Cloud%20Fundamentals-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)
[![DevOps](https://img.shields.io/badge/DevOps-Compute%20%26%20Linux-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Best%20Practices-green)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security.html)

Structured notes, reference diagrams, and hands-on steps covering **Cloud Computing Fundamentals**, **AWS Global Infrastructure**, **Multi-AZ High Availability**, and launching and connecting to your first **Amazon EC2** instance.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`EC2.md`**](./EC2.md) | On-Premises vs Cloud Computing, AWS Free Tier & Billing Awareness, Regions vs Availability Zones, Multi-AZ High Availability Architecture, Launching & SSH into your first EC2 instance, Essential Linux Commands, Security & Cost Best Practices, and Quick Recap |

---

## Quick Reference

| Concept / Command | Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **On-Premises vs. Cloud** | Own and maintain hardware vs. rent scalable infrastructure on demand | Launching startup environments rapidly without upfront hardware costs |
| **AWS Free Tier** | Up to $200 credits (~6 months) on new accounts + Always-Free monthly limits | Practicing EC2, S3, and Lambda safely while tracking billing limits |
| **AWS Region** | Geographic area containing multiple isolated data centers (e.g., `ap-south-1`, `us-east-1`) | Latency optimization, data residency, and disaster recovery |
| **Availability Zone (AZ)** | Physically separate data center inside a region (e.g., `ap-south-1a`, `ap-south-1b`) | Fault tolerance and high availability |
| **Multi-AZ Architecture** | Redundancy designed across multiple AZs (not automatic by default) | Keeping apps online with EC2 + ALB + Auto Scaling + RDS Multi-AZ |
| **`ssh -i <key>.pem ec2-user@<dns>`** | Authenticate via key pair and connect to an Amazon Linux EC2 instance | Secure remote administration on a newly provisioned server |
| **`sudo su -`** | Elevate shell privileges to `root` when administrative access is required | Installing packages and managing system-level configurations. |

---

## Directory Structure

```text
EC2/
├── README.md
└── EC2.md
```
