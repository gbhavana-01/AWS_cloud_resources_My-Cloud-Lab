# Amazon Route 53 (DNS) — Notes & Traffic Routing Guide

Practical documentation covering **Amazon Route 53**—DNS fundamentals, record types, Alias vs. CNAME, all 7 routing policies, connecting an external domain registrar (such as GoDaddy) to Route 53, and routing production traffic to AWS workloads.

---

## 1. What Is Amazon Route 53?

**Amazon Route 53** is AWS's highly available, scalable **DNS (Domain Name System)** service—named after **port `53`**, the standard UDP/TCP port used by DNS.

DNS translates human-readable domain names into IP addresses or target resources:
```text
User enters:    www.myapp.com
DNS resolves:   54.23.10.8  (or an AWS resource via Alias)
```

### Core Capabilities
1. **Domain Registration** *(optional)* — register domains directly through AWS, or keep registration with an external registrar (GoDaddy, Namecheap, etc.) and host DNS in Route 53.
2. **DNS Hosting** — manage public/private Hosted Zones and records (`A`, `AAAA`, `CNAME`, `Alias`, `MX`, `TXT`, `NS`).
3. **Traffic Routing** — direct requests to EC2, ALB/NLB, CloudFront, S3 static websites, or external endpoints.
4. **Health Checks** — monitor endpoint availability and route around failures automatically.
5. **Routing Policies** — distribute traffic by weight, latency, geography, or failover rules.

---

## 2. Common DNS Record Types

| Record Type | Purpose | Example |
| :--- | :--- | :--- |
| **`A`** | Maps a domain to an **IPv4** address | `myapp.com → 54.10.20.30` |
| **`AAAA`** | Maps a domain to an **IPv6** address | `myapp.com → 2001:db8::1` |
| **`CNAME`** | Maps a subdomain to another domain name *(cannot be used at zone apex)* | `api.myapp.com → backend.myapp.com` |
| **`Alias`** *(AWS)* | Maps a domain/apex directly to an AWS resource (auto-tracks IP changes, free queries) | `myapp.com → ALB / CloudFront / S3` |
| **`MX`** | Directs email delivery to mail servers | `myapp.com → mail.provider.com` |
| **`TXT`** | Verification and metadata records | SPF, DKIM, domain ownership checks |
| **`NS`** | Identifies authoritative name servers for the zone | Route 53's 4 auto-generated `awsdns` records |

### Alias vs. CNAME
Standard DNS rules forbid `CNAME` records at a **zone apex** (bare domain like `myapp.com` with no subdomain). Route 53 **Alias** records solve this:
- Work on both **zone apex** (`myapp.com`) and subdomains (`www.myapp.com`).
- Point directly to supported AWS targets (**ALB/NLB**, **CloudFront**, **S3 website endpoints**, API Gateway).
- Automatically track underlying IP changes.
- **No query charge** for Alias queries pointing to AWS resources.

---

## 3. Routing Policies

| Policy | How It Routes Traffic | Common Use Case |
| :--- | :--- | :--- |
| **Simple** | Returns a single resource (or list of IPs) with no conditional logic | Single-endpoint apps |
| **Weighted** | Splits traffic by configured percentages (e.g., 70% v1 / 30% v2) | Canary & blue/green deployments |
| **Latency-Based** | Sends users to the AWS Region with the lowest measured latency | Multi-region global apps |
| **Failover** | Routes to primary when healthy; switches to secondary if health check fails | Active-passive disaster recovery |
| **Geolocation** | Routes based on the user's geographic country/continent | Localized content or compliance |
| **Geoproximity** | Routes by proximity to resources with tunable **bias** | Shifting traffic load between Regions |
| **Multi-Value Answer** | Returns multiple healthy IPs per query | Simple client-side health-aware distribution |

---

## 4. Delegating an External Domain (e.g., GoDaddy → Route 53)

Your domain registrar and DNS host do **not** have to be the same provider. A common real-world setup keeps registration/billing at **GoDaddy** while managing DNS records in **Route 53**.

```mermaid
flowchart LR
    Reg["External Registrar<br/>(GoDaddy · Domain & Renewal)"] -->|"Update Nameservers<br/>to 4 awsdns NS Records"| R53["Route 53 Public Hosted Zone<br/>(myapp.com)"]
    R53 -->|"Alias / A / CNAME Records"| Target["AWS Workload<br/>(CloudFront / ALB / S3)"]
```

### Step-by-Step Delegation
1. **Create a Public Hosted Zone in Route 53**
   - Go to **Route 53 → Hosted zones → Create hosted zone** → enter `myapp.com` → type **Public hosted zone**.
2. **Copy Route 53's 4 auto-generated `NS` records**
   ```text
   ns-123.awsdns-45.com
   ns-456.awsdns-67.net
   ns-789.awsdns-01.org
   ns-012.awsdns-23.co.uk
   ```
3. **Update Nameservers at the Registrar**
   - In GoDaddy's DNS/Nameservers settings, switch to **Custom nameservers** and enter all 4 Route 53 `NS` values.
4. **Create DNS Records in Route 53**
   - Add your `Alias`, `A`, `CNAME`, `MX`, or `TXT` records inside the Route 53 Hosted Zone.
5. **Verify DNS Propagation**
   ```bash
   nslookup -type=NS myapp.com
   # or
   dig NS myapp.com
   ```
   Propagation takes anywhere from a few minutes up to ~48 hours. Once the `awsdns` records appear, Route 53 is authoritative.

> **Renewal Reminder:** Domain ownership and renewal billing remain with the registrar (GoDaddy). An expired registration takes the domain offline regardless of Route 53 configuration.

---

## 5. Production Routing Pattern (Route 53 → ALB → EC2 → RDS)

```mermaid
flowchart TD
    User["User Browser<br/>https://myapp.com"] --> R53["Route 53<br/>(Alias Record + Health Check)"]
    R53 --> ALB["Application Load Balancer<br/>(myapp-alb.region.elb.amazonaws.com)"]
    ALB --> EC2["Private EC2 / Auto Scaling Group"]
    EC2 --> RDS[("Private RDS MySQL")]
```

1. Create an **Alias `A` record** inside your Hosted Zone pointing `myapp.com` to the ALB's DNS name.
2. Attach a **Route 53 Health Check** to monitor availability and pair with **Failover routing** if you maintain a secondary standby Region or backup page.
3. Combine with [CloudFront](../CloudFront/CloudFront.md) and **ACM** TLS certificates for global low-latency HTTPS delivery.

---

## Quick Recap Table

| Concept | Summary | Practical DevOps Example |
| :--- | :--- | :--- |
| **Route 53** | Managed DNS, registration, and routing | `myapp.com → ALB / CloudFront` |
| **Port `53`** | Standard UDP/TCP DNS port | Basis for the Route 53 name |
| **`A` / `CNAME` / `Alias`** | IPv4 / hostname / AWS apex-safe target | Apex Alias pointing to ALB at zero query cost |
| **Hosted Zone** | DNS record container for a domain | Public zone created manually for external domains |
| **`NS` Delegation** | Registrar points nameservers to Route 53 | Using GoDaddy for registration and Route 53 for DNS |
| **Weighted Routing** | Percentage-based traffic splitting | Canary rollout (70% stable / 30% new) |
| **Failover + Health Checks** | Automatic switch on primary outage | Low-effort active-passive disaster recovery |
