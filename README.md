# workflows

Reusable GitHub Actions workflows for building, testing and shipping containerised
services, with Terraform-managed infrastructure on AWS. Nothing in them is tied to one
project: everything a project decides (paths, commands, names, roles) is an input, and most
inputs have defaults.

| Workflow | What it does |
| --- | --- |
| [`nodejs.yml`](.github/workflows/nodejs.yml) | Install, lint, test, build a Node.js project; build and scan its Docker image |
| [`python.yml`](.github/workflows/python.yml) | Install, lint, test a Python project (optionally against MySQL); build and scan its Docker image |
| [`ecr-push.yml`](.github/workflows/ecr-push.yml) | Build, scan and push an image to Amazon ECR |
| [`ecs-deploy.yml`](.github/workflows/ecs-deploy.yml) | Deploy an image to an Amazon ECS service, or roll back to the previous one |
| [`terraform.yml`](.github/workflows/terraform.yml) | `terraform plan` (fmt, validate, plan to the job summary), `apply`, or an approved `destroy` |

GitHub only runs reusable workflows from the `.github/workflows/` folder at the root of a
repository, so this folder is its own repository. Replace `<owner>` below with the account
or organisation it lives in.

## Typical pipeline

```
pull request ──▶ nodejs.yml / python.yml      lint, test, build + scan image
                 terraform.yml  plan           plan for each environment

main ──────────▶ nodejs.yml / python.yml
                 ecr-push.yml                  push <registry>/<repo>:<sha>
                 ecs-deploy.yml  staging
                 ecs-deploy.yml  production    after the environment's reviewers approve

manual ────────▶ ecs-deploy.yml  image: ''     roll back to the previous image
```

A service's caller workflow:

```yaml
name: api

on:
  pull_request:
    paths: [services/api/**]
  push:
    branches: [main]
    paths: [services/api/**]

permissions:
  contents: read

jobs:
  ci:
    uses: <owner>/workflows/.github/workflows/nodejs.yml@v1
    with:
      working-directory: services/api

  push:
    if: github.event_name == 'push'
    needs: ci
    permissions: { contents: read, id-token: write }
    uses: <owner>/workflows/.github/workflows/ecr-push.yml@v1
    with:
      working-directory: services/api
      ecr-repository: my-team/api
      aws-region: eu-west-1
      role-to-assume: arn:aws:iam::123456789012:role/ci-ecr-push

  deploy-production:
    needs: push
    permissions: { contents: read, id-token: write }
    uses: <owner>/workflows/.github/workflows/ecs-deploy.yml@v1
    with:
      environment: production
      aws-region: eu-west-1
      role-to-assume: arn:aws:iam::123456789012:role/ci-deploy-production
      cluster: production
      service: api
      release-parameter-prefix: /releases/production/api
      image: ${{ needs.push.outputs.image }}
```

## AWS access

The AWS workflows authenticate with [GitHub OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services),
so no AWS keys are stored in GitHub. For each one:

- The calling job grants `permissions: { contents: read, id-token: write }`.
- `role-to-assume` is an IAM role whose trust policy accepts
  `token.actions.githubusercontent.com` with audience `sts.amazonaws.com`.
- Restrict the role's `sub` condition to what should use it. A job that runs in a GitHub
  environment presents `repo:<owner>/<repo>:environment:<name>`, so a production role can
  require the production environment, and with it its required reviewers. Pull requests
  present `repo:<owner>/<repo>:pull_request`, and pushes `repo:<owner>/<repo>:ref:refs/heads/<branch>`.
- Newer repositories put numeric IDs in the subject: `repo:<owner>@<owner-id>/<repo>@<repo-id>:...`
  (get them from `https://api.github.com/repos/<owner>/<repo>`, fields `.owner.id` and
  `.id`). If `Could not assume role with OIDC` appears, check the subject GitHub actually
  sent: CloudTrail logs each rejected `AssumeRoleWithWebIdentity` call with it as
  `userIdentity.userName`.

## Reference

