# Amazon CloudFront (CDN)

[![AWS](https://img.shields.io/badge/AWS-CloudFront%20%26%20CDN-232F3E?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/cloudfront/)
[![DevOps](https://img.shields.io/badge/DevOps-Edge%20Caching%20%26%20HTTPS-blue)](https://aws.amazon.com/devops/)
[![Security](https://img.shields.io/badge/Security-WAF%20%26%20Prefix%20Lists-green)](https://docs.aws.amazon.com/cloudfront/)

Comprehensive notes, architecture diagrams, and operational checklists covering **Amazon CloudFront**—edge locations, regional edge caches, cache vs. origin request policies, TTL & behaviors, HTTPS with ACM (`us-east-1`), locking down ALB origins with managed prefix lists, cache invalidation, and troubleshooting.

---

## Contents

| File | Topics Covered |
| :--- | :--- |
| [**`CloudFront.md`**](./CloudFront.md) | CDN fundamentals, POPs/Edge Locations/Regional Edge Caches, request flow, Cache Hit/Miss & Ratio, Cache Policy vs Origin Request Policy, TTL & behaviors, Viewer vs Origin Protocol Policy, ACM (`us-east-1`) custom domains, console walkthrough, ALB origin lockdown via prefix list, invalidation, dynamic-content caching risks, full production architecture, troubleshooting (`403`/`502`/`504`), and configuration checklist |

---

## Quick Reference

| Concept | Summary | DevOps Use Case |
| :--- | :--- | :--- |
| **CloudFront (CDN)** | Global edge network sitting between users and origins | Serving S3/ALB apps with lower latency worldwide. |
| **Cache Hit Ratio** | `Cache Hits ÷ Total Requests` | Measuring how effectively edge caching offloads the origin. |
| **Cache Policy vs. Origin Request Policy** | Controls the **cache key** vs. what is **forwarded to origin** | Forwarding `Authorization` without fragmenting the cache. |
| **ACM Cert Region** | Custom-domain certificates **must** live in **`us-east-1`** | Required for CloudFront HTTPS on custom domains. |
| **Origin-Facing Prefix List** | `com.amazonaws.global.cloudfront.origin-facing` | Locking `ALB-SG` so users cannot bypass CloudFront. |
| **Cache Invalidation** | Force immediate edge eviction (`/*` or `/index.html`) | Publishing updated frontend builds before TTL expires. |

---

## Directory Structure

```text
CloudFront/
├── README.md
└── CloudFront.md
```
