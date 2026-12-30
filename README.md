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

## Featured Lab: AWS Identity & Access Management (IAM)

The [`AWS-IAM`](./AWS-IAM/README.md) module covers a comprehensive hands-on implementation of security access controls on AWS:

- **RBAC with User Groups**: Structured `devops_team` and `qa_team` user groups to separate administrative compute duties from testing/auditing roles.
- **Managed vs. Customer-Managed Policies**: Progressed from standard `AmazonEC2FullAccess` and `AmazonEC2ReadOnlyAccess` to fine-grained JSON policies.
- **Resource-Level Control & Least Privilege**: Created `mc-ec2-start-stop-instance` to permit operational tasks (`StartInstances`, `StopInstances`) on a specific server ARN while actively preventing unauthorized actions (`TerminateInstances`).
- **Evidence-Based Verification**: Includes all 12 console screenshots verifying permission enforcement and error diagnostics.

For the full breakdown and policy documents, explore the [AWS-IAM Module](./AWS-IAM/README.md).

---

## Featured Module: Amazon EC2 & Cloud Fundamentals

The [`EC2`](./EC2/README.md) module covers foundational AWS cloud concepts and your first hands-on compute deployment:

- **Cloud & Billing Fundamentals ([`EC2.md`](./EC2/EC2.md))**: On-Premises vs. Cloud comparison, hybrid cloud use cases, AWS Free Tier credit model vs. legacy 12-month tier, Always-Free limits, and billing best practices.
- **Global Infrastructure & Multi-AZ HA**: Regions vs. Availability Zones and how combining EC2, ALB, Auto Scaling, and RDS Multi-AZ achieves fault tolerance (with Mermaid architecture diagrams).
- **First EC2 Instance & Linux Basics**: Console launch checklist, key-pair SSH connection (`chmod 400` + `ssh -i`), privilege escalation, essential Linux commands, and Day-1 security/cost best practices.

For the full notes and command reference, explore the [EC2 Module](./EC2/README.md).

---

## Featured Module: Amazon EBS (Elastic Block Store)

The [`EBS`](./EBS/README.md) module covers persistent block storage and backup workflows for Amazon EC2:

- **EBS Fundamentals & Volume Types ([`EBS.md`](./EBS/EBS.md))**: Disk inspection (`lsblk`, `df -Th`, `hostnamectl`), persistence vs. local storage, durability, encryption, resizing, and volume types (`gp3`/`gp2`, `io1`/`io2`, `st1`, `sc1`).
- **Volume Provisioning & Mounting**: Creating and attaching volumes via the AWS Console, identifying NVMe/Xen device names, formatting with `mkfs.ext4`, and mounting to directories.
- **Snapshots & Cross-Region DR**: Cloning volumes onto another EC2 instance via snapshots without reformatting, copying snapshots across AWS Regions for disaster recovery, and cleaning up unused resources.

For the full notes and command reference, explore the [EBS Module](./EBS/README.md).

---

## Featured Module: Amazon EFS (Elastic File System)

The [`EFS`](./EFS/README.md) module covers fully managed, shared, Multi-AZ file storage for Amazon EC2 and container workloads:

- **NFS & EFS Fundamentals ([`EFS.md`](./EFS/EFS.md))**: How NFS (`TCP 2049`) powers EFS, auto-scaling shared file access, performance modes (General Purpose vs. Max I/O), and a clear **EFS vs. EBS** decision guide.
- **Mounting & Security**: Creating a file system, mounting securely with `amazon-efs-utils` and TLS (`-o tls`), fallback NFSv4 mounting, and Security Group rules scoped to EC2 instances.
- **Lifecycle Tiers & Multi-AZ Architecture**: Automatic tiering across **Standard / IA / Archive** and deploying one **Mount Target per AZ** for high availability (with Mermaid diagrams).

For the full notes and command reference, explore the [EFS Module](./EFS/README.md).

---

## Featured Module: Amazon VPC, VPC Peering & Multi-AZ Mini Project

The [`VPC`](./VPC/README.md) module covers AWS cloud networking from fundamentals to a highly available, production-style deployment:

- **VPC Fundamentals ([`VPC.md`](./VPC/VPC.md))**: Physical-to-VPC evolution, CIDR planning and the 5 AWS-reserved IPs (`10.81.0.0/16` / `/24`), Public vs. Private Subnets, Route Tables, Internet Gateway vs. NAT Gateway, Bastion (jump server) pattern, Security Groups vs. NACLs, and 3-tier architecture.
- **VPC Peering ([`VPC-Peering.md`](./VPC/VPC-Peering.md))**: Private VPC-to-VPC connectivity over the AWS backbone, non-overlapping CIDR rules, route table and SG/NACL setup, cross-region & cross-account peering, non-transitive routing gotcha, Transit Gateway comparison, AWS CLI commands, Terraform snippet, and troubleshooting with `nc -vz`.
- **Multi-AZ Mini Project ([`VPC_MiniProject.md`](./VPC/VPC_MiniProject.md))**: Production-style `prod-vpc` (`10.81.0.0/16`) across 2 Availability Zones featuring an Application Load Balancer (`HTTP :80`), Target Group health checks, one NAT Gateway per AZ, private Amazon Linux/Apache (`httpd`) EC2 instances, Auto Scaling Group (`Min: 2 / Desired: 2 / Max: 4`), Launch Template + User Data, self-healing, and Security Group best practices.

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
