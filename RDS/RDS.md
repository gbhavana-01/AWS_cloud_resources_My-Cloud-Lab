# Amazon RDS (Relational Database Service) — Hands-on Notes & Architecture

Practical documentation covering **Amazon RDS**—managed relational databases, RDS vs. self-managed MySQL on EC2, core architecture components, private networking and Security Group chaining, console provisioning, connectivity troubleshooting, and CRUD SQL operations.

---

## 1. What Is Amazon RDS?

**Amazon Relational Database Service (RDS)** is a fully managed AWS service for operating relational databases without managing underlying servers.

- **Supported Engines**: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon **Aurora** (MySQL/PostgreSQL-compatible).
- **What AWS Manages**: OS patching, engine patching, automated backups, optional storage autoscaling, CloudWatch monitoring, and automatic failover (with Multi-AZ).
- **What You Manage**: Schema design, SQL queries, application connectivity, and security configuration.

---

## 2. RDS vs. Self-Managed MySQL on EC2

| Aspect | Amazon RDS | MySQL on EC2 |
| :--- | :--- | :--- |
| **OS & Engine Patching** | Managed by AWS (maintenance window) | Manual responsibility |
| **Backups & PITR** | Automated and built in | Scripted and tested manually |
| **High Availability** | Multi-AZ standby with automatic failover | Architected and maintained manually |
| **Storage Scaling** | Optional autoscaling | Manual volume resize/mount |
| **OS / SSH Access** | None (managed service) | Full root shell access |
| **Best For** | Most production relational workloads | Custom OS/engine configurations requiring root control |

---

## 3. Core RDS Components

| Component | Description |
| :--- | :--- |
| **DB Instance** | The managed database environment running your chosen engine. |
| **DB Instance Class** | Compute capacity (CPU + RAM), e.g., `db.t3.micro` or `db.t4g.micro`. |
| **Storage** | Underlying disk type, allocated GiB, and optional autoscaling. |
| **Endpoint** | Stable DNS hostname used to connect (never rely on a raw IP). |
| **Port** | TCP port listened on by the engine (`3306` for MySQL). |
| **DB Subnet Group** | Subnets across **at least 2 AZs** where RDS may place the instance/standby. |
| **Security Group** | Stateful virtual firewall controlling inbound DB access. |
| **Multi-AZ** | Synchronous standby replica in a second AZ for automatic failover. |
| **Read Replica** | Asynchronous read-only copy to offload heavy read traffic. |
| **Parameter / Option Groups** | Engine configuration parameters and optional engine features. |
| **Maintenance Window** | Scheduled window for AWS-managed patching and updates. |
| **Public Accessibility** | Controls whether the instance receives a public endpoint (use **No** in production). |

---

## 4. Production 3-Tier Architecture & Security Group Chaining

Place RDS inside **private subnets** with no direct internet exposure. Allow traffic **only** from your application tier's Security Group—never `0.0.0.0/0`.

```mermaid
flowchart TD
    Internet["Internet / Users"] --> ALB["Application Load Balancer<br/>(Public Subnets)"]
    ALB --> EC2["EC2 / Auto Scaling Group<br/>(Private Subnets · EC2-SG)"]
    EC2 -->|"TCP 3306<br/>Source: EC2-SG → RDS-SG"| RDS[("RDS MySQL<br/>(Private Subnets · Multi-AZ)")]
```

### Why Reference a Security Group Instead of an IP/CIDR?
- Referencing `EC2-SG` as the source inside `RDS-SG` automatically authorizes new or replaced instances launched by an Auto Scaling Group—no manual IP updates needed.

| Setup | Internet-Reachable? | Typical Use | Risk |
| :--- | :--- | :--- | :--- |
| **Private RDS** | No | Production | Isolated inside the VPC (access externally via VPN/Bastion) |
| **Public RDS** | Yes *(if SG permits)* | Temporary dev/test only | Exposed if misconfigured — restrict SG strictly to `<your-ip>/32` |

See also: [VPC Mini Project](../VPC/VPC_MiniProject.md).

---

## 5. Hands-on: Creating a MySQL RDS Instance

1. Open **AWS Console → Amazon RDS → Databases → Create database**.
2. Choose **Standard create** (full control over networking, security, and parameters).
3. Select **Engine**: `MySQL` (choose a supported version compatible with your app).
4. Choose a **Template**: `Production`, `Dev/Test`, or `Free tier`. *(Verify current Free Tier eligibility and credit limits in your account billing console.)*
5. Set **DB instance identifier** (e.g., `prod-mysql-db`)—this names the RDS instance in AWS, *not* the SQL database schema inside it.
6. Configure credentials:
   - **Master username**: e.g., `admin`
   - **Master password**: Strong unique password. *(Never hardcode DB passwords in Git, Terraform, or scripts—use AWS Secrets Manager or SSM Parameter Store beyond lab testing.)*
