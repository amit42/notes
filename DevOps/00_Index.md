# DevOps — A Refined Study Tome

## How to read this book

Cloud and DevOps span many disciplines — infra, code, networks, security, release engineering. The chapters build on each other but each is self-contained.

**Reading paths:**

- **"I'm new to cloud and containers"** — read in order: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8.
- **"I know the cloud, want Kubernetes"** — chapters 2 → 3, then cross-link into `../Java/04_Kubernetes_Operations/` for operations depth.
- **"I run AWS and want to be opinionated"** — chapters 4 → 5 → 7 → 8.
- **"I'm setting up CI/CD for a microservices team"** — chapters 3 → 6, with detours into 8 for security.
- **"I'm migrating from on-prem to cloud"** — chapters 1 → 8 → 4 → 6.

## Cross-cutting principle

> **Treat infrastructure like code, releases like data, and humans as the unreliable element.** Everything must be reproducible from a Git commit. Every deploy must be idempotent. Every change must leave an audit trail. The cloud is unreliable hardware run reliably through automation — your job is to keep the automation honest.

This is the spine of the tome. Each chapter reinforces it.

---

## Chapter 1 — Cloud Fundamentals

The vocabulary of cloud. Why we moved, the service models, the deployment models, the cost mental model.

- [1.1 What Cloud Is and Why It Won](./01_Cloud_Fundamentals/01-what-cloud-is.md) — *History, economics, the big three providers.*
- [1.2 Service Models — IaaS, PaaS, SaaS, FaaS](./01_Cloud_Fundamentals/02-service-models.md) — *Where the line between you and the provider sits.*
- [1.3 Deployment Models — Public, Private, Hybrid, Multi-cloud](./01_Cloud_Fundamentals/03-deployment-models.md) — *Where the workload runs.*
- [1.4 Scaling, Elasticity, and High Availability](./01_Cloud_Fundamentals/04-scaling-and-ha.md) — *Vertical vs horizontal, regions, AZs, redundancy.*
- [1.5 Storage on the Cloud — Object, Block, File](./01_Cloud_Fundamentals/05-cloud-storage.md) — *S3 vs EBS vs EFS, when each fits.*
- [1.6 Cost Mental Model and Pricing Gotchas](./01_Cloud_Fundamentals/06-cost-mental-model.md) — *On-demand vs reserved, egress traps, savings plans.*

## Chapter 2 — Containers

Docker, images, networking, volumes, Compose, registries.

- [2.1 Why Containers](./02_Containers/01-why-containers.md) — *Bare metal → VMs → containers; the dependency problem.*
- [2.2 Docker Architecture — Engine, Images, Containers](./02_Containers/02-docker-architecture.md) — *Client / daemon, layers, registries.*
- [2.3 Working with Images and Dockerfiles](./02_Containers/03-images-and-dockerfiles.md) — *Build, layers, multi-stage, tags.*
- [2.4 Running Containers — CLI, Volumes, Networks](./02_Containers/04-running-containers.md) — *`docker run`, ports, volumes, bridge vs host networks.*
- [2.5 Docker Compose for Multi-Container Apps](./02_Containers/05-docker-compose.md) — *Local dev orchestration; `docker-compose.yml`.*
- [2.6 Registries and Image Distribution](./02_Containers/06-registries.md) — *Docker Hub, ECR, GCR, private registries, image signing.*
- [2.7 Docker Security and Production Hygiene](./02_Containers/07-docker-security.md) — *Non-root, secrets, scanning, minimal base images.*

## Chapter 3 — Kubernetes

Pods, services, deployments, ingress, ConfigMap, Secret, namespaces, RBAC. For autoscaling, monitoring, logging, debugging — cross-link `../Java/04_Kubernetes_Operations/`.

