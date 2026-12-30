# Amazon EFS (Elastic File System) — Hands-on Notes & Architecture

Practical documentation and lab workflows covering **NFS**, **Amazon EFS (Elastic File System)**, mounting shared storage across multiple EC2 instances with TLS, **EFS vs. EBS**, **lifecycle storage tiers**, and **Multi-AZ mount targets**.

---

## 1. What Is NFS?

- **NFS (Network File System)** is a standard protocol for **sharing files over a network**, allowing multiple machines to access the same directory tree simultaneously.
- Functions like a shared folder mounted across separate Linux servers.
- Uses **TCP port `2049`**.

---

## 2. What Is Amazon EFS?

**Amazon Elastic File System (EFS)** is a fully managed, elastic, **shared file storage** service built on top of the **NFS protocol**:
- Multiple EC2 instances across Availability Zones can mount and read/write to it **at the same time**.
- **Automatically scales** up and down as files are added or removed—no upfront capacity provisioning required.
- Integrates natively with **EC2**, **Amazon ECS**, **Amazon EKS**, and **AWS Lambda**.

> **NFS vs. EFS:** *NFS* is the underlying network protocol (`TCP 2049`). *EFS* is the managed AWS service that delivers scalable, Multi-AZ file storage using NFS.

### Common Use Cases
- Shared application assets and user uploads across load-balanced web servers
- Persistent shared storage for container workloads (ECS, EKS)
- Content management systems (CMS) and media processing pipelines
- Shared analytics and batch-processing directories

---

## 3. Hands-on: Create & Mount an EFS File System

### Step 1: Create the File System (AWS Console)
1. Open the **Amazon EFS Console** and click **Create file system**.
2. Configure core settings:
   - **Name**: e.g., `app-shared-efs`
   - **VPC**: Select the VPC hosting your EC2 instances
   - **Lifecycle management**: Choose transition policies for storage classes (see Section 7)
3. Configure optional settings: encryption at rest (KMS), tags, and performance mode.
4. Configure **Network settings**:
   - Select one subnet per Availability Zone to create **mount targets** (see Section 8).
   - Attach a dedicated Security Group allowing inbound **NFS (`TCP 2049`)** from your EC2 instances' Security Group.
5. Review and click **Create file system**. Wait until the state becomes **Available**.

### Step 2: Mount EFS on Each EC2 Instance

#### Recommended: Using `amazon-efs-utils` with TLS
```bash
sudo yum install -y amazon-efs-utils
sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls <fs-id>:/ /mnt/efs
```

- **`amazon-efs-utils`**: AWS helper package that adds the `efs` mount helper and simplified options (such as `tls`).
- **`-t efs -o tls`**: Enables **TLS encryption in transit**—recommended over unencrypted NFS mounts.
- **`<fs-id>`**: Your EFS file system ID (e.g., `fs-0123456789abcdef0`).

#### Alternative: Standard NFSv4 Mount (Without `amazon-efs-utils`)
```bash
sudo mkdir -p /mnt/efs
sudo mount -t nfs4 <efs-dns-name>:/ /mnt/efs
```

### Verification
Verify the mount with `df -Th`, write a test file on **Server 1**, and confirm it appears immediately on **Server 2** when both instances mount the same file system (e.g., `/mnt/efs`).

> **Real-World Pattern:** Three EC2 web servers behind an Application Load Balancer mount the same EFS file system at `/mnt/uploads`. Any file uploaded through one server is instantly accessible to the others.

---

## 4. Key Features & Performance Modes

### Key Features
- **Fully Managed**: No storage servers to patch or capacity limits to manage manually.
- **Elastic & Pay-As-You-Go**: Automatically expands/shrinks; billed only for storage actually used.
- **Multi-AZ High Availability & Durability**: Redundantly stored across multiple AZs in a Region.
- **Concurrent Multi-Instance Access**: Shared read/write access across hundreds or thousands of EC2 instances.
- **Encryption**: Supports encryption at rest (AWS KMS) and in transit (TLS).

### Performance Modes
| Mode | Characteristics | Best For |
| :--- | :--- | :--- |
| **General Purpose** *(default)* | Lowest per-operation latency | Most web apps, CMS, microservices, and general workloads |
| **Max I/O** | Scales to higher aggregate throughput/IOPS across very large fleets, with slightly higher per-operation metadata latency | Large-scale big data, analytics, and media workloads |

---

## 5. EFS vs. EBS

| Attribute | Amazon EBS | Amazon EFS |
| :--- | :--- | :--- |
| **Storage Type** | Block-level storage | File-level storage (NFS) |
| **Scope / Attachment** | Single EC2 instance in one AZ *(except `io2` Multi-Attach)* | Many EC2 instances across multiple AZs simultaneously |
| **Analogy** | Virtual hard disk | Managed shared network drive |
| **Capacity Sizing** | Provisioned manually (can be resized) | Scales automatically on demand |
| **Typical Use** | OS boot volumes, databases, low-latency single-node apps | Shared web assets, CMS, container/Lambda shared storage |

