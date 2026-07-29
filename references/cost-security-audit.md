# Cost & security audits

These two are grouped because the same sweep through an account tends to surface both kinds
of findings, and a lot of cost waste and security exposure share a root cause: something
provisioned once and never revisited.

## Cost

Check in order of "biggest and easiest to confirm" first — don't start with a fine-grained
tagging analysis before ruling out the obvious:

- **Idle/oversized compute**: EC2 instances with near-zero CPU/network over the last 1-2
  weeks (CloudWatch metrics), stopped-but-not-terminated instances still holding EBS volumes,
  oversized instance types vs. actual utilization.
- **Orphaned storage**: unattached EBS volumes, old EBS snapshots with no retention policy,
  S3 buckets with no lifecycle policy accumulating old objects/versions, RDS snapshots kept
  indefinitely.
- **NAT Gateway cost**: often a top-3 line item people don't expect — check data transfer
  volume through it; sometimes it's traffic that could go through a VPC endpoint instead
  (S3/DynamoDB gateway endpoints are free and common to miss).
- **Load balancers/Elastic IPs provisioned but unused**: an unattached Elastic IP or an ALB
  with no registered targets is pure waste, easy to confirm, easy to fix.
- **Reserved/Savings Plan coverage vs. actual on-demand spend**: if steady-state usage is high
  and there's no commitment coverage, that's a real recommendation — but don't push this if
  usage is volatile/new, committing early on an unstable workload is the wrong trade.

Use Cost Explorer's grouping by service/tag to find the actual top spenders before proposing
fixes for a service that's 2% of the bill.

## Security

Check in rough order of exposure severity:

- **Public S3 buckets**: `aws s3api get-public-access-block` per bucket, and check bucket
  policies/ACLs directly — account-level Block Public Access doesn't override a bucket that
  has it explicitly disabled.
- **Overly permissive security groups**: ingress `0.0.0.0/0` on anything other than 80/443 on
  a public-facing ALB is worth flagging; SSH (22)/RDP (3389) open to the world is a same-day
  fix, not a backlog item.
- **IAM**: users/roles with `AdministratorAccess` or wildcard policies attached beyond what
  they need, IAM users with console access and no MFA, access keys older than ~90 days with no
  rotation, root account usage (should be ~never, and should have MFA if it exists at all).
- **Unencrypted data at rest**: RDS/EBS/S3 without encryption enabled — flag it, but note that
  fixing existing unencrypted resources often requires a rebuild/migration, not a toggle; say
  that up front so it isn't mistaken for a quick fix.
- **CloudTrail**: confirm it's enabled account-wide (or org-wide via Organizations) and
  logging to a bucket that isn't itself world-writable — an audit trail that can be tampered
  with isn't much of an audit trail.

## Containers

For ECS/EKS specifically: check for task/pod IAM roles broader than the app needs (same
least-privilege check as IaC review, but worth re-verifying against what's actually deployed,
not just what's defined in code — drift happens), and check whether container images come
from a scanned/trusted registry (ECR image scanning enabled) rather than unscanned public
images pulled straight from Docker Hub in prod.

## Presenting findings

Rank by (impact × ease of fix), not just severity — a $2k/month idle NAT Gateway with a
one-line fix belongs above a theoretical IAM tightening that needs a week of testing to avoid
breaking something. One line per finding: what it is, why it matters, the fix.
