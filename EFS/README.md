# AWS EFS (Elastic File System)

[![AWS](https://img.shields.io/badge/AWS-EFS%20%26%20Shared%20Storage-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/efs/)
[![DevOps](https://img.shields.io/badge/DevOps-NFS%20%26%20Multi--AZ-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-TLS%20%26%20SG%20Controls-green)](https://docs.aws.amazon.com/efs/)

Structured notes, architecture diagrams, and hands-on steps covering **Amazon EFS (Elastic File System)**—NFS fundamentals, multi-instance mounting with TLS, EFS vs. EBS comparison, performance modes, lifecycle storage tiers, mount targets, and security group configuration.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`EFS.md`**](./EFS.md) | NFS protocol (`TCP 2049`), Amazon EFS architecture & use cases, creating & mounting EFS (`amazon-efs-utils` with TLS vs. NFSv4), features & performance modes, EFS vs. EBS comparison, lifecycle policies (Standard / IA / Archive), mount targets & Security Group rules, quick Linux recap, and summary table |

---

## Quick Reference

| Command / Concept | Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **NFS (`TCP 2049`)** | Network File System protocol for sharing files over a network | Underlying protocol powering Amazon EFS. |
| **Amazon EFS** | Fully managed, auto-scaling, Multi-AZ shared file storage | Shared uploads/content directory across multiple EC2 instances behind an ALB. |
| **`mount -t efs -o tls <fs-id>:/ /mnt/efs`** | Mount EFS via `amazon-efs-utils` with TLS encryption in transit | Recommended, secure way to mount EFS on Amazon Linux. |
| **Performance Modes** | **General Purpose** (low latency, default) vs. **Max I/O** (high aggregate throughput) | Selecting the right mode during file system creation. |
| **EFS Lifecycle Policies** | Auto-tier files across Standard, Infrequent Access (IA), and Archive | Reducing storage costs for rarely accessed files automatically. |
| **Mount Target** | ENI/endpoint placed inside one subnet per AZ | Required for EC2 instances in that AZ to reach EFS. |

---

## Directory Structure

```text
EFS/
├── README.md
└── EFS.md
```
