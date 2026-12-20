# terraform-aws-github-runner

Terraform module to deploy self-hosted GitHub Actions runners on EC2 that scale
with demand. It builds on
[`philips-labs/terraform-aws-github-runner`](https://github.com/philips-labs/terraform-aws-github-runner).

## Features

- Runners start when jobs are queued and stop when idle
- Spot or on-demand instances, across several instance types
- Optional ephemeral runners that take one job, then terminate
- Keep warm runners on a schedule
- Job work directory and Docker data on fast instance store volumes
- Runners log in to your Docker registries at boot
- Org-wide runners, ready for any repository in the organization

## Usage

```hcl
module "github_runner" {
  source = "github.com/cruxstack/terraform-aws-github-runner?ref=v1.x.x"

  github_organization = "my-org"
  github_app_secrets = {
    id  = "123456"
    key = var.github_app_private_key_base64
  }

  vpc_id         = "vpc-0123456789abcdef0"
  vpc_subnet_ids = ["subnet-0123456789abcdef0", "subnet-0123456789abcdef1"]
}
```

The machine running Terraform needs Docker, which packages the runner's Lambda
functions. You also need a GitHub App on the organization; see
[Set up the GitHub app](#set-up-the-github-app).

See [`examples/complete`](examples/complete) for a full setup.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `github_organization` | Name of the GitHub organization. | `string` | n/a | yes |
| `github_app_secrets` | Object containing `id` and `key` for the GitHub app. | `object({ id = string key = string })` | n/a | yes |
| `vpc_id` | ID of the VPC to run the runners in. | `string` | n/a | yes |
| `vpc_subnet_ids` | IDs of the VPC subnets to run the runners in. | `list(string)` | n/a | yes |
| `github_app_webhook_password` | Password for the GitHub app webhook. An empty string implies a randomly generated password. | `string` | `""` | no |
| `github_organization_runner_enabled` | Toggle to activate runners for all projects in the organization. | `bool` | `true` | no |
| `runner_labels` | Additional labels for the GitHub Action runners. | `list(string)` | `[]` | no |
| `runner_ephemeral_mode_enabled` | Toggle to activate ephemeral runners. | `bool` | `false` | no |
| `runner_maximum_count` | Maximum number of EC2 action runners. | `number` | `10` | no |
| `runner_min_running_time` | Minimum runtime (in minutes) for an EC2 action runner before termination if idle. | `number` | `15` | no |
| `runner_pool_config` | List of time periods (cron expressions) to maintain a pool of warm runners. | `list(object)` | `[]` | no |
| `instance_types` | Set of instance types for the action runner. | `set(string)` | `["m5ad.large", "m5d.large"]` | no |
| `instance_lifecycle_type` | Lifecycle type for action runner instances. Options: `spot` or `on-demand`. | `string` | `"spot"` | no |
| `instance_ami_name` | Name of the Amazon Machine Image (AMI) for the GitHub Action runner. | `string` | `"al2023-ami-2023.*-kernel-*-x86_64"` | no |
| `docker_logins` | List of Docker auth credentials for Secrets Manager. | `list(object)` | `[]` | no |
| `log_retention` | Retention period (in days) for logs in CloudWatch. | `number` | `90` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/github-runner/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `runners` | Information about the runner resources created. |
| `webhook_endpoint` | Endpoint for the webhook resources. |
| `webhook_password` | Password for the webhook resources. |

## Set up the GitHub app

The runners register through a GitHub App installed on the organization.
Create it as the
[upstream module](https://github.com/philips-labs/terraform-aws-github-runner)
describes, subscribed to `Workflow job` events, then:

1. Pass the app ID and its private key, base64-encoded, in
   `github_app_secrets`.
2. After the first apply, set the app's webhook URL to the `webhook_endpoint`
   output and its secret to the `webhook_password` output.

Jobs use the runners with `runs-on: [self-hosted, <label>]`, where `<label>` is
one of `runner_labels`.

## Runner pools

`runner_pool_config` keeps runners ready on a schedule. Its meaning depends on
`runner_ephemeral_mode_enabled`:

- Off: each entry keeps `count` runners idle while `cron` matches, in time
  zone `tz`. `cron` has six fields, starting with seconds.
- On: each entry tops the pool up to `count` runners each time `cron` fires, in
  UTC. `cron` is an EventBridge expression without the `cron()` wrapper, and
  `tz` is ignored.

```hcl
# non-ephemeral: two idle runners on weekday working hours
runner_pool_config = [{
  cron  = "* * 9-17 * * mon-fri"
  tz    = "America/New_York"
  count = 2
}]

# ephemeral: refill the pool to two runners every 15 minutes on weekdays
runner_pool_config = [{
  cron  = "0/15 * ? * MON-FRI *"
  count = 2
}]
```

## Docker logins

Runners log in to each registry in `docker_logins` at boot. The module stores
the credentials in Secrets Manager and grants the runners read access.

```hcl
docker_logins = [{
  user = "my-user"
  pass = var.docker_hub_token
}]
```

`server` defaults to Docker Hub.

## Runner instances

Each runner:

- Runs the newest AMI matching `instance_ami_name`, Amazon Linux 2023 by
  default, and installs Docker, Git and common build tools at boot.
- Runs jobs as root, so jobs can use Docker.
- Keeps the job work directory and Docker's data on its instance store
  volumes, in RAID 0 when there are several. The default instance types have
  instance store volumes.
- Has an encrypted 100 GiB gp3 root volume, requires IMDSv2, and allows
  Session Manager access.

## License

Apache-2.0. See [LICENSE](LICENSE).
