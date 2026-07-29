# CI/CD pipeline design & debugging (targeting AWS)

## Debugging a failing pipeline

Read the actual failing step's logs before theorizing — "the deploy failed" could mean the
build failed, tests failed, the AWS credentials/role expired, or the deploy step succeeded
but the health check after it didn't. Each has a completely different fix, so pin down which
stage first.

Common AWS-specific failure points, roughly in order of how often they bite:

- **Auth**: OIDC federation (GitHub Actions/GitLab → AWS role via `sts:AssumeRoleWithWebIdentity`)
  misconfigured trust policy — check the `sub` claim condition matches the actual repo/branch.
  Long-lived access keys in CI are themselves a finding worth flagging even if they're not
  the cause of today's failure.
- **Permissions**: the deploy role can push to ECR/S3 but can't do the specific action the new
  step needs (e.g. `ecs:UpdateService`, `cloudformation:CreateChangeSet`). IAM errors are
  usually explicit in the log — read the actual denied action rather than guessing.
- **Registry/version drift**: image tag `latest` deployed but ECS/EKS still running an old
  task def revision because nothing forced a new deployment — `aws ecs update-service
  --force-new-deployment` is the tell.
- **Health check timing**: deploy "succeeds" but the service flaps because the ALB/target
  group health check interval is shorter than the app's actual startup time.

## Designing a new pipeline

Default shape, adjust to what's already in the repo:

```
build → unit test → build image/artifact → push to ECR/S3 → deploy to staging →
smoke test → (manual gate or automated check) → deploy to prod → post-deploy verify
```

Decisions worth being deliberate about rather than defaulting blindly:

- **Auth method**: OIDC federation over long-lived IAM access keys stored as CI secrets —
  no credential to leak or rotate. Only fall back to access keys if the CI platform genuinely
  doesn't support OIDC.
- **Deploy strategy**: rolling (default, simplest), blue/green (when you need instant
  rollback and can afford double capacity briefly), canary (when you need gradual exposure
  and have the metrics to gate on). Don't reach for blue/green or canary by default — it's
  real infra cost and complexity that only pays off if rollback speed or blast-radius control
  actually matters for this service.
- **Rollback**: know the one command that undoes a bad deploy before you need it —
  previous task def revision (ECS), previous CDK/CloudFormation stack version, `kubectl
  rollout undo` (EKS), previous Lambda version alias. Write it down in the pipeline docs, not
  just in your head.
- **Secrets**: pull from Secrets Manager/SSM Parameter Store at deploy/runtime, never bake
  into the image or commit to the pipeline config.

## Containers in CI/CD

For ECS: prefer `register-task-definition` + `update-service` (or CDK/Terraform equivalents)
over hand-editing task defs via console — CI should own the task def as code so a rollback is
just redeploying the previous revision number.

For EKS: `kubectl apply` from CI needs a kubeconfig scoped via IAM (aws-auth ConfigMap or EKS
access entries) — check that the CI role is actually mapped to a Kubernetes RBAC role, that's
the most common "CI can auth to AWS but `kubectl` still gets 403" cause.
