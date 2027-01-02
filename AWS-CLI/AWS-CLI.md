# AWS CLI (Command Line Interface) — Cheat Sheet & DevOps Guide

Practical reference for interacting with AWS services directly from the terminal using the **AWS CLI**—enabling fast troubleshooting, repeatable scripting, and CI/CD automation.

---

## 1. AWS CLI vs. Management Console (GUI)

| Aspect | AWS Console (GUI) | AWS CLI |
| :--- | :--- | :--- |
| **Best For** | Learning, exploration, one-off visual tasks | Speed, repeatable scripts, automation |
| **Automation-Friendly** | No | Yes (shell scripts, GitHub Actions, Jenkins) |
| **Browser Required** | Yes | No — works on headless servers and runners |

---

## 2. Setup & Credential Security

1. Install AWS CLI v2.
2. Configure your profile locally:

```bash
aws configure
```

You will be prompted for:
- **AWS Access Key ID**
- **AWS Secret Access Key**
- **Default Region Name** (e.g., `ap-south-1` or `us-east-1`)
- **Default Output Format** (`json`, `yaml`, `table`, or `text`)

Credentials are stored locally under `~/.aws/`.

> **Security Best Practices:**
> - Treat Access Keys and Secret Keys like passwords—**never** commit them to Git, paste them into scripts, or share them in chat.
> - On EC2 instances, containers, and CI/CD pipelines, prefer **IAM Roles / OIDC federation** or **IAM Identity Center (`aws sso login`)** over long-lived static access keys.

---

## 3. Command Syntax

```bash
aws <service> <operation> [--parameters]
```

Examples:
```bash
aws s3 ls
aws ec2 describe-instances
aws s3 cp file.txt s3://<bucket-name>/
```

---

## 4. Everyday DevOps Command Reference

### Amazon S3
```bash
aws s3 ls                                  # List all buckets
aws s3 ls s3://<bucket-name>/              # List objects in a bucket
aws s3 cp file.txt s3://<bucket-name>/     # Upload a file
aws s3 cp s3://<bucket-name>/file.txt .    # Download a file
aws s3 sync ./dist s3://<bucket-name>/     # Sync a local directory to S3
```

### Amazon EC2
```bash
aws ec2 describe-instances                                # List instances
aws ec2 start-instances --instance-ids <instance-id>      # Start an instance
aws ec2 stop-instances --instance-ids <instance-id>       # Stop an instance
aws ec2 terminate-instances --instance-ids <instance-id>  # Terminate an instance

# Launch a new EC2 instance with tags
aws ec2 run-instances \
  --image-id <ami-id> \
  --instance-type t3.micro \
  --key-name <key-pair-name> \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Dev-Server},{Key=Env,Value=Dev}]'
```

### Security Groups
```bash
aws ec2 describe-security-groups

# Allow SSH only from your IP (replace <your-ip>)
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 22 \
  --cidr <your-ip>/32
```

### AWS IAM
```bash
aws iam list-users
aws iam create-user --user-name <username>

aws iam attach-user-policy \
  --user-name <username> \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

### CloudWatch Logs & Auto Scaling
```bash
aws logs describe-log-groups
aws autoscaling describe-auto-scaling-groups
```

---

## 5. DevOps & Automation Use Cases

- **CI/CD Deployments**: Sync static builds to [S3](../S3/S3.md) and trigger CloudFront cache invalidations from GitHub Actions or Jenkins.
- **Fleet Management**: Inspect, start, stop, or tag EC2 instances across environments via scripts.
- **IAM Automation**: Provision and audit identities and policy attachments (see [AWS-IAM Module](../AWS-IAM/README.md)).
- **Live Troubleshooting**: Query logs, Security Groups, Auto Scaling health, and networking directly from a terminal.
- **Infrastructure as Code Companion**: Terraform and CloudFormation call the same AWS APIs used by the CLI.

---

## Quick Recap Table

| Command / Concept | Summary | Practical DevOps Example |
| :--- | :--- | :--- |
| **`aws configure`** | Sets up local credentials and defaults | Initial workstation setup before running CLI commands |
| **`aws <service> <operation>`** | Standard AWS CLI syntax | `aws s3 ls`, `aws ec2 describe-instances` |
| **`aws s3 sync`** | Mirrors a local directory to an S3 bucket | Deploying a built frontend app in one command |
| **`aws ec2 run-instances`** | Launches EC2 instances via API | Automating dev/test server provisioning |
| **`aws iam attach-user-policy`** | Grants managed policy permissions | Scripted identity setup |
| **CLI in CI/CD** | Integrates natively with pipelines | Running deploy/backup steps inside GitHub Actions or Jenkins |
