# Security Hardening for ECS Pipelines

## GitLab CI/CD Variables

Never hardcode secrets. Use GitLab CI/CD variables (Settings > CI/CD > Variables):

| Variable | Type | Protected | Masked | Scope |
|----------|------|-----------|--------|-------|
| `AWS_ACCESS_KEY_ID` | Variable | Yes | Yes | production |
| `AWS_SECRET_ACCESS_KEY` | Variable | Yes | Yes | production |
| `SANDBOX_AWS_ACCESS_KEY_ID` | Variable | Yes | Yes | sandbox |
| `SANDBOX_AWS_SECRET_ACCESS_KEY` | Variable | Yes | Yes | sandbox |

Mark variables as **Protected** to only expose them on protected branches (main, develop).
Mark as **Masked** to prevent them from appearing in job logs.

## OIDC Federation (Recommended)

Eliminate long-lived AWS credentials entirely using GitLab OIDC:

```yaml
.aws-oidc:
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://gitlab.com
  before_script:
    - >
      STS=$(aws sts assume-role-with-web-identity
      --role-arn $AWS_ROLE_ARN
      --role-session-name "gitlab-ci-${CI_PROJECT_ID}-${CI_PIPELINE_ID}"
      --web-identity-token $GITLAB_OIDC_TOKEN
      --duration-seconds 3600
      --query 'Credentials'
      --output json)
    - export AWS_ACCESS_KEY_ID=$(echo $STS | jq -r '.AccessKeyId')
    - export AWS_SECRET_ACCESS_KEY=$(echo $STS | jq -r '.SecretAccessKey')
    - export AWS_SESSION_TOKEN=$(echo $STS | jq -r '.SessionToken')
```

IAM trust policy for the OIDC role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/gitlab.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "gitlab.com:sub": "project_path:GROUP/PROJECT:ref_type:branch:ref:main"
        }
      }
    }
  ]
}
```

## ECR Repository Policies

Restrict ECR push access to specific IAM roles:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCICDPush",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT_ID:role/gitlab-ci-role"
      },
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ]
    }
  ]
}
```

## Image Scanning

Enable ECR image scanning and fail pipeline on critical findings:

```yaml
scan-image:
  stage: scan
  image: amazon/aws-cli:latest
  script:
    - |
      aws ecr start-image-scan \
        --repository-name $CI_PROJECT_NAME \
        --image-id imageTag=$CI_COMMIT_SHA
    - |
      aws ecr wait image-scan-complete \
        --repository-name $CI_PROJECT_NAME \
        --image-id imageTag=$CI_COMMIT_SHA
    - |
      CRITICAL=$(aws ecr describe-image-scan-findings \
        --repository-name $CI_PROJECT_NAME \
        --image-id imageTag=$CI_COMMIT_SHA \
        --query 'imageScanFindings.findingSeverityCounts.CRITICAL' \
        --output text)
    - |
      if [ "$CRITICAL" != "None" ] && [ "$CRITICAL" != "0" ]; then
        echo "CRITICAL vulnerabilities found: $CRITICAL"
        exit 1
      fi
  allow_failure: false
```

## Least Privilege IAM Policies

### ECS Task Execution Role (minimum)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:sa-east-1:ACCOUNT_ID:log-group:/ecs/*"
    }
  ]
}
```

### CI/CD Deploy Role (minimum)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecs:RegisterTaskDefinition",
        "ecs:DescribeTaskDefinition",
        "ecs:DescribeServices",
        "ecs:UpdateService",
        "ecs:DescribeTasks",
        "iam:PassRole"
      ],
      "Resource": "*"
    }
  ]
}
```
