# IaC authoring & review (Terraform, CDK, CloudFormation)

## First figure out which tool the repo already uses

Look for `*.tf`/`*.tf.json` (Terraform), `cdk.json` + a `lib/`or `stacks/` directory (CDK),
or `template.yaml`/`template.json` with `AWSTemplateFormatVersion` (CloudFormation). Match
the existing tool — don't propose a rewrite in a different IaC framework because you have a
preference; that's a multi-week migration disguised as a code review.

## Reviewing existing IaC

Read the actual resource definitions, not just the diff — a "small" change to a security
group or IAM policy can be the whole story. Check for:

- **State risk**: does this change force a resource replacement (`terraform plan` shows
  `-/+`)? Replacement of a stateful resource (RDS, EBS-backed instance without a snapshot,
  anything holding data) is a red flag — call it out explicitly before anyone applies.
- **Hardcoded values that should be variables/data sources**: account IDs, AMI IDs (use
  `data "aws_ami"` lookups or SSM parameter references instead — a hardcoded AMI ID rots the
  moment AWS deprecates it), hardcoded ARNs across environments.
- **IAM scope**: `Resource: "*"` or `Action: "*"` on anything besides a handful of read-only
  service-linked roles. Ask "does this role actually need every action in this service, or
  just the 3 it calls?"
- **Public exposure**: `0.0.0.0/0` on ingress rules, S3 buckets without `block_public_access`,
  RDS with `publicly_accessible = true`. These are the ones that turn into 2am pages.
- **Tagging/ownership**: is there a way to tell whose resource this is and what it costs?
  Missing tags aren't a blocker but are worth one line.
- **Module boundaries**: is this repeating a pattern that exists elsewhere in the repo as a
  module already? Point at the existing module rather than approving a copy-paste.

## Writing new IaC

Reach for the smallest thing that's correct, in this order: an existing module in the repo →
a well-known AWS-provided/community module (e.g. `terraform-aws-modules/vpc/aws`) → hand-rolled
resources. Hand-rolling a VPC or an EKS cluster from scratch when a maintained module already
covers it is the over-engineering direction, not the safe one — those modules encode years of
edge cases (subnet math, NAT gateway placement, IAM for cluster autoscaling) that are easy to
get subtly wrong by hand.

Default to remote state with locking (S3 + DynamoDB lock table for Terraform, or the
CDK/CloudFormation-managed equivalent) — local state files are a footgun the moment more than
one person touches the stack.

For containers (ECS/EKS) in IaC: get the task role vs. execution role distinction right —
execution role is what ECS itself uses to pull the image and write logs, task role is what
your application code assumes at runtime. A common bug is granting app permissions (e.g. S3
read) to the execution role instead of the task role, which silently does nothing.

## Before recommending `apply`/`deploy`

Always mean to run (or ask the user to run) `terraform plan`, `cdk diff`, or
`aws cloudformation deploy --no-execute-changeset` first and read the actual output. Narrate
what the plan shows in plain terms ("this will replace the RDS instance", "this only adds
one new IAM policy") rather than assuming the diff matches intent.
