# Backup and recovery design

Status: planned; no backups or recovery tests have been performed yet.

## Data to protect

- MySQL logical data, schema and necessary database configuration.
- PrestaShop media, modules, themes, configuration and other mutable files required by the selected image.
- Terraform state and version history, separate from application backup storage.
- Encrypted Vault files and separately protected recovery credentials.

Use separate bind mounts under `/srv/commerceops` on encrypted EBS. Persistence survives container replacement only when correctly mounted; it does not guarantee recovery from deletion, corruption or AZ failure.

## Backup strategy

Create encrypted logical database dumps using a restricted backup identity and a credential file/secret mechanism rather than a password in shell arguments. Coordinate database and application-file backups to maintain consistency. Store copies outside the EC2 host, with restricted access, retention and lifecycle rules. EBS snapshots supplement logical backups; coordinate application consistency before taking them. Do not copy a live MySQL data directory as the sole backup strategy. For RDS, enable automated backups and use snapshots as appropriate.

Proposed lab policy: daily backups when running, before every destructive change, seven daily copies and a recent verified restore point. RPO target 24 hours and RTO target 4 hours are **unmeasured design goals**, not service commitments.

## Restore drill

1. Select the last known-good backup and verify checksums/access.
2. Provision an isolated recovery environment with matching compatible versions.
3. Restore database and required application files; preserve correct permissions.
4. Reconfigure the environment and start services in dependency order.
5. Verify health, fictional product records and uploaded media; record elapsed time and any missing data.
6. Only then consider cutover; retain the original environment until verification and approval. Destroy the temporary restore environment safely after recording results.

Never mark recovery as successful until data and application functionality have been verified. Keep backup and restore logs free of secrets.
