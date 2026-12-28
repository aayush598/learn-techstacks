# AWS ECR Interview Questions and Answers

## Q1: What is Amazon ECR?
**A:** Amazon Elastic Container Registry is a managed container image registry to store, manage, scan, and deploy Docker/OCI images and artifacts.

**Code:**
```bash
aws ecr describe-repositories
```

## Q2: ECR public vs private?
**A:** Private repositories are IAM-controlled in your AWS account. Public ECR hosts publicly accessible container images.

**Code:**
```bash
aws ecr-public describe-repositories --region us-east-1
```

## Q3: What is an ECR repository?
**A:** A logical namespace for image tags/versions of a container image.

**Code:**
```bash
aws ecr create-repository --repository-name myapp
```

## Q4: What is an image URI in ECR?
**A:** Format: `<account>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>`.

**Code:**
```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
```

## Q5: How do you authenticate Docker to ECR?
**A:** Use AWS CLI to get login password and pass to docker login.

**Code:**
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

## Q6: How to push an image to ECR?
**A:** Build/tag image then push after login.

**Code:**
```bash
docker build -t myapp:1.0.0 .
docker tag myapp:1.0.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
```

## Q7: How to pull an image from ECR?
**A:** Authenticate and docker pull using full image URI.

**Code:**
```bash
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
```

## Q8: What is image tag immutability?
**A:** Repository setting that prevents overwriting existing tags. Improves reproducibility and supply-chain safety.

**Code:**
```bash
aws ecr put-image-tag-mutability --repository-name myapp --image-tag-mutability IMMUTABLE
```

## Q9: Why use immutable tags?
**A:** Prevents accidental/malicious tag replacement, ensures deployments use exact artifact, and supports audits/rollbacks.

**Code:**
```text
Use semantic versions or commit SHA tags with IMMUTABLE
```

## Q10: What is an image manifest?
**A:** Metadata describing image layers/config and multi-arch manifest lists.

**Code:**
```bash
aws ecr batch-get-image --repository-name myapp --image-id imageTag=1.0.0 --query 'images[0].imageManifest'
```

## Q11: What is a multi-architecture image?
**A:** A manifest list pointing to platform-specific images (amd64, arm64) under same tag.

**Code:**
```bash
docker buildx build --platform linux/amd64,linux/arm64 -t <ecr-uri>:1.0.0 --push .
```

## Q12: How does ECR support ARM64?
**A:** Store ARM64 images/manifests and run on Graviton-based ECS/EKS/EC2 nodes.

**Code:**
```text
Buildx pushes amd64+arm64 manifest to ECR
```

## Q13: What is ECR image scanning?
**A:** Scans images for known vulnerabilities (CVEs). Basic scanning or enhanced scanning (Amazon Inspector integration).

**Code:**
```bash
aws ecr start-image-scan --repository-name myapp --image-id imageTag=1.0.0
```

## Q14: Basic vs enhanced scanning?
**A:** Basic uses common CVE database scans. Enhanced scanning uses Amazon Inspector for continuous scanning and deeper integration.

**Code:**
```bash
aws ecr put-registry-scanning-configuration --scan-type ENHANCED --rules '[{"scanFrequency":"CONTINUOUS_SCAN","repositoryFilters":[{"filter":"*","filterType":"WILDCARD"}]}]'
```

## Q15: What is scan on push?
**A:** Automatically scans images when pushed to repository.

**Code:**
```bash
aws ecr put-image-scanning-configuration --repository-name myapp --image-scanning-configuration scanOnPush=true
```

## Q16: How to view scan findings?
**A:** Use describe-image-scan-findings or Inspector console/APIs.

**Code:**
```bash
aws ecr describe-image-scan-findings --repository-name myapp --image-id imageTag=1.0.0
```

## Q17: What is ECR lifecycle policy?
**A:** Rules to expire/clean old images by age, count, or tag patterns to control storage/cost.

**Code:**
```json
{"rules":[{"rulePriority":1,"description":"keep last 10","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}
```

