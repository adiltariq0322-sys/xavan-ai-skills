# Cloud Computing / AWS — Production Skill (Adil / Xavan Solutions)

Use when: deploying or planning a client site/app on AWS, choosing AWS vs
Vercel/Hostinger, EC2/S3/Lambda/RDS/DynamoDB/ALB/Auto Scaling/CloudWatch/
Route 53/CloudFront work, cloud security or cost review, or DigiSkills
Cloud Computing revision. Source: DigiSkills Cloud Computing, DSTP3.0-Batch-04,
**99.81%, certificate received** (LMS-verified 2026-12-20), 126 topics, 12 weeks.
Pairs with Microsoft Azure Essentials Professional Certificate (Dec 2026) —
cloud concepts transfer; **AZ-900 is NOT held, never claim it. No "AWS expert"
claim beyond this course** — say "trained in AWS cloud fundamentals, certificate
with 99.81%" only.

## Evidence limit (honest, always)
Deep-listen done 2026-12-20: **Lec 1–105 transcript-verified** (YouTube
auto-captions, Hindi/Urdu mix, garbled in places; notes
`~/workspace/digiskills-deep/cloud-week-01..09.md`, progress.md).
**Lec 106–126 not found publicly — UNVERIFIED title-theme only** (Route 53/
CloudFront/security/cost/Well-Architected/final project). Never present
UNVERIFIED points as instructor wording. Verify production steps against
current AWS documentation — console screens, defaults and prices change.

## Hard rules (Adil, standing)
- **Free-only / cost first:** never start a billable AWS resource for Adil or a
  client without Adil's explicit yes and a written monthly estimate. Free Tier
  limits checked first; a billing alarm is set before anything runs.
- **Never attempt Adil's quiz/exam.** Explain, he answers himself.
- Teach in simple Roman Urdu/English, one step at a time, learn by building.
- Secrets never in code/chat: IAM keys, .pem key pairs, DB passwords live in
  Secure Vault / AWS Secrets Manager / environment, never in Git or screenshots.
- Client data and client AWS accounts stay the client's; never mix two clients
  in one account/VPC/bucket.
- No invented uptime, cost-saving or performance numbers in client copy.

## Course map (126 topics; Lec 1–105 transcript-verified)
- **W1 Foundations + EC2 (1–27):** IaaS/PaaS/SaaS, deployment models, regions/
  AZs/edge, Free Tier + account setup, shared responsibility, console tour,
  EC2 types/pricing (On-Demand/Reserved/Spot), security groups, key pairs,
  lifecycle, Linux launch + connect/configure, AMI.
- **W2 IAM, S3, EBS (28–54):** IAM users/groups/policies (JSON, effect/action/
  resource), roles + temporary credentials, best practices; S3 buckets/objects,
  storage classes, lifecycle + versioning, security/access, static hosting
  lab; EBS volume types.
- **W3 EFS, VPC, Lambda intro (55–74):** EBS attach/format/mount (same-AZ,
  lsblk, XFS, delete-on-termination); EFS (NFS 2049, throughput modes);
  VPC CIDR math (5 reserved IPs, /24=251 usable), public/private by route
  table, IGW vs NAT (outbound-only, per-AZ), longest-prefix routing, custom
  VPC + bastion labs, SG (stateful, allow-only) vs NACL (stateless, numbered
  allow/deny), peering (non-transitive) vs endpoints (gateway free S3/DynamoDB,
  interface/PrivateLink paid); Lambda (128MB–10GB, 15-min max, execution role).
- **W4 Serverless API + RDS (75–84):** Lambda lab (test events, sync/async,
  Deploy); API Gateway REST/HTTP/WebSocket, resources/methods/stages,
  throttling, API keys; **orders API GET/POST/DELETE, JSON in S3**; RDS engines,
  backups ≤35d vs snapshots indefinite, Multi-AZ failover 60–120s (standby no
  reads) vs read replicas, MySQL create (public No, Secrets Manager, /32 SG),
  CRUD from EC2, cleanup/cost warnings.
- **W5 DynamoDB + ELB (85–89):** partition/sort keys, hot-partition trap,
  Query vs Scan, RCU/WCU, consistency, On-Demand vs Provisioned, 400KB item;
  ALB L7 vs NLB L4 vs Gateway L3 vs Classic, target groups/health checks,
  listener priority, HTTP→HTTPS 301.
