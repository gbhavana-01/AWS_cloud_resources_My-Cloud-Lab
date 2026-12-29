# AWS Cloud Fundamentals & Your First EC2 Instance

Practical study notes and hands-on walkthrough covering core AWS cloud concepts—**On-Premises vs. Cloud**, **AWS Free Tier**, **Regions vs. Availability Zones**, **Multi-AZ High Availability**—followed by launching, connecting to, and running essential Linux commands on your first **Amazon EC2** instance.

---

## 1. On-Premises vs. Cloud Computing

### What is On-Premises?
In an **on-premises** model, an organization owns, operates, and maintains its entire IT stack inside its own physical data center:
- Physical servers and compute hardware
- Storage systems
- Networking equipment (switches, routers, firewalls)
- Power, cooling, and physical facility security
- Dedicated IT staff for ongoing maintenance and upgrades

### What is Cloud Computing?
In a **cloud** model, you consume compute, storage, and networking resources over the internet from a cloud provider (such as AWS) on demand, instead of owning and managing the underlying physical hardware.

### Comparison: Running a Web Application

| Aspect | On-Premises | Cloud (AWS) |
| :--- | :--- | :--- |
| **Provisioning Workflow** | Purchase server → install OS/software → configure network → manage power/cooling → maintain hardware → manually upgrade for growth | Create account → launch instance → select instance size → pay per usage → scale up or down on demand |
| **Storage Capacity** | Fixed and limited to owned drives/arrays | Virtually unlimited and scales on demand |
| **Hardware Failure Risk** | Direct risk of downtime or data loss without redundant investment | Cloud provider maintains and replaces physical infrastructure |
| **Speed & Cost** | Slow lead times, high upfront CapEx, heavy operational overhead | Fast provisioning, flexible OpEx, beginner- and startup-friendly |

### Key Benefits of the Cloud
- **No Upfront Hardware Costs**: Avoid large capital expenditure (CapEx) on physical servers.
- **Pay-As-You-Go Pricing**: Pay only for the resources you consume—similar to a utility bill.
- **Elastic Scalability**: Add or remove capacity in minutes to handle traffic spikes.
- **High Availability**: Build across multiple isolated data centers maintained by the provider.
- **Faster Time to Market**: Provision production-ready servers in minutes instead of days or weeks.
- **Global Reach & Remote Access**: Manage infrastructure securely from anywhere over the internet.

### When On-Premises Is Still Used
- **Strict Regulatory / Data Residency Rules**: Workloads required to remain physically inside a specific facility or country.
- **Unreliable Connectivity**: Environments where internet access cannot be guaranteed for cloud management.
- **Legacy Systems**: Monolithic or specialized applications that cannot be easily migrated.
- **Specialized Control Requirements**: Custom hardware, low-level compliance, or strict physical isolation needs.

> **Real-World Example (Hybrid Cloud):** A financial institution with strict compliance requirements may keep its core transaction ledger on-premises while hosting public web portals, analytics, and dev/test environments on AWS.

> **Quick Mental Model:** *On-premises* = owning the building. *Cloud* = renting space in someone else's well-managed building.

---

## 2. AWS Free Tier & Billing Awareness

The **AWS Free Tier** allows learners and developers to explore AWS services at no upfront cost for practice, labs, and small experiments.

### Current Usage Model (New Accounts)
- New AWS accounts offer a **Free Plan with credits**—up to **$200 in AWS credits** ($100 at signup, plus up to $100 more by completing guided learning activities).
- Valid for **6 months**, or until the credits are exhausted—whichever happens first.
- No charges apply unless you upgrade to a Paid Plan.

### Free Plan (6 Months) vs. Legacy 12-Month Free Tier
- **Older accounts** historically received a 12-month Free Tier across selected services.
- **New accounts** primarily use the 6-month credit-based Free Plan model.
- AWS pricing and eligibility evolve over time—always verify current limits directly inside the **AWS Billing & Cost Management Console** before launching resources.

### Always-Free Services (Monthly Limits)
Certain services include ongoing monthly free usage limits even after promotional credits end:

| Service | Always-Free Limit (Examples) |
| :--- | :--- |
| **AWS Lambda** | 1 million free requests per month |
| **Amazon S3** | Limited free storage allowance |
| **Amazon DynamoDB** | Limited free storage and read/write capacity |

Usage beyond these thresholds is billed at standard on-demand rates.

### Important Billing Notes
- **Payment Method Verification**: AWS requires a valid payment method during signup for identity verification, even on the Free Tier.
  - *For accounts in India:* Alongside credit cards, AWS India supports **UPI** and eligible **debit cards** (Visa, Mastercard, RuPay). A small temporary authorization charge (around ₹2) is placed for verification and refunded afterward.
- **Pay-As-You-Use Outside Limits**: Exceeding free limits or running non-eligible resource types incurs automatic charges.
- **Monitor Billing Proactively**: Check the billing dashboard regularly and configure **AWS Budgets / Billing Alerts** so experiments never turn into unexpected charges.