## Q18: Why use lifecycle policies?
**A:** Prevent unbounded repository growth, reduce cost, and keep only relevant images.

**Code:**
```bash
aws ecr put-lifecycle-policy --repository-name myapp --lifecycle-policy-text file://policy.json
```

## Q19: What is ECR replication?
**A:** Automatically replicates images to other regions/accounts for DR and low-latency pulls.

**Code:**
```bash
aws ecr put-replication-configuration --replication-configuration file://replication.json
```

## Q20: Cross-region replication use case?
**A:** Disaster recovery and faster pulls by local ECS/EKS clusters in other regions.

**Code:**
```text
us-east-1 push -> replicated to eu-west-1
```

## Q21: Cross-account replication use case?
**A:** Central build account publishes images to workload accounts/regions.

**Code:**
```text
Shared services account ECR -> prod account ECR
```

## Q22: What is ECR repository policy?
**A:** Resource-based policy controlling who can pull/push or perform actions on a repository.

**Code:**
```bash
aws ecr set-repository-policy --repository-name myapp --policy-text file://repo-policy.json
```

## Q23: Repository policy vs IAM policy?
**A:** IAM policy attaches to identity. Repository policy attaches to resource and can allow cross-account access directly.

**Code:**
```text
Cross-account pull often easiest via repo policy + IAM
```

## Q24: How do ECS/EKS pull from ECR?
**A:** ECS uses task execution role; EKS nodes use node IAM role or IRSA/Pod Identity for specific flows. Network path must allow ECR endpoints/NAT.

**Code:**
```text
ECS task execution role needs ECR pull permissions
```

## Q25: Minimum IAM permissions for pulling from ECR?
**A:** `ecr:GetAuthorizationToken` (often *), `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`.

**Code:**
```json
{"Action":["ecr:GetAuthorizationToken","ecr:BatchCheckLayerAvailability","ecr:GetDownloadUrlForLayer","ecr:BatchGetImage"],"Effect":"Allow","Resource":"*"}
```

## Q26: How to encrypt ECR images?
**A:** ECR supports encryption at rest with AES-256 or KMS. Configure at repository/registry settings.

**Code:**
```bash
aws ecr create-repository --repository-name myapp --encryption-configuration encryptionType=KMS,kmsKey=arn:aws:kms:...
```

## Q27: What is KMS encryption for ECR?
**A:** Uses your KMS key for image encryption and access control via key policy/IAM.

**Code:**
```text
KMS key policy must allow ECR and authorized principals
```

## Q28: What is pull-through cache?
**A:** ECR can cache images from upstream public registries (e.g., Docker Hub, Quay) in your private ECR.

**Code:**
```bash
aws ecr create-pull-through-cache-rule --ecr-repository-prefix docker-hub --upstream-registry-url registry-1.docker.io
```

## Q29: Why use pull-through cache?
**A:** Reduce external dependency/rate limits, improve reliability, centralize scanning/governance, and keep images in VPC-friendly registry.

**Code:**
```text
Pull docker.io/library/nginx via ECR cache prefix
```

## Q30: How to use pull-through cache in image pull?
**A:** Use ECR cache repository URI/prefix path instead of upstream registry directly.

**Code:**
```bash
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/docker-hub/library/nginx:latest
```

## Q31: What is ECR image signing?
**A:** Use cryptographic signatures (e.g., Notation/Cosign) to verify image provenance/integrity before deploy.

**Code:**
```bash
cosign sign 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
```

## Q32: How to verify signed images?
**A:** Use cosign/notation verify in CI/CD or admission controls (Kyverno/Gatekeeper).

**Code:**
```bash
cosign verify 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0 --key cosign.pub
```

## Q33: What is AWS Signer with ECR?
**A:** AWS Signer/Notation integrations can be used for signing container images; policies can enforce trusted signatures.

**Code:**
```text
Only deploy images signed by trusted signer profile
```

## Q34: What is ECR repository creation template?
**A:** Registry-level templates that apply defaults (encryption, tag immutability, lifecycle, permissions) to new repos.

**Code:**
```text
Use templates for consistent repo governance
```

