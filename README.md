# Scalable Web Application on AWS (ALB + Auto Scaling)

Graduation project for the AWS Solutions Architect – Associate course.

The goal was to run an event ticketing site (I called it **TicketDrop**) on EC2, where users browse events and buy tickets. It had to survive an AZ going down, scale on its own during ticket-release spikes, and not leave anything exposed to the internet that shouldn't be.

## Architecture

![Architecture diagram](images/image.png)


### How a request flows

1. The user opens `app.example.com`. Route 53 has an **alias A record** pointing at the ALB.
2. The request goes through **AWS WAF**, which is attached to the ALB. Bad requests (SQL injection, known bad IPs, too many requests from one IP) are blocked there.
3. The **ALB** sits in the public subnets of both AZs. It terminates HTTPS and forwards to the target group on port 8080.
4. The target group holds the **EC2 instances** in the private app subnets. They are launched by the **Auto Scaling group**, so there is always at least one per AZ.
5. The app reads and writes data in **RDS MySQL (Multi-AZ)**, which sits in the private DB subnets. The standby in AZ b is kept in sync and takes over automatically if the primary fails.
6. CSS, JS and images are not served by EC2 at all. They live in a private S3 bucket and are served by **CloudFront** (S3 is only reachable through CloudFront, using Origin Access Control).
7. Instances reach the internet (OS updates, AWS APIs) through a **NAT Gateway in their own AZ**. Nothing can reach them from outside.

## AWS services used

| Service | What it does here |
|---|---|
| **VPC** | 1 VPC, 2 AZs, 6 subnets (public / private app / private DB), IGW, 2 NAT Gateways, route tables, Security Groups, NACLs |
| **EC2 + Auto Scaling** | Launch template (Amazon Linux 2023, IMDSv2 only, encrypted gp3), ASG min 2 / max 6 across both private app subnets |
| **Application Load Balancer** | HTTP → HTTPS redirect, HTTPS listener with ACM certificate, path-based listener rules, health checks on `/health` |
| **AWS WAF** | AWS managed rule groups + rate limiting, attached to the ALB |
| **CloudFront** | Caches static assets from S3 at edge locations |
| **S3** | Private bucket for static assets |
| **RDS MySQL Multi-AZ** | Primary in AZ a, synchronous standby in AZ b, automated backups (7 days), encryption at rest |
| **Route 53** | Alias record to the ALB + health check on `/health` |
| **ACM** | Free TLS certificate for the ALB, DNS validated |
| **Secrets Manager** | Holds the DB password (RDS-managed, auto rotated). The app reads it at runtime, it's never hard-coded |
| **Systems Manager** | Session Manager for shell access to instances. No SSH, no key pairs, no bastion host |
| **CloudWatch + SNS** | Dashboard, alarms, logs. Alarms send an email through an SNS topic |

## Network design

| Subnet | AZ a | AZ b | Route to internet |
|---|---|---|---|
| Public | 10.20.0.0/24 | 10.20.1.0/24 | Internet Gateway |
| Private app | 10.20.10.0/24 | 10.20.11.0/24 | NAT Gateway in the same AZ |
| Private DB | 10.20.20.0/24 | 10.20.21.0/24 | None |

I left gaps between the ranges (0-1, 10-11, 20-21) so a third AZ can be added later without renumbering anything.

Each private app subnet has its **own route table pointing to the NAT in its own AZ**. With a single NAT, losing AZ a would also cut internet access for the instances in AZ b, which defeats the point of going multi-AZ. For a cheap test run, one NAT is fine.

The DB subnets have no route to the internet at all. RDS doesn't need one.

## Security

**Security groups** are chained, so each layer only accepts traffic from the one in front of it:

| Security group | Inbound | From |
|---|---|---|
| `alb-sg` | 80, 443 | 0.0.0.0/0 |
| `app-sg` | 8080 | `alb-sg` only |
| `db-sg` | 3306 | `app-sg` only |

There is no port 22 open anywhere.

**NACLs** are a second, coarser layer per subnet tier. Since NACLs are stateless, return traffic on ephemeral ports (1024-65535) has to be allowed explicitly. Forgetting that is the classic mistake that breaks everything.

| NACL | Allows in |
|---|---|
| Public | 80, 443 from anywhere, ephemeral ports, all traffic from inside the VPC (for the NAT) |
| Private app | 8080 from the public subnets only, ephemeral ports |
| Private DB | 3306 from the app subnets only, traffic between the two DB subnets |

**WAF rules** on the ALB:

| Priority | Rule | Why |
|---|---|---|
| 1 | Rate limit, 1000 requests / 5 min per IP | Basic flood / brute force protection |
| 10 | `AWSManagedRulesAmazonIpReputationList` | Known malicious IPs, bots |
| 20 | `AWSManagedRulesCommonRuleSet` | Core OWASP Top 10 coverage (XSS, LFI, bad user agents…) |
| 30 | `AWSManagedRulesKnownBadInputsRuleSet` | Log4j style exploits, bad paths |
| 40 | `AWSManagedRulesSQLiRuleSet` | SQL injection |



## Load balancer

**Target group health check**

| Setting | Value |
|---|---|
| Path | `/health` |
| Port | 8080 |
| Interval / timeout | 15s / 5s |
| Healthy / unhealthy threshold | 2 / 3 |
| Deregistration delay | 30s (default 300s makes scale-in feel very slow) |

`/health` only checks that the app process is up. It **does not query the database**. If it did, a short RDS failover would make every instance fail its health check at the same time. The ASG would then terminate all of them, which is much worse than a 60 second DB blip. There is a separate `/health/deep` endpoint that does check the DB, for manual checks.

**Listener rules**

| Listener | Rule | Action |
|---|---|---|
| :80 | default | Redirect to HTTPS (301) |
| :443 | `/internal/*` | Fixed response 404 (never exposed publicly) |
| :443 | `/static/*` | Redirect (302) to the CloudFront domain |
| :443 | `/api/*` | Forward to target group (its own rule so it can move to a separate service later) |
| :443 | default | Forward to target group |

## Auto Scaling

| Setting | Value |
|---|---|
| Min / desired / max | 2 / 2 / 6 |
| Subnets | Both private app subnets |
| Health check type | **ELB** (not EC2), so instances that are running but broken get replaced |
| Health check grace period | 180s |
| Instance refresh | Rolling, min healthy 50% |

Two scaling policies:

1. **Target tracking**: keep average CPU at **50%**. This is the main policy and handles both scaling out and scaling in.
2. **Step scaling** on `RequestCountPerTarget` (CloudWatch alarm at 1000 req/min per instance):
   - 1000 to 2000 → add 1 instance
   - over 2000 → add 2 instances

   This catches ticket-release spikes, where lots of light requests hit at once and CPU doesn't climb much but the instances are still busy. Scaling in is left to the target tracking policy.

The launch template has detailed monitoring enabled (1-minute metrics), so scaling reacts in a couple of minutes instead of 5+.

## Database

RDS MySQL 8.0, db.t3.micro, Multi-AZ, 20 GB gp3 (autoscaling to 50 GB), encrypted, not publicly accessible. The password is managed and rotated by Secrets Manager. Automated backups are kept for 7 days.

## Monitoring and alerts

A CloudWatch dashboard tracks requests, 5xx errors, latency, instance count, target health, RDS CPU and WAF blocks. The CloudWatch agent adds memory, disk and app logs.

Alarms send an email through SNS when:
- a target is unhealthy for 3 min
- p90 latency is over 1s for 10 min
- the ASG is stuck at max for 10 min
- RDS CPU is over 80% or free storage drops below 2 GB

