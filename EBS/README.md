# AWS EBS (Elastic Block Store)

[![AWS](https://img.shields.io/badge/AWS-EBS%20%26%20Block%20Storage-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ebs/)
[![DevOps](https://img.shields.io/badge/DevOps-Storage%20%26%20Snapshots-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Backup%20%26%20DR-green)](https://docs.aws.amazon.com/ebs/)

Notes and hands-on steps covering **Amazon EBS (Elastic Block Store)**—disk inspection commands, volume types, creating/attaching/formatting/mounting volumes, cloning via snapshots, cross-region snapshot copy for disaster recovery, and cleanup.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`EBS.md`**](./EBS.md) | Extra EC2 disk commands (`hostnamectl`, `lsblk`, `df -Th`), Regions/AZs recap, EBS features & volume types (`gp3`/`gp2`, `io1`/`io2`, `st1`, `sc1`), creating/attaching/formatting/mounting volumes, cloning a volume using snapshots, cross-region snapshot copy for DR, cleanup checklist, and quick recap |

---

## Quick Reference

| Command / Concept | Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **`hostnamectl set-hostname <name>`** | Permanently rename a Linux EC2 instance | Assigning clear, persistent server names. |
| **`lsblk`** | List attached block devices and real device names | Confirming a newly attached EBS volume is visible to the OS. |
| **`df -Th`** | Show disk usage and filesystem types (human-readable) | Verifying whether a disk is formatted and mounted. |
| **Amazon EBS** | Persistent, detachable, resizable block storage for EC2 | Durable storage for databases, logs, and applications. |
| **`mkfs.ext4 /dev/<device>`** | Format a new raw disk with `ext4` (one-time only) | Preparing a brand-new EBS volume for use. |
| **`mount -t ext4 /dev/<device> /<dir>`** | Mount a formatted volume to a directory path | Making an EBS volume accessible on Linux. |
| **EBS Snapshot** | Point-in-time backup stored internally in S3 | Cloning volumes, creating AMIs, and disaster recovery. |
| **Cross-Region Snapshot Copy** | Copy a snapshot to another AWS Region | Restoring data in a secondary Region during outages. |

---

## Directory Structure

```text
EBS/
├── README.md
└── EBS.md
```