## Q35: How to prevent untagged image sprawl?
**A:** Lifecycle rule to expire untagged images after N days.

**Code:**
```json
{"rulePriority":1,"selection":{"tagStatus":"untagged","countType":"sinceImagePushed","countUnit":"days","countNumber":7},"action":{"type":"expire"}}
```

## Q36: How to keep latest N tagged images?
**A:** Lifecycle policy with tag prefix list and imageCountMoreThan.

**Code:**
```json
{"selection":{"tagStatus":"tagged","tagPrefixList":["prod"],"countType":"imageCountMoreThan","countNumber":20},"action":{"type":"expire"}}
```

## Q37: Can lifecycle policy delete in-use images?
**A:** Lifecycle deletes images in ECR repo based on rules; ensure deployment references immutable tags/digests and keep needed versions.

**Code:**
```text
Deploy by digest for strongest reproducibility
```

## Q38: Tag vs digest?
**A:** Tag is mutable pointer (unless immutability enforced). Digest is immutable content hash.

**Code:**
```bash
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp@sha256:...
```

## Q39: Why deploy by digest?
**A:** Guarantees exact image content even if tag misuse occurs.

**Code:**
```text
image: repo@sha256:abc...
```

## Q40: What is ECR authorization token?
**A:** Temporary token used for Docker registry auth; retrieved via GetAuthorizationToken.

**Code:**
```bash
aws ecr get-authorization-token --query 'authorizationData[0].authorizationToken'
```

## Q41: How long is ECR auth token valid?
**A:** Typically 12 hours (subject to AWS behavior). Re-authenticate as needed.

**Code:**
```text
Token expires -> docker push/pull unauthorized
```

## Q42: What is VPC endpoint for ECR?
**A:** Private connectivity to ECR without internet/NAT using interface endpoints (ecr.api, ecr.dkr) and S3 gateway endpoint.

**Code:**
```text
Needed in private subnets: com.amazonaws.region.ecr.api, ecr.dkr, s3
```

## Q43: Why S3 endpoint needed for ECR?
**A:** ECR stores image layers in S3; private subnet pulls need S3 access path.

**Code:**
```text
No S3 endpoint/NAT -> layer download failures
```

## Q44: Common ECR pull error in private subnet?
**A:** CannotPullContainerError due to missing ECR/S3 endpoints or NAT, DNS disabled, SG blocking 443, or IAM missing.

**Code:**
```text
Check endpoints + SG + IAM + DNS hostnames/resolution
```

## Q45: How to troubleshoot ECR auth errors?
**A:** Verify IAM permissions, correct region/account in login command, token refreshed, clock sync.

**Code:**
```bash
aws sts get-caller-identity
```

## Q46: How to restrict ECR access by IP/VPC?
**A:** Use IAM conditions like aws:SourceVpce or aws:SourceIp in repository/IAM policies.

**Code:**
```json
{"Condition":{"StringEquals":{"aws:SourceVpce":"vpce-123"}}}
```

## Q47: What is ECR registry policy?
**A:** Registry-level permissions for replication and other registry features.

**Code:**
```bash
aws ecr put-registry-policy --policy-text file://registry-policy.json
```

## Q48: Can Lambda use ECR images?
**A:** Yes. Lambda supports container images stored in ECR (with required media type/manifest compatibility).

**Code:**
```bash
aws lambda create-function --package-type Image --code ImageUri=<ecr-uri>:1.0.0 ...
```

## Q49: Can App Runner/ECS/EKS use ECR?
**A:** Yes, all can pull container images from ECR with proper IAM/network configuration.

**Code:**
```text
ECR is common image source across AWS container services
```

## Q50: What is image layer caching?
**A:** Docker/ECR layer reuse speeds builds and pulls when layers unchanged.

**Code:**
```dockerfile
COPY package*.json .
RUN npm ci
COPY . .
```

## Q51: How to optimize image size?
**A:** Use small base images, multi-stage builds, remove build tools, .dockerignore, combine layers carefully.

