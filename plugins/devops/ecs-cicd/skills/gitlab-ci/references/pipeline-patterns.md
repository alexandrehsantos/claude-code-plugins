# Advanced Pipeline Patterns

## Monorepo with Multiple ECS Services

When a single repo deploys multiple ECS services, use `rules:changes` to build only what changed:

```yaml
stages:
  - test
  - build
  - deploy

.build-template:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - apk add --no-cache aws-cli
    - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY

build-api:
  extends: .build-template
  variables:
    SERVICE_DIR: services/api
    IMAGE: "${ECR_REGISTRY}/api"
  script:
    - docker build -t $IMAGE:$CI_COMMIT_SHA $SERVICE_DIR
    - docker push $IMAGE:$CI_COMMIT_SHA
  rules:
    - changes:
        - services/api/**/*
        - shared/**/*

build-worker:
  extends: .build-template
  variables:
    SERVICE_DIR: services/worker
    IMAGE: "${ECR_REGISTRY}/worker"
  script:
    - docker build -t $IMAGE:$CI_COMMIT_SHA $SERVICE_DIR
    - docker push $IMAGE:$CI_COMMIT_SHA
  rules:
    - changes:
        - services/worker/**/*
        - shared/**/*
```

## Blue/Green with CodeDeploy

For zero-downtime production deploys using AWS CodeDeploy:

```yaml
deploy-production-blue-green:
  stage: deploy-production
  image: amazon/aws-cli:latest
  script:
    - |
      # Register new task definition
      NEW_REVISION=$(aws ecs register-task-definition \
        --cli-input-json file://task-definition.json \
        --query 'taskDefinition.taskDefinitionArn' \
        --output text)
    - |
      # Create CodeDeploy deployment
      DEPLOYMENT_ID=$(aws deploy create-deployment \
        --application-name $CODEDEPLOY_APP \
        --deployment-group-name $CODEDEPLOY_GROUP \
        --revision '{"revisionType":"AppSpecContent","appSpecContent":{"content":"{\"version\":0.0,\"Resources\":[{\"TargetService\":{\"Type\":\"AWS::ECS::Service\",\"Properties\":{\"TaskDefinition\":\"'$NEW_REVISION'\",\"LoadBalancerInfo\":{\"ContainerName\":\"app\",\"ContainerPort\":8080}}}}]}"}}' \
        --query 'deploymentId' \
        --output text)
    - echo "CodeDeploy deployment $DEPLOYMENT_ID started"
    - aws deploy wait deployment-successful --deployment-id $DEPLOYMENT_ID
  when: manual
  allow_failure: false
  only:
    - main
```

## Matrix Builds for Multiple Environments

```yaml
.deploy-matrix:
  stage: deploy
  image: amazon/aws-cli:latest
  script:
    - |
      aws ecs update-service \
        --cluster $CLUSTER \
        --service $SERVICE \
        --task-definition $TASK_FAMILY \
        --force-new-deployment
    - aws ecs wait services-stable --cluster $CLUSTER --services $SERVICE

deploy-sandbox-api:
  extends: .deploy-matrix
  variables:
    CLUSTER: sandbox-cluster
    SERVICE: api-service
    TASK_FAMILY: api-task
  environment: sandbox
  only:
    - develop

deploy-sandbox-worker:
  extends: .deploy-matrix
  variables:
    CLUSTER: sandbox-cluster
    SERVICE: worker-service
    TASK_FAMILY: worker-task
  environment: sandbox
  only:
    - develop
```

## Rollback Stage

```yaml
rollback-production:
  stage: rollback
  image: amazon/aws-cli:latest
  script:
    - |
      PREVIOUS_TASK_DEF=$(aws ecs describe-services \
        --cluster $CLUSTER \
        --services $SERVICE \
        --query 'services[0].deployments[1].taskDefinition' \
        --output text)
    - |
      aws ecs update-service \
        --cluster $CLUSTER \
        --service $SERVICE \
        --task-definition $PREVIOUS_TASK_DEF \
        --force-new-deployment
    - aws ecs wait services-stable --cluster $CLUSTER --services $SERVICE
    - echo "Rolled back to $PREVIOUS_TASK_DEF"
  when: manual
  allow_failure: true
  only:
    - main
```

## Docker Build Optimization

### Multi-stage with cache

```yaml
build-optimized:
  stage: build
  script:
    - docker pull $IMAGE:latest || true
    - |
      docker build \
        --cache-from $IMAGE:latest \
        --build-arg BUILDKIT_INLINE_CACHE=1 \
        -t $IMAGE:$CI_COMMIT_SHA \
        -t $IMAGE:latest \
        .
    - docker push $IMAGE:$CI_COMMIT_SHA
    - docker push $IMAGE:latest
```

### Kaniko (no Docker-in-Docker)

```yaml
build-kaniko:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.9.0-debug
    entrypoint: [""]
  script:
    - |
      /kaniko/executor \
        --context $CI_PROJECT_DIR \
        --dockerfile $CI_PROJECT_DIR/Dockerfile \
        --destination $IMAGE:$CI_COMMIT_SHA \
        --destination $IMAGE:latest \
        --cache=true \
        --cache-repo=$ECR_REGISTRY/cache
```

## Pipeline with CDK Deploy

When using CDK to manage ECS infrastructure:

```yaml
cdk-deploy-sandbox:
  stage: deploy-sandbox
  image: node:20-alpine
  before_script:
    - npm ci
    - npx cdk --version
  script:
    - npx cdk diff --profile sandbox
    - npx cdk deploy --profile sandbox --require-approval never
  only:
    - develop

cdk-deploy-production:
  stage: deploy-production
  image: node:20-alpine
  before_script:
    - npm ci
  script:
    - npx cdk diff --profile production
    - npx cdk deploy --profile production --require-approval never
  when: manual
  allow_failure: false
  only:
    - main
```