- [3.1 Why Kubernetes (and When Not)](./03_Kubernetes/01-why-kubernetes.md) — *The orchestration problem; alternatives.*
- [3.2 Cluster Anatomy and `kubectl`](./03_Kubernetes/02-cluster-anatomy.md) — *Control plane, nodes, kubeconfig, the API.*
- [3.3 Pods and ReplicaSets](./03_Kubernetes/03-pods-and-replicasets.md) — *Smallest unit; multi-container pods; sidecars.*
- [3.4 Deployments and Rolling Updates](./03_Kubernetes/04-deployments.md) — *Rolling, recreate, blue-green, canary.*
- [3.5 Services and Internal Networking](./03_Kubernetes/05-services-and-networking.md) — *ClusterIP, NodePort, LoadBalancer; DNS.*
- [3.6 Ingress and External Traffic](./03_Kubernetes/06-ingress.md) — *Ingress controllers, path/host routing, TLS.*
- [3.7 ConfigMaps and Secrets](./03_Kubernetes/07-config-and-secrets.md) — *12-factor config; secrets that aren't very secret.*
- [3.8 Volumes and Persistent Storage](./03_Kubernetes/08-volumes-and-storage.md) — *emptyDir, hostPath, PV / PVC, StorageClass.*
- [3.9 Namespaces, RBAC, and Resource Quotas](./03_Kubernetes/09-namespaces-rbac.md) — *Multi-tenant clusters, least privilege.*
- [3.10 Production-Ready Clusters](./03_Kubernetes/10-production-clusters.md) — *Managed vs self-hosted; cross-link to ops chapters.*

## Chapter 4 — AWS Deep Dive

Core services and an opinionated default-heuristic curation.

- [4.1 The AWS Mental Model](./04_AWS_Deep_Dive/01-aws-mental-model.md) — *Regions, AZs, services, IAM as the connective tissue.*
- [4.2 Compute — EC2, ECS, EKS, Lambda](./04_AWS_Deep_Dive/02-compute.md) — *When to pick which.*
- [4.3 Storage — S3, EBS, EFS, Glacier](./04_AWS_Deep_Dive/03-storage.md) — *Object, block, file, archive.*
- [4.4 Databases — RDS, Aurora, DynamoDB, ElastiCache](./04_AWS_Deep_Dive/04-databases.md) — *SQL, scale-out, key-value, caching.*
- [4.5 Networking — VPC, Subnets, ALB, Route 53, CloudFront](./04_AWS_Deep_Dive/05-networking.md) — *The network you build before anything else.*
- [4.6 Identity and Access Management (IAM)](./04_AWS_Deep_Dive/06-iam.md) — *Users, roles, policies, the principle of least privilege.*
- [4.7 Application Integration — SQS, SNS, EventBridge, Kinesis](./04_AWS_Deep_Dive/07-application-integration.md) — *Queues, topics, event buses, streams.*
- [4.8 The Good Parts — Opinionated AWS Defaults](./04_AWS_Deep_Dive/08-good-parts.md) — *The default-heuristic curation.*

## Chapter 5 — Serverless

Lambda, API Gateway, event-driven patterns, the realistic limits.

- [5.1 Serverless Mental Model](./05_Serverless/01-serverless-mental-model.md) — *Functions over servers; the pricing axis.*
- [5.2 AWS Lambda — Anatomy and Constraints](./05_Serverless/02-lambda-anatomy.md) — *Cold starts, memory, timeouts, concurrency limits.*
- [5.3 Building Lambda Apps with SAM](./05_Serverless/03-sam-and-iac.md) — *Infrastructure as code; templates; deployment.*
- [5.4 API Gateway and HTTP Lambdas](./05_Serverless/04-api-gateway.md) — *REST APIs from functions; CORS; pitfalls.*
- [5.5 Event-Driven Patterns](./05_Serverless/05-event-driven-patterns.md) — *S3 triggers, SNS/SQS, Step Functions, dead letters.*
- [5.6 When to Use Serverless (and When Not)](./05_Serverless/06-when-not-to-use.md) — *The honest cost / fit analysis.*
- [5.7 Publishing and Distribution (SAR)](./05_Serverless/07-publishing-and-distribution.md) — *Sharing Lambda apps; modern alternatives.*
- [5.8 Hexagonal Lambda — Ports and Adapters](./05_Serverless/08-hexagonal-lambda.md) — *Testable serverless via ports-and-adapters.*
- [5.9 S3 Presigned-URL Upload Pattern](./05_Serverless/09-s3-presigned-upload.md) — *Browser → S3 directly; skip the Lambda for large uploads.*

## Chapter 6 — CI/CD and GitOps

Pipelines, GitOps philosophy, modern toolchain.

