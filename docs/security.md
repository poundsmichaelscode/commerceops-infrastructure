# Security design and checklist

All infrastructure controls below are planned unless explicitly verified. The Git ignore exclusions and isolated local Python environment have been verified.

| Threat | Planned control | Acceptance evidence |
| --- | --- | --- |
| Public DB exposure | Internal Compose network; no host port; RDS private and SG-to-SG rule | External connection to 3306 fails; application succeeds |
| Credential leakage | Vault, restricted secret files, temporary AWS profiles, CI OIDC | Secret scanning; no keys or state tracked |
| EC2 compromise | Minimal ingress, SSM, IMDSv2, scoped IAM, OS patching | SG review and instance metadata settings |
| Unencrypted data | Encrypted EBS/RDS/S3; HTTPS; verified DB TLS | Encryption flags, TLS certificate and connection evidence |
| Supply-chain risk | Pin reviewed versions/digests, scan images and IaC, review upgrades | CI report and dependency review |
| State tampering | Private S3, versioning, encryption, lockfiles, scoped access | Backend configuration and permissions review |
| Data loss | Logical DB backups, application files, snapshots and restore drills | Successful restore test |
| Deployment abuse | Protected branches, scoped OIDC, approvals, restricted logs | Workflow review and approval evidence |

## Secrets lifecycle

Do not commit `.env`, `.tfvars` containing secrets, state, private keys, Vault passwords or generated inventories. Commit only example placeholders and verified encrypted Vault files. Prefer file-based secrets when supported by the image; otherwise tightly protect rendered environment files (`0600`) and Docker host access. Environment variables can be visible to privileged host users and Docker inspection: container environment configuration is not a secret manager. Treat Docker access as root-equivalent. Avoid `docker inspect`, `docker compose config` and shell tracing with real secrets in shared logs.

Use separate deployment, instance and CI roles. Avoid broad administrator policies for runtime. Scope S3 access to backend state/lock paths, and CloudWatch/SSM access to operational requirements. Restrict GitHub OIDC trust to the intended repository and protected environment. Do not store long-lived AWS access keys in GitHub.

## Web and database

During installation restrict access to trusted operators. Public HTTP is demo-only with fictional data. Require HTTPS before handling actual customer accounts, passwords or payments. Validate certificate hostname/CA, renewals, secure cookies and appropriate admin restrictions. Ensure the installer is not publicly exposed after setup. Use a dedicated DB account with privileges limited to the application's database. Test DB TLS with certificate verification; an isolated Docker network is not an encrypted channel. For RDS, use a private instance and the applicable CA bundle.

## Evidence and response

Redact account IDs, tokens, private addresses if required, passwords, keys and customer information in submission evidence. If a secret is accidentally committed, revoke/rotate it immediately, investigate access and remove it from history as appropriate; merely deleting the latest file is not sufficient.
