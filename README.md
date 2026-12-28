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
| [**`VPC/`**](./VPC/README.md) | **Virtual Private Cloud (VPC) & VPC Peering** | CIDR & Reserved IPs, Public vs Private Subnets, Route Tables, IGW, NAT Gateway, Bastion Host, SG vs NACL, VPC Peering, CLI & Terraform, Multi-AZ VPC Mini Project (ALB + ASG) | Completed |

---

## Featured Lab: AWS Identity & Access Management (IAM)

The [`AWS-IAM`](./AWS-IAM/README.md) module covers a comprehensive hands-on implementation of security access controls on AWS:

- **RBAC with User Groups**: Structured `devops_team` and `qa_team` user groups to separate administrative compute duties from testing/auditing roles.
- **Managed vs. Customer-Managed Policies**: Progressed from standard `AmazonEC2FullAccess` and `AmazonEC2ReadOnlyAccess` to fine-grained JSON policies.
- **Resource-Level Control & Least Privilege**: Created `mc-ec2-start-stop-instance` to permit operational tasks (`StartInstances`, `StopInstances`) on a specific server ARN while actively preventing unauthorized actions (`TerminateInstances`).
- **Evidence-Based Verification**: Includes all 12 console screenshots verifying permission enforcement and error diagnostics.

For the full breakdown and policy documents, explore the [AWS-IAM Module](./AWS-IAM/README.md).

---

## Featured Module: Amazon VPC, VPC Peering & Multi-AZ Mini Project

The [`VPC`](./VPC/README.md) module covers AWS cloud networking from fundamentals to a highly available, production-style deployment:

- **VPC Fundamentals ([`VPC.md`](./VPC/VPC.md))**: Physical-to-VPC evolution, CIDR planning and the 5 AWS-reserved IPs (`10.81.0.0/16` / `/24`), Public vs. Private Subnets, Route Tables, Internet Gateway vs. NAT Gateway, Bastion (jump server) pattern, Security Groups vs. NACLs, and 3-tier architecture.
- **VPC Peering ([`VPC-Peering.md`](./VPC/VPC-Peering.md))**: Private VPC-to-VPC connectivity over the AWS backbone, non-overlapping CIDR rules, route table and SG/NACL setup, cross-region & cross-account peering, non-transitive routing gotcha, Transit Gateway comparison, AWS CLI commands, Terraform snippet, and troubleshooting with `nc -vz`.
- **Multi-AZ Mini Project ([`VPC_MiniProject.md`](./VPC/VPC_MiniProject.md))**: Production-style `prod-vpc` (`10.81.0.0/16`) across 2 Availability Zones featuring an Application Load Balancer (`HTTP :80`), Target Group health checks, one NAT Gateway per AZ, private Amazon Linux/Apache (`httpd`) EC2 instances, Auto Scaling Group (`Min: 2 / Desired: 2 / Max: 4`), Launch Template + User Data, self-healing, and Security Group best practices.

![Production-Style AWS VPC Architecture](./VPC/diagrams/aws-vpc-mini-project.jpg)

For all notes, diagrams, CLI/Terraform examples, and troubleshooting runbooks, explore the [VPC Module](./VPC/README.md).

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
