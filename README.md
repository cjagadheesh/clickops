# clickops

clickops watches one AWS account and posts to Slack when someone changes Terraform-managed
infrastructure outside Terraform, for example by editing a security group in the console.

> **Status:** early development. The models, the config loader, `clickops doctor` and the
> `bootstrap` and `sandbox` Terraform roots are built. Detection, alerting, `scan` and `import` are
> next.

## How it works (planned)

```
CloudTrail → EventBridge rule → clickops-detector Lambda
  → normalize event → classify actor → resolve resources
  → compare live config with Terraform state → decide outcome and severity
  → store in DynamoDB → alert on Slack (plus SNS email for critical)
```

- **Actors** are classified in this order: clickops itself, CI, AWS services, console users, CLI users.
  Changes made by CI or trusted roles never alert.
- **Outcomes** are `managed-drift`, `managed-delete`, `shadow-create` and `ignored`.
- **Critical** alerts are for ingress from anywhere on a port other than 80 or 443, IAM wildcards that
  grant a write action, and S3 Block Public Access being turned off.
- **Covered resources:** security groups, IAM roles and policies, S3 buckets, EC2 instances, Lambda
  functions and Route 53 records.
- Tag a resource `clickops:ignore=true` to silence its alerts.

Two more commands are planned: `clickops scan` lists resources that no Terraform state knows about,
and `clickops import` writes `import` blocks for them and runs
`terraform plan -generate-config-out`.

## Requirements

- Python 3.12 and [uv](https://docs.astral.sh/uv/)
- Terraform 1.10 or newer
- AWS CLI v2, with a profile that can reach the account (`clickops-admin` for setup)

## Quick start

```bash
uv python install 3.12
uv sync
cp clickops.example.yaml clickops.yaml   # then replace the placeholders
uv run clickops doctor
```

`clickops doctor` checks your AWS credentials, the Terraform version, `clickops.yaml` and read
access to each state file. It prints a fix for each check that fails and exits with 1 if any do.

## Configuration

`clickops.yaml` (start from [`clickops.example.yaml`](clickops.example.yaml)) sets:

| Key | Purpose |
| --- | --- |
| `region` | Region to watch, `ap-south-1` |
| `state_locations` | S3 bucket and key of each Terraform state file to compare against |
| `trusted_roles` | Role ARNs treated as CI, in addition to `clickops-ci` |
| `ignore` | Resources that never alert, by type and ID glob |
| `severity_overrides` | Replace the default severity for an outcome |

## Infrastructure

Terraform roots under [`infra/`](infra/), applied in this order:

| Root | What it creates | Notes |
| --- | --- | --- |
| [`bootstrap/`](infra/bootstrap/README.md) | State bucket, GitHub OIDC provider, `clickops-ci` role | Local state, applied once |
| [`sandbox/`](infra/sandbox/README.md) | Small VPC, security groups, a stopped `t4g.nano`, bucket, role, Lambda, private DNS zone | The infrastructure that gets drifted on purpose |
| `detector/` (planned) | CloudTrail, EventBridge rules, Lambda, DynamoDB, SNS | |

Every resource is tagged `project=clickops` and `owner=agent`. The sandbox costs about USD 1.25 a
month ([`docs/cost.md`](docs/cost.md)). There are no NAT gateways, load balancers, RDS or EKS, and
tests enforce that.

Account-specific values go in gitignored `*.auto.tfvars` and `backend.hcl` files. The Slack webhook
is stored in SSM at `/clickops/slack-webhook` and never in git.

## Development

```bash
make check      # ruff format check, ruff lint, mypy --strict, pytest
make fmt        # format and auto-fix
uv run pytest tests/test_config.py::test_name   # one test
```

CI runs `make check` on every pull request and on every push to `main`. It reaches AWS only through
GitHub OIDC, by assuming the `clickops-ci` role.

## Layout

```
clickops/        Python package (CLI, Lambda handler, pipeline modules)
tests/           pytest suite (moto for AWS, plus infra hygiene and cost checks)
infra/           Terraform roots
docs/            cost notes
```
