# Cloud Infrastructure Setup

> Production-grade AWS infrastructure for high-traffic applications — ECS Fargate, Aurora PostgreSQL, CloudFront CDN, WAF, auto-scaling to >2 million concurrent users.

## About

End-to-end cloud infrastructure setup on AWS designed for applications that start lean and scale massively. Built with cost optimization as a core principle — idle costs under $165/month, auto-scales seamlessly to handle >2 million simultaneous users during peak events. Includes ECS Fargate with ARM64 Graviton processors (20% cheaper than x86), Aurora PostgreSQL Serverless v2 with RDS Proxy for connection pooling, ElastiCache Redis with TLS, CloudFront CDN with WAF protection (7 security rules including bot control and rate limiting), automated monitoring with 7 CloudWatch alarms, budget alerts, and zero-downtime rolling deployments with circuit breaker auto-rollback. Complete with infrastructure-as-code scripts, DevOps documentation, deploy automation, and production runbooks.

## Why this matters

{'intro': "Most startups either overpay for cloud infrastructure they don't need yet, or under-provision and crash during their first viral moment. This architecture solves both problems with auto-scaling that starts at $165/month and grows to handle millions.", 'points': ['Start at $165/month idle — ARM64 Graviton processors are 20% cheaper than Intel/AMD equivalents', 'Auto-scale to >2 million concurrent users with zero manual intervention — request-based, CPU, and memory scaling policies', '7-layer security: CloudFront CDN, WAF with bot control, rate limiting, TLS everywhere, private subnets, least-privilege IAM', 'Zero-downtime deployments with circuit breaker — bad deploys auto-rollback in 60 seconds']}

## Tech stack

- AWS
- ECS Fargate
- Aurora PostgreSQL
- ElastiCache Redis
- CloudFront
- WAF
- Docker
- ARM64/Graviton
- Bash
- Terraform

## Impact

Idle: $165/month → Peak: >2 million users. Zero-downtime deploys. 7-layer security.

## Status

completed

## Category

Backend + Infrastructure, DevOps + Cloud

---

**This project is part of the [BaoDev.studio](https://baodev.studio) portfolio** — senior engineers + AI agents shipping production systems fast.

- 🌐 Live site: [baodev.studio](https://baodev.studio)
- 💼 Start a project: [baodev.studio/intake.html](https://baodev.studio/intake.html)
- 📧 [hello@baodev.studio](mailto:hello@baodev.studio)
