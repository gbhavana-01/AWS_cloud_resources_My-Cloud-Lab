# Amazon Route 53 (DNS)

[![AWS](https://img.shields.io/badge/AWS-Route%2053%20%26%20DNS-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/route53/)
[![DevOps](https://img.shields.io/badge/DevOps-Traffic%20Routing-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-Health%20Checks%20%26%20DR-green)](https://docs.aws.amazon.com/route53/)

Structured notes, diagrams, and hands-on steps covering **Amazon Route 53**—DNS fundamentals, record types (`A`, `AAAA`, `CNAME`, `Alias`, `MX`, `TXT`, `NS`), routing policies, external registrar delegation (e.g., GoDaddy → Route 53), health checks, and production traffic flow.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`Route53.md`**](./Route53.md) | DNS & port `53` basics, core Route 53 capabilities, record types & Alias vs CNAME, all 7 routing policies, delegating an external domain (GoDaddy → Route 53), NS verification (`nslookup`/`dig`), production ALB routing example, and quick recap |

---

## Quick Reference

| Concept | Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **Route 53 (`UDP/TCP 53`)** | Managed AWS DNS, domain registration, and traffic routing | Mapping `myapp.com` to an ALB, CloudFront, or S3 endpoint. |
| **Hosted Zone** | Container holding all DNS records for a domain | Authoritative DNS zone for `myapp.com`. |
| **Alias vs. CNAME** | Alias works at the zone apex and targets AWS resources free | Pointing bare `myapp.com` directly to an ALB or CloudFront. |
| **NS Delegation** | Registrar's nameservers pointed to Route 53's 4 NS records | Buying a domain on GoDaddy while hosting DNS in Route 53. |
| **Routing Policies** | Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, Multi-Value | Canary releases, lowest-latency routing, and automatic failover. |
| **Health Checks** | Continuous endpoint monitoring | Removing unhealthy primary endpoints during outages. |

---

## Directory Structure

```text
Route53/
├── README.md
└── Route53.md
```
