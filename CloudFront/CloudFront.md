# Amazon CloudFront (CDN) — Architecture, Caching & Security Guide

Practical documentation covering **Amazon CloudFront**—global content delivery, edge caching mechanics, Cache vs. Origin Request Policies, TLS/custom domains with ACM (`us-east-1`), locking down ALB origins with AWS-managed prefix lists, cache invalidation, and production troubleshooting.

---

## 1. What Is Amazon CloudFront?

**Amazon CloudFront** is AWS's global **Content Delivery Network (CDN)** service delivering static and dynamic content (HTML, CSS, JS, images, video, APIs) over HTTP/HTTPS from servers physically close to end users.

```text
User → Nearest CloudFront Edge Location → [Regional Edge Cache] → Origin (S3 / ALB / API Gateway / EC2)
```

### Core Building Blocks
- **Edge Location / Point of Presence (POP)**: Physical site close to viewers that terminates requests, caches objects, and serves responses.
- **Regional Edge Cache**: Larger intermediate cache sitting between Edge Locations and origins, retaining less-popular objects longer so origins see fewer requests.
- **Origin**: Source backend providing uncached content (e.g., S3 bucket, ALB, NLB, API Gateway, or custom HTTP server).
- **Distribution**: Complete CloudFront configuration (origins, cache behaviors, protocols, TLS certificate, WAF, logging), assigned a default domain such as `d123456abcdef.cloudfront.net`.

### Benefits Over Origin-Only Delivery
- Lower global latency and faster page loads
- Reduced traffic and compute load on the origin (ALB/EC2/S3)
- Edge caching, Gzip/Brotli compression, and HTTPS termination at the edge
- Built-in AWS Shield Standard DDoS protection and optional AWS WAF integration

---

## 2. Full Production Architecture

```mermaid
flowchart TD
    Users["Global Users"] --> R53["Route 53<br/>(Alias Record)"]
    R53 --> CF["Amazon CloudFront<br/>(Edge Cache + WAF + ACM us-east-1)"]
    CF -->|"Cache Hit"| Users
    CF -->|"Cache Miss · HTTPS 443<br/>Prefix List → ALB-SG"| ALB["Application Load Balancer<br/>(Public Subnets)"]
    ALB -->|"ALB-SG → EC2-SG"| EC2["Private EC2 / Auto Scaling Group"]
    EC2 -->|"TCP 3306 · EC2-SG → RDS-SG"| RDS[("Private RDS MySQL")]
```

| Layer | Responsibility |
| :--- | :--- |
| **Route 53** | DNS resolution & health-checked routing ([Route53 Module](../Route53/Route53.md)) |
| **CloudFront** | Global edge delivery, caching, HTTPS termination, WAF filtering |
| **ALB** | Regional traffic distribution across healthy AZs ([VPC Mini Project](../VPC/VPC_MiniProject.md)) |
| **Private EC2 / ASG** | Stateless application tier |
| **Private RDS** | Persistent relational database ([RDS Module](../RDS/RDS.md)) |

---

## 3. Caching Mechanics: Hits, Misses & Ratio

| Metric / Outcome | Flow | Result |
| :--- | :--- | :--- |
| **Cache Hit** | `User → Edge → Cached Object → User` | Fast response; origin untouched |
| **Cache Miss** | `User → Edge → Origin → Cache & Return` | Origin serves object; cached if eligible |
| **Cache Hit Ratio** | `Cache Hits ÷ Total Requests` | Example: 800 / 1000 = **80%** (higher reduces origin load) |

- **Good Cache Candidates**: CSS, JS, images, fonts, video, static HTML, safe public API responses.
- **Cache With Care**: Personalized dashboards, login/session pages, shopping carts, authenticated APIs.

---

## 4. Cache Policy vs. Origin Request Policy

Understanding this separation prevents subtle caching bugs and protects cache-hit ratios:

