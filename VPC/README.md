# AWS VPC & VPC Peering

[![AWS](https://img.shields.io/badge/AWS-VPC%20%26%20Networking-232F3E)](https://aws.amazon.com/vpc/)
[![DevOps](https://img.shields.io/badge/DevOps-Cloud%20Networking-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Network%20Isolation-green)](https://docs.aws.amazon.com/vpc/)

Structured notes, reference architectures, CLI/Terraform examples, and troubleshooting guides covering **Amazon VPC (Virtual Private Cloud)** and **VPC Peering**.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`VPC.md`**](./VPC.md) | Virtual Private Cloud fundamentals, CIDR & AWS-reserved IPs, Public vs Private Subnets, Route Tables, Internet Gateway (IGW), NAT Gateway, Bastion / Jump Server pattern, Security Groups vs NACLs, 3-tier architecture, and hands-on lab steps |
| [**`VPC-Peering.md`**](./VPC-Peering.md) | Private VPC-to-VPC connectivity, non-overlapping CIDR rules, peering setup & route tables, Security Group/NACL checks, cross-region & cross-account peering, non-transitive routing, Transit Gateway comparison, AWS CLI, Terraform, and troubleshooting |
| [**`17.3September_MiniProject.md`**](./17.3September_MiniProject.md) | Production-style multi-AZ VPC mini project (`prod-vpc`, `10.81.0.0/16`) with ALB, Target Group, NAT Gateway per AZ, Auto Scaling Group (2/2/4), Launch Template, User Data (Apache), Security Group best practices, self-healing, and troubleshooting runbooks |

---

## Reference Diagrams

### 1. AWS VPC & Public/Private Subnets
![AWS VPC & Subnets Explained](./diagrams/aws-vpc-subnets.jpg)

### 2. AWS VPC Peering & Non-Transitive Routing
![AWS VPC Peering Explained](./diagrams/aws-vpc-peering.jpg)

### 3. Production-Style AWS VPC Mini Project
![Production-Style AWS VPC Architecture](./diagrams/aws-vpc-mini-project.jpg)

---

## Quick Comparison: Core AWS Networking Components

| Component | Connects / Scope | Direction | Primary Purpose |
| :--- | :--- | :--- | :--- |
| **Internet Gateway (IGW)** | VPC ↔ Internet | Bidirectional (public resources) | Provides internet connectivity for public subnets |
| **NAT Gateway** | Private subnet → Internet | Outbound only | Lets private instances download updates/packages without inbound exposure |
| **Bastion Host** | Admin ↔ Private EC2 | Controlled SSH | Secure jump server sitting in a public subnet |
| **VPC Peering** | VPC ↔ VPC | Bidirectional (private IPs) | Direct, private, non-transitive link between two VPCs |
| **Transit Gateway** | Many VPCs ↔ Each other | Centralized hub | Simplifies routing when scaling beyond a few peered VPCs |
| **Security Group (SG)** | ENI / resource level | Stateful · Allow only | Instance-level virtual firewall |
| **Network ACL (NACL)** | Subnet level | Stateless · Allow + Deny | Subnet-level firewall evaluated in rule-number order |

---

## Directory Structure

```text
VPC/
├── README.md
├── VPC.md
├── VPC-Peering.md
├── 17.3September_MiniProject.md
└── diagrams/
    ├── aws-vpc-subnets.jpg
    ├── aws-vpc-peering.jpg
    └── aws-vpc-mini-project.jpg
```
