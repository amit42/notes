# 5.7 — Publishing and Distribution

> Once a Lambda app works for you, how do you let someone else install it? The Serverless Application Repository (SAR) is AWS's answer — a marketplace of CloudFormation/SAM templates anyone can deploy into their own account in one click. The 2026 reality is mixed: SAR is still useful for internal sharing and a handful of vendor offerings, but the open-source community has largely moved to CDK Patterns, Terraform modules, and GitHub-distributed SAM templates.

## What SAR actually is

The Serverless Application Repository is a managed catalogue of SAM templates. A publisher uploads a `template.yaml` plus the artefacts it references; a consumer browses the repository, parameterises the template, and deploys it into their own AWS account as a CloudFormation stack.

Important: **SAR doesn't run your code on its servers.** It distributes a *recipe* — the consumer ends up owning the deployed resources, paying for them, and operating them.

## The publishing flow

The minimum to publish is a `Metadata` section on the SAM template. The publisher adds:

```yaml
Metadata:
  AWS::ServerlessRepo::Application:
    Name: image-thumbnails
    Description: Generates thumbnails for images uploaded to S3.
    Author: Your Name
    SemanticVersion: 1.2.0
    SpdxLicenseId: MIT
    LicenseUrl: LICENSE.md
    ReadmeUrl: README.md
    Labels: ['image', 'lambda', 'thumbnails']
    HomePageUrl: https://example.com
    SourceCodeUrl: https://github.com/you/repo
```

Then a bucket policy that lets SAR read the deployment bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "serverlessrepo.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::your-deploy-bucket/*"
  }]
}
```

Apply it once with `aws s3api put-bucket-policy`. Then:

```bash
sam build
sam package --output-template-file out.yaml --s3-bucket your-deploy-bucket
sam publish --template out.yaml
```

The application starts **private** — visible only to the publishing account. To share more broadly, attach a serverless-repo policy:

```bash
# Share with specific accounts:
aws serverlessrepo put-application-policy \
  --application-id arn:aws:serverlessrepo:us-east-1:123:applications/your-app \
  --statements Principals=111111111111,222222222222 Actions=Deploy

# Make fully public (toggle in the console, or set Principals='*'):
aws serverlessrepo put-application-policy \
  --application-id <ARN> \
  --statements Principals='*' Actions=Deploy
```

## Versioning — semantic and sticky

`SemanticVersion` in the metadata is what consumers pin to. SAR enforces classic SemVer:

- **Major** — breaking change. Existing consumers must rewrite their integration.
- **Minor** — backward-compatible feature. Existing consumers can upgrade by changing the version.
- **Patch** — bug fix. Always safe to upgrade.

Two important rules:

1. **Versions are immutable.** You cannot republish `1.0.0` after publishing it. Bump and republish.
2. **There is no `latest` channel** consumers can pin to. They must specify a version in their template. This is good — no surprise upgrades. It is also a maintenance tax — you cannot push a security fix that auto-rolls out.

When consumers include your application from theirs:

```yaml
Resources:
  MyApp:
    Type: AWS::Serverless::Application
    Properties:
      Location:
        ApplicationId: arn:aws:serverlessrepo:us-east-1:123:applications/image-thumbnails
        SemanticVersion: 1.2.0
      Parameters:
        ThumbnailWidth: '300'
```

## When SAR fits

- **Internal sharing.** A platform team publishes a "logging Lambda" or "S3-bucket-with-best-practices" template; every team uses it as a building block. Private SAR is the cleanest distribution channel within an AWS Org.
- **Vendor offerings.** A SaaS company wants customers to run a small Lambda inside *their* AWS account (for log shipping, IAM auditing, etc.). SAR gives them a one-click install path with no glue code.
- **Open-source serverless components.** Reusable layers (e.g., ImageMagick layer for Lambda) — anyone can install with a parameter form.

## When SAR doesn't fit (the 2026 reality)

- **Multi-cloud or non-AWS.** SAR is AWS-only.
- **Complex multi-resource applications.** SAR is one CloudFormation stack. If your "application" is twelve services with cross-stack references, you want a higher-level packaging system (CDK / Terraform).
- **Frequent updates with automatic rollout.** Version immutability + no `latest` means consumers stay on whatever version they pinned. For continuously updated services, GitOps is the better model.
- **Discovery.** Public SAR is a sleepy marketplace. Most teams reach for **GitHub repos with `sam deploy`** or **CDK Patterns** before they search SAR.

## Modern alternatives

| Distribution channel | What it is | When to use |
|---|---|---|
| **AWS SAR** | Managed catalogue of SAM templates. | Internal Org sharing; lightweight vendor installs; published Lambda layers. |
| **CDK Patterns library** ([`cdkpatterns.com`](https://cdkpatterns.com/)) | Open-source TypeScript/Python CDK patterns. | When the consumer team uses CDK and wants to compose. |
| **Terraform Registry modules** | Versioned modules in HCL. | Multi-cloud teams; orgs standardised on Terraform. |
| **GitHub + `sam deploy`** | Just publish the template repo. | Most open-source serverless projects in 2026 — discoverable via GitHub search, versioned via tags. |
| **AWS Marketplace** | Paid AMIs / containers / SaaS subscriptions. | Commercial software with billing through AWS. |
| **Construct Hub** | Catalogue of CDK constructs (replaced JSII registry). | Teams shipping reusable CDK building blocks. |

## A pragmatic publishing checklist

If you're publishing for the first time:

1. **Decide the scope.** A reusable component (lambda layer, single function) → SAR or GitHub. An entire stack → CDK / Terraform module.
2. **Write the README.** Describe the inputs, outputs, IAM permissions created, expected cost, and a "remove this app" command. Hostile interpretation: consumers will not read source.
3. **Lock down IAM.** Your template provisions IAM in the *consumer's* account. Apply least privilege by default; don't create wildcard roles.
4. **Version from day one.** Even `0.1.0` is fine. Never re-tag.
5. **Tag every resource** the template creates (`Application: your-app-name`, `Version: x.y.z`). Consumers will need to find and remove them.
6. **Test in a clean account.** Use `aws-vault` or a sandbox account so you catch implicit dependencies on your dev account state.
7. **Publish with a CI job**, not manually. The same `sam publish` you'd run locally — but with the version pulled from a Git tag, so the SemVer matches the commit history.

## Practical pitfalls

- **Hard-coded region.** Many SAM templates embed `us-east-1`. Make the region a parameter or rely on the deploying region.
- **Hidden dependencies on other stacks.** If your template uses `!ImportValue`, the consumer must have published a matching stack — a foot-gun.
- **Bucket-policy gotcha.** Forgetting the SAR bucket policy is the #1 reason `sam publish` fails with a permissions error.
- **Treating SAR as a code host.** It isn't. Keep source in Git; publish artefacts.

## Cross-references

- **Building the template:** [§5.3 — SAM and IaC](./03-sam-and-iac.md).
- **CI for serverless publishing:** [§6.3 — Pipeline Patterns](../06_CICD_and_GitOps/03-pipeline-patterns.md).
- **Modern alternatives for app distribution:** [§5.8 — Hexagonal Lambda](./08-hexagonal-lambda.md) for code organisation, and the [Architecture chapter](../08_Cloud_Architecture_Patterns/01-well-architected.md) for full-stack patterns.

SAR is one of those AWS services that's perfectly fine and quietly underused. Reach for it when you want a one-click install for someone else's account; reach past it when you want anything more ambitious.

Next: [§5.8 — Hexagonal Lambda](./08-hexagonal-lambda.md).