**Code:**
```dockerfile
FROM node:20-alpine AS build
# build
FROM node:20-alpine
COPY --from=build /app/dist /app/dist
```

## Q52: What is .dockerignore?
**A:** Excludes files from build context, reducing upload/build time and accidental secret inclusion.

**Code:**
```gitignore
node_modules
.git
.env
```

## Q53: How to avoid secrets in images?
**A:** Don't COPY .env/secrets. Use runtime secret injection (Secrets Manager/SSM), build args carefully, scan images.

**Code:**
```text
Bad: COPY .env /app/.env
Good: inject env var at runtime
```

## Q54: How to scan for secrets in repos/images?
**A:** Use git secrets scanners, CI SAST, ECR/Inspector scanning, and pre-commit hooks.

**Code:**
```text
Pre-commit + CI secret scan + image scan
```

## Q55: What is ECR pull through cache for Docker Hub rate limits?
**A:** Caching Docker Hub images in ECR reduces pull rate limit issues and external dependency.

**Code:**
```text
Builds pull from ECR cache instead of Docker Hub directly
```

## Q56: How does ECR support OCI artifacts?
**A:** ECR supports OCI-compatible artifacts (Helm charts, etc.) in addition to container images.

**Code:**
```bash
helm push mychart-0.1.0.tgz oci://123456789012.dkr.ecr.us-east-1.amazonaws.com/
```

## Q57: How to store Helm charts in ECR?
**A:** Use Helm OCI support and push chart to ECR repository.