- [6.1 The CI/CD Mental Model](./06_CICD_and_GitOps/01-cicd-mental-model.md) — *CI vs CD vs CDeployment; the deploy pipeline.*
- [6.2 GitOps — Principles and Practice](./06_CICD_and_GitOps/02-gitops-principles.md) — *Git as the source of truth; ten commandments.*
- [6.3 Pipeline Patterns](./06_CICD_and_GitOps/03-pipeline-patterns.md) — *Build, test, scan, deploy; environment promotion.*
- [6.4 Deployment Strategies — Rolling, Blue-Green, Canary](./06_CICD_and_GitOps/04-deployment-strategies.md) — *Risk, blast radius, rollback.*
- [6.5 Modern Toolchain — GitHub Actions, ArgoCD, Flux, Tekton](./06_CICD_and_GitOps/05-modern-toolchain.md) — *What replaced Jenkins X.*
- [6.6 Progressive Delivery and Feature Flags](./06_CICD_and_GitOps/06-progressive-delivery.md) — *Canary at the request level, not the deploy level.*

## Chapter 7 — Deployment and DNS

Domain, hosting, TLS, CDN — getting a website from localhost to live.

- [7.1 Registering a Domain and the DNS Hierarchy](./07_Deployment_and_DNS/01-domain-and-dns.md) — *Registrars, TLDs, NS records, propagation.*
- [7.2 DNS Records — A, AAAA, CNAME, MX, TXT](./07_Deployment_and_DNS/02-dns-records.md) — *What each does; common mistakes.*
- [7.3 TLS, HTTPS, and Let's Encrypt](./07_Deployment_and_DNS/03-tls-and-letsencrypt.md) — *Free certificates; ACME; renewal.*
- [7.4 CDN — CloudFront and the Edge](./07_Deployment_and_DNS/04-cdn-and-edge.md) — *Why a CDN, how it caches, when to invalidate.*
- [7.5 Hosting Strategies for Small to Medium Sites](./07_Deployment_and_DNS/05-hosting-strategies.md) — *Static hosting, VMs, PaaS, managed K8s.*
- [7.6 SSH Workflow](./07_Deployment_and_DNS/06-ssh-workflow.md) — *Keys, bastions, ProxyJump; SSM / Tailscale / Cloudflare Access as modern alternatives.*

## Chapter 8 — Cloud Architecture Patterns

The Well-Architected lens; multi-region, disaster recovery, security defaults.

- [8.1 The Well-Architected Framework](./08_Cloud_Architecture_Patterns/01-well-architected.md) — *Five pillars: operations, security, reliability, performance, cost.*
- [8.2 Reliability and Disaster Recovery](./08_Cloud_Architecture_Patterns/02-reliability-and-dr.md) — *RPO/RTO, backups, multi-AZ, multi-region.*
- [8.3 Security on the Cloud — Defense in Depth](./08_Cloud_Architecture_Patterns/03-security-defense-in-depth.md) — *Network segmentation, IAM, encryption.*
- [8.4 Cost Optimization](./08_Cloud_Architecture_Patterns/04-cost-optimization.md) — *Right-sizing, RI/SPs, the cost-attribution problem.*
- [8.5 Cloud-Native Principles and Application Migration](./08_Cloud_Architecture_Patterns/05-cloud-native-and-migration.md) — *The 6 Rs; strangler fig; modernization.*

---

## The whole book in 100 lines

A condensed cheat-sheet.

### Cloud fundamentals

- Cloud = compute, storage, network rented over the web with an API.
- IaaS (you manage OS), PaaS (you manage code), SaaS (you use it), FaaS (you write a function).
- Public, private, hybrid, multi-cloud — pick by data sovereignty, regulatory, and lock-in tolerance.
- Vertical scale = bigger; horizontal scale = more. Horizontal needs statelessness.
- Region = geography; AZ = isolated data center within a region. Multi-AZ for HA, multi-region for DR.
- Storage: object (S3) for blobs, block (EBS) for OS disks, file (EFS) for shared FS.

### Containers

- Containers = process isolation + image bundle. Not VMs; share host kernel.
- Image = layered, immutable, content-addressed. Container = running instance.
- Dockerfile builds layers. Multi-stage build = small final image.
- Volumes for state. Bind mounts for dev. Named volumes for prod.
- Compose = local dev with multiple containers. Not production orchestration.
- Registries (Docker Hub, ECR, GCR, Harbor) store images. Always scan.

### Kubernetes

- Pod = one or more containers sharing network + storage; ephemeral.
- Deployment = declarative replica management + rolling updates.
- Service = stable DNS + IP for pod groups. ClusterIP default.
- Ingress = HTTP routing from outside the cluster. Needs a controller.
- ConfigMap for non-secret config; Secret for secrets (base64, not encrypted — use external KMS).
- Namespace = virtual cluster; RBAC = permissions per namespace.
- Managed: EKS, GKE, AKS. Self-hosted with kops/kubeadm only if you must.

### AWS

- IAM is the connective tissue. Roles for services. No long-lived access keys in production.
- EC2 = VMs. ECS / Fargate for containers. EKS for K8s. Lambda for functions.
- S3 = object storage. RDS = managed SQL. DynamoDB = managed key-value at scale.
- VPC = your network. Public subnets for ALBs; private subnets for app + DB.
- Route 53 = DNS. CloudFront = CDN. ALB = L7 load balancer.
- SQS = queue, SNS = topic, EventBridge = event bus, Kinesis = stream.
- Default heuristic: pick a service you've used before that won't fail you. Optimize later.

### Serverless

- Lambda = stateless function with up to 15 min timeout, 10 GB memory.
- Cold start = ~100ms - few seconds; warm = µs.
- Use Lambda for: bursty, parallel, intermittent workloads. Glue between services.
- Don't use Lambda for: low-latency-guaranteed, long-running, heavy-compute, static content.
- API Gateway + Lambda + DynamoDB = a common HTTP serverless stack.
- SAM / CDK / Serverless Framework = IaC for Lambda apps.

### CI/CD and GitOps

- CI = "every commit builds and tests." CD = "every passing commit can be deployed." CDeployment = "every passing commit is deployed."
- GitOps: Git is the only source of truth. Pull-based reconciliation. ArgoCD / Flux.
- Pipelines: build → test → security scan → package → deploy → verify.
- Deployment strategies: rolling (default), blue-green (fast switch), canary (gradual).
- Modern stack (2026): GitHub Actions / GitLab CI for CI; ArgoCD or Flux for CD; Tekton for cloud-native pipelines.
- Feature flags + canary at the request level for risky changes.

### Deployment and DNS

- Domain → registrar → DNS records → IP / load balancer → server.
- A/AAAA = IP record. CNAME = alias. MX = mail. TXT = verification, SPF, DKIM.
- TLS is free (Let's Encrypt); renew via ACME; never let it expire.
- CDN = cache at the edge. Static assets always. Dynamic with care.
- For a small site, a managed PaaS or static host beats a VM every time.

### Cloud architecture

- Well-Architected: operations, security, reliability, performance, cost. Five pillars.
- RTO = how long to recover. RPO = how much data you can lose.
- Defense in depth: network → IAM → app → data layers all separate.
- Encrypt at rest and in transit. Use KMS, not file-based keys.
- Cost: right-size, use reserved instances or savings plans for steady workloads, tag everything.
- 6 Rs of migration: Rehost, Replatform, Refactor, Repurchase, Retire, Retain.

---

---

## What's in this book — by the numbers

| Chapter | Files | Topic |
|---|---:|---|
| 1. Cloud Fundamentals | 6 | Service models, scaling, storage, cost |
| 2. Containers | 7 | Docker, images, Compose, registries, security |
| 3. Kubernetes | 10 | Pods, services, deployments, ingress, config, RBAC |
| 4. AWS Deep Dive | 8 | EC2, S3, RDS, VPC, IAM, queues, opinionated picks |
| 5. Serverless | 6 | Lambda, SAM, API Gateway, event-driven, anti-patterns |
| 6. CI/CD and GitOps | 6 | Pipelines, GitOps, deployment strategies, modern tools |
| 7. Deployment and DNS | 5 | Domain, DNS, TLS, CDN, hosting |
| 8. Cloud Architecture | 5 | Well-Architected, DR, security, cost, migration |
| **Total** | **53** | one unified DevOps book |
