# Simple Todo — Spring Boot + AWS CI/CD practice

A minimal todo app used to practice a full pipeline: build → test → containerize → push to ECR → run on ECS (EC2).

- **App:** Java 17, Spring Boot 3, Thymeleaf UI, JPA + in-memory H2 (data resets on restart).
- **CI:** GitHub Actions runs `mvn verify` (build + tests) on every push/PR.
- **CD:** On push to `main`, GitHub Actions builds a Docker image, pushes it to **ECR**, and redeploys the **ECS-on-EC2** service.
- **Infra:** One **CloudFormation** template provisions ECR + ECS cluster + a single EC2 host + IAM + security group.

```
Browser ──http://<ec2-ip>:8080──> EC2 instance (ECS host) ──runs──> todo container
                                        ▲
GitHub push to main ─> CI (test) ─> CD (build image) ─> ECR ─pull─┘
```

## Project layout

```
pom.xml                         Maven build
Dockerfile                      Multi-stage build (Maven -> JRE)
src/main/java/...               App code (entity, repo, controller)
src/main/resources/templates/   Thymeleaf UI (index.html)
src/test/java/...               MockMvc tests
infra/todo-infra.yaml           CloudFormation (ECR + ECS + EC2 + IAM)
.github/workflows/ci.yml        Build + test
.github/workflows/cd.yml        Build image -> ECR -> redeploy ECS
```

## Run locally

```bash
mvn spring-boot:run
# open http://localhost:8080
```

Or with Docker:

```bash
docker build -t todo .
docker run -p 8080:8080 todo
```

---

## Deploy to AWS

### Step 1 — Create the infrastructure (CloudFormation)

You need a **default VPC** with a **public subnet** (every AWS account has one by default). Find their IDs:

```bash
# VPC id
aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text

# a subnet id in that VPC
aws ec2 describe-subnets --filters Name=vpc-id,Values=<VPC_ID> \
  --query 'Subnets[0].SubnetId' --output text
```

Deploy the stack:

```bash
aws cloudformation deploy \
  --stack-name todo \
  --template-file infra/todo-infra.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides VpcId=<VPC_ID> SubnetId=<SUBNET_ID>
```

> The ECS service starts with **0 running tasks** until the first image is pushed (Step 3) — that's expected. The `todo-app` ECR repo is created empty here.

See the outputs (ECR URI, app URL, etc.) any time:

```bash
aws cloudformation describe-stacks --stack-name todo \
  --query 'Stacks[0].Outputs' --output table
```

### Step 2 — Wire up GitHub Actions credentials

In your GitHub repo: **Settings → Secrets and variables → Actions → New repository secret**, add:

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | An IAM user's access key |
| `AWS_SECRET_ACCESS_KEY` | That user's secret key |

The IAM user needs permission for ECR push + `ecs:UpdateService`/`ecs:DescribeServices`. For practice, the managed policies `AmazonEC2ContainerRegistryPowerUser` + `AmazonECS_FullAccess` are enough.

If your region is **not** `us-east-1`, edit `AWS_REGION` at the top of `.github/workflows/cd.yml`. The `ECR_REPOSITORY`, `ECS_CLUSTER`, and `ECS_SERVICE` values already match the CloudFormation stack.

### Step 3 — Deploy the app

Push to `main` (or run the **CD** workflow manually from the Actions tab). The pipeline will:

1. Build the Docker image and push `:latest` + `:<git-sha>` to ECR.
2. `aws ecs update-service --force-new-deployment` so ECS pulls the new image.
3. Wait for the service to stabilize.

Then open the `AppUrl` from the stack outputs: `http://<ec2-public-ip>:8080`.

### Tear down (avoid charges)

```bash
aws cloudformation delete-stack --stack-name todo
```

---

## How the pieces map to what you wanted to practice

| Service | Role in this project |
|---|---|
| **ECR** | Stores the Docker image the CD pipeline builds |
| **ECS** | Orchestrates/runs the container as a service |
| **EC2** | The actual host the ECS task runs on (in the cluster) |
| **CloudFormation** | Infrastructure-as-code for everything above |
| **GitHub Actions** | CI (test) + CD (build, push, deploy) |

**Left out on purpose (kept it simple):** S3 and API Gateway aren't needed for an IP-accessible single container. Easy add-ons later if you want to practice them: put a static copy of the UI or the CF templates in **S3**, or front the EC2 IP with an **API Gateway** HTTP API proxy.

## Notes & possible next steps

- **`latest` tag + force-new-deployment** keeps CD tiny. A more production-like approach registers a new task-definition revision per commit (immutable image tags) — a good next exercise.
- **Data is in-memory** — restarting the container clears todos. Swap H2 for DynamoDB or RDS to persist.
- **Security:** the security group opens `8080` and `22` to the world for simplicity. Lock these down for anything real, and consider GitHub OIDC instead of long-lived AWS keys.