> **Common Beginner Pitfall:** Launching a larger EC2 instance type "just to test it," forgetting to stop or terminate it, and discovering a surprise bill later. Always verify Free Tier eligibility and clean up unused resources.

> **Quick Mental Model:** *Free Tier* = a starter pack, not an unlimited free pass.

---

## 3. AWS Global Infrastructure: Region vs. Availability Zone

### AWS Region
- A physical **geographic area** in the world (e.g., `us-east-1` N. Virginia, `ap-south-1` Mumbai, `eu-west-1` Ireland).
- Each region contains multiple isolated data centers.
- Regions are fully independent of one another.
- Key selection factors: **latency** (deploy close to users), **data residency/compliance**, **service availability**, and **disaster recovery**.

### Availability Zone (AZ)
- One or more **physically separate data centers** within a single AWS Region, each with independent power, cooling, and networking.
- Most regions contain **3 or more AZs** (typically 2–6+).
- Connected via high-bandwidth, ultra-low-latency private fiber links.
- Used to design **high availability (HA)** and **fault tolerance**.
- Example AZs in `ap-south-1` (Mumbai): `ap-south-1a`, `ap-south-1b`, `ap-south-1c`.

```mermaid
flowchart TB
    subgraph Region["AWS Region: ap-south-1 (Mumbai)"]
        subgraph AZA["Availability Zone: ap-south-1a"]
            DC1["Isolated Data Center<br/>(Independent Power & Cooling)"]
        end
        subgraph AZB["Availability Zone: ap-south-1b"]
            DC2["Isolated Data Center<br/>(Independent Power & Cooling)"]
        end
        subgraph AZC["Availability Zone: ap-south-1c"]
            DC3["Isolated Data Center<br/>(Independent Power & Cooling)"]
        end
        DC1 <-->|"Low-Latency Private Link"| DC2
        DC2 <-->|"Low-Latency Private Link"| DC3
    end
```

### Side-by-Side Comparison

| Attribute | AWS Region | Availability Zone (AZ) |
| :--- | :--- | :--- |
| **Scope** | Broad geographic location | Isolated data center cluster within a region |
| **Examples** | `us-east-1`, `ap-south-1`, `eu-west-1` | `ap-south-1a`, `ap-south-1b`, `ap-south-1c` |
| **Primary Purpose** | Latency optimization, compliance, multi-region DR | High availability, fault tolerance, redundancy |

> **Quick Mental Model:** *Region* = the city. *Availability Zone* = a separate data center building inside that city.

---

## 4. Why Multi-AZ Deployments Provide High Availability

By default, Availability Zones are **not automatic replicas** of each other. Launching a single EC2 instance in `ap-south-1a` does not protect your application if that AZ experiences an outage.

**High availability is an architectural decision**: you achieve it by deliberately distributing compute, traffic routing, and data across multiple AZs.

### Typical Multi-AZ Architecture
- **2+ EC2 Instances** spread across separate AZs (`AZ-a` and `AZ-b`).
- **Application Load Balancer (ALB)** distributing incoming requests across healthy instances in both AZs.
- **Auto Scaling Group (ASG)** automatically replacing failed instances to maintain desired capacity.
- **Amazon RDS Multi-AZ** maintaining a synchronous standby database replica in a second AZ for automatic failover.

```mermaid
flowchart TD
    Users["Users / Internet Traffic"] --> ALB["Application Load Balancer (ALB)"]

    subgraph Region["AWS Region"]
        subgraph AZA["Availability Zone A"]
            EC2A["EC2 Instance A<br/>(Auto Scaling Group)"]
            RDSA[("RDS Primary DB")]
        end

        subgraph AZB["Availability Zone B"]
            EC2B["EC2 Instance B<br/>(Auto Scaling Group)"]
            RDSB[("RDS Standby Replica")]
        end
    end

    ALB --> EC2A
    ALB --> EC2B
    EC2A --> RDSA
    EC2B --> RDSA
    RDSA -.->|"Synchronous Replication"| RDSB
```

If an entire Availability Zone goes offline, the ALB routes traffic exclusively to the healthy AZ and RDS fails over to the standby instance—keeping the application online without manual intervention.

---

## 5. Hands-on: Launch & Connect to Your First EC2 Instance

This walkthrough covers the foundational Day-1 DevOps workflow: **Launch an EC2 instance → Connect over SSH → Run basic Linux commands**.

### Step 1: Launch an EC2 Instance from the Console
1. Sign in to the **AWS Management Console**.
2. Search for and open **EC2**.
3. Click **Launch instance** and configure:
   - **Name**: e.g., `my-first-ec2`
   - **AMI (OS Image)**: Amazon Linux (Free Tier eligible)
   - **Instance Type**: e.g., `t2.micro` or `t3.micro` (verify Free Tier eligibility in your account)
   - **Key Pair**: Create or select a key pair and download the `.pem` private key file securely
   - **Network / Security Group**: Allow SSH (`TCP 22`)—prefer restricting the source to **My IP** instead of `0.0.0.0/0`