### `nodejs.yml`

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `working-directory` | string | `.` | Project directory |
| `node-version` | string | `22` | |
| `cache` | string | `npm` | setup-node cache (`npm`, `yarn`, `pnpm`); empty disables it |
| `cache-dependency-path` | string | `<working-directory>/package-lock.json` | Lock file used as the cache key |
| `install-command` | string | `npm ci` | |
| `lint-command` | string | `npm run lint` | Empty skips the step |
| `test-command` | string | `npm test` | Empty skips the step |
| `build-command` | string | `''` | e.g. `npm run build`; empty skips the step |
| `mysql-database` | string | `''` | Start MySQL and create this database; empty starts none |
| `mysql-version` | string | `8.4` | |
| `docker-build` | boolean | `true` | Build the image after the tests |
| `dockerfile` | string | `<working-directory>/Dockerfile` | |
| `image-name` | string | directory name, or repo name | Local tag and build cache scope |
| `scan` | boolean | `true` | Trivy scan of the built image |
| `scan-severity` | string | `HIGH,CRITICAL` | Fails only on findings that have a fix |
| `runs-on` | string | `ubuntu-latest` | |

### `python.yml`

Same inputs as `nodejs.yml` for MySQL, Docker, scanning and `runs-on`, plus:

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `working-directory` | string | `.` | Project directory |
| `python-version` | string | `3.12` | |
| `requirements-file` | string | `requirements.txt` | Installed with pip; also the cache key |
| `install-command` | string | `''` | Replaces `pip install -r <requirements-file>`, e.g. `pip install -e .[dev]` |
| `lint-command` | string | `ruff check .` | Empty skips the step |
| `test-command` | string | `pytest` | Empty skips the step |

With `mysql-database` set, both workflows start MySQL on `127.0.0.1:3306` and export
`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER=root` and `DB_PASSWORD=root` to every step.

### `ecr-push.yml`

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `working-directory` | string | `.` | Docker build context |
| `dockerfile` | string | `<working-directory>/Dockerfile` | |
| `build-args` | string | `''` | One `KEY=value` per line |
| `ecr-repository` | string | required | Repository name, e.g. `my-team/api` |
| `image-tag` | string | first 12 characters of the commit SHA | |
| `aws-region` | string | required | |
| `role-to-assume` | string | required | Role allowed to push to the repository |
| `scan` | boolean | `true` | Trivy scan before pushing |
| `scan-severity` | string | `HIGH,CRITICAL` | |
| `runs-on` | string | `ubuntu-latest` | |

| Output | Description |
| --- | --- |
| `image` | `<registry>/<repository>:<tag>` |
| `image-tag` | The tag alone |

If the tag already exists in the repository (for example when a run is re-run), the build
is skipped and the existing image is used, so this works with immutable tags.

The role needs `ecr:GetAuthorizationToken` on `*`, and `BatchCheckLayerAvailability`,
`BatchGetImage`, `CompleteLayerUpload`, `DescribeImages`, `InitiateLayerUpload`,
`PutImage` and `UploadLayerPart` on the repository.

### `ecs-deploy.yml`

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `environment` | string | required | GitHub environment; its protection rules gate the job |
| `aws-region` | string | required | |
| `role-to-assume` | string | required | |
| `cluster` | string | required | |
| `service` | string | required | |
| `container-name` | string | the service name | Container whose image is replaced |
| `image` | string | `''` | Image to deploy; empty rolls back to the previous image |
| `release-parameter-prefix` | string | `''` | SSM path for the release pointers, e.g. `/releases/production/api`; empty records nothing |
| `placeholder-image-tag` | string | `''` | Tag of a bootstrap image that was never built; never recorded as a rollback target |
| `wait-minutes` | number | `10` | How long to wait for the service to become stable |
| `runs-on` | string | `ubuntu-latest` | |

Steps:

1. Copies the latest task definition revision of the service's family, swaps in the image
   and registers a new revision. Configuration changed by Terraform or another tool is kept.
2. Updates the service and waits until it runs a single deployment at the desired count.
3. Fails if the ECS deployment circuit breaker rolled the service back (the new tasks never
   passed their health checks). The old tasks keep serving in that case.
4. With `release-parameter-prefix` set, writes the image that ran before to
   `<prefix>/previous-image` and the new one to `<prefix>/current-image`.

