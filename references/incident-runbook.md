# Production incident troubleshooting on AWS

## Triage order

Work from "what changed" before "what's broken" — most incidents are caused by a recent
deploy, a config change, or an external dependency, not spontaneous decay. Ask or check:

1. **What changed recently?** Last deploy time, last IaC apply, any autoscaling event, any
   AWS-side event (check the [AWS Health Dashboard](https://health.aws.amazon.com/health/status)
   for regional issues before assuming it's your code).
2. **What does the error actually say?** Pull the real error from CloudWatch Logs
   (`aws logs tail /aws/... --follow` or Logs Insights query) rather than working from a
   symptom description like "it's slow" or "it's down".
3. **Where in the request path is it failing?** ALB → target group → service → downstream
   (RDS/DynamoDB/external API). Check ALB target group health first — it tells you in one
   command whether the problem is "nothing is healthy" (app-level) vs. "app is healthy but
   still slow/erroring" (downstream or code-level).

## Fast checks by symptom

- **503s from the ALB**: target group health (`aws elbv2 describe-target-health`). Zero
  healthy targets means the app isn't starting or is failing its health check path — check
  the actual health check URL/port match what the app serves.
- **Service won't start (ECS/EKS)**: `aws ecs describe-tasks` / `kubectl describe pod` for the
  actual stopped-reason/exit code before guessing. `CannotPullContainerError` = ECR
  permissions or image tag doesn't exist. `OutOfMemoryError` = task/pod memory limit too low
  for what changed. Exit code 137 = OOM-killed.
- **Sudden latency spike**: CloudWatch metrics for the datastore first (RDS `CPUUtilization`,
  `FreeableMemory`, `DatabaseConnections` — connection pool exhaustion is a frequent cause
  that looks like "everything is slow" from the app side). Then check for a Lambda cold-start
  pattern if the path includes Lambda inside a VPC.
- **Intermittent errors, no obvious pattern**: check if it correlates with AZ — a single bad
  AZ (networking, degraded instance) produces exactly this signature. Compare error rate by
  AZ if the load balancer/logs support it.
- **"It was working, now IAM errors everywhere"**: check for a recent policy change and
  remember IAM policy changes can take up to a minute or two to propagate — don't chase a
  ghost if the fix was already applied and it just hasn't propagated yet.
- **DNS/connectivity failures after infra change**: check security group rules and NACLs in
  that order (SG is stateful and usually the actual blocker; NACL is stateless and rarer but
  worth a quick check if SG looks fine).

## Once you find the cause

State the fix and the blast radius of applying it before doing it — an incident is exactly
the moment where the pressure to move fast makes it easiest to skip the plan/diff step. Read
"Ground rules" in the main SKILL.md; it applies doubly under incident pressure, not less.

After the immediate fix, name one line of what monitoring/alarm (if any) should have caught
this sooner — that's the actual root-cause fix, not just today's patch.