4. Click **Launch instance** and wait until the instance state reaches **Running**.

### Step 2: Connect via SSH
Open **Git Bash** (Windows) or your terminal (Linux/macOS), navigate to the folder containing your `.pem` file, set restrictive permissions (required by OpenSSH), and connect:

```bash
chmod 400 my-ec2-key.pem
ssh -i "my-ec2-key.pem" ec2-user@<instance-public-dns>
```

- **`-i "my-ec2-key.pem"`**: Specifies the private key matching the EC2 key pair used to authenticate instead of a password.
- **`ec2-user@<instance-public-dns>`**: The default login user for Amazon Linux, followed by the instance's public DNS name (or public IPv4 address).

### Step 3: Elevate Privileges (When Needed)
You initially log in as `ec2-user`. To switch to the `root` user for full administrative access during lab practice:

```bash
sudo su -
```

> **Security Tip:** In real production environments, prefer running individual privileged commands with `sudo <command>` instead of staying logged in permanently as `root`.

---

## 6. Essential Linux Commands Practiced on EC2

Once connected to your EC2 instance, practice navigating the filesystem and working with files directly on a live cloud server:

```bash
# Check current directory
pwd

# Create empty files and directories
touch file1 file2 file3
mkdir dir1 dir2 dir3

# List directory contents in different views
ll
ls -lrth
ls -la

# Remove a file
rm -rf file1

# Clear terminal output and navigate directories
clear
cd dir1
cd ..

# Print text, redirect into a file, and read file contents
echo "Hello AWS"
echo "Welcome to the AWS DevOps world" > fname
cat fname
```

### Command Reference

| Command | Meaning / Purpose | Example |
| :--- | :--- | :--- |
| **`pwd`** | **Print Working Directory** — prints the full path of your current folder | `pwd` → `/root` |
| **`touch`** | Creates one or more new empty files (or updates timestamps) | `touch file1 file2 file3` |
| **`mkdir`** | **Make Directory** — creates one or more new folders | `mkdir dir1 dir2 dir3` |
| **`ll`** | Lists files and directories in long format (permissions, owner, size, modified date) | `ll` |
| **`ls -lrth`** | Long (`-l`), reverse (`-r`), sorted by time (`-t`), human-readable sizes (`-h`) — newest item appears last | `ls -lrth` |
| **`ls -la`** | Long format including **hidden** files starting with `.` (e.g., `.bashrc`) | `ls -la` |
| **`rm -rf`** | Removes files/folders permanently (`-r` recursive, `-f` force without prompt). **Use with caution — no undo.** | `rm -rf file1` |
| **`clear`** | Clears the terminal display (does not delete files or command history) | `clear` |
| **`cd`** | **Change Directory** — moves into the specified folder | `cd dir1` |
| **`cd ..`** | Moves **up** one level to the parent directory | `cd ..` |
| **`echo`** | Prints text output to the terminal | `echo "Hello AWS"` |
| **`echo "text" > file`** | Redirects output into a file (creates it or overwrites existing contents) | `echo "Welcome..." > fname` |
| **`cat`** | Prints the contents of a file to the terminal | `cat fname` |

---

## 7. Security & Cost Best Practices

1. **Protect Your Key Pair (`.pem`)**: Never share private keys or commit `.pem` files to Git repositories.
2. **Restrict SSH Access**: Scope inbound port `22` rules in your Security Group to **your IP** rather than `0.0.0.0/0` (or use **AWS Systems Manager Session Manager** for keyless access).
3. **Follow Least Privilege**: Avoid operating as `root` for everyday tasks; use `ec2-user` with `sudo` when needed.
4. **Clean Up Lab Resources**: Stop or **terminate** test EC2 instances once you finish practicing to avoid unnecessary charges.
5. **Enable Billing Alerts**: Set up AWS Budgets notifications early so you are alerted immediately if usage approaches or exceeds Free Tier limits.

---

## 8. Quick Recap Table

| Concept / Command | One-Line Summary | DevOps Example |
| :--- | :--- | :--- |
| **On-Premises vs. Cloud** | Own servers vs. rent scalable capacity on demand | Choosing AWS over buying hardware for a new web app |
| **AWS Free Tier** | Up to $200 credits (~6 months) + limited Always-Free services | Learning EC2/S3 safely while monitoring billing |
| **Region** | Geographic area containing multiple data centers | Deploying in `ap-south-1` (Mumbai) for lower latency in India |
| **Availability Zone (AZ)** | Physically isolated data center within a region | Spreading instances across `ap-south-1a` and `ap-south-1b` |
| **Multi-AZ Deployment** | Fault tolerance you actively architect | 2+ EC2 instances + ALB + ASG + RDS Multi-AZ |
| **`ssh -i key.pem user@host`** | Connect securely to a Linux EC2 instance | Accessing a freshly launched cloud server |
| **`sudo su -`** | Switch to the `root` shell on the instance | Elevating privileges for admin configuration tasks |
