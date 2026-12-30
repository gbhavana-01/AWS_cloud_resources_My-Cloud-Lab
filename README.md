# AWS Cloud Resources & Hands-on Lab Portfolio

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Architecture-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![DevOps](https://img.shields.io/badge/DevOps-Hands--on%20Labs-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Best%20Practices-green)](https://docs.aws.amazon.com/security/)

This repository serves as a centralized portfolio of hands-on cloud engineering and DevOps labs on Amazon Web Services (AWS). Each module contains practical implementations, architecture designs, policy definitions, and step-by-step verification evidence.

---

## Repository Modules & Hands-on Labs

| Module / Directory | Topic | Key Concepts & Services | Status |
| :--- | :--- | :--- | :--- |
| [**`AWS-IAM/`**](./AWS-IAM/README.md) | **Identity & Access Management (IAM)** | IAM Users, User Groups (RBAC), AWS Managed Policies, Customer Managed Policies, Resource-Level ARNs, Least Privilege, Authorization Troubleshooting | Completed |
| [**`EC2/`**](./EC2/README.md) | **Amazon EC2 & Cloud Fundamentals** | On-Premises vs Cloud, AWS Free Tier, Regions vs Availability Zones, Multi-AZ High Availability, Launching EC2, SSH Access, Essential Linux Commands | Completed |
| [**`EBS/`**](./EBS/README.md) | **Amazon EBS (Elastic Block Store)** | `lsblk`, `df -Th`, `hostnamectl`, EBS Volume Types, Create/Attach/Format/Mount, Snapshots, Volume Cloning, Cross-Region DR Copy, Cleanup | Completed |
| [**`EFS/`**](./EFS/README.md) | **Amazon EFS (Elastic File System)** | NFS (`TCP 2049`), Shared Multi-AZ File Storage, `amazon-efs-utils` + TLS Mount, EFS vs EBS, Lifecycle Policies, Mount Targets, SG Rules | Completed |
| [**`VPC/`**](./VPC/README.md) | **Virtual Private Cloud (VPC) & VPC Peering** | CIDR & Reserved IPs, Public vs Private Subnets, Route Tables, IGW, NAT Gateway, Bastion Host, SG vs NACL, VPC Peering, CLI & Terraform, Multi-AZ VPC Mini Project (ALB + ASG) | Completed |

---

## Repository Structure

```text
AWS_cloud_resources_My-Cloud-Lab/
├── README.md
├── AWS-IAM/
│   ├── README.md
│   ├── IAM_Lab_Documentation.md
│   ├── policies/
│   └── screenshots/
├── EC2/
│   ├── README.md
│   └── EC2.md
├── EBS/
│   ├── README.md
│   └── EBS.md
├── EFS/
│   ├── README.md
│   └── EFS.md
└── VPC/
    ├── README.md
    ├── VPC.md
    ├── VPC-Peering.md
    ├── VPC_MiniProject.md
    └── diagrams/
        ├── aws-vpc-subnets.jpg
        ├── aws-vpc-peering.jpg
        └── aws-vpc-mini-project.jpg
```