7. Select **DB instance class**: e.g., `db.t3.micro` for lab testing; size up for production workloads.
8. Configure **Storage**: e.g., `20 GiB` with optional storage autoscaling enabled.
9. Configure **Connectivity**:
   - Select your **VPC** (e.g., `prod-vpc`, `10.81.0.0/16`) and **DB Subnet Group** (2+ AZs).
   - **Public access**: `No` for production-style private isolation.
   - **VPC Security Group**: Attach `RDS-SG` with inbound `TCP 3306` from `EC2-SG`.
   - **Database port**: Keep `3306` (default).
10. *(Optional)* Under **Additional configuration**, set an **Initial database name** (e.g., `appdb`).
11. Review and click **Create database**. Wait until status changes from **Creating** to **Available**.

### Locating the Endpoint
Go to **RDS → Databases → `<instance>` → Connectivity & security** and note:
```text
Endpoint: prod-mysql-db.<unique-id>.<region>.rds.amazonaws.com
Port:     3306
```

---

## 6. Connecting to RDS & Troubleshooting

### Connecting with a SQL Client (e.g., SQL Electron / MySQL CLI)
Provide five values:
```text
Host:     prod-mysql-db.<unique-id>.<region>.rds.amazonaws.com
Port:     3306
User:     admin
Password: <stored-secret>
Database: appdb
```

### Reaching a *Private* RDS Instance from a Laptop
A private RDS instance cannot be reached directly from the internet. Use one of:
- **VPN** (Site-to-Site or Client VPN)
- **AWS Direct Connect**
- **Bastion Host / SSH Tunnel** (or SSM Session Manager port forwarding)

```text
Laptop → Bastion / VPN / SSM Tunnel → Private RDS (TCP 3306)
```

### Dev/Test-Only Public Connection Rule
If temporarily testing directly from your laptop:
- Enable `Public access: Yes`.
- Allow inbound `TCP 3306` **only** from `<your-public-ip>/32`—**never** `0.0.0.0/0`.

### Connection Failure Checklist
1. Instance status is **Available** (not `Creating`).
2. Correct **endpoint**, **port**, **username**, and **password**.
3. `RDS-SG` permits inbound `TCP 3306` from the client's Security Group or IP.
4. **Public accessibility** matches your network path (Yes for internet, No for VPC/VPN/Bastion).
5. **Network ACLs** allow both inbound `3306` and ephemeral return ports.
6. Local/corporate firewall allows outbound `TCP 3306`.

---

## 7. Essential SQL CRUD Operations

Once connected, verify schema creation and basic **CRUD** operations:

```sql
SHOW DATABASES;
CREATE DATABASE IF NOT EXISTS appdb;
USE appdb;
SELECT DATABASE();

-- Create table
CREATE TABLE employees (
    employee_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name  VARCHAR(50),
    last_name   VARCHAR(50)
);

-- Create (INSERT)
INSERT INTO employees (first_name, last_name) VALUES ('Alice', 'Smith');
INSERT INTO employees (first_name, last_name) VALUES ('Bob', 'Patel');

-- Read (SELECT)
SELECT * FROM employees;
SELECT first_name, last_name FROM employees;

-- Update (UPDATE — always include WHERE!)
UPDATE employees
SET last_name = 'Kumar'
WHERE employee_id = 2;

-- Delete (DELETE — always include WHERE!)
DELETE FROM employees
WHERE employee_id = 2;
```

> **Safety Reminder:** Omitting the `WHERE` clause in `UPDATE` or `DELETE` modifies or removes **every row** in the table.

| CRUD Operation | SQL Statement |
| :--- | :--- |
| **Create** | `INSERT INTO employees (...) VALUES (...)` |
| **Read** | `SELECT * FROM employees` |
| **Update** | `UPDATE employees SET ... WHERE ...` |
| **Delete** | `DELETE FROM employees WHERE ...` |

---

## Quick Recap Table

| Concept | Summary | Practical DevOps Example |
| :--- | :--- | :--- |
| **Amazon RDS** | Managed relational DB service | Running MySQL/PostgreSQL without patching OS servers |
| **Endpoint** | Stable DNS hostname for client connections | `prod-mysql-db.<id>.<region>.rds.amazonaws.com` |
| **DB Subnet Group** | Subnets in 2+ AZs for RDS placement | Required for VPC deployment & Multi-AZ failover |
| **RDS Security Group** | Inbound `TCP 3306` from `EC2-SG` | Zero-trust app-to-DB connectivity |
| **Private RDS** | No public IP, isolated inside private subnets | Production database accessed only via app tier / VPN / Bastion |
| **Secrets Management** | Never hardcode DB passwords | Storing credentials in AWS Secrets Manager or SSM |
| **CRUD in SQL** | Core data operations | `INSERT` / `SELECT` / `UPDATE` / `DELETE` |