| Aspect | Cache Policy | Origin Request Policy |
| :--- | :--- | :--- |
| **Controls** | What identifies a cached object (**cache key**) | What headers/cookies/query strings are **forwarded to the origin** |
| **Includes** | Cache key fields, TTL (min/default/max), compression | Forwarded headers, cookies, query strings |
| **Core Question** | *"Is this the same cached object?"* | *"What extra context does the origin need?"* |

> **Why It Matters:** Forwarding an `Authorization` header via the **Origin Request Policy** keeps it *out* of the **Cache Policy** key when appropriate—avoiding a separate cached copy per user header that would destroy cache hit ratio.

### TTL (Time To Live)
| Setting | Meaning | Example |
| :--- | :--- | :--- |
| **Minimum TTL** | Minimum duration cached before revalidation *(keep `0` unless certain)* | `0s` |
| **Default TTL** | Used when origin sends no `Cache-Control` / `Expires` header | `86400s` (24 hr) |
| **Maximum TTL** | Maximum duration an object may remain cached | `31536000s` (~1 yr) |

> **TTL Pitfall:** Setting **Minimum TTL > 0** allows CloudFront to cache responses even if the origin sends `Cache-Control: no-cache`, `no-store`, or `private`.

### Cache Behaviors (Per-Path Rules)
| Path Pattern | Origin | Caching Strategy |
| :--- | :--- | :--- |
| `/images/*`, `/static/*` | S3 or ALB | Aggressive caching, long TTL, minimal cache key |
| `/api/*` | Application ALB | Careful Origin Request Policy / caching disabled for user-specific routes |
| `*` *(default)* | Primary Origin | Catch-all fallback behavior |

---

## 5. Protocols, Methods, Compression & Custom Domains

| Setting | Options | Recommended Production Choice |
| :--- | :--- | :--- |
| **Viewer Protocol Policy** | HTTP & HTTPS / Redirect HTTP to HTTPS / HTTPS Only | **Redirect HTTP to HTTPS** |
| **Origin Protocol Policy** | HTTP Only / HTTPS Only / Match Viewer | **HTTPS Only** (end-to-end TLS) |
| **Allowed HTTP Methods** | `GET, HEAD` / `+ OPTIONS` / all CRUD verbs | `GET, HEAD` for static; full set for APIs |
| **Compression** | Gzip / Brotli | **Enabled** (reduces payload size & latency) |

### Custom Domains & ACM Certificate Requirement
> **Critical Rule:** Any **AWS Certificate Manager (ACM)** certificate attached to CloudFront **must be requested or imported in `us-east-1` (N. Virginia)**—even if your ALB, EC2, or S3 resources run in another Region (such as `ap-south-1`).

- For subdomains (e.g., `app.myapp.com`), point Route 53 to the distribution domain.
- For zone apex domains (`myapp.com`), use a **Route 53 Alias record**.

---

## 6. Securing the ALB Origin (Preventing CloudFront Bypass)

If an ALB's Security Group still permits `0.0.0.0/0`, clients can bypass CloudFront and WAF entirely. Lock `ALB-SG` down using the **AWS-managed CloudFront origin-facing prefix list** (IP ranges auto-maintained by AWS):

```text
IPv4 Prefix List: com.amazonaws.global.cloudfront.origin-facing
IPv6 Prefix List: com.amazonaws.global.ipv6.cloudfront.origin-facing
```

### Layered Security Group Chain
```text
CloudFront → ALB-SG : Allow HTTPS (443) from CloudFront origin-facing prefix list
ALB        → EC2-SG : Allow application port from ALB-SG only
EC2        → RDS-SG : Allow TCP 3306 from EC2-SG only
```

*(For S3 origins, keep the bucket completely private and use **Origin Access Control (OAC)**.)*

---

## 7. Console Setup Walkthrough

