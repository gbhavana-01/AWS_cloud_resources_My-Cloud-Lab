# Amazon VPC (Virtual Private Cloud)

[![AWS](https://img.shields.io/badge/AWS-VPC-232F3E)](https://aws.amazon.com/vpc/)
[![Networking](https://img.shields.io/badge/Topic-Subnets%20%7C%20CIDR%20%7C%20IGW%20%7C%20NAT-blue)](https://docs.aws.amazon.com/vpc/)

Comprehensive notes covering **Amazon VPC**, CIDR planning, public vs. private subnets, route tables, Internet Gateway (IGW), NAT Gateway, the bastion (jump server) pattern, Security Groups vs. NACLs, and a production 3-tier layout.

![AWS VPC & Subnets Explained](./diagrams/aws-vpc-subnets.jpg)

---

## 1. From Physical Servers to VPC — The Big Picture

| Stage | Summary |
| :--- | :--- |
| **Physical Server** | One hardware machine running one OS. Expensive, limited scalability, often underutilized. |
| **Virtualization (VMware)** | Multiple VMs running on one physical server, each with its own OS. Better utilization, still self-managed on-premises. |
| **Cloud** | Servers delivered over the internet on demand; hardware managed by the provider; pay-as-you-go. |
| **Public Cloud** | Shared infrastructure (AWS, Azure, GCP) with logical isolation between customers. |
| **Private Cloud** | Dedicated infrastructure for a single organization — more control and cost. |
| **VPC (Virtual Private Cloud)** | Your own isolated private network carved out **inside** the public cloud. |

> **Key takeaway:** A VPC gives you control over IP ranges, subnets, routing, and firewalls while keeping the elasticity and convenience of the public cloud.

---

## 2. What is a VPC?

- **VPC** = **Virtual Private Cloud** — your logically isolated virtual network inside AWS.
- You control:
  - IPv4/IPv6 **CIDR address ranges**
  - **Subnets** (public and private)
  - **Route Tables**
  - **Gateways** (IGW, NAT Gateway, VPN, Direct Connect)
  - **Firewalls** (Security Groups and NACLs)

---

## 3. Core VPC Components

| Component | Purpose |
| :--- | :--- |
| **Subnet** | A smaller IP range inside the VPC, tied to a single Availability Zone (AZ) |
| **Route Table** | Defines where network traffic from each subnet is directed |
| **Internet Gateway (IGW)** | Connects the VPC to the public internet (used by public subnets) |
| **NAT Gateway** | Enables **outbound-only** internet access for private subnets |
| **Security Group (SG)** | Stateful virtual firewall attached to an ENI / resource (allow rules only) |
| **Network ACL (NACL)** | Stateless virtual firewall at the subnet level (allow + deny rules) |
| **VPC Peering** | Direct, private connection between two VPCs over private IPs |
| **VPN / Direct Connect** | Encrypted/dedicated link between on-premises data centers and AWS |
| **VPC Endpoints** | Private access to AWS services without traversing the public internet |
| **VPC Flow Logs** | Captures IP traffic metadata for troubleshooting and security auditing |

---

## 4. Subnets — Public vs. Private

- **Public Subnet:** Has a route to the Internet Gateway (`0.0.0.0/0 → igw-id`) **and** public IP addressing for resources that must face the internet (e.g., Application Load Balancer, Bastion host, NAT Gateway).
- **Private Subnet:** Has **no direct route** to the Internet Gateway (e.g., application EC2 servers, RDS databases).

> **Important:** Attaching an Internet Gateway to a VPC alone does **not** make every EC2 instance internet-accessible. All four pieces must align:
> 1. Route table entry (`0.0.0.0/0 → igw-id`)
> 2. Public IP / Elastic IP on the instance
> 3. Security Group rules allowing the traffic
> 4. Network ACL rules allowing inbound and outbound traffic

---

## 5. Route Tables

Every subnet must be associated with one route table.

| Destination | Public Subnet Target | Private Subnet Target |
| :--- | :--- | :--- |
| `10.81.0.0/16` | `local` | `local` |
| `0.0.0.0/0` | `igw-id` (Internet Gateway) | *(none, or `nat-gw-id` for outbound only)* |

---

## 6. CIDR Planning & AWS-Reserved IPs

An IPv4 address consists of 4 octets (32 bits total). The prefix length (e.g., `/16`, `/24`) specifies how many bits are fixed (network) vs. variable (hosts).

| CIDR | Free Bits | Total IPs | Usable IPs (AWS reserves 5) | Typical Use |
| :--- | :---: | :---: | :---: | :--- |
| `/16` (e.g. `10.81.0.0/16`) | 16 | 65,536 | **65,531** | Whole VPC |
| `/24` (e.g. `10.81.1.0/24`) | 8 | 256 | **251** | Single subnet |

**Why 5 IPs are reserved in every AWS subnet:**
1. First IP — **Network address**
2. Second IP — **VPC router**
3. Third IP — **Amazon DNS server**
4. Fourth IP — **Reserved for future AWS use**
5. Last IP — **Broadcast address**

**Example subnet split inside `10.81.0.0/16`:**
- `10.81.1.0/24` — Public subnet (AZ-a)
- `10.81.2.0/24` — Private app subnet (AZ-a)
- `10.81.3.0/24` — Private DB subnet (AZ-b)

> Plan non-overlapping CIDRs across environments (Dev, Test, Prod) upfront so VPC Peering or VPNs can connect them later without re-architecting.

---

## 7. Internet Gateway (IGW) vs. NAT Gateway

### Internet Gateway (IGW)
- Attached to the **VPC**, not to individual EC2 instances.
- Provides the VPC's path to and from the internet for public resources.
- One IGW per VPC serves all public subnets in that VPC.

### NAT Gateway
- Lets **private subnet** instances initiate **outbound** internet connections (OS updates, package installs, external APIs) without exposing them to inbound internet traffic.
- Must be created in a **public subnet** and attached to an **Elastic IP (EIP)**.
- For high availability, deploy **one NAT Gateway per Availability Zone**.

**Traffic paths:**
```text
Public EC2:   EC2 → Public RT (0.0.0.0/0 → IGW) → Internet Gateway → Internet
Private EC2:  EC2 → Private RT (0.0.0.0/0 → NAT GW) → NAT Gateway (Public Subnet + EIP)
                  → Public RT (0.0.0.0/0 → IGW) → Internet Gateway → Internet
```

| Feature | Internet Gateway | NAT Gateway |
| :--- | :--- | :--- |
| **Direction** | Inbound & outbound (public resources) | Outbound only (private resources) |
| **Subnet placement** | Attached to the VPC | Placed inside a public subnet |
| **Requires Elastic IP** | No | Yes (public NAT Gateway) |

---

## 8. Reaching Private Instances — Bastion Host (Jump Server)

Because private instances have no public IP, direct SSH from a laptop is blocked.

**Standard jump-server flow:**
```text
Admin Laptop → SSH → Internet Gateway → Bastion Host (Public Subnet) → Private IP → Private EC2
```

1. Copy/forward SSH access to the bastion host in the public subnet (avoid leaving long-lived private keys on shared bastions; restrict SSH to `My-IP/32`).
2. If using a `.pem` file in a lab: `chmod 400 yourkey.pem`.
3. Connect using the private instance's private IP:
   ```bash
   ssh -i "yourkey.pem" ec2-user@10.81.2.15
   ```

---

## 9. Two Firewall Layers: Security Group vs. NACL

Traffic reaching an EC2 instance must pass **both** the subnet's NACL and the instance's Security Group.

```text
Internet → Public Subnet → NACL (subnet level) → EC2 → ENI → Security Group (resource level)
```

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Scope / Level** | Resource / ENI | Subnet |
| **State** | **Stateful** (return traffic auto-allowed) | **Stateless** (inbound & outbound checked separately) |
| **Rules** | **Allow only** | **Allow and Deny** |
| **Evaluation** | All matching rules evaluated together | Lowest rule number first; stops at first match |
| **Association** | One or more SGs per ENI | Exactly one NACL per subnet |

**Security best practices:**
- Restrict SSH (port `22`) to `YOUR-IP/32` instead of `0.0.0.0/0`.
- For database tiers (e.g., MySQL `3306`, PostgreSQL `5432`), use an **SG-to-SG reference** (source = App Server Security Group) instead of an open CIDR range.

---

## 10. Real-World 3-Tier VPC Architecture

```text
VPC: 10.81.0.0/16

Public Subnet (10.81.1.0/24) — AZ-a
  ├── Application Load Balancer (ALB)
  ├── Bastion / Jump Server
  ├── NAT Gateway (with Elastic IP)
  └── Route Table: 10.81.0.0/16 → local | 0.0.0.0/0 → IGW

Private Subnet — App Tier (10.81.2.0/24) — AZ-a
  ├── Application EC2 Instances
  └── Route Table: 10.81.0.0/16 → local | 0.0.0.0/0 → NAT Gateway

Private Subnet — DB Tier (10.81.3.0/24) — AZ-b
  ├── Database (RDS)
  └── Route Table: 10.81.0.0/16 → local (no internet route)
```

> **Design rule:** *"The closer to the internet, the less should live there."*

---

## 11. Hands-on Lab Summary (AWS Console)

1. **VPC → Create VPC** (`VPC only`), Name: `Lab-VPC`, IPv4 CIDR: `10.81.0.0/16`.
2. **Subnets → Create Subnet**:
   - Public subnet: `10.81.1.0/24` (AZ-a)
   - Private subnet: `10.81.2.0/24` (AZ-b)
3. **Internet Gateways → Create IGW** and attach it to the VPC.
4. **Route Tables → Create Route Table** for the public subnet; add route `0.0.0.0/0 → IGW`; associate with the public subnet.
5. Leave the private subnet on a route table with no IGW route (optionally add a NAT Gateway for outbound updates).
6. Launch an EC2 instance in the public subnet (Auto-assign Public IP enabled) and verify reachability.
7. Launch a second EC2 instance in the private subnet (no Public IP) and verify it can only be reached via the jump server over its private IP.

---

## 12. Quick Recap Table

| Concept | One-Line Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **VPC** | Isolated private network in AWS | Foundation for every AWS environment |
| **Public / Private Subnet** | Internet-facing vs. internal | ALB in public subnet; app & DB in private subnets |
| **IGW** | VPC-to-internet gateway | Enables public subnet connectivity |
| **Route Table** | Directs subnet traffic | `0.0.0.0/0 → IGW` (public) or `→ NAT GW` (private) |
| **NAT Gateway** | Outbound-only internet for private subnets | OS patching without public exposure |
| **CIDR (`/16`, `/24`)** | Defines IP pool size (5 IPs reserved per subnet) | Non-overlapping ranges for Dev / Test / Prod |
| **Bastion Host** | Controlled SSH jump server | Admin access to private EC2 instances |
| **SG vs. NACL** | Stateful ENI firewall vs. stateless subnet firewall | Defense in depth for multi-tier apps |
