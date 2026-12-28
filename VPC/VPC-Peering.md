# AWS VPC Peering

[![AWS](https://img.shields.io/badge/AWS-VPC%20Peering-232F3E)](https://docs.aws.amazon.com/vpc/latest/peering/)
[![Networking](https://img.shields.io/badge/Topic-Private%20Connectivity%20%7C%20Routing-blue)](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)

Structured notes covering **AWS VPC Peering**, CIDR requirements, route tables, Security Groups & NACLs, non-transitive routing, Transit Gateway comparison, AWS CLI, Terraform, and troubleshooting.

![AWS VPC Peering Explained](./diagrams/aws-vpc-peering.jpg)

---

## 1. What is VPC Peering?

- **VPC Peering** establishes a direct, private networking connection between **two VPCs**.
- Resources in both VPCs communicate using **private IP addresses** — no public IPs and no public internet involved.
- Traffic stays entirely on the AWS global backbone.

```text
VPC-A: 10.0.0.0/16            VPC-B: 20.0.0.0/16
EC2-A: 10.0.1.10   -------->   EC2-B: 20.0.1.10
                 (private IP, via peering)
```

---

## 2. Why Use VPC Peering?

Typical real-world use case: isolating application and database workloads in separate VPCs (potentially owned by different teams or accounts) while maintaining private connectivity.

```text
VPC-A (App) — 10.0.0.0/16 — App EC2: 10.0.1.10
VPC-B (DB)  — 20.0.0.0/16 — DB EC2:  20.0.1.20

App connects to MySQL: 10.0.1.10 ---> 20.0.1.20:3306 (via peering)
```

---

## 3. Core Requirement: Non-Overlapping CIDRs

| Scenario | Example | Allowed? |
| :--- | :--- | :---: |
| Different CIDRs | VPC-A `10.0.0.0/16`, VPC-B `20.0.0.0/16` | ✅ Yes |
| Same / overlapping CIDRs | VPC-A `10.0.0.0/16`, VPC-B `10.0.0.0/16` | ❌ No |

---

## 4. Setup Workflow (Create → Accept → Route → Firewall)

1. **Create** the VPC Peering connection from VPC-A targeting VPC-B.
2. **Accept** the peering request (must be accepted by the owner of VPC-B).
3. **Update Route Tables on BOTH sides** *(not automatic!)*:
   ```text
   VPC-A Route Table:  20.0.0.0/16 → pcx-12345
   VPC-B Route Table:  10.0.0.0/16 → pcx-12345
   ```
4. **Update Security Groups (and verify NACLs)**:
   - Example DB Security Group inbound rule:
     ```text
     Type:   MySQL (TCP)
     Port:   3306
     Source: 10.0.0.0/16
     ```

> **Formula to remember:** `VPC Peering + Route Tables (both sides) + Security Groups + NACLs = working traffic`. Missing any single step causes timeouts or blocked packets.

---

## 5. Supported Peering Modes

- **Same Region & Same Account** — most common setup (e.g., both VPCs in `ap-south-1`).
- **Inter-Region Peering** — connects VPCs in different Regions (e.g., `ap-south-1` ↔ `us-east-1`) privately over the AWS backbone.
- **Cross-Account Peering** — connects VPCs belonging to separate AWS accounts (the peer account owner must accept the request).

---

## 6. Key Gotcha: VPC Peering is NOT Transitive

If **VPC-A** is peered with **VPC-B**, and **VPC-B** is peered with **VPC-C**, **VPC-A cannot communicate with VPC-C through VPC-B**.

- Peering is strictly a **direct point-to-point** connection.
- You must create a direct peering connection between VPC-A and VPC-C if they need to communicate.

---

## 7. VPC Peering vs. IGW vs. NAT Gateway vs. Transit Gateway

| Service | Connects | Primary Use Case |
| :--- | :--- | :--- |
| **Internet Gateway** | VPC ↔ Internet | Public internet access for public subnets |
| **NAT Gateway** | Private subnet → Internet | Outbound-only internet access for private resources |
| **VPC Peering** | VPC ↔ VPC | Simple, low-cost direct connection between a few VPCs |
| **Transit Gateway** | Many VPCs ↔ Each other | Centralized hub to avoid managing a full peering mesh at scale |

> **Rule of thumb:** Few VPCs → **VPC Peering**. Many VPCs → **AWS Transit Gateway**.

---

## 8. AWS CLI Quick Reference

```bash
# 1. Create the VPC Peering connection
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-AAAA \
  --peer-vpc-id vpc-BBBB

# 2. Accept the peering connection
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id pcx-123456

# 3. Add routes on BOTH VPC route tables
aws ec2 create-route \
  --route-table-id rtb-AAAA \
  --destination-cidr-block 20.0.0.0/16 \
  --vpc-peering-connection-id pcx-123456

aws ec2 create-route \
  --route-table-id rtb-BBBB \
  --destination-cidr-block 10.0.0.0/16 \
  --vpc-peering-connection-id pcx-123456
```

---

## 9. Terraform Example

```hcl
resource "aws_vpc_peering_connection" "peer" {
  vpc_id      = aws_vpc.vpc_a.id
  peer_vpc_id = aws_vpc.vpc_b.id
  auto_accept = true

  tags = {
    Name = "vpc-a-to-vpc-b"
  }
}

resource "aws_route" "vpc_a_to_b" {
  route_table_id            = aws_route_table.vpc_a.id
  destination_cidr_block    = "20.0.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.peer.id
}

resource "aws_route" "vpc_b_to_a" {
  route_table_id            = aws_route_table.vpc_b.id
  destination_cidr_block    = "10.0.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.peer.id
}
```

---

## 10. Troubleshooting Checklist ("VPC-A can't reach VPC-B")

1. Verify the peering connection status is **`Active`**.
2. Confirm the VPC CIDR blocks do **not** overlap.
3. Verify the route table in **VPC-A** points to the peering ID (`pcx-...`).
4. Verify the route table in **VPC-B** points back to VPC-A's CIDR via the peering ID.
5. Check **Security Group** inbound and outbound rules on both ends.
6. Check **Network ACL (NACL)** inbound and outbound rules on both subnets.
7. Confirm the target service/port is listening and reachable:
   ```bash
   nc -vz 20.0.1.20 3306
   # Expected: Connection to 20.0.1.20 3306 port [tcp/mysql] succeeded!
   ```

---

## Quick Recap Table

| Concept | One-Line Summary | DevOps Example |
| :--- | :--- | :--- |
| **VPC Peering** | Direct private connection between two VPCs | App VPC talking privately to DB VPC |
| **Non-overlapping CIDR** | Mandatory requirement | `10.0.0.0/16` ↔ `20.0.0.0/16` |
| **Route table update** | Manual on **both** VPCs | `20.0.0.0/16 → pcx-12345` |
| **Non-transitive** | A↔B + B↔C does not imply A↔C | Requires direct A↔C peering or Transit Gateway |
| **Cross-region / account** | Supported over AWS backbone | Multi-account App ↔ Shared Services VPC |
| **`nc -vz <ip> <port>`** | Port connectivity verification | Confirm MySQL `3306` across peering |