1. Open **AWS Console → CloudFront → Create distribution**.
2. Select your **Origin** (e.g., ALB DNS name or S3 bucket with OAC) and optional Origin Path.
3. Set **Origin protocol** to **HTTPS Only** (for ALBs with valid TLS listeners).
4. Configure **Default cache behavior**:
   - **Viewer Protocol Policy**: `Redirect HTTP to HTTPS`
   - **Allowed HTTP Methods**: based on static vs. API workload
   - **Cache Policy** & **Origin Request Policy** (AWS-managed or custom)
   - **Compression**: enable Gzip/Brotli
5. *(Optional)* Attach **AWS WAF**, set **Price Class**, **Default Root Object** (`index.html`), **Logging**, and custom domain + **`us-east-1` ACM certificate**.
6. Click **Create distribution** and wait until status reaches **Deployed**.
7. Test with the distribution domain (`https://d123456abcdef.cloudfront.net`) and inspect cache headers:
   ```bash
   curl -I https://d123456abcdef.cloudfront.net/
   ```
   Look for response headers such as `X-Cache` (`Miss from cloudfront` → `Hit from cloudfront`) and `Age`.

---

## 8. Cache Invalidation

When deploying updated content before TTL expires, create an **invalidation** to purge cached objects across edge locations immediately:

```bash
# Invalidate a specific file
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/index.html"

# Invalidate everything (use sparingly)
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/*"
```

> **Invalidation vs. TTL:** TTL lets cached content expire naturally over time; invalidation forces immediate eviction regardless of remaining TTL.

---

## 9. Dynamic & Personalized Content Risk

Never blindly cache user-specific responses (e.g., `/api/user/profile`). If User A and User B share the same cache key without distinguishing cookies or authorization context, **User B could receive User A's cached data**—a critical security leak.

---

## 10. Troubleshooting Common CloudFront Errors

| Error | Likely Causes |
| :--- | :--- |
| **`403 Forbidden`** | ALB/origin SG blocking CloudFront, WAF rule, S3 OAC misconfiguration, or origin auth rejection |
| **`502 Bad Gateway`** | TLS handshake mismatch between CloudFront and origin, unreachable origin, or invalid origin cert |
| **`504 Gateway Timeout`** | Origin overloaded, stalled app response, or network path timeout |

### Quick Verification Checklist
- Distribution status is **Deployed** and points to the correct origin.
- Origin protocol (`HTTP`/`HTTPS`) matches the ALB listener; certificate is valid.
- Target Group targets are **Healthy** and web server is running on EC2.
- `ALB-SG` allows inbound `443` from CloudFront's origin-facing prefix list; `EC2-SG` allows traffic from `ALB-SG`.
- No WAF rule is unexpectedly blocking legitimate requests.

---

## 11. CloudFront vs. Related AWS Services

| Service | Scope & Primary Role |
| :--- | :--- |
| **CloudFront** | **Global** CDN / edge caching & viewer-facing entry point |
| **ALB / NLB** | **Regional** load balancer distributing traffic to targets (often an origin behind CloudFront) |
| **NAT Gateway** | **Outbound** internet access for private subnets (unrelated direction to CloudFront) |
| **Amazon S3** | **Object storage** holding files (frequently paired as `User → CloudFront → S3`) |

---

## Quick Recap Table

| Concept | Summary | Practical DevOps Example |
| :--- | :--- | :--- |
| **CloudFront** | Global CDN caching near viewers | `User → CloudFront → ALB / S3` |
| **Edge Location / POP** | Closest edge serving cached content | Faster global load times |
| **Cache Policy vs. Origin Request Policy** | Cache key vs. forwarded origin data | Keep auth tokens out of cache key when appropriate |
| **TTL** | Cache freshness window (`Min`/`Default`/`Max`) | Keep `Min TTL = 0` unless overriding origin headers intentionally |
| **ACM in `us-east-1`** | Mandatory cert Region for CloudFront | Common deployment gotcha |
| **Origin-Facing Prefix List** | Locks `ALB-SG` to CloudFront IPs only | Prevents direct origin bypass |
| **Invalidation** | Immediate edge cache purge | `aws cloudfront create-invalidation` after frontend deploy |