**Rollback:** call it with `image: ''` to deploy `<prefix>/previous-image`. Rolling back
twice swaps back to the image you rolled back from. To go to a specific version, pass that
image instead.

Deploys of the same service in the same cluster run one at a time.

The role needs `ecs:DescribeTaskDefinition` and `ecs:RegisterTaskDefinition` (on `*`),
`ecs:DescribeServices` and `ecs:UpdateService` on the service, `iam:PassRole` on the task
and execution roles (condition `iam:PassedToService = ecs-tasks.amazonaws.com`), and, when
recording releases, `ssm:GetParameter` and `ssm:PutParameter` on `<prefix>/*`.

If the task definition was first created with an image that doesn't exist yet (a common way
to bootstrap with Terraform), pass that tag as `placeholder-image-tag`.

### `terraform.yml`

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | string | required | `plan`, `apply` or `destroy` |
| `environment` | string | required | Name on the job; GitHub environment for `apply` and `destroy` |
| `github-environment` | string | `''` | GitHub environment for `apply`/`destroy` if not `environment`, e.g. `destroy-production` |
| `working-directory` | string | `.` | Root module |
| `fmt-directory` | string | `.` | `terraform fmt -check -recursive` during plan; empty skips it |
| `var-file` | string | `''` | Relative to `working-directory` |
| `backend-config` | string | `''` | One file or `key=value` per line, passed to `terraform init` |
| `aws-region` | string | `''` | |
| `role-to-assume` | string | `''` | Empty skips AWS credentials, e.g. for other clouds or no backend |
| `plan-role-to-assume` | string | `''` | `destroy` only: role for the review plan; defaults to `role-to-assume` |
| `destroy-vars` | string | `''` | `destroy` only: `key=value` per line, applied before destroying (e.g. deletion protection off) |
| `terraform-version` | string | `1.16.1` | |
| `runs-on` | string | `ubuntu-latest` | |

`apply` plans and applies in the same job, after the environment's reviewers approve. The
plan to review is the one posted by the pull request's `plan` job.

Give the plan role read-only access and keep it away from secret values, since it runs code
from pull requests. With an S3 backend it also needs `s3:PutObject` and `s3:DeleteObject` on
the `.tflock` file.

`destroy` runs two jobs. **Destroy plan** runs `terraform plan -destroy` and posts it to the
job summary, without an environment. **Destroy** waits for the environment's reviewers,
applies `destroy-vars` if given, then plans the destroy again and applies it. Use a separate
GitHub environment for destroys (via `github-environment`) with its own required reviewers,
so an environment you deploy to freely still needs approval to delete. Shares a
concurrency group with `apply`, so the two never overlap.

```yaml
on:
  workflow_dispatch:
    inputs:
      environment: { type: choice, options: [staging, production] }

jobs:
  destroy:
    if: github.ref == 'refs/heads/main'
    permissions: { contents: read, id-token: write }
    uses: <owner>/workflows/.github/workflows/terraform.yml@v1
    with:
      command: destroy
      environment: ${{ inputs.environment }}
      github-environment: destroy-${{ inputs.environment }}
      var-file: ${{ inputs.environment }}.tfvars
      destroy-vars: |
        deletion_protection=false
      aws-region: eu-west-1
      plan-role-to-assume: arn:aws:iam::123456789012:role/ci-terraform-plan
      role-to-assume: arn:aws:iam::123456789012:role/ci-terraform-${{ inputs.environment }}
```

## Repo access

If this repository is private, other repositories can only call it with this setting on:

**Settings → Actions → General → Access → "Accessible from repositories owned by the
user"** (or "...in the organization").

Otherwise callers fail with `error parsing called workflow ... workflow was not found`.

## Versioning

Callers can pin a tag (`@v1`), a commit SHA, or follow a branch (`@main`).

- **`@v1`** (recommended): release by tagging, e.g. `git tag v1.2.0 && git tag -f v1`,
  then `git push --tags --force`. Callers get fixes without breaking changes.
- **`@main`**: anything merged goes live for every caller on its next run.

Adding an input with a default is backwards compatible. Renaming or removing an input,
changing a default, or making an input required is a breaking change and needs a new
major tag (`v2`).

Test a change on a branch first: point one caller at `...@my-branch`, run it, then merge
and tag.
