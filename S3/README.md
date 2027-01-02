# Amazon S3 (Simple Storage Service)

[![AWS](https://img.shields.io/badge/AWS-S3%20%26%20Object%20Storage-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/s3/)
[![DevOps](https://img.shields.io/badge/DevOps-Storage%20%26%20CI%2FCD-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Versioning%20%26%20Policies-green)](https://docs.aws.amazon.com/s3/)

Structured notes, lifecycle guides, and DevOps architecture patterns covering **Amazon S3 (Simple Storage Service)**—object storage fundamentals, versioning, delete markers, lifecycle policies, static website hosting, storage classes, and real-world DevOps use cases.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`S3.md`**](./S3.md) | S3 fundamentals & terminology, versioning & delete markers, lifecycle policy rules (all 6 actions), static website hosting, all 7 S3 storage classes & minimum-duration traps, S3 vs EBS vs EFS, and DevOps project patterns |

---

## Quick Reference

| Concept | Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **Bucket / Object / Key** | Global container / stored file / unique object path inside the bucket | Organizing build artifacts, logs, and static assets. |
| **Versioning & Delete Marker** | Preserves every object version; deletes insert a marker instead of erasing data | Recovering from accidental overwrites or deletes. |
| **Lifecycle Policies** | Automated daily rules to transition, expire, or abort multipart uploads | Lowering storage spend on logs, backups, and failed CI uploads. |
| **Storage Classes** | Standard → Standard-IA / One Zone-IA → Intelligent-Tiering → Glacier tiers | Balancing access speed, availability, and storage cost. |
| **Static Website Hosting** | Serve HTML/CSS/JS directly without EC2 (pair with CloudFront + OAC for HTTPS) | Hosting React/Vue SPAs, docs, and portfolios. |
| **Terraform Remote State** | Versioned, encrypted S3 backend with state locking | Enabling safe team collaboration on IaC state files. |

---

## Directory Structure

```text
S3/
├── README.md
└── S3.md
```
