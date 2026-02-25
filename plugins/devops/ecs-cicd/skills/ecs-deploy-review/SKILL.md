---
name: ecs-deploy-review
description: This skill should be used when the user asks to "review my deploy", "check task definition", "review ECS config", "validate before deploy", "review service config", "check my pipeline before deploying", or mentions reviewing ECS/deploy configurations before pushing to any environment. Provides a systematic review checklist for ECS deployment safety.
---

# ECS Deploy Review

Systematic review of ECS task definitions, service configurations, and pipeline configs before deployment to any environment.

## Review Checklist

Run through each section before approving a deploy.

### 1. Task Definition Review

Verify these fields in the task definition JSON or CDK construct:

| Field | Check |
|-------|-------|
| `image` | Points to correct ECR repo and tag (not `latest` in production) |
| `cpu` / `memory` | Appropriate for the workload, matches Fargate valid combinations |
| `environment` | No hardcoded secrets, all env vars reference SSM/Secrets Manager |
| `secrets` | ARNs point to correct account (sandbox vs production) |
| `logConfiguration` | CloudWatch log group exists, retention set |
| `healthCheck` | Command, interval, retries are reasonable |
| `portMappings` | containerPort matches application listen port |
| `executionRoleArn` | Has ECR pull + CloudWatch logs + Secrets Manager read permissions |
| `taskRoleArn` | Has only the permissions the application needs (least privilege) |

**Fargate valid CPU/memory combinations:**

| CPU (units) | Memory (MiB) |
|-------------|-------------|
| 256 | 512, 1024, 2048 |
| 512 | 1024 - 4096 |
| 1024 | 2048 - 8192 |
| 2048 | 4096 - 16384 |
| 4096 | 8192 - 30720 |

### 2. Service Configuration Review

| Field | Check |
|-------|-------|
| `desiredCount` | Appropriate for expected load |
| `deploymentConfiguration` | `minimumHealthyPercent` >= 50, `maximumPercent` >= 200 |
| `deploymentCircuitBreaker` | Enabled with `rollback: true` for production |
| `networkConfiguration` | Correct subnets (private for tasks), correct security groups |
| `loadBalancers` | Target group ARN matches correct ALB, container port correct |
| `platformVersion` | `LATEST` or specific version, not outdated |
| `enableExecuteCommand` | `false` in production unless debugging |

### 3. Pipeline Configuration Review

| Check | Details |
|-------|---------|
| Production gate | `when: manual` with `allow_failure: false` |
| Branch protection | Deploy only from `develop` (sandbox) and `main` (production) |
| Image tag | Uses `$CI_COMMIT_SHA`, never `latest` for deploys |
| Rollback plan | Pipeline has rollback stage or circuit breaker is enabled |
| Secret management | All credentials via CI/CD variables, not hardcoded |
| Region consistency | `AWS_DEFAULT_REGION` matches target environment |
| Account isolation | Sandbox and production use different AWS credentials |

### 4. Cross-Account Safety

Verify environment isolation:

- Sandbox uses account `111111111111`
- Production uses account `222222222222`
- IAM roles are scoped to the correct account
- ECR image was pushed to the correct registry
- SSM parameters and Secrets Manager ARNs match the target account

## Red Flags

Stop the deploy if any of these are found:

- Hardcoded AWS credentials or secrets in task definition
- `latest` tag used for production deploy
- Missing health check on the container
- `executionRoleArn` with `AdministratorAccess`
- Production deploy without `when: manual`
- Cross-account ARN mismatch (sandbox ARN in production config)
- Security group with `0.0.0.0/0` inbound on task ports
- No deployment circuit breaker in production

## Review Output Format

After reviewing, provide:

1. **Status**: SAFE / NEEDS FIXES / BLOCKED
2. **Issues found** (if any): severity + description + fix
3. **Recommendation**: proceed or fix first
