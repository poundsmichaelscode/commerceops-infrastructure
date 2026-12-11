# Troubleshooting guide

Start with the failing layer. Do not change infrastructure or delete data until the failure is understood. Commands requiring deployed resources are intended for later phases.

| Symptom | Likely cause | Diagnostic or action |
| --- | --- | --- |
| AWS `NoCredentials` (current blocker) | No active profile/session | `aws configure list-profiles`; sign in with appropriate profile; STS test |
| AWS `AccessDenied` | Identity lacks action permissions | Confirm account/role and ask administrator for scoped permissions |
| Terraform provider login fails | Credential provider mismatch | Test CLI profile; use separate credential-process profile if needed |
| Terraform lock held | Concurrent operation or stale lock | Identify active owner; never force-unlock a running operation |
| EC2 SSH timeout | Wrong public IP, route, SG or key | Verify IP, public route and trusted IP rule; use SSM if configured |
| Ansible interpreter warning | Autodiscovery selects other Python | Explicitly set local venv interpreter; remote interpreter separately |
| Docker unavailable | Daemon not running or access denied | `docker info`; start Docker Desktop locally or inspect service on EC2 |
| Compose DB unhealthy | Credentials, startup, volume, memory or image compatibility | `docker compose ps`; review bounded, redacted service logs |
| PrestaShop redirect loop | Domain/proxy or TLS configuration mismatch | Check configured shop URL and forwarded scheme; verify chosen image settings |
| Store HTTP 500 | Application or database failure | Inspect app health/logs, DB availability and free storage |
| Disk full | Data/log growth | `df -h`; `df -i`; verify log retention and storage; never delete volumes blindly |
| Missing EBS mount | Device/UUID mismatch or failed mount | `lsblk -f`; `findmnt /srv/commerceops`; stop deployment until corrected |
| CloudWatch no data | Agent configuration, IAM or egress | Review agent/service logs, role and HTTPS connectivity |

## Safe diagnosis on future EC2 host

```bash
sudo systemctl status docker --no-pager
lsblk -f
findmnt /srv/commerceops
df -h
free -m
# From the deployed Compose directory:
docker compose ps
docker compose logs --tail=100 prestashop
```

Service names are proposed. Review logs locally and redact sensitive contents before sharing. Do not run `docker compose down -v`, `docker system prune --volumes`, filesystem formatting or `terraform destroy` as routine troubleshooting.
