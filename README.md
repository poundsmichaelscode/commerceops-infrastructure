# CommerceOps Infrastructure

**Automated AWS infrastructure for a containerised PrestaShop e-commerce platform.**

![Status](https://img.shields.io/badge/status-design%20%26%20foundation-blue)
![Infrastructure](https://img.shields.io/badge/IaC-Terraform-844FBA)
![Configuration](https://img.shields.io/badge/configuration-Ansible-EE0000)
![Cloud](https://img.shields.io/badge/cloud-AWS-FF9900)
![Containers](https://img.shields.io/badge/runtime-Docker-2496ED)

CommerceOps is a production-minded DevOps portfolio project by **Olayenikan Michael**. It addresses the challenge of deploying an e-commerce application consistently, securely and repeatably without manual server configuration. The project separates cloud provisioning, server configuration, application deployment and operational monitoring into independently maintainable layers.

> **Submission status — 11 December 2026:** Architecture, repository foundation, Python dependency management and local tool validation are complete. AWS authentication is pending (`NoCredentials`). Terraform resources, Ansible deployment roles, application containers, CI/CD and cloud monitoring have not yet been implemented or deployed. The diagrams describe the target architecture, not running infrastructure.

## Objectives

- Provision repeatable AWS infrastructure with Terraform and encrypted, locked remote state.
- Configure Linux servers and deploy the application using idempotent Ansible roles.
- Run PrestaShop and MySQL with Docker Compose, persistent storage and isolated database networking.
- Protect credentials, administrative access and application data.
- Validate changes in GitHub Actions before controlled deployments.
- Monitor, troubleshoot, back up, recover and safely decommission the environment.

## Architecture

### Version 1 — Cost-conscious development environment

![Proposed AWS architecture with Terraform, Ansible, EC2, Docker, PrestaShop and MySQL](docs/architecture/v1.svg)

The initial architecture uses a dedicated VPC, one public subnet for EC2 and two private subnets reserved for an RDS upgrade. The EC2 server runs PrestaShop and MySQL using Docker Compose. Only the web service is published; the database listens on an internal container network. Application files and database data live on a separately mounted encrypted EBS volume. An IAM instance role supports Systems Manager and CloudWatch without static server credentials.

### Version 2 — Managed database and HTTPS

![Proposed advanced architecture with HTTPS and private RDS](docs/architecture/v2.svg)

The advanced design moves the database to private Amazon RDS, introduces a domain and TLS-enabled reverse proxy, and restricts database access to the application security group. A Multi-AZ DB instance is optional. Both versions still have a single application server; full application high availability is a future enhancement.

See the [architecture specification](docs/architecture/overview.md) and [architecture decision record](docs/decisions/001-infrastructure-architecture.md) for topology, security boundaries and trade-offs.

## Technology stack

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Cloud | AWS VPC, EC2, IAM, EBS, S3 | Networking, compute, access and storage |
| Infrastructure as Code | Terraform | Provisioning, lifecycle, inputs and outputs |
| Configuration | Ansible Core, Vault, Jinja2 | Server configuration and secrets handling |
| Application | PrestaShop, MySQL, Docker Compose | Storefront, database and runtime |
| Automation | Git, GitHub Actions | Version control, validation and gated deployment |
| Operations | CloudWatch, Systems Manager | Metrics, logs and secure administration |
| Quality | Ansible Lint, YAML Lint, security scanners | Configuration checks and security validation |

## Implementation status

| Phase | Milestone | Status |
| --- | --- | --- |
| 01 | Architecture, Git foundation, local development setup | Local setup verified; AWS login pending |
| 02 | Terraform providers, variables and data sources | Planned |
| 03 | S3 remote state and locking | Planned |
| 04 | VPC, subnets, routes and security boundaries | Planned |
| 05 | EC2, IAM, EBS and infrastructure outputs | Planned |
| 06 | Ansible inventory, roles, Vault and connectivity | Planned |
| 07 | Docker, Compose, storage and networking | Planned |
| 08 | PrestaShop and MySQL deployment | Planned |
| 09 | CI/CD, scanning and deployment approvals | Planned |
| 10 | Monitoring, backups and recovery | Planned |
| 11 | Private RDS and HTTPS | Planned |
| 12 | Integration testing, evidence and teardown | Planned |

### Verified local milestones

- Git repository initialised; clean feature branch `feat/terraform-foundation` at the last validation.
- Python 3.13.13 virtual environment and 36 pinned development dependencies; `pip check` reported no broken requirements.
- Ansible Core 2.22.1 installed; local module execution returned `SUCCESS` / `pong`.
- Terraform 1.15.5, AWS CLI 2.38.5 and Docker Compose 5.6.1 reported installed.
- Docker Engine responded with server version 29.3.1.
- Git ignore rules verified for state, local credentials and environment files.

Foundation commits: `59c49ab`, `36e7553`, `7777ec5`. These are local commit references reported by the author. No live AWS endpoint, deployment logs or application screenshots are available yet.

## Repository layout

Current directories and documentation, with planned implementation files added incrementally:

```text
commerceops-infrastructure/
├── README.md
├── .editorconfig
├── .gitignore
├── requirements-dev.txt
├── .github/workflows/          # Planned CI/CD
├── terraform/
│   ├── bootstrap/             # Planned S3 backend bootstrap
│   └── environments/
│       ├── dev/
│       └── prod/
├── ansible/
│   ├── inventory/
│   ├── group_vars/
│   ├── host_vars/
│   ├── playbooks/
│   └── roles/                 # Common, storage, Docker, database,
│                              # environment, PrestaShop, health, monitoring
├── docker/                    # Planned Compose files and env example
├── docs/
│   ├── architecture/          # Diagrams and design specification
│   ├── decisions/             # Architecture decision records
│   ├── screenshots/           # Future redacted deployment evidence
│   ├── deployment.md
│   ├── security.md
│   ├── troubleshooting.md
│   ├── backup-recovery.md
│   ├── cost-management.md
│   ├── validation.md
│   └── cleanup.md
├── scripts/                   # Planned inventory, validation and backup helpers
└── tests/                     # Planned infrastructure, integration and security tests
```

## Getting started — available now

Clone your repository using its actual GitHub URL, then enter the project directory. Requirements: Git, Terraform, AWS CLI v2, Python 3.13 and Docker with Compose.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pip check

terraform version
aws --version
ansible --version
ansible localhost -i localhost, -c local \
  -e "ansible_python_interpreter=$VIRTUAL_ENV/bin/python" \
  -m ansible.builtin.ping
docker info --format '{{.ServerVersion}}'
docker compose version
```

Configure a named AWS profile using an authorised non-root IAM identity. Use the authentication method appropriate for your account; see the [deployment guide](docs/deployment.md). No AWS resources are required to run the local checks.

## Target deployment workflow

```mermaid
flowchart LR
    A[Git feature branch] --> B[CI validation and security scan]
    B --> C[Reviewed Terraform plan]
    C --> D[Approved Terraform apply]
    D --> E[Outputs to Ansible inventory]
    E --> F[Idempotent server configuration]
    F --> G[Docker Compose deployment]
    G --> H[Smoke tests and monitoring]
    H --> I[Backup and operational review]
```

This workflow is a design target. Deployment commands will become executable as their corresponding Terraform and Ansible files are implemented. See [deployment instructions](docs/deployment.md) for the planned sequence and release gates.

## Security and operational design

- No public MySQL port or database root account for the application.
- Restricted SSH during initial deployment; Systems Manager preferred for ongoing administration.
- IMDSv2, scoped IAM roles, encrypted EBS and protected S3 state.
- Vault-encrypted secrets; restricted runtime secret files; no plaintext credentials in Git or logs.
- Verified database TLS planned; HTTPS required before handling real customer data.
- Health checks, bounded log retention, disk monitoring and tested database/application backups.
- GitHub OIDC and environment approval for deployment; no standing AWS access keys in CI.

See [security controls](docs/security.md), [backup and recovery](docs/backup-recovery.md), and [troubleshooting](docs/troubleshooting.md).

## Cost strategy

The initial design targets approximately **USD 39–44/month** for a continuously running `t3.medium` instance, 40 GB total gp3 storage, public IPv4, modest logging, state storage and backup usage in `us-east-1`. This is a planning estimate, not a live quote or a bill. No NAT Gateway, ALB or RDS is required for Version 1. Stop or remove unused resources, retain only required backups, and set a budget alert before applying infrastructure. See [cost management](docs/cost-management.md) and [cleanup](docs/cleanup.md).

## Documentation and acceptance criteria

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture/overview.md) | Network, components, deployment flow and trade-offs |
| [ADR 001](docs/decisions/001-infrastructure-architecture.md) | Why EC2 and Docker Compose were selected |
| [Deployment](docs/deployment.md) | Current setup and future deployment runbook |
| [Security](docs/security.md) | Threats, controls and verification |
| [Validation](docs/validation.md) | Tests and evidence required for acceptance |
| [Troubleshooting](docs/troubleshooting.md) | Failure diagnosis |
| [Backup and recovery](docs/backup-recovery.md) | Persistence, restore and recovery testing |
| [Cost management](docs/cost-management.md) | Assumptions and cost controls |
| [Cleanup](docs/cleanup.md) | Safe teardown and residual charges |

Completion requires a successful infrastructure apply, idempotent Ansible deployment, a functional storefront, confirmed database isolation, persistence testing, passing CI, operational metrics and documented cleanup. Screenshots will be added only after real deployment and redaction.

## Author

**Olayenikan Michael** — Software Engineer | Backend Engineering | DevOps & Cloud

[GitHub](https://github.com/poundsmichaelscode) · [LinkedIn](https://www.linkedin.com/in/olayenikan-michael/)

Built as a hands-on engineering and learning project, with security, reproducibility and honest deployment evidence as first-class requirements.
