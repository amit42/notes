# 4.6 — Identity and Access Management (IAM)

> IAM is the single most important AWS service to understand. Every API call in AWS — every `S3:GetObject`, every `RDS:DescribeDBInstances`, every `EC2:RunInstances` — is mediated by IAM. Get IAM right and the rest is manageable. Get it wrong and you've either built a fortress that blocks legitimate work or a sieve that leaks everything.

## The IAM model

```
   ┌─────────────┐
   │  Principal  │  (user, role, federated identity, AWS service)
   └──────┬──────┘
          │ attempts
          ▼
   ┌─────────────┐
   │   Action    │  (e.g., s3:GetObject, dynamodb:Query)
   └──────┬──────┘
          │ on
          ▼
   ┌─────────────┐
   │  Resource   │  (e.g., arn:aws:s3:::my-bucket/path/*)
   └──────┬──────┘
          │
          ▼
   ┌─────────────┐
   │   Allowed   │  ← evaluated against attached policies
   │   or Denied │
   └─────────────┘
```

Every API request is evaluated: "is this principal allowed this action on this resource?"

## Principals

- **Root user** — the account creator. Has full access. **Never use day-to-day.** Lock down MFA; use IAM users / SSO instead.
- **IAM user** — a long-lived AWS identity. Username + password and/or access keys.
- **IAM role** — an identity that can be assumed (by users, services, or federated identities). No long-lived credentials.
- **Federated identity** — external IdP (Okta, AzureAD, Google) via OIDC/SAML. Maps to roles.
- **AWS service** — services like Lambda, EC2 assume roles via service-linked roles.

### Users vs roles in 2026

Modern best practice: **almost no IAM users.** Instead:

- Humans authenticate via **SSO** (IAM Identity Center, formerly AWS SSO) and assume roles.
- Workloads (EC2, ECS, Lambda, EKS Pods) assume roles via instance profiles / task roles / IRSA.
- Long-lived access keys are rare and audited.

This dramatically reduces credential leak risk.

## Policies