- **W6–7 ALB lab + Auto Scaling + HA (90–99):** ALB creation labs, ASG
  fundamentals/config labs, HA architecture across AZs, CloudWatch intro.
- **W8 CloudWatch (100–104):** alarms + notifications, monitoring setup labs,
  CloudWatch Logs.
- **W9 Lec 105 verified:** CloudTrail audit logging.
  **Lec 106–126 UNVERIFIED:** Route 53/CloudFront/security/cost/
  Well-Architected/final project themes — AWS docs first, never quote course.

## When AWS is the right choice (Xavan decision rule)
Default stays **Vercel** (static/Next.js marketing sites, xavansolutions.com,
EverShine) and **Hostinger** (mailboxes, simple PHP/WordPress, future school
VPS) — cheaper and simpler. Choose AWS only when one is true:
1. Client already lives on AWS or demands it in writing.
2. True serverless API needed (Lambda + API Gateway) with spiky traffic.
3. Managed MySQL HA (RDS Multi-AZ) or DynamoDB scale is a real requirement.
4. Files/media at scale (S3 + CloudFront) beyond Vercel/Hostinger limits.
5. Auto Scaling/ALB needed for proven traffic, not imagined traffic.
Always present the monthly estimate beside the Vercel/Hostinger alternative;
Adil approves spend before any resource is created. Lightsail is the first
AWS option to price for a simple client server (fixed monthly, easier billing).

## Production architecture checklist
- [ ] One-line goal, traffic estimate, monthly budget cap agreed with client
- [ ] Region chosen near users (client country), AZ spread for HA parts only
- [ ] VPC: CIDR planned, public subnet only for ALB/NAT, app+DB in private
- [ ] Compute picked deliberately: Lightsail / EC2 / Lambda — reason written
- [ ] Data: RDS MySQL (relational) vs DynamoDB (key-value scale) vs S3 (files)
- [ ] Static assets on S3 + CloudFront; HTTPS everywhere (ACM certificate)
- [ ] Route 53 DNS with TTL plan; domain ownership stays with client
- [ ] Backups: AMI/snapshot schedule, RDS automated backups, S3 versioning
- [ ] Rollback plan named before launch (previous AMI / snapshot / deploy)

## Security checklist (non-negotiable)
- [ ] Root account: MFA on, no access keys, never used for daily work
- [ ] IAM least-privilege: one user/role per person/service, no Administrator
      for apps; policies scoped to exact bucket/table/queue
- [ ] Security groups: only needed ports, SSH (22) never 0.0.0.0/0 — Adil's
      IP or Session Manager only; DB port never public
- [ ] Key pairs stored in Secure Vault, never emailed, never in Git
- [ ] S3 buckets private by default; public only for deliberate static hosting,
      Block Public Access reviewed bucket by bucket
- [ ] Secrets in Secrets Manager/SSM Parameter Store, rotated, not in env files
      committed to Git
- [ ] CloudTrail on; billing alarm + budget alert to adil@xavansolutions.com

## Cost guardrails
- Billing alarm at 50% / 80% / 100% of agreed cap before launch.
- Tag every resource (client, project, environment) — untagged = unknown cost.
- NAT Gateway, Elastic IPs left idle, old snapshots/AMIs and data transfer are
  the silent bill-makers; review monthly, delete with Adil's yes.
- Dev/staging resources stopped or scheduled off; nothing runs 24/7 by habit.
- Monthly cost report to client in plain words: what ran, what it cost, what
  can be cut. No surprise bills, ever.

## Monitoring & operations
- CloudWatch alarms: CPU, status check failed, ALB 5xx, RDS storage/connections.
- Log groups with retention set (never infinite), app errors visible in one place.
- Health check endpoint on every app; alarm goes to a human, not just a graph.
- Patch/update window agreed with client; AMI before every major change.

## School system note
Smart School Management System stays on current hosting until client money
exists (standing rule). Future migration path when paying schools arrive:
Hostinger VPS first (researched), AWS Lightsail/EC2 + RDS as the step after —
owner counts-only rule and parent-sees-only-own-child privacy must be
re-tested after any migration, before go-live.

## Teaching / revision mode
Roman Urdu, one concept, one small build: launch EC2 → S3 static site →
Lambda API → RDS connect → ALB + Auto Scaling → CloudWatch alarm. Each build
ends with cost check and resource cleanup. Quiz questions explained, never
answered for him.
