# ADR 001: Initial Infrastructure Architecture

## Status

Accepted

## Context

The project requires a secure, reproducible and
cost-conscious AWS environment for an e-commerce
application.

## Decision

Use a single EC2 instance with Docker Compose to run
PrestaShop and MySQL during the initial implementation.

Provision private subnets for a future RDS migration.

Use encrypted EBS storage, restrictive security groups,
IAM instance roles and Terraform remote state.

## Alternatives Considered

- Amazon RDS from the beginning
- Amazon ECS
- Amazon EKS
- Multi-AZ EC2 architecture

## Consequences

Benefits:

- Lower infrastructure cost
- Easier troubleshooting
- Reduced initial complexity
- Practical Linux and container experience

Limitations:

- Single point of failure
- Self-managed database backups
- Limited horizontal scalability
- Shared application and database resources

## Future Improvements

- Private Amazon RDS database
- HTTPS and domain configuration
- Application Load Balancer
- Auto Scaling
- Multi-AZ deployment
