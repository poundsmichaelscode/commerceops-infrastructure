# Cost management

Planning estimate for `us-east-1`, USD, 730 running hours/month. These assumptions were selected for the lab design; pricing and account-specific discounts must be checked before deployment.

| Item | Assumption | Monthly USD |
| --- | --- | ---: |
| EC2 | t3.medium, 730 × $0.0416 | 30.37 |
| Root gp3 | 20 GB × $0.08 | 1.60 |
| Data gp3 | 20 GB × $0.08 | 1.60 |
| Public IPv4 | 730 × $0.005 | 3.65 |
| S3 state | Small usage allowance | 0.05–0.50 |
| CloudWatch | Modest usage allowance | 1–4 |
| Backups | Modest usage allowance | 1–2 |
| Total | Approximate | 39.27–43.72 |

VPC, ordinary subnet/route table/security group resources and the internet gateway itself are not assigned hourly charges here. Data transfer, CPU credit surcharges, additional storage/IOPS, taxes, log usage and optional managed services are excluded. No free-tier entitlement is assumed. RDS, domain registration, ALB and NAT would be additional costs; price each before enabling.

## Cost controls

- Configure AWS Budgets notifications before provisioning; alerts do not automatically cap spend.
- Tag resources with Project, Environment, Owner and ManagedBy.
- Use a single application host initially; avoid NAT and load balancers until required.
- Stop EC2 between learning sessions; EBS and some other allocated resources still incur charges. Public IPv4 billing depends on allocation and usage; an auto-assigned address may change on restart.
- Set log retention and snapshot lifecycle; review billing and orphaned resources.
- Follow [cleanup](cleanup.md) after the lab. Do not delete required backups or state prematurely.

References: [AWS Pricing Calculator](https://calculator.aws/), [EC2 pricing](https://aws.amazon.com/ec2/pricing/), [EBS pricing](https://aws.amazon.com/ebs/pricing/), [VPC pricing](https://aws.amazon.com/vpc/pricing/), [RDS pricing](https://aws.amazon.com/rds/mysql/pricing/).
