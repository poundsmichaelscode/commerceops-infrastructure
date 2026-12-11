# Safe teardown

No CommerceOps cloud resources have been confirmed provisioned as of this submission. These steps apply after deployment exists.

## Before destroying

Confirm the account, region, environment and state key. Stop writes or place the store in maintenance mode. Create and verify database/application backups, record any resources requiring retention, and obtain approval. The separately bootstrapped S3 backend must remain available while destroying the application stack.

## Review and destroy application stack

From repository root, after authenticating and confirming the correct Terraform configuration/backend:

```bash
terraform -chdir=terraform plan -destroy -out=destroy.tfplan
terraform -chdir=terraform show destroy.tfplan
# Execute only after reviewing every deletion and verifying backups:
terraform -chdir=terraform apply destroy.tfplan
```

This may delete application data if the volume is managed by the stack. Implement explicit retention/protection and documented release of that protection when necessary. RDS deletion protection/final snapshots and EBS retention must be handled intentionally; never disable protections just to bypass an error.

## Residual resource checks

Review EC2 instances, unattached EBS volumes, snapshots, allocated IPv4 addresses, load balancers, NAT gateways, RDS instances/snapshots, CloudWatch log groups, DNS/domain charges, S3 backup and state storage, and IAM resources created for the project. Only remove resources verified as project-owned and no longer required. Confirm AWS billing after usage data updates.

## State backend lifecycle

Keep the bootstrap state and backend separate. Archive required state securely and verify no workloads use the bucket before considering backend removal. A versioned bucket can retain old state versions, and removal of state is irreversible without backups. Follow an explicitly reviewed bootstrap teardown; do not force-delete a shared bucket or state used by other environments.
