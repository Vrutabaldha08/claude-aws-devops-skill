# claude-aws-devops-skill

A [Claude Code](https://claude.com/claude-code) skill that makes Claude think and work like a
senior **AWS DevOps / SRE engineer**: reviewing and writing Infrastructure as Code (Terraform,
CDK, CloudFormation), designing or debugging CI/CD pipelines, troubleshooting production
incidents on AWS, and auditing accounts for cost waste or security gaps.

## What it covers

- **IaC review & authoring** — Terraform / CDK / CloudFormation, state-risk checks, IAM scope,
  public-exposure checks, module boundaries.
- **CI/CD pipelines** — debugging failing deploys, OIDC auth, rollback strategy, ECS/EKS
  release patterns.
- **Incident troubleshooting** — a triage order for AWS production issues (ALB/target group
  health, ECS/EKS failure signatures, RDS/Lambda latency causes, IAM propagation delays).
- **Cost & security audits** — idle compute, orphaned storage, public S3, over-permissive
  security groups and IAM, ranked by impact × ease of fix.

See [`SKILL.md`](SKILL.md) for the full instructions Claude follows, and the `references/`
folder for the detailed checklist behind each of the four situations above.

## Install

Copy this folder into your Claude Code skills directory as `aws-devops-engineer`:

```bash
git clone https://github.com/<your-username>/claude-aws-devops-skill.git ~/.claude/skills/aws-devops-engineer
```

Or if you already have the repo cloned elsewhere, symlink it instead:

```bash
ln -s /path/to/claude-aws-devops-skill ~/.claude/skills/aws-devops-engineer
```

Restart Claude Code (or start a new session) and the skill is available. Claude will pull it
in automatically for AWS infra, deploy, pipeline, incident, or cost/security questions — no
slash command needed.

## Example prompts

- "Is this Terraform safe to apply? \[paste plan/resource block\]"
- "Our ECS service started returning 503s right after the last deploy, what do I check first?"
- "Our AWS bill jumped 30% this month, where do I start looking?"
- "Why is our GitHub Actions deploy to ECS failing on the update-service step?"

## Contributing

Issues and PRs welcome — especially real incident patterns, IaC review checklist items, or
pipeline gotchas this is missing. Keep additions concrete and AWS-specific rather than generic
DevOps advice; the goal is that this skill knows something a generic assistant wouldn't.

## License

MIT — see [LICENSE](LICENSE).
