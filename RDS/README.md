# Amazon RDS (Relational Database Service)

[![AWS](https://img.shields.io/badge/AWS-RDS%20%26%20MySQL-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/rds/)
[![DevOps](https://img.shields.io/badge/DevOps-Managed%20Databases-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Private%20Subnets%20%26%20SG-green)](https://docs.aws.amazon.com/rds/)

Structured notes, architecture diagrams, and hands-on MySQL setup steps covering **Amazon RDS**—managed engines, RDS vs. self-managed EC2 databases, DB Subnet Groups, Security Group layering, private connectivity, and CRUD SQL verification.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`RDS.md`**](./RDS.md) | RDS fundamentals, supported engines, RDS vs MySQL-on-EC2, core components, endpoints & port `3306`, DB Subnet Groups, private subnet & SG chaining, console creation walkthrough, SQL client connection & troubleshooting checklist, private access via Bastion/VPN, and live CRUD SQL commands |

---

## Quick Reference

| Concept | Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **Amazon RDS** | Managed relational database service (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora) | Offloading OS/engine patching, backups, and failover. |
| **Endpoint & Port** | Stable DNS hostname + engine port (MySQL: `TCP 3306`) | Application connection target (never hardcode DB IPs). |
| **DB Subnet Group** | Subnets spanning 2+ AZs where RDS can deploy | Required for VPC deployment and Multi-AZ readiness. |
| **RDS Security Group** | Allow inbound `TCP 3306` from `EC2-SG` only | Zero-trust database access without broad CIDRs. |
| **Private RDS** | `Public access: No` inside a private subnet | Production isolation (access externally via VPN or Bastion). |
| **CRUD SQL** | `INSERT`, `SELECT`, `UPDATE`, `DELETE` | Validating live database connectivity and schema operations. |

---

## Directory Structure

```text
RDS/
├── README.md
└── RDS.md
```