Policies are JSON documents granting (or denying) permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/path/*"
    },
    {
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "*"
    }
  ]
}
```

Each statement has:

- **Effect**: Allow or Deny.
- **Action**: API operations (`s3:GetObject`, `*` wildcard).
- **Resource**: ARNs the action applies to.
- **Condition** (optional): IP, time, MFA, tags, etc.

### Policy evaluation order

1. **Default deny** — nothing is allowed by default.
2. **Explicit Allow** — at least one matching Allow statement is needed.
3. **Explicit Deny wins** — even if there's an Allow, a Deny anywhere blocks.

```
   Decision = (
       no explicit Deny
       AND at least one explicit Allow
       AND not blocked by SCP, permission boundary, session policy
   )
```

### Policy types

| Type | Attached to | Use |
|---|---|---|
| **Identity-based** | User, group, role | What the principal can do. |
| **Resource-based** | S3 bucket, KMS key, SNS topic, etc | Who can act on this resource. |
| **Service Control Policy (SCP)** | Organization OU / account | Cap maximum permissions; for governance. |
| **Permissions boundary** | User / role | Max permissions for a principal (e.g., "even if you grant yourself admin, you can't exceed this"). |
| **Session policy** | Temporary session | Per-session restrictions. |
| **ACL** (legacy) | S3 objects | Per-object permissions. |

### AWS managed vs customer managed

- **AWS-managed policies** — pre-built (e.g., `AmazonS3ReadOnlyAccess`). Convenient but often too broad.
- **Customer-managed policies** — you write. Reusable, attachable to multiple identities.
- **Inline policies** — embedded in one identity. Avoid; not reusable.

## Roles in depth

A role is an identity with a trust policy ("who can assume me") and one or more permission policies ("what I can do").

```json
// Trust policy: who can assume this role
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}

// Permissions policy: what the role can do
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```

Now an EC2 instance can assume this role and get temporary creds to call `S3:GetObject`.

### EC2 instance profile

```bash
aws ec2 run-instances --iam-instance-profile Name=my-role-profile ...
```

The instance gets an instance profile (a wrapper around an IAM role). SDK / CLI on the instance automatically picks up temporary credentials from the EC2 metadata service.

### ECS task role

A role attached to a task definition. The container's SDK fetches credentials automatically.

### Lambda execution role

Similar; the function has an execution role granting needed AWS access.

### IRSA — IAM Roles for Service Accounts (EKS)

A K8s ServiceAccount can be linked to an IAM role:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::1234:role/my-app-role
```

Pods using this SA assume the IAM role via OIDC tokens. No static keys; per-workload least privilege.

**Use IRSA (or its equivalent on GCP/Azure) in any K8s cluster.** Don't share node-level IAM roles across workloads.

### Cross-account role assumption

```
   Account A (security)           Account B (workload)
   IAM user "audit"  ──assume──▶  IAM role "audit-readonly"
                                  (trust policy allows Account A)
```

Common in multi-account orgs: audit/security/billing in one account assumes roles in others. Avoids credential proliferation.

## STS — Security Token Service

The service that issues temporary credentials. Every "assume role" goes through STS.

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::1234:role/admin \
  --role-session-name alice-session
```

Returns temporary access key + secret + session token (default 1 hour, max 12 hours).

For SSO / federated logins, the same machinery — STS issues short-lived tokens.

## SSO — IAM Identity Center

The modern way to manage human access at scale:

```
   Okta / AzureAD / Google Workspace
              │
              │ SAML/OIDC
              ▼
   AWS IAM Identity Center
              │
              │ federated to
              ▼
   Permission sets in N accounts
              │
              ▼
   "Alice" can switch into "dev-engineer" role in "dev-account",
   or "admin" role in "sandbox-account", etc.
```

Users see a portal with their assigned roles across accounts. Temporary credentials only. Audit log everywhere.

**Adopt IAM Identity Center early.** Hand-managing IAM users across accounts is a nightmare.

## MFA

For human IAM users: **mandatory MFA**. Period.

For SSO users: MFA at the IdP (Okta, etc).

For root: hardware token MFA. The root account should be unused; lock it down.

Programmatic access (access keys) can be conditioned on MFA via policy:

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "BoolIfExists": {
      "aws:MultiFactorAuthPresent": "false"
    }
  }
}
```

## Conditions

The `Condition` block in policies is powerful — restrict by:

- **Source IP** (`aws:SourceIp`).
- **VPC endpoint** (`aws:SourceVpce`).
- **MFA presence**.
- **Time** (`aws:CurrentTime`).
- **Resource tags** (`aws:ResourceTag/...`).
- **Principal tag** (`aws:PrincipalTag/...`).

Example: "Only allow this action from a specific VPC endpoint":

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": {
    "StringEquals": {
      "aws:SourceVpce": "vpce-0123abc"
    }
  }
}
```

### ABAC — attribute-based access control

Modern pattern: grant by *tag*, not by *resource ARN*.

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "aws:ResourceTag/Environment": "${aws:PrincipalTag/Environment}"
    }
  }
}
```

"Allow this principal to access only resources tagged with the same Environment they're tagged with." Scales without rewriting policies as you add resources.

## Least privilege in practice

### The journey

You can't write a perfect policy on day one. The practical iteration:

1. Start with AWS-managed read-only policy.
2. Application fails because it needs a specific action.
3. Look at CloudTrail to see what `AccessDenied` errors occurred.
4. Add that action to a customer-managed policy.
5. Repeat until things work.

Tools to accelerate:

- **IAM Access Analyzer.** Generates least-privilege policies from CloudTrail logs.
- **`aws iam simulate-principal-policy`** — test what's allowed.

### Anti-patterns

- `"Action": "*", "Resource": "*"` — admin. Almost never the right answer.
- `"s3:*"` — broad. Narrow to specific actions.
- `"Resource": "arn:aws:s3:::*"` — every bucket in the account. Narrow.
- Inline policies on every role — unmanageable. Use customer-managed.

### A real least-privilege policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-app-uploads",
        "arn:aws:s3:::my-app-uploads/users/*"
      ]
    },
    {
      "Sid": "WriteObjects",
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": "arn:aws:s3:::my-app-uploads/users/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

Specific actions, specific resources, specific conditions.

## Service Control Policies (SCPs)

For multi-account orgs, SCPs cap what's possible at the OU level. Example: prevent any account in the "Sandbox" OU from creating things in regions other than us-east-1.

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": { "aws:RequestedRegion": "us-east-1" }
  }
}
```

SCPs are guardrails — even if a user has admin in their account, the SCP blocks them.

## CloudTrail

Every API call in AWS is logged by CloudTrail. Critical for:

- Security investigations.
- Compliance audits.
- IAM policy refinement.

Enable a multi-region CloudTrail in your security account; send to an S3 bucket; aggregate from all accounts. CloudTrail is free for management events; data events (S3, Lambda) cost extra.

## Common pitfalls

- **Root account daily-use.** Lock it. MFA + no access keys.
- **Long-lived access keys committed to Git.** Use IAM Access Analyzer + secret scanners. Rotate; better, use SSO and roles.
- **Wide `*:*` admin in dev = wide `*:*` admin in prod.** Boundary by environment.
- **No CloudTrail.** Can't reconstruct breaches.
- **Manually managed IAM in 50 accounts.** Use IAM Identity Center + permission sets.
- **Ignoring resource-based policies.** A bucket policy can override an IAM allow. Both sides of evaluation matter.
- **Failing to set permissions boundaries.** Devs can grant themselves admin without boundaries.

## Summary

| Concept | One-line |
|---|---|
| Principal | Who's making the request. |
| Action | What they're doing. |
| Resource | What it's done to. |
| Policy | JSON: Allow/Deny on Action+Resource with Conditions. |
| Role | Assumable identity with trust + permission policies. |
| Service role | EC2/ECS/Lambda/EKS-Pod assumes role for AWS access. |
| IRSA | K8s SA → IAM role via OIDC. |
| STS | Issues temp credentials. |
| SSO / Identity Center | SSO + role assignment across accounts. |
| MFA | Mandatory for humans. |
| SCP | Guardrails at the org/OU level. |
| Permissions boundary | Cap a principal's max permissions. |
| ABAC | Grant by tags. |
| CloudTrail | Audit log of every API call. |

Master IAM and the rest of AWS becomes operable.

Next: [4.7 Application Integration — SQS, SNS, EventBridge, Kinesis](./07-application-integration.md).