### Quick Decision Guide
- Choose **EBS** for a boot volume, single-instance storage, or high-IOPS databases.
- Choose **EFS** when multiple EC2 instances, containers, or serverless functions need concurrent access to the same shared files.

---

## 6. EFS Lifecycle Policies & Storage Classes

EFS lifecycle policies automatically transition files between internal storage tiers based on access patterns to reduce costs:

| Storage Class | Typical Use | Approx. Cost *(US East / GB-mo)* | Notes |
| :--- | :--- | :--- | :--- |
| **Standard** | Frequently accessed files | ~$0.30 | Lowest latency, no retrieval fee |
| **Infrequent Access (IA)** | Files not accessed for 30+ days (configurable) | ~$0.016 | Includes a small per-GB read fee (~$0.01/GB) |
| **Archive** | Rarely accessed long-term data | ~$0.008 | Lowest storage cost, higher access latency + retrieval fee |

> **Pricing Note:** Rates above are approximate `us-east-1` figures and vary by Region and over time. Check the [AWS EFS Pricing page](https://aws.amazon.com/efs/pricing/) or AWS Pricing Calculator for accurate estimates.

```mermaid
flowchart LR
    S["EFS Standard<br/>(Active Files)"] -->|"Inactive 30 Days"| IA["EFS Infrequent Access (IA)"]
    IA -->|"Inactive 90 Days"| AR["EFS Archive"]
    IA -.->|"Accessed Again"| S
    AR -.->|"Accessed Again"| S
```

> **Important Distinction:** EFS **Standard / IA / Archive** are **internal EFS storage tiers**—your files remain inside the same EFS file system and are *not* moved into an Amazon S3 bucket. S3 has its own separate storage classes using similar naming conventions.

---

## 7. Mount Targets & Multi-AZ Connectivity

A **Mount Target** is a network endpoint (with an IP address) created inside a **VPC subnet** that enables EC2 instances to reach a regional EFS file system.

- **Rule of Thumb:** Create **one Mount Target per Availability Zone** (e.g., 3 AZs → 3 mount targets) for high availability and to avoid cross-AZ data transfer costs.
- **Security Group Rule:** Attach a Security Group to the mount targets allowing inbound **NFS (`TCP 2049`)** with the **source set to your EC2 instances' Security Group**.

```mermaid
flowchart TD
    subgraph Region["AWS Region (VPC)"]
        subgraph AZA["Availability Zone A"]
            EC2A["EC2 Instance(s)"] --> MTA["Mount Target (AZ-a)<br/>SG: Allow TCP 2049"]
        end

        subgraph AZB["Availability Zone B"]
            EC2B["EC2 Instance(s)"] --> MTB["Mount Target (AZ-b)<br/>SG: Allow TCP 2049"]
        end

        subgraph AZC["Availability Zone C"]
            EC2C["EC2 Instance(s)"] --> MTC["Mount Target (AZ-c)<br/>SG: Allow TCP 2049"]
        end

        MTA --> EFS[("Amazon EFS File System<br/>(Regional & Auto-Scaling)")]
        MTB --> EFS
        MTC --> EFS
    end
```

---

## 8. Supporting Linux Commands

Basic commands commonly used when testing shared file operations inside your mounted EFS directory:

| Command | Purpose |
| :--- | :--- |
| **`touch file1 file2`** | Create empty test files (e.g., verify replication across servers). |
| **`mkdir dir1 dir2`** | Create subdirectories inside the mounted share. |
| **`ll`** / **`ls`** | List directory contents (`ll` shows permissions, owner, and size). |
| **`cd <dir>`** / **`cd ..`** | Navigate into a directory or back up to its parent directory. |

---

## Quick Recap Table

| Command / Concept | Summary | Practical DevOps Use Case |
| :--- | :--- | :--- |
| **NFS (`TCP 2049`)** | Network protocol for shared file storage | Underlying transport protocol for EFS |
| **Amazon EFS** | Managed, auto-scaling, shared Multi-AZ file system | Shared uploads directory across load-balanced web servers |
| **`mount -t efs -o tls <fs-id>:/ /mnt/efs`** | Mount EFS with TLS encryption in transit | Recommended mount method on Amazon Linux |
| **General Purpose vs. Max I/O** | Low-latency default vs. large-scale aggregate throughput | Matching EFS performance mode to workload needs |
| **EFS Lifecycle Policies** | Auto-move inactive files across Standard / IA / Archive | Reducing storage spend without manual archiving |
| **Mount Target** | Subnet-level ENI endpoint inside each AZ | Allowing EC2 instances in every AZ to reach EFS securely |