**Code:**
```bash
aws ecr get-login-password --region us-east-1 | helm registry login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

## Q58: What is repository permissions for CI/CD?
**A:** CI role needs push permissions (PutImage, InitiateLayerUpload, UploadLayerPart, CompleteLayerUpload, BatchCheckLayerAvailability).

**Code:**
```json
{"Action":["ecr:PutImage","ecr:InitiateLayerUpload","ecr:UploadLayerPart","ecr:CompleteLayerUpload","ecr:BatchCheckLayerAvailability","ecr:GetAuthorizationToken"],"Effect":"Allow","Resource":"*"}
```

## Q59: How to separate build and deploy permissions?
**A:** Build role can push to ECR. Deploy role can pull/read and update ECS/EKS, not push.

**Code:**
```text
CI: push image
Runtime: pull image only
```

## Q60: How to promote image across environments?
**A:** Prefer same immutable image digest promoted from dev->staging->prod; retag or reference digest, avoid rebuilding.

**Code:**
```text
Build once: sha256:abc promoted across envs
```

## Q61: How to implement image retention for prod tags?
**A:** Lifecycle rules with tag prefixes (prod, release) to keep more; expire untagged/feature tags faster.

**Code:**
```text
keep prod last 50, expire feature after 14 days
```

## Q62: What is ECR image detail metadata?
**A:** Includes pushed at, size, tags, digest, scan status, artifact media type.

**Code:**
```bash
aws ecr describe-images --repository-name myapp
```

## Q63: How to delete an image?
**A:** Delete by tag or digest using batch-delete-image.

**Code:**
```bash
aws ecr batch-delete-image --repository-name myapp --image-ids imageTag=old
```

## Q64: What is force delete repository?
**A:** Deletes repository and all images in it.

**Code:**
```bash
aws ecr delete-repository --repository-name myapp --force
```

## Q65: How to monitor ECR usage?
**A:** Use CloudWatch metrics, CloudTrail for API actions, and ECR scan findings/Inspector dashboards.

**Code:**
```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventSource,AttributeValue=ecr.amazonaws.com
```

## Q66: How to audit who pushed image?
**A:** Use CloudTrail events for PutImage and related auth events.

**Code:**
```text
CloudTrail eventName: PutImage
```

## Q67: What is soft supply-chain security for ECR?
**A:** Immutable tags, scan on push, SBOM, signing, least-privilege IAM, private endpoints, provenance in CI.

**Code:**
```text
Build -> scan -> sign -> push immutable tag -> deploy digest
```

## Q68: What is SBOM?
**A:** Software Bill of Materials listing components/dependencies in an image; useful for vulnerability/compliance management.

**Code:**
```bash
syft 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0 -o spdx-json
```

## Q69: How to handle base image CVEs?
**A:** Rebuild images regularly, use minimal patched base images, monitor enhanced scanning findings, automate patch PRs.

**Code:**
```text
Nightly rebuild + scan + dependency updates
```

## Q70: What is regionality of ECR?
**A:** ECR repositories are regional. Pulling cross-region works but adds latency/cost; use replication for local pulls.

**Code:**
```text
App in eu-west-1 should pull from eu-west-1 ECR
```

## Q71: How to make pulls faster in EKS?
**A:** Use same-region ECR, smaller images, warm nodes, image caching, pull-through cache, ARM64 where appropriate.

**Code:**
```text
Same region + small layers + pre-pull critical images
```

## Q72: How to handle Docker Hub anonymous rate limits?
**A:** Use authenticated pulls, pull-through cache, mirror in ECR.

**Code:**
```text
Use ECR pull-through cache rule for docker.io
```

## Q73: What is ECR endpoint policy consideration?
**A:** Interface endpoint security group must allow HTTPS 443 from worker nodes/tasks; private DNS should be enabled as needed.

**Code:**
```text
SG inbound 443 from ECS/EKS node SG
```

## Q74: Can ECR be accessed from on-prem?
**A:** Yes via VPN/Direct Connect and private endpoints, or public endpoints with auth and internet path.

**Code:**
```text
On-prem -> DX/VPN -> VPC ECR endpoints
```

## Q75: What is tag naming strategy?
**A:** Use commit SHA, semver, environment/build metadata. Avoid mutable `latest` for production deployments.

**Code:**
```text
myapp:1.4.2, myapp:sha-a1b2c3d
```

## Q76: Why avoid latest in prod?
**A:** `latest` is ambiguous and can change, making rollbacks/debugging harder.

**Code:**
```text
Deploy digest or versioned immutable tag, not latest
```

## Q77: How to clean up old CI images?
**A:** Lifecycle rules by tag prefix (`pr-`, `feature-`) and age/count.

**Code:**
```text
expire tagPrefix pr- after 14 days
```

## Q78: How to share ECR images cross-account?
**A:** Set repository policy allowing target account principals to pull; allow KMS decrypt if encrypted.

**Code:**
```json
{"Sid":"CrossAccountPull","Effect":"Allow","Principal":{"AWS":"arn:aws:iam::111122223333:root"},"Action":["ecr:BatchGetImage","ecr:GetDownloadUrlForLayer"]}
```

## Q79: What happens if ECR KMS key access missing?
**A:** Pull/push may fail due to decrypt/encrypt permission issues when KMS encryption used.

**Code:**
```text
Check KMS key policy grants for ECR and principals
```

## Q80: How to enforce no public ECR repos?
**A:** Use SCPs/IAM deny for ecr-public create/put actions where required; governance checks.

**Code:**
```text
Deny ecr-public:* in production accounts
```

## Q81: How to integrate ECR in CI pipeline?
**A:** Build, test, scan, sign, tag, push to ECR, then deploy immutable reference.

**Code:**
```bash
# CI steps: login -> build -> test -> scan -> push -> deploy
```

## Q82: What is cache-from in Docker build with ECR?
**A:** Use previously pushed image as build cache source to speed builds.

**Code:**
```bash
docker build --cache-from <ecr-uri>:buildcache -t <ecr-uri>:1.0.0 .
```

## Q83: How to handle large images?
**A:** Use multi-stage builds, slim base, strip artifacts, avoid unnecessary files, compress layers effectively.

**Code:**
```text
1.2GB image -> 180MB alpine multi-stage image
```

## Q84: What is ECR storage cost?
**A:** You pay for stored image data per GB-month and data transfer depending on usage/region; cleanup unused images.

**Code:**
```text
Lifecycle policies reduce monthly ECR storage cost
```

## Q85: How to secure ECR in private networks?
**A:** Use VPC endpoints, endpoint policies, SG restrictions, private DNS, IAM least privilege.

**Code:**
```text
No internet path required for pulls in private subnet
```

## Q86: What is ECR pull permission for Fargate?
**A:** ECS task execution role must have ECR pull permissions and network path to ECR/S3 endpoints.

**Code:**
```text
CannotPullContainerError -> check execution role + endpoints
```

## Q87: How to make ECR immutable and scanned?
**A:** Set tag immutability IMMUTABLE and scanOnPush true; add lifecycle policy.

**Code:**
```bash
aws ecr put-image-scanning-configuration --repository-name myapp --image-scanning-configuration scanOnPush=true
```

## Q88: How to replicate only selected repos?
**A:** Use replication rules with repository filters/prefixes.

**Code:**
```json
{"rules":[{"destinations":[{"region":"eu-west-1","registryId":"123456789012"}],"repositoryFilters":[{"filter":"prod-","filterType":"PREFIX_MATCH"}]}]}
```

## Q89: How to handle emergency rollback with ECR?
**A:** Redeploy previous known-good immutable tag/digest from ECR.

**Code:**
```bash
# ECS rollback to previous task def image digest/tag
```

## Q90: What is provenance/attestation?
**A:** Metadata proving how image was built (source, builder, workflow). Store/verify before deploy.

**Code:**
```text
SLSA provenance + signed attestation
```

## Q91: How to block vulnerable images in deployment?
**A:** CI/CD policy gate checks scan severity; Kubernetes admission checks signatures/SBOM/scan status.

**Code:**
```text
Fail pipeline if CRITICAL CVEs found
```

## Q92: ECR best practices?
**A:** Private repos, immutable tags, scan on push/enhanced scanning, lifecycle policies, least-privilege IAM, VPC endpoints, sign images, deploy by digest.

**Code:**
```text
Immutable + scanned + signed + least privilege
```
## Q93: How to use ECR with Docker Compose?
**A:** Authenticate to ECR then reference full ECR image URI in compose file.

**Code:**
```yaml
services:
  app:
    image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0.0
