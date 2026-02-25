---
name: gitlab-ci
description: This skill should be used when the user asks to "create a gitlab-ci.yml", "generate a pipeline", "add a deploy stage", "configure CI/CD for ECS", "setup ECR push pipeline", "add pipeline stages", or mentions ".gitlab-ci.yml" in the context of ECS deployments. Provides optimized GitLab CI/CD pipeline templates for AWS ECS Fargate workloads.
---

# GitLab CI/CD for AWS ECS

Generate and maintain `.gitlab-ci.yml` pipelines optimized for AWS ECS Fargate deployments with ECR as container registry.

## Pipeline Structure

Standard ECS pipeline follows this stage order:

```yaml
stages:
  - lint
  - test
  - build
  - push
  - deploy-sandbox
  - deploy-production
```

## Stage Templates

### Docker Build + ECR Push

```yaml
variables:
  AWS_DEFAULT_REGION: sa-east-1
  DOCKER_BUILDKIT: "1"

.ecr-login: &ecr-login
  - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY

build-and-push:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  variables:
    ECR_REGISTRY: "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_DEFAULT_REGION}.amazonaws.com"
    IMAGE: "${ECR_REGISTRY}/${CI_PROJECT_NAME}"
  before_script:
    - apk add --no-cache aws-cli
    - *ecr-login
  script:
    - docker build --cache-from $IMAGE:latest -t $IMAGE:$CI_COMMIT_SHA -t $IMAGE:latest .
    - docker push $IMAGE:$CI_COMMIT_SHA
    - docker push $IMAGE:latest
  only:
    - develop
    - main
```

### ECS Deploy

```yaml
.ecs-deploy:
  image: amazon/aws-cli:latest
  script:
    - |
      TASK_DEF=$(aws ecs describe-task-definition \
        --task-definition $TASK_FAMILY \
        --query 'taskDefinition' \
        --output json)
    - |
      NEW_TASK_DEF=$(echo $TASK_DEF | jq \
        --arg IMAGE "$ECR_REGISTRY/$CI_PROJECT_NAME:$CI_COMMIT_SHA" \
        '.containerDefinitions[0].image = $IMAGE |
         del(.taskDefinitionArn, .revision, .status, .requiresAttributes, .compatibilities, .registeredAt, .registeredBy)')
    - |
      NEW_REVISION=$(aws ecs register-task-definition \
        --cli-input-json "$NEW_TASK_DEF" \
        --query 'taskDefinition.taskDefinitionArn' \
        --output text)
    - |
      aws ecs update-service \
        --cluster $CLUSTER \
        --service $SERVICE \
        --task-definition $NEW_REVISION \
        --force-new-deployment
    - aws ecs wait services-stable --cluster $CLUSTER --services $SERVICE

deploy-sandbox:
  extends: .ecs-deploy
  stage: deploy-sandbox
  variables:
    AWS_PROFILE: sandbox
    CLUSTER: sandbox-cluster
    SERVICE: my-service
    TASK_FAMILY: my-task
  environment:
    name: sandbox
  only:
    - develop

deploy-production:
  extends: .ecs-deploy
  stage: deploy-production
  variables:
    AWS_PROFILE: production
    CLUSTER: production-cluster
    SERVICE: my-service
    TASK_FAMILY: my-task
  environment:
    name: production
  when: manual
  allow_failure: false
  only:
    - main
```

## Critical Rules

These rules are non-negotiable when generating pipelines:

1. **Production deploys MUST use `when: manual`** with `allow_failure: false`
2. **Never hardcode secrets** in the YAML - use GitLab CI/CD variables ($AWS_ACCESS_KEY_ID, etc.)
3. **Never trigger pipelines on other people's branches** - use `only:` or `rules:` to restrict
4. **Never edit .gitlab-ci.yml while a pipeline is running** - check pipeline status first
5. **Never merge to main without asking** - only merge to develop from ops/ branches
6. **Use `glab api`** for any GitLab operations, never `glab mr create`

## Optimization Techniques

- **Docker layer caching**: Use `--cache-from` with the `latest` tag
- **Multi-stage Dockerfile**: Reduce final image size, faster ECR push
- **Parallel stages**: Run lint and test in parallel before build
- **`rules:changes`**: Only rebuild when Dockerfile or source code changes
- **DOCKER_BUILDKIT=1**: Faster builds with BuildKit

## AWS Account Reference

| Environment | Account ID | Profile | Region |
|-------------|-----------|---------|--------|
| Sandbox | 111111111111 | sandbox | sa-east-1 |
| Production | 222222222222 | production | sa-east-1 |

## Additional Resources

For detailed pipeline patterns and advanced configurations, consult:
- **`references/pipeline-patterns.md`** - Multi-service, monorepo, and matrix pipelines
- **`references/security-hardening.md`** - IAM roles, OIDC federation, secret management
