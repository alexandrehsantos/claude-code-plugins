# Claude Code Plugins

A curated marketplace of [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugins organized by domain.

## Installation

```bash
# Add the marketplace
/plugin marketplace add alexandrehsantos/claude-code-plugins

# Install a plugin
/plugin install ecs-cicd@alexandrehsantos-plugins
```

## Plugins

### DevOps

| Plugin | Description | Agents | Skills |
|--------|-------------|--------|--------|
| [ecs-cicd](plugins/devops/ecs-cicd) | GitLab CI/CD + AWS ECS Fargate pipeline engineering | 2 | 2 |

## ecs-cicd

End-to-end tooling for GitLab CI/CD pipelines deploying to AWS ECS Fargate with ECR as container registry.

### Agents

**ecs-cicd-engineer** — Designs and implements `.gitlab-ci.yml` pipelines for ECS workloads. Handles Docker build optimization, ECR push, multi-environment deploys (sandbox/production), rolling updates, and blue/green via CodeDeploy. Enforces safety gates on production deploys.

**ecs-troubleshooter** — Read-only diagnostic agent for pipeline failures, ECS task crashes, stuck deployments, health check failures, and ECR auth errors. Outputs structured reports: root cause, evidence, fix, prevention.

### Skills

**gitlab-ci** — Ready-to-use `.gitlab-ci.yml` templates with stages for lint, test, build, ECR push, and ECS deploy. Triggered by requests to create or modify pipelines.

**ecs-deploy-review** — Pre-deployment safety checklist covering task definitions (CPU/memory validation, IAM roles, health checks), service configuration (circuit breaker, networking), pipeline config (manual gates, image tagging), and cross-account isolation. Flags red flags that should block a deploy.

### Reference Material

- **Pipeline Patterns** — Monorepo multi-service, blue/green with CodeDeploy, matrix builds, rollback stages, Docker cache optimization, Kaniko builds, CDK deploy integration
- **Security Hardening** — GitLab OIDC federation (no long-lived credentials), ECR repository policies, image vulnerability scanning, least-privilege IAM policies

## Configuration

The plugin ships with placeholder AWS account IDs (`111111111111`, `222222222222`). After installing, update your local copy or override via your project's `CLAUDE.md` with your actual account IDs and cluster names.

## Structure

```
plugins/
└── devops/           # DevOps & CI/CD
    └── ecs-cicd/
        ├── agents/
        │   ├── ecs-cicd-engineer.md
        │   └── ecs-troubleshooter.md
        └── skills/
            ├── ecs-deploy-review/
            │   └── SKILL.md
            └── gitlab-ci/
                ├── SKILL.md
                └── references/
                    ├── pipeline-patterns.md
                    └── security-hardening.md
```

Future plugins will be organized under their respective domains: `security/`, `aws/`, `observability/`, etc.

## Contributing

1. Fork the repo
2. Create your plugin under the appropriate `plugins/<category>/` directory
3. Follow the [Claude Code plugin structure](https://docs.anthropic.com/en/docs/claude-code/plugins)
4. Submit a PR

## License

MIT
