# APP-SKELETON — DevOps Deployment Project

A small Node.js application packaged with Docker and deployed to AWS using Terraform, Amazon ECR, GitHub Actions, AWS IAM OpenID Connect (OIDC), and AWS Systems Manager (SSM).

This repository demonstrates an end-to-end DevOps workflow: configure an application through environment variables, build and run it in a container, provision supporting AWS infrastructure, publish versioned container images, deploy to an EC2 instance, and verify the running service through health and readiness endpoints.

---

## Contents

- [Project overview](#project-overview)
- [Architecture and deployment flow](#architecture-and-deployment-flow)
- [Repository layout](#repository-layout)
- [Application behaviour](#application-behaviour)
- [Runtime configuration](#runtime-configuration)
- [Run locally with Node.js](#run-locally-with-nodejs)
- [Build and run with Docker](#build-and-run-with-docker)
- [Docker Compose](#docker-compose)
- [AWS infrastructure with Terraform](#aws-infrastructure-with-terraform)
- [Terraform resource-by-resource explanation](#terraform-resource-by-resource-explanation)
- [GitHub Actions CI/CD workflow](#github-actions-cicd-workflow)
- [AWS authentication with GitHub OIDC](#aws-authentication-with-github-oidc)
- [Deployment to EC2 through SSM](#deployment-to-ec2-through-ssm)
- [Health and readiness verification](#health-and-readiness-verification)
- [Screenshots and deployment evidence](#screenshots-and-deployment-evidence)
- [GitHub repository variables](#github-repository-variables)
- [Initial setup and deployment](#initial-setup-and-deployment)
- [Operational commands](#operational-commands)
- [Security considerations](#security-considerations)
- [Rollback and recovery](#rollback-and-recovery)
- [Troubleshooting](#troubleshooting)
- [Current implementation notes](#current-implementation-notes)

---

## Project overview

The application is a lightweight Node.js service called **Ops Starter**. It serves a small web interface from the `public/` directory and exposes API endpoints used for health, readiness, and runtime configuration checks.

The project adds the operational components required to run the service consistently:

1. **Runtime configuration** — environment variables control the environment, version, AWS region, instance identifier, deployment identifier, log level, and listening port.
2. **Containerization** — a Dockerfile packages the application into a reproducible image and runs it as a non-root user.
3. **Local orchestration** — Docker Compose provides a convenient local run configuration and container health check.
4. **Infrastructure as Code** — Terraform provisions the ECR repository, EC2 instance, security group, IAM role and instance profile, and CloudWatch log group.
5. **Continuous integration and delivery** — GitHub Actions checks the application, builds the image, authenticates to AWS using OIDC, pushes the image to ECR, and starts a deployment through SSM.
6. **Post-deployment verification** — the remote deployment script checks `/api/health` and `/api/ready` before reporting success.

## Architecture and deployment flow

```text
Developer
   |
   | git push to feature/vishnu-devops-readiness
   v
GitHub repository / GitHub Actions
   |
   +--> Configure Git SHA-256 object format
   +--> Check out source code
   +--> Set up Node.js and install dependencies
   +--> Validate server.js
   +--> Build Docker image
   |
   +--> Request GitHub OIDC identity token
   |       |
   |       v
   |   AWS STS assumes GitHubActionsDeployRole
   |       |
   |       v
   +--> Authenticate to Amazon ECR
   +--> Push image tagged with the Git commit SHA
   |
   +--> AWS Systems Manager SendCommand
           |
           v
       EC2 instance (Amazon Linux)
           |
           +--> Use EC2 instance role to authenticate to ECR
           +--> Pull the new image
           +--> Replace the application container
           +--> Start container with runtime environment variables
           +--> Check /api/health and /api/ready locally
                   |
                   v
              Deployment result returned to GitHub Actions
```

The GitHub Actions deployment job runs for pushes to the configured feature branch and for manual workflow dispatches. Pull-request runs perform the CI checks but skip AWS authentication, ECR publishing, and EC2 deployment.

## Repository layout

```text
APP-SKELETON/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions CI/CD workflow
├── public/
│   ├── index.html              # Application web page
│   ├── app.js                  # Browser-side application logic
│   └── app.css                 # Browser-side styling
├── terra_infra/
│   ├── ecr.tf                  # ECR repository and lifecycle policy
│   ├── iam.tf                  # EC2 role, instance profile, and permissions
│   ├── main.tf                 # EC2, data sources, and CloudWatch log group
│   ├── outputs.tf              # Useful Terraform outputs
│   ├── provider.tf             # Terraform and AWS provider configuration
│   ├── security.tf             # EC2 security group rules
│   ├── user_data.sh            # EC2 first-boot installation/configuration
│   ├── variables.tf             # Configurable Terraform inputs
│   ├── .terraform.lock.hcl     # Provider dependency lock file
│   └── .gitignore              # Excludes local Terraform data and state
├── .dockerignore               # Files excluded from Docker build context
├── .env.example                # Example local runtime configuration
├── .gitignore                  # Excludes local secrets, state, and build data
├── Dockerfile                  # Application container image definition
├── docker-compose.yml          # Local container orchestration
├── package.json                # Node.js project metadata and scripts
└── server.js                   # HTTP server, APIs, and application logic
```

The local `.env`, `terra_infra/terraform.tfvars`, Terraform state files, and `.terraform/` working directory are intentionally not committed. They are machine- or environment-specific and may contain sensitive configuration or state information.

---

## Application behaviour

`server.js` starts the HTTP service, reads runtime configuration from environment variables, serves the static files in `public/`, and exposes API routes.

### API endpoints

| Endpoint | Purpose | Expected result |
|---|---|---|
| `GET /api/health` | Liveness/health check. Confirms that the HTTP service is responding. | HTTP `200` with a JSON status of `ok`. |
| `GET /api/ready` | Readiness check. Confirms that required runtime configuration is present. | HTTP `200` with `status: ready` when configuration is complete; otherwise the application reports missing configuration and returns an unsuccessful readiness response. |
| `GET /api/config` | Returns the application's runtime configuration for inspection. | JSON configuration information. Do not put secrets in these variables. |

Example successful health response:

```json
{
  "status": "ok",
  "service": "Ops Starter",
  "timestamp": "<ISO-8601 timestamp>"
}
```

Example successful readiness response:

```json
{
  "status": "ready",
  "missing": []
}
```

The health endpoint is intended to answer **“Is the process responding?”** The readiness endpoint answers **“Has the service received the runtime configuration it needs to serve requests?”** They test different conditions and are both checked after deployment.

The server also writes structured log output to standard output and handles termination signals so that the process can shut down cleanly when its container is stopped.

## Runtime configuration

The service uses the following environment variables:

| Variable | Purpose | Example value |
|---|---|---|
| `APP_ENV` | Identifies the deployment environment. | `dev` |
| `APP_VERSION` | Identifies the application version or image revision. | `0.1.0` locally; Git commit SHA in CI/CD |
| `APP_REGION` | AWS region associated with the deployment. | `ap-south-1` |
| `INSTANCE_ID` | Identifies the machine/container instance running the service. | EC2 instance ID or `local-test` |
| `DEPLOYMENT_ID` | Identifies a particular deployment execution. | `dev-initial` or GitHub run identifier |
| `LOG_LEVEL` | Selects the application logging level. | `info` |
| `PORT` | HTTP port used by the application. | `3000` |

These values are configuration, not credentials. Do not place AWS access keys, passwords, tokens, or other secrets in the application source, Dockerfile, image, or committed `.env.example` file.

## Run locally with Node.js

Requirements:

- Node.js 20 or later (the project is configured for Node.js 24 in CI).
- npm.

From the project root:

```bash
cp .env.example .env
```

Review `.env` and set the runtime values for your local environment. A typical development configuration is:

```dotenv
APP_ENV=dev
APP_VERSION=0.1.0
APP_REGION=ap-south-1
INSTANCE_ID=local-test
DEPLOYMENT_ID=local-initial
LOG_LEVEL=info
PORT=3000
```

Install dependencies and start the service:

```bash
npm install
npm start
```

In another terminal, test the endpoints:

```bash
curl -i http://localhost:3000/api/health
curl -i http://localhost:3000/api/ready
```

Stop the local service with `Ctrl+C`.

## Build and run with Docker

The `Dockerfile` creates the deployable application image.

Its main responsibilities are:

- Use the Node.js 24 Alpine base image.
- Set `/app` as the working directory.
- Copy the package metadata, server source, and static public files into the image.
- Set production mode through `NODE_ENV`.
- Run the application as the unprivileged `node` user rather than root.
- Expose the application port (`3000`).
- Define a Docker `HEALTHCHECK` that calls `/api/health`.
- Start the service using `npm start`.

Build the image:

```bash
docker build -t app-skeleton:local .
```

Run it:

```bash
docker run -d \
  --name app-skeleton \
  -p 3000:3000 \
  -e APP_ENV=dev \
  -e APP_VERSION=0.1.0 \
  -e APP_REGION=ap-south-1 \
  -e INSTANCE_ID=local-test \
  -e DEPLOYMENT_ID=local-docker \
  -e LOG_LEVEL=info \
  -e PORT=3000 \
  app-skeleton:local
```

Check the container and its logs:

```bash
docker ps
docker logs app-skeleton
```

Test the endpoints:

```bash
curl -i http://localhost:3000/api/health
curl -i http://localhost:3000/api/ready
```

Stop and remove the container:

```bash
docker rm -f app-skeleton
```

### `.dockerignore`

The `.dockerignore` file prevents unnecessary local files from entering the Docker build context. In particular, local environment configuration, Git metadata, and installed dependencies should not be copied into the image build context. This reduces build context size and helps prevent accidental inclusion of local-only files.

## Docker Compose

`docker-compose.yml` provides a convenient local way to run the container using the environment configuration from `.env`.

Start the service:

```bash
docker compose up -d --build
```

Inspect status:

```bash
docker compose ps
docker compose logs -f
```

Stop the service:

```bash
docker compose down
```

The Compose configuration maps the configured application port to the host and includes a health check so the container's health can be inspected through Docker.

---

## AWS infrastructure with Terraform

Terraform files are stored in `terra_infra/`. The configuration uses the AWS provider and the `ap-south-1` (Mumbai) region by default.

### Requirements

- An AWS account with permission to create the resources in the Terraform configuration.
- AWS CLI configured with an appropriate profile.
- Terraform 1.6 or later.
- The AWS provider version selected by the committed `.terraform.lock.hcl` file.

The existing deployment used an EC2 `t3.micro` instance and an Amazon Linux 2023 image. Review the variables and account restrictions before applying the configuration in a different AWS account or environment.

### Terraform file responsibilities

| File | Responsibility |
|---|---|
| `provider.tf` | Declares the minimum Terraform version, the HashiCorp AWS provider requirement, and configures the provider region from `var.aws_region`. |
| `variables.tf` | Defines input variables such as AWS region, project name, environment, EC2 instance type, application port, allowed application CIDR, and deployment instance ID. Defaults make the development configuration easier to reproduce. |
| `main.tf` | Looks up the default VPC, its subnets, and a suitable Amazon Linux 2023 AMI; creates the EC2 instance and CloudWatch log group; and connects the instance to the IAM instance profile and security group. |
| `ecr.tf` | Creates the private ECR repository used to store application images, enables image scanning on push, configures encryption, and adds a lifecycle rule to retain a limited number of recent images. |
| `iam.tf` | Creates the EC2 IAM role and instance profile, attaches SSM and CloudWatch managed policies, and grants the instance the ECR permissions required to pull images. It also contains GitHub OIDC and deployment-role resources if those resources are managed through this Terraform configuration. |
| `security.tf` | Defines the EC2 security group, including application-port ingress and outbound traffic rules. |
| `user_data.sh` | Runs at EC2 first boot. Installs and configures Docker and the Amazon CloudWatch Agent, and configures log collection. |
| `outputs.tf` | Prints deployment information such as the ECR repository URL, EC2 instance ID, public address/application URL, CloudWatch log group, and GitHub Actions role ARN when that output is defined. |
| `.terraform.lock.hcl` | Locks the selected provider versions and checksums so Terraform installs consistent provider packages. Commit this file. |
| `.gitignore` | Excludes the local Terraform working directory, state, variable files, and plan files. |

### Provision or update infrastructure

From the repository root:

```bash
cd terra_infra
terraform init
terraform fmt -recursive
terraform validate
terraform plan
```

Review the plan carefully before applying it. In particular, confirm that it does not unexpectedly replace or destroy an EC2 instance, ECR repository, security group, or IAM resource.

Apply the reviewed plan:

```bash
terraform apply
```

After applying, view the outputs:

```bash
terraform output
terraform output -raw ecr_repository_url
terraform output -raw ec2_instance_id
terraform output -raw application_url
```

The exact set of outputs depends on the output declarations in `outputs.tf`.

### Terraform state and local variables

Terraform state contains resource identifiers and other infrastructure metadata. Keep it out of Git. The local `terraform.tfvars` file is also ignored because it can contain account- or environment-specific values.

Do not commit any of these:

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan
```

For team or production use, configure a protected remote Terraform backend with state locking and restricted access. The current local-state setup is suitable only for a controlled single-operator exercise, not as a shared production state-management design.

---

## GitHub Actions CI/CD workflow

The workflow is defined in:

```text
.github/workflows/deploy.yml
```

It is named **Build and Deploy to AWS** and contains one job called **Build, Push and Deploy**.

### Workflow triggers

- **Push:** Runs when code is pushed to `feature/vishnu-devops-readiness`.
- **Pull request:** Runs the application checks for pull requests targeting `main`. AWS authentication, ECR publishing, and SSM deployment are skipped for pull-request events.
- **Manual dispatch:** Allows an authorized user to start the workflow manually from the GitHub Actions interface.

### Explanation of each workflow step

| Step | What it does | Why it is needed |
|---|---|---|
| Configure Git SHA-256 object format | Sets `init.defaultObjectFormat` to `sha256` before checkout. | The repository uses Git's SHA-256 object format. The setting must run before `actions/checkout` initializes the runner's repository, otherwise the checkout can fail with an object-format mismatch. |
| Checkout source code | Uses `actions/checkout` to retrieve the repository content for the workflow run. | Makes the application source, Dockerfile, and workflow context available to subsequent steps. |
| Set up Node.js | Uses `actions/setup-node` to install/select Node.js 24 on the GitHub-hosted runner. | Ensures validation uses the project's intended Node.js runtime. |
| Install dependencies | Runs `npm install`. | Installs the packages declared by the Node.js project before validation. |
| Validate application | Runs `node --check server.js`. | Performs a JavaScript syntax check on the server entry point. This is a syntax validation, not a full unit-test suite. |
| Build Docker image | Runs `docker build` and tags the local image with the Git commit SHA. | Confirms that the Dockerfile and application files can be packaged into a container image. The commit SHA provides a unique image revision. |
| Debug GitHub OIDC claims | Requests a GitHub OIDC token for the `sts.amazonaws.com` audience and prints only the `iss`, `aud`, and `sub` claims. | Helps diagnose identity-provider and IAM trust-policy mismatches. The workflow must never print the complete token. |
| Configure AWS credentials using OIDC | Uses `aws-actions/configure-aws-credentials` to exchange the GitHub OIDC identity for temporary AWS credentials by assuming the configured IAM role. | Avoids storing long-lived AWS access keys in GitHub. The role's trust policy controls which repository and branch may assume it. |
| Login to Amazon ECR | Uses `aws-actions/amazon-ecr-login` to authenticate Docker to the ECR registry. | Allows the runner to push the image to the private ECR repository. |
| Build and push Docker image | Tags the locally built image with the ECR repository URI and full Git commit SHA, then pushes it to ECR. | Publishes an immutable revision that can be identified and deployed by commit. The workflow uses the commit SHA as the image tag. |
| Deploy application through SSM | Calls `ssm:SendCommand` with the `AWS-RunShellScript` document for the configured EC2 instance. It waits for the command invocation to finish and reports its output. | Deploys to the instance without opening SSH or storing SSH private keys in GitHub. |
| Remote ECR login | On EC2, obtains an ECR authorization password using the instance's AWS role and logs Docker into the registry. | Keeps image-pull credentials on the instance and uses its instance profile rather than passing registry credentials from GitHub. |
| Pull image | Runs `docker pull` for the exact ECR image URI and commit-SHA tag. | Ensures the instance deploys the image built by this workflow run. |
| Replace and start container | Removes the existing `app-skeleton` container, then starts a new container with the required runtime variables and restart policy. | Replaces the application version on EC2 and makes the container restart automatically if the Docker daemon or instance restarts. |
| Verify health and readiness | Calls both endpoints on `127.0.0.1:3000` on the EC2 instance, retrying for a bounded period. | Confirms the new service responds and has the required runtime configuration before SSM reports success. |
| Report deployment result | The GitHub runner polls `get-command-invocation` until SSM reports success or a failure/timeout state. | Makes the workflow wait for the remote deployment instead of treating command submission alone as a successful deployment. |

### Git SHA-256 compatibility note

The SHA-256 Git configuration is deliberately placed **before** the checkout action. Moving it after checkout is too late because checkout initializes and fetches the repository before later workflow steps run.

### Image tagging

The workflow uses the GitHub commit SHA as the ECR image tag:

```text
<account-id>.dkr.ecr.<region>.amazonaws.com/<repository>:<commit-sha>
```

This makes the deployed version traceable to the exact source revision. The current workflow pushes the commit-SHA tag; it does not depend on a mutable `latest` tag.

---

## AWS authentication with GitHub OIDC

GitHub Actions uses OpenID Connect to obtain temporary credentials from AWS STS.

### How it works

1. The workflow declares `id-token: write` permission.
2. GitHub Actions requests an OIDC identity token for the `sts.amazonaws.com` audience.
3. AWS validates the token against the IAM OIDC identity provider `token.actions.githubusercontent.com`.
4. AWS evaluates the `GitHubActionsDeployRole` trust policy, including the token audience and subject (`sub`) conditions.
5. If the claims match, AWS issues temporary role credentials to the workflow.
6. The AWS credentials action makes those temporary credentials available to later AWS CLI and AWS action steps.

The subject condition must match the actual subject claim emitted by GitHub for the repository and branch. GitHub's subject format can include repository or owner identifiers depending on repository configuration. Use the actual `sub` claim from the workflow's OIDC diagnostic output when configuring the trust relationship; do not guess it or replace it with an unnecessarily broad wildcard.

### Separate IAM roles

The project uses two distinct IAM roles for different purposes:

- **GitHubActionsDeployRole** — assumed by GitHub Actions through OIDC. It is used to authenticate to ECR and request deployments through SSM.
- **EC2 instance role** (`app-skeleton-dev-ec2-role` in the development environment) — attached to the EC2 instance through an instance profile. It enables the instance to register with Systems Manager, publish/ship logs through the configured CloudWatch Agent permissions, and pull application images from ECR.

The EC2 role should not be reused as the GitHub Actions role. Keeping the roles separate limits the permissions available to each component.

### GitHub role permissions

The GitHub deployment role requires:

- `ecr:GetAuthorizationToken` for registry authentication (this action uses `Resource: "*"`).
- ECR upload/publish actions such as `ecr:BatchCheckLayerAvailability`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, and `ecr:PutImage`, scoped to the application's ECR repository.
- SSM actions to send the remote command and read its invocation status/output. Scope these permissions to the specific SSM document and EC2 instance wherever the action/resource authorization model permits.

The policy is defined as an IAM inline policy on `GitHubActionsDeployRole`. Review the live policy in IAM before deploying if it has changed from the configuration documented here.

---

## Deployment to EC2 through SSM

The workflow sends an SSM command to the EC2 instance using the AWS Systems Manager `AWS-RunShellScript` document.

The remote command performs these operations:

1. Enables strict shell error handling so a failed command stops the remote script.
2. Uses the EC2 instance role to request an ECR authorization password.
3. Logs Docker into the ECR registry.
4. Pulls the image identified by the workflow's commit-SHA tag.
5. Removes the existing container named `app-skeleton` if one is running.
6. Starts the new container, mapping host port `3000` to container port `3000`.
7. Supplies the runtime values `APP_ENV`, `APP_VERSION`, `APP_REGION`, `INSTANCE_ID`, `DEPLOYMENT_ID`, `LOG_LEVEL`, and `PORT`.
8. Checks the service endpoints locally on the instance.
9. Writes container logs if verification fails and returns a non-zero exit status.

The GitHub runner records the SSM command ID and polls its invocation status. A successful SSM command is required for the workflow step to pass.

### Why SSM is used

SSM allows the deployment runner to execute commands on a managed EC2 instance without opening an inbound SSH port or storing an SSH private key in GitHub. The EC2 instance must be registered and show **Online** in Systems Manager. Its instance profile and network connectivity must allow it to communicate with Systems Manager endpoints and access ECR.

---

## Health and readiness verification

After the new container starts, the remote deployment script checks:

```bash
curl -fsS http://127.0.0.1:3000/api/health
curl -fsS http://127.0.0.1:3000/api/ready
```

The script retries the checks for a limited period. If both endpoints respond successfully, the remote deployment reports success. If the checks continue to fail, it prints the container logs and returns an error so the GitHub Actions workflow fails visibly.

The checks run locally from EC2. They do not require the GitHub runner to access the instance's public address for post-deployment verification.

To verify from your own workstation after deployment, use the current application address shown by Terraform (if the instance has a public address and the security group permits your source IP):

```bash
curl -i http://<EC2-PUBLIC-IP>:3000/api/health
curl -i http://<EC2-PUBLIC-IP>:3000/api/ready
```

Expected successful HTTP status: `200 OK` for both endpoints.

## Screenshots and deployment evidence

The following screenshots provide visual evidence of the application running on the EC2 instance and the GitHub Actions deployment workflow completing successfully. The image files are stored in `docs/images/` so GitHub can render them directly in this README.

### Live application dashboard

The dashboard screenshot shows the Ops Starter application accessible through the EC2 public address. It displays the service as live and ready, shows the `dev` environment and `ap-south-1` region, identifies the EC2 instance, and indicates that all three required runtime values are configured.

![Ops Starter application dashboard showing the live service and ready status](https://github.com/user-attachments/assets/83e0a681-8227-4198-9f2c-08416388586c)

### Successful GitHub Actions deployment

The GitHub Actions screenshot shows a successful **Build and Deploy to AWS** run. The completed stages include Git SHA-256 configuration, source checkout, Node.js setup and validation, Docker image build, GitHub OIDC authentication, ECR login and image publishing, and deployment to EC2 through SSM.

![GitHub Actions workflow showing successful build, ECR push, and SSM deployment](https://github.com/user-attachments/assets/ef963d51-6fa7-4cb4-86c5-aed0655adfbc)

> These screenshots are deployment evidence from the development environment. They are illustrative records of the shown run and environment; they do not replace checking the latest workflow result, application endpoints, or AWS resource status.

---

## GitHub repository variables

Add the following under **Repository → Settings → Secrets and variables → Actions → Variables**.

| Variable | Example value | Description |
|---|---|---|
| `AWS_REGION` | `ap-south-1` | Region containing the ECR repository and EC2 instance. |
| `AWS_ROLE_ARN` | `arn:aws:iam::<account-id>:role/GitHubActionsDeployRole` | IAM role assumed by GitHub Actions through OIDC. Use the actual role ARN from your account. |
| `ECR_REPOSITORY` | `app-skeleton/dev` | ECR repository name, including the project/environment path. |
| `EC2_INSTANCE_ID` | `<EC2-instance-id>` | EC2 target for the SSM deployment command. |

These values identify AWS resources and are not passwords. Do not store long-lived AWS access keys in repository variables. The workflow uses OIDC for temporary credentials.

The role trust policy must be configured for the actual GitHub OIDC `sub` claim of the intended repository and branch. A push to another repository or branch should not be allowed to assume this deployment role unless explicitly authorized.

---

## Initial setup and deployment

The following is an overview for setting up a development environment. Review the Terraform plan and security settings for your own AWS account before applying.

### 1. Clone the repository

```bash
git clone <your-fork-url>
cd APP-SKELETON
git checkout feature/vishnu-devops-readiness
```

### 2. Run locally

```bash
cp .env.example .env
npm install
npm start
```

Verify `/api/health` and `/api/ready` locally.

### 3. Build and test the Docker image

```bash
docker build -t app-skeleton:local .
docker run --rm -p 3000:3000 \
  -e APP_ENV=dev \
  -e APP_VERSION=local \
  -e APP_REGION=ap-south-1 \
  -e INSTANCE_ID=local-test \
  -e DEPLOYMENT_ID=local-test \
  -e LOG_LEVEL=info \
  -e PORT=3000 \
  app-skeleton:local
```

### 4. Provision AWS resources

```bash
cd terra_infra
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

Check the created ECR repository, EC2 instance, security group, IAM instance profile, and CloudWatch log group in the AWS console or with Terraform outputs.

### 5. Configure the GitHub OIDC provider and deployment role

- Create or reuse the IAM OIDC provider with URL `https://token.actions.githubusercontent.com` and audience `sts.amazonaws.com`.
- Create `GitHubActionsDeployRole` with a trust policy restricted to the required repository and branch.
- Attach a least-privilege policy for ECR image publishing and SSM deployment.
- Keep the EC2 instance role separate and grant it ECR pull and SSM managed-instance permissions.
- Ensure the role's trust policy subject matches the actual GitHub OIDC claim.

### 6. Add GitHub repository variables

Configure `AWS_REGION`, `AWS_ROLE_ARN`, `ECR_REPOSITORY`, and `EC2_INSTANCE_ID` as described above.

### 7. Push to the configured deployment branch

```bash
git add .
git commit -m "Describe your change"
git push origin feature/vishnu-devops-readiness
```

GitHub Actions then runs the workflow. Open the repository's **Actions** tab to follow each step and inspect logs if a step fails.

---

## Operational commands

### GitHub Actions

- View workflow runs from the repository's **Actions** tab.
- Open a run and expand the failed step to view its logs.
- A failed run should be diagnosed at the first failed step; later skipped steps are usually consequences of that failure.

### ECR

List images in the repository:

```bash
aws ecr describe-images \
  --repository-name app-skeleton/dev \
  --region ap-south-1 \
  --output table
```

Authenticate Docker from a machine with AWS CLI permissions:

```bash
aws ecr get-login-password --region ap-south-1 \
  | docker login --username AWS --password-stdin \
    <account-id>.dkr.ecr.ap-south-1.amazonaws.com
```

### SSM

Check managed instance status:

```bash
aws ssm describe-instance-information \
  --region ap-south-1 \
  --query 'InstanceInformationList[*].[InstanceId,PingStatus,PlatformName]' \
  --output table
```

Start an interactive SSM session:

```bash
aws ssm start-session \
  --target <EC2-instance-id> \
  --region ap-south-1
```

The Session Manager Plugin must be installed on the local workstation for interactive sessions.

### EC2 container

Run these commands inside an SSM session:

```bash
sudo docker ps
sudo docker logs --tail 100 app-skeleton
sudo docker inspect app-skeleton
```

### CloudWatch

The Terraform configuration creates a log group for the development application and sets a retention period. The EC2 bootstrap script installs the CloudWatch Agent and configures collection of system/cloud-init logs and Docker container log files. Check the log group configured by Terraform for incoming log streams and recent events.

---

## Security considerations

1. **No long-lived AWS keys in GitHub.** Use OIDC and temporary role credentials.
2. **Least privilege.** Scope ECR publishing to the application repository. Scope SSM deployment access to the deployment document and target EC2 instance where supported. Avoid `AdministratorAccess` for GitHub Actions.
3. **Protect the OIDC trust policy.** Limit the trusted subject to the expected repository and branch. Do not use broad subject wildcards merely to make authentication work.
4. **Protect runtime configuration.** Do not commit `.env`, `terraform.tfvars`, state files, AWS credentials, or tokens.
5. **Restrict application ingress.** The current `allowed_app_cidr` default in `variables.tf` is `0.0.0.0/0`, which makes the application port reachable from any IPv4 address when applied as-is. Before using this configuration, set it to a trusted source range (for a single developer workstation, your current public IP with `/32`) or place the service behind an appropriately configured load balancer. Do not leave port `3000` open to the entire internet for a production service.
6. **Use SSM rather than SSH for deployment.** This avoids exposing SSH solely for CI/CD and avoids storing a private key in GitHub.
7. **Review image scanning and retention.** ECR image scanning is enabled on push and the lifecycle policy limits the number of retained images. Confirm the retention count and scanning findings meet the environment's needs.
8. **Review IAM and organization restrictions.** An explicit AWS Organizations SCP deny can override an IAM allow. Make policy changes only with the organization's administrator and without weakening organization-wide safeguards.
9. **Keep diagnostic output safe.** The OIDC diagnostic step should print only `iss`, `aud`, and `sub`; never print the full identity token or authorization header.

## Rollback and recovery

The current deployment script pulls the new image, removes the existing `app-skeleton` container, and starts the new image. It verifies health and readiness afterwards.

**Current limitation:** the workflow does not yet automatically restore the previous container if the new container fails its health/readiness checks. A failure is reported to GitHub Actions, and the container logs are printed, but the previous container has already been removed.

A production-ready rollback enhancement should:

1. Record the currently deployed image URI before changing the container.
2. Pull and start the candidate image without discarding the previous version prematurely (for example, use a second container name or an atomic traffic switch).
3. Run health and readiness checks against the candidate.
4. Switch traffic only after the candidate passes checks.
5. If validation fails, keep or restore the previous known-good image and report deployment failure.
6. Retain prior commit-SHA image tags in ECR long enough to support rollback.

Until that enhancement is implemented, a manual recovery can redeploy a previously successful ECR image tag through SSM. Use the exact prior commit-SHA tag and verify both endpoints afterwards.

---

## Troubleshooting

| Symptom | Likely area to inspect | Checks |
|---|---|---|
| Git checkout fails with an object-format mismatch | Git SHA-256 initialization order | Ensure `git config --global init.defaultObjectFormat sha256` runs before `actions/checkout`. |
| Git fetch cannot find a remote commit | Branch/commit availability and checkout ref | Confirm the commit exists on the pushed branch using `git ls-remote origin refs/heads/<branch>`. Inspect the checkout log. |
| OIDC role assumption is denied | Token claims and IAM trust policy | Compare actual `iss`, `aud`, and `sub` claims with the IAM OIDC provider and role trust policy. Also check for explicit AWS Organizations SCP denies. |
| ECR login fails | ECR authentication permission, registry, or region | Check `ecr:GetAuthorizationToken`, AWS region, account/registry, and OIDC role credentials. |
| ECR push returns `403 Forbidden` | Repository-scoped ECR permissions or explicit deny | Check upload/manifest actions, repository ARN, repository policy, permissions boundary, and SCPs. |
| SSM `SendCommand` is denied | GitHub role policy or SSM resource authorization | Check `ssm:SendCommand` permission for the SSM document and target instance, and check for explicit denies. |
| EC2 is not a managed SSM node | Instance profile, SSM Agent, network | Confirm the EC2 instance profile includes `AmazonSSMManagedInstanceCore`, the SSM Agent is running, and the instance can reach Systems Manager endpoints. |
| EC2 cannot pull from ECR | EC2 instance role and network | Confirm ECR pull actions are allowed on the EC2 role and the instance can reach ECR endpoints. |
| Container exits or readiness fails | Runtime configuration or application/container logs | Run `sudo docker logs app-skeleton`, check environment variables, port mapping, and both API endpoints. |
| Public endpoint is unreachable | Security group, instance state, public address, container | Confirm the instance is running, the container binds to port 3000, the public address is current, and inbound access is intentionally allowed from the test source. |

---

## Current implementation notes

- The configured development region is `ap-south-1`.
- The application listens on port `3000` in the current deployment configuration.
- The ECR image is tagged with the Git commit SHA for traceability.
- GitHub Actions uses OIDC for AWS authentication; the workflow does not require static AWS access keys.
- EC2 deployments are performed with Systems Manager Run Command rather than SSH.
- The post-deployment checks run on the EC2 instance against `127.0.0.1:3000`.
- The health and readiness endpoints were verified from the developer workstation with HTTP `200 OK` after a successful deployment.
- The current deployment implementation replaces the existing container before validating the replacement; automated rollback is a planned improvement, not a currently implemented feature.

---
