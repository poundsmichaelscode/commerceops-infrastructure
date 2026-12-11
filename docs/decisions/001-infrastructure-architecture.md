# ADR 001 — Start with EC2 and Docker Compose

- Status: accepted as a design decision; implementation pending
- Date: 2026-12-11
- Author: Olayenikan Michael

## Context

The project needs affordable, reproducible AWS infrastructure that teaches cloud networking, Linux, infrastructure provisioning, configuration management, deployment and operations. A learning environment does not justify the expense or complexity of a fully distributed production platform.

## Decision

Use one Ubuntu EC2 instance for PrestaShop and MySQL with Docker Compose, encrypted EBS persistence, a dedicated VPC and controlled ingress. Prepare two private subnets for a later RDS migration. Use Terraform for cloud provisioning and Ansible for configuration. Use a separate encrypted, versioned S3 backend with native lockfiles. Prefer temporary AWS credentials and SSM administration.

## Alternatives

| Alternative | Reason deferred |
| --- | --- |
| RDS from the start | Higher recurring costs; less hands-on database container administration |
| ECS/Fargate | Requires a different persistence and orchestration design |
| EKS | Cluster overhead and complexity disproportionate to initial requirements |
| Multi-AZ EC2 with ALB | More cost and requires externalised application state |

## Consequences

Benefits: lower initial cost, fewer moving parts, straightforward troubleshooting, and demonstrable Linux and container skills. Drawbacks: one host and AZ are failure domains; the operator manages backups, patching and database recovery; scaling is limited. No real customer data until TLS, hardening and operational acceptance criteria are met.

## Revisit criteria

Move to private RDS and HTTPS after the first deployment passes validation. Revisit multi-host architecture if uptime, scaling or recovery requirements exceed the single-host design. Document measured recovery objectives and costs before making production availability claims.
