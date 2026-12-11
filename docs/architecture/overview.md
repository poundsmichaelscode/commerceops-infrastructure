# Architecture specification

Status: proposed / not provisioned. Region: `us-east-1`; environment: `dev`. The topology is an initial design subject to verification during implementation.

## Context and scope

CommerceOps automates infrastructure and deployment for a PrestaShop store. Version 1 prioritises affordability and operational learning. Version 2 separates database administration from the application and adds HTTPS. Neither is a fully highly available application deployment.

## Version 1 — Single-server topology

![Version 1 architecture](v1.svg)

| Component | Proposed configuration | Purpose |
| --- | --- | --- |
| VPC | `10.20.0.0/16` | Dedicated network |
| Public subnet A | `10.20.1.0/24` | EC2 with public IPv4 |
| Private subnet A | `10.20.11.0/24` | Future RDS subnet |
| Private subnet B | `10.20.12.0/24` | Future RDS subnet in another AZ |
| Internet gateway | One | Public subnet internet route |
| Public route table | Local + `0.0.0.0/0` to IGW | Public connectivity |
| Private route table | Local only | No direct internet route |
| EC2 | Ubuntu 24.04 LTS, x86_64, t3.medium | Docker host, 2 vCPU / 4 GiB RAM |
| EBS | 20 GB root + 20 GB data, gp3, encrypted | OS and durable store data |
| IAM | Scoped instance role/profile | SSM and monitoring access |
| S3 | Separate state bucket, versioning, encryption, locking | Terraform state |
| CloudWatch | Metrics, bounded logs, alarms | Operational visibility |

AZ identifiers will be discovered from the target account. S3 and CloudWatch are regional services, not resources inside the VPC. No NAT Gateway is required in the initial design: public EC2 can reach required internet endpoints through the IGW; private subnets remain unused.

### Network and application data flow

1. The public IPv4 and internet gateway provide a route to EC2; the security group allows only explicitly enabled web ingress (HTTP for demo, HTTPS once configured).
2. Ansible configures Linux and mounts the EBS data volume at `/srv/commerceops` using a verified filesystem UUID. Never format a non-empty volume.
3. Compose publishes the PrestaShop HTTP endpoint and joins it to an application network and an internal database network. MySQL joins only the database network and has no published port.
4. The application resolves the database using its service name. A dedicated, scoped database account and verified TLS are planned; network isolation alone does not encrypt traffic.
5. The application and database use separate persistent paths under the data mount. A mount check must prevent deployment if the volume is missing. Health checks verify MySQL readiness and the store endpoint.
6. CloudWatch receives selected logs and metrics; sensitive headers, tokens and customer data must be excluded. EC2 uses its instance role rather than access keys.

### Trust boundaries

| Source | Destination | Allowed |
| --- | --- | --- |
| Internet | Application | TCP 80 during demo; TCP 443 after TLS is enabled |
| Trusted operator IP | EC2 | TCP 22 only if SSH is needed; `/32` allowlist |
| Application | MySQL container | TCP 3306 on internal network, authenticated |
| Internet | MySQL | Denied; no host port mapping |
| EC2 | AWS APIs and updates | Required outbound HTTPS and supporting DNS; refine egress after testing |
| Operator / CI | AWS control plane | Scoped short-lived credentials |

SSM is preferred for administration, after connectivity and IAM permissions are validated. The public demo must use fictional data. A public IP may change after a stop/start unless a stable address or DNS strategy is implemented.

## Version 2 — RDS and HTTPS

![Version 2 architecture](v2.svg)

Retain the application EC2 host and move MySQL into a private RDS DB subnet group spanning two AZs. Use `publicly_accessible = false` and a separate database security group accepting TCP 3306 only from the application security group. Configure certificate verification for DB connections using the applicable RDS CA bundle and test it. Obtain a valid TLS certificate for a domain using a reverse proxy/ACME flow; redirect HTTP to HTTPS after issuance and validate renewal. An optional Multi-AZ DB instance adds a standby. A two-subnet group alone does not make the database Multi-AZ.

| Concern | Docker MySQL | Private RDS |
| --- | --- | --- |
| Cost | Lower | Additional instance, storage and backup charges |
| Maintenance | Operator manages OS/container/database | AWS manages underlying platform and selected maintenance |
| Persistence | EBS filesystem and logical backups | Managed storage, snapshots and automated backups |
| Network | Container isolation | Private subnet + security-group rules |
| Availability | Shared EC2 failure domain | Optional Multi-AZ database failover |
| Migration | N/A | Tested export/import, cutover and rollback |

## Terraform to Ansible contract

Terraform owns AWS resources and outputs non-secret instance ID, public address, region, SSH username and storage identifiers. Ansible generates an inventory from those outputs or uses AWS dynamic inventory. Ansible owns operating-system configuration and deployment. No database password is passed via Terraform outputs. Docker Compose manages service lifecycles; the host mount remains the durable storage boundary.

Terraform remote state will use a separately bootstrapped S3 bucket, environment-specific keys, encryption, versioning, restricted IAM access and native `use_lockfile = true`. Bootstrap state must also be protected; never commit it.

## Reliability limitations and future improvements

A single EC2 instance, single-AZ EBS data volume and local reverse proxy are failure domains. Health checks detect problems but are not automatic multi-host failover. Future work may add an ALB, private application instances across AZs, Auto Scaling, externalised/shared application state, a CDN and Multi-AZ RDS. Such an upgrade requires application-specific session, cache and file persistence design, rather than merely adding replicas.

## References

- [Amazon VPC user guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)
- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [PrestaShop official Docker repository](https://github.com/PrestaShop/docker)
