# Validation and evidence matrix

## Verified results from local terminal output — 2026-12-11

| Test | Observed result |
| --- | --- |
| Git foundation | `7777ec5` on `feat/terraform-foundation`; clean working tree |
| Python | 3.13.13 inside `.venv` |
| Dependency consistency | `No broken requirements found.` |
| Ansible Core | 2.22.1 |
| Ansible localhost | `SUCCESS`, `changed: false`, `ping: pong` |
| Docker daemon | Server 29.3.1 |
| Terraform CLI | 1.15.5 installed |
| AWS identity and VPC list | Failed: `NoCredentials` |
| Cloud provisioning / store deployment | Not performed |

The Ansible local test reported DSA deprecation and automatic Python interpreter discovery warnings; neither caused test failure. Explicitly selecting the virtual environment interpreter is recommended for repeatable local tests. No evidence of live cloud resources is available.

## Future acceptance tests

| Gate | Verification | Expected result |
| --- | --- | --- |
| Infrastructure syntax | `terraform fmt -check -recursive`, `terraform validate` | Pass |
| Provisioning | Reviewed plan and apply; follow-up plan | Expected resources only; no unexpected changes |
| State | Verify bucket protection and lockfile support | Encrypted, versioned, non-public and restricted |
| Network | Inspect subnets, routes and SGs | No public database access |
| Ansible | Syntax check; two playbook runs | Success; no unnecessary changes on second run |
| Docker | `docker compose ps` on EC2 | Services running and healthy |
| Application | `curl -fsS --max-time 15 "$APP_URL"` | Successful expected store response |
| Database | Authenticated app query and health check | Connection succeeds; TLS verified as designed |
| External isolation | From trusted external test machine, `nc -vz -w 5 "$APP_HOST" 3306` | Connection fails; confirm network configuration too |
| Persistence | Create fictional product; restart/recreate containers without deleting volumes | Product and application files remain |
| Monitoring | Inspect CloudWatch logs, disk/CPU/memory metrics and alarm state | Data arrives and alarms tested |
| Recovery | Restore backup in isolated environment | Expected fictional product and files recovered |
| Reproducibility | Redeploy using clean approved environment | Equivalent infrastructure and healthy app |
| CI | PR validation and review | Checks pass; deployment requires approval |
| Teardown | Reviewed destroy and residual-resource inventory | Unneeded resources removed |

All commands depending on deployed files or resources are future examples. Do not run destructive persistence tests against a live commercial environment. Capture screenshot evidence only after the corresponding test actually passes. Record date, environment, test command, result and any limitation; do not include secrets.
