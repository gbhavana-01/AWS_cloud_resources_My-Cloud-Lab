# AWS CLI (Command Line Interface)

[![AWS](https://img.shields.io/badge/AWS-CLI%20%26%20Automation-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/cli/)
[![DevOps](https://img.shields.io/badge/DevOps-Scripting%20%26%20CI%2FCD-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Credential%20Hygiene-green)](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-authentication.html)

Concise reference guide and command cheat sheet for the **AWS Command Line Interface (CLI)**—configuration, command syntax, everyday operations across S3, EC2, Security Groups, IAM, CloudWatch Logs, and Auto Scaling, plus credential best practices.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`AWS-CLI.md`**](./AWS-CLI.md) | Why CLI over Console, configuration & credential hygiene, command syntax, practical S3/EC2/SG/IAM/CloudWatch/ASG commands, CI/CD automation use cases, and quick recap. |

---

## Quick Reference

| Command | Purpose |
| :--- | :--- |
| **`aws configure`** | Configure local CLI credentials, default Region, and output format. |
| **`aws s3 sync ./dist s3://<bucket>/`** | Synchronize a local build folder to an S3 bucket. |
| **`aws ec2 describe-instances`** | List EC2 instances and inspect their states and metadata. |
| **`aws ec2 run-instances ...`** | Provision a new EC2 instance programmatically. |
| **`aws iam attach-user-policy ...`** | Attach an IAM managed policy to a user via CLI. |
| **`aws logs describe-log-groups`** | List CloudWatch log groups for inspection and automation. |

---

## Directory Structure

```text
AWS-CLI/
├── README.md
└── AWS-CLI.md
```
