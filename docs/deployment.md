# Deployment runbook

**Status:** local setup only. The infrastructure and application deployment steps below are planned, not currently runnable end to end.

## 1. Local environment (available)

From the repository root:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pip check
ansible localhost -i localhost, -c local \
  -e "ansible_python_interpreter=$VIRTUAL_ENV/bin/python" \
  -m ansible.builtin.ping
terraform version
docker info --format '{{.ServerVersion}}'
```

## 2. Authenticate to AWS (pending)

Use an authorised non-root identity with MFA. For CLI browser login:

```bash
aws configure set region us-east-1 --profile commerceops
aws configure set output json --profile commerceops
aws login --profile commerceops
export AWS_PROFILE=commerceops
export AWS_REGION=us-east-1
aws sts get-caller-identity
aws ec2 describe-vpcs --query 'length(Vpcs)'
```

If the account uses IAM Identity Center, use `aws configure sso --profile commerceops` and `aws sso login --profile commerceops` instead of `aws login`. For SDKs not supporting the login credential provider, configure a **separate** profile in `~/.aws/config` (never in Git) using `credential_process = aws configure export-credentials --profile commerceops --format process` and `region = us-east-1`. Test that profile before using Terraform. Never print exported credentials in logs. Successful STS does not grant permission to provision all resources.

Reference: [AWS CLI local development login](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html).

## 3. Provision infrastructure (future)

1. Establish a budget and verify the account/region. Obtain appropriately scoped provisioning permissions.
2. Create the separate bootstrap configuration for S3 state. Enable encryption, versioning, block public access and protect bootstrap state. Review the plan before applying.
3. Configure the application root backend with a unique state key and `use_lockfile = true`. Give the operator role only necessary state object and lock object access. Migrate local state if applicable.
4. Define and validate VPC, subnets, routing, IAM, security groups, EC2, EBS and monitoring. Commit provider lock files, never state or binary plans.

Example commands, **only after Terraform files exist** (from repository root):

```bash
terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform init
terraform -chdir=terraform validate
terraform -chdir=terraform plan -out=tfplan
terraform -chdir=terraform show tfplan
# Only after reviewing costs, security and target account:
terraform -chdir=terraform apply tfplan
```

Saved plans may contain secrets; store securely and remove when no longer needed. For CI use `init -backend=false` for syntax/provider validation, separate from actual authenticated planning.

## 4. Configure and deploy (future)

Generate inventory using Terraform outputs; validate SSH host fingerprints or use SSM. Install approved Ansible collections. Roles will configure baseline packages, mount the existing data disk safely, install Docker and Compose, render secrets and templates, deploy MySQL and PrestaShop, then verify health. A missing or wrong disk must fail the run; never format blindly.

Proposed commands after files exist:

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/generated.yml playbooks/site.yml --syntax-check
ansible-playbook -i inventory/generated.yml playbooks/site.yml --ask-vault-pass
```

Pin compatible supported application and database image versions after testing. Use a dedicated database user; keep MySQL internal. Limit runtime secret-file permissions and use `no_log: true` on sensitive Ansible tasks. Never echo passwords. Validate installation, disable/remove setup paths as required by the chosen image, and protect administrative access. Confirm repeat runs do not reset or reinstall the store.

## 5. CI/CD release gates (future)

PR: formatting, Terraform validation, YAML and Ansible lint, syntax checks, Compose config validation using synthetic credentials, IaC and image scanning. Keep deployment separate from untrusted PR jobs. Use GitHub OIDC with a tightly scoped trust policy, environment approval, least privilege, concurrency control, reviewed plan from the same commit and verified target environment. Never upload unredacted plans, secrets or state as public artifacts. Deploy only after approval; verify health and rollback readiness.

## 6. Operational acceptance

Follow [validation](validation.md). Record redacted evidence in `docs/screenshots/`; do not mark a deployment successful until the store, database, persistence, repeatability, security and monitoring tests pass.