```

## Q94: How to handle multi-region DR for ECR?
**A:** Enable cross-region replication and ensure IAM/KMS policies allow replication; deploy from local region ECR.

**Code:**
```text\nPrimary push us-east-1 -> replicate eu-west-1 -> ECS eu-west-1 pulls local\n```

## Q95: What is ECR image tag mutability exception?
**A:** With immutable repos, you cannot overwrite an existing tag; push a new tag instead. Use mutable only where necessary.

**Code:**
```text\nIMMUTABLE: myapp:1.0.0 cannot be replaced\n```

## Q96: How to inspect manifest media type?
**A:** Use batch-get-image with accepted media types or describe images.

**Code:**
```bash\naws ecr batch-get-image --repository-name myapp --image-id imageTag=1.0.0 --accepted-media-types application/vnd.docker.distribution.manifest.v2+json\n```

## Q97: What is lifecycle policy preview?
**A:** Test lifecycle rules before applying to see which images would be expired.

**Code:**
```bash\naws ecr start-lifecycle-policy-preview --repository-name myapp --lifecycle-policy-text file://policy.json\n```

## Q98: How to grant pull access to ECS task execution role?
**A:** Attach ECR read permissions to execution role and allow KMS decrypt if encrypted.

**Code:**
```json\n{"Action":["ecr:GetAuthorizationToken","ecr:BatchGetImage","ecr:GetDownloadUrlForLayer"],"Effect":"Allow","Resource":"*"}\n```

## Q99: What is an ECR registry scanning configuration?
**A:** Registry-level setting controlling scan type and filters across repositories.

**Code:**
```bash\naws ecr get-registry-scanning-configuration\n```

## Q100: ECR interview summary?
**A:** ECR is a managed container registry; key topics are auth, IAM, immutability, scanning, lifecycle, replication, VPC endpoints, signing, and secure CI/CD image promotion.

**Code:**
```text\nSecure build -> scan/sign -> push immutable -> deploy digest -> lifecycle cleanup\n```
