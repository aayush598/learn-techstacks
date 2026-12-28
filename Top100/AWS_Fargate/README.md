# AWS Fargate Interview Questions and Answers


## Q1: What is AWS Fargate?
**A:** AWS Fargate is a serverless compute engine for containers that works with Amazon ECS and EKS. You run containers without managing EC2 instances; AWS provisions and manages infrastructure.

**Code:**
```text
ECS/EKS task/pod -> Fargate (no EC2 to manage)
```

## Q2: Fargate vs EC2 launch type?
**A:** Fargate removes host management, patching, and capacity planning; you pay per task resources. EC2 gives node-level control, custom AMIs, GPUs, daemonsets/agents flexibility, and can be cheaper for steady workloads.

**Code:**
```text
Choose Fargate: simplicity/isolation
Choose EC2: control/cost optimization/special workloads
```

## Q3: Which orchestrators support Fargate?
**A:** Amazon ECS and Amazon EKS both support Fargate.

**Code:**
```text
ECS on Fargate
EKS on Fargate
```

## Q4: What is a Fargate task?
**A:** In ECS, a task is one running copy of a task definition. On Fargate, each task runs in its own isolated compute environment.

**Code:**
```bash
aws ecs run-task --launch-type FARGATE --task-definition app:1 --cluster demo --network-configuration ...
```

## Q5: What is a Fargate pod?
**A:** In EKS, pods matching a Fargate Profile are scheduled on Fargate. Each pod gets isolated compute.

**Code:**
```yaml
# pod scheduled via Fargate profile selector
metadata:
  namespace: apps
  labels: {run: api}
```

## Q6: How is isolation provided in Fargate?
**A:** Each ECS task or EKS pod runs in a dedicated kernel/runtime boundary (microVM-like isolation), reducing noisy-neighbor and security risks.

**Code:**
```text
Task A isolated from Task B (no shared host kernel access)
```

## Q7: What networking mode is used by Fargate in ECS?
**A:** `awsvpc` is required. Each task gets its own ENI and private IP.

**Code:**
```json
"networkMode": "awsvpc"
```

## Q8: Do Fargate tasks get public IPs?
**A:** Only if launched in a public subnet and `assignPublicIp` is ENABLED. For private subnets, use NAT/endpoints and no public IP.

**Code:**
```json
"awsvpcConfiguration":{"subnets":["subnet-1"],"assignPublicIp":"DISABLED"}
```

## Q9: How do you define CPU and memory for Fargate?
**A:** Use supported CPU/memory combinations in task definition. Invalid combinations are rejected.

**Code:**
```json
"cpu": "512", "memory": "1024"
```

## Q10: What are common Fargate CPU/memory combos?
**A:** Examples: 0.25 vCPU with 0.5-2GB, 0.5 vCPU with 1-4GB, 1 vCPU with 2-8GB, etc. Check current AWS docs for full list.

**Code:**
```text
256 CPU -> 512-2048 MB
512 CPU -> 1024-4096 MB
```

## Q11: What is ephemeral storage in Fargate?
**A:** Task-local storage. Default 20 GiB; configurable larger (up to supported max). Data is lost when task stops.

**Code:**
```json
"ephemeralStorage": {"sizeInGiB": 100}
```

## Q12: How do you persist data with Fargate?
**A:** Use EFS for shared persistent files, or external services like S3/RDS/DynamoDB. Local ephemeral storage is not durable.

**Code:**
```json
"volumes":[{"name":"efs","efsVolumeConfiguration":{"fileSystemId":"fs-123","transitEncryption":"ENABLED"}}]
```

## Q13: Can Fargate use EBS?
**A:** EBS is not a general shared persistent volume for Fargate tasks. Prefer EFS for file persistence or managed databases/object storage.

**Code:**
```text
Need POSIX shared persistent FS on Fargate -> EFS
```

## Q14: How does Fargate pull container images?
**A:** ECS agent infrastructure (managed by AWS) pulls image using task execution role. Ensure ECR permissions and network path (NAT or VPC endpoints).

**Code:**
```text
Task execution role -> ECR pull -> start container
```

## Q15: What IAM roles are used with ECS on Fargate?
**A:** Task execution role (pull image, logs, secrets) and task role (application AWS API permissions).

**Code:**
```json
"executionRoleArn":"arn:aws:iam::123:role/ecsTaskExecutionRole",
"taskRoleArn":"arn:aws:iam::123:role/appRole"
```

## Q16: How do you pass secrets to Fargate tasks?
**A:** Reference Secrets Manager or SSM Parameter Store in task definition `secrets`; values injected as env vars at launch.

**Code:**
```json
"secrets":[{"name":"DB_PASS","valueFrom":"arn:aws:secretsmanager:...:secret:dbpass"}]
```

## Q17: How does logging work on Fargate?
**A:** Use `awslogs` driver to CloudWatch Logs, or FireLens to route logs to other destinations.

**Code:**
```json
"logConfiguration":{"logDriver":"awslogs","options":{"awslogs-group":"/ecs/app","awslogs-region":"us-east-1","awslogs-stream-prefix":"fargate"}}
```

## Q18: How do you debug a Fargate task?
**A:** Check stopped reason, exit code, CloudWatch logs, task definition, ENI/SG/subnet, IAM roles, health checks. Use ECS Exec for interactive shell if enabled.

**Code:**
```bash
aws ecs describe-tasks --cluster demo --tasks <task-arn>
```

## Q19: What is ECS Exec on Fargate?
**A:** Allows running commands inside a running container via SSM Session Manager. Requires task role permissions and Exec enabled on service/task.

**Code:**
```bash
aws ecs execute-command --cluster demo --task <id> --container app --interactive --command "sh"
```

## Q20: How do you enable ECS Exec?
**A:** Enable `--enable-execute-command` on service/task, ensure task role has SSM Messages permissions, and platform/version requirements met.

**Code:**
```bash
aws ecs update-service --cluster demo --service web --enable-execute-command
```

## Q21: What is Fargate platform version?
**A:** Defines the runtime environment (kernel, container runtime, features) used by Fargate tasks. Use LATEST or pin specific version for control.

**Code:**
```bash
aws ecs describe-services --cluster demo --services web --query 'services[0].platformVersion'
```

## Q22: Why pin platform version?
**A:** For controlled change management. `LATEST` gets new platform features/fixes automatically; pinned version avoids unexpected behavior changes.

**Code:**
```text
platformVersion: 1.4.0 (pinned) vs LATEST
```

## Q23: How does autoscaling work for ECS on Fargate?
**A:** Use Application Auto Scaling on service desired count with target tracking/step/scheduled policies.

**Code:**
```bash
aws application-autoscaling register-scalable-target --service-namespace ecs --resource-id service/demo/web --scalable-dimension ecs:service:DesiredCount --min-capacity 2 --max-capacity 20
```

## Q24: Can Fargate scale to zero?
**A:** ECS services can be set to desired count 0 (no running tasks). Event-driven processing can use EventBridge to run tasks on demand.

**Code:**
```bash
aws ecs update-service --cluster demo --service web --desired-count 0
```

## Q25: What is Fargate Spot?
**A:** Runs Fargate tasks on spare capacity at discount. Tasks may be interrupted with a 2-minute warning.

**Code:**
```json
"capacityProviderStrategy":[{"capacityProvider":"FARGATE","weight":1,"base":1},{"capacityProvider":"FARGATE_SPOT","weight":4}]
```

## Q26: When use Fargate Spot?
**A:** For fault-tolerant, stateless, retryable, batch/queue workloads. Avoid for single-instance critical latency-sensitive tasks.

**Code:**
```text
Good: queue workers, batch jobs
Risky: single-replica production API
```

## Q27: How to handle Fargate Spot interruption?
**A:** Design stateless tasks, checkpoint progress, handle SIGTERM, use multiple replicas and mixed capacity providers.

**Code:**
```text
SIGTERM received -> stop polling new work -> finish/flush -> exit
```

## Q28: How do you deploy on ECS Fargate?
**A:** Register new task definition revision and update service. Use rolling, blue/green (CodeDeploy), or external deployment controllers.

**Code:**
```bash
aws ecs update-service --cluster demo --service web --task-definition app:2
```

## Q29: What is a rolling deployment on Fargate?
**A:** ECS starts new tasks and stops old tasks based on min healthy/max percent. No EC2 management required.

**Code:**
```json
"deploymentConfiguration":{"minimumHealthyPercent":100,"maximumPercent":200}
```

## Q30: What is blue/green for ECS Fargate?
**A:** CodeDeploy shifts traffic between blue and green target groups. Supports canary, linear, and all-at-once with rollback.

**Code:**
```text
ALB -> Blue TG (old) / Green TG (new)
```

## Q31: How do health checks work for Fargate tasks?
**A:** Container health check determines task health; ALB/NLB target group health checks determine traffic eligibility.

**Code:**
```json
"healthCheck":{"command":["CMD-SHELL","curl -f http://localhost:8080/health || exit 1"],"interval":30,"retries":3}
```

## Q32: What happens if a Fargate task fails health check?
**A:** ECS service replaces unhealthy tasks. Load balancer stops routing traffic to unhealthy targets.

**Code:**
```text
Unhealthy container -> task replaced by service scheduler
```

## Q33: How do you load balance Fargate tasks?
**A:** Use ALB/NLB with target groups. For awsvpc tasks, register targets by IP.

**Code:**
```text
ALB -> target group (type ip) -> Fargate task ENIs
```

## Q34: Can you use NLB with Fargate?
**A:** Yes. NLB supports Fargate tasks (IP targets). Useful for TCP/UDP, static IPs, PrivateLink.

**Code:**
```bash
aws elbv2 create-target-group --target-type ip --protocol TCP --port 80 --vpc-id vpc-123
```

## Q35: How do you use private subnets for Fargate?
**A:** Run tasks in private subnets, disable public IP, route outbound via NAT or VPC endpoints for ECR/Logs/Secrets.

**Code:**
```text
Private subnet task -> VPC endpoints (ECR, S3, Logs) -> no internet needed
```

## Q36: Which VPC endpoints are important for Fargate?
**A:** ECR API, ECR DKR, S3 gateway, CloudWatch Logs, Secrets Manager, SSM, STS, ECS telemetry as needed.

**Code:**
```text
com.amazonaws.us-east-1.ecr.dkr
com.amazonaws.us-east-1.ecr.api
```

## Q37: What security groups apply to Fargate tasks?
**A:** The ENI attached to each task uses configured security groups. This gives per-task network firewall control.

**Code:**
```json
"securityGroups":["sg-app"],"subnets":["subnet-private-a"]
```

## Q38: How do you restrict Fargate task egress?
**A:** Use SG egress rules, NACLs, private subnets without NAT, and VPC endpoints/firewall/proxy as needed.

**Code:**
```text
Egress only to sg-db:5432 and VPC endpoints
```

## Q39: Does Fargate support privileged containers?
**A:** No. Fargate does not allow privileged mode or host-level operations. This improves security but limits some workloads.

**Code:**
```text
Need privileged/sysctl/custom kernel modules -> use EC2/EKS nodes
```

## Q40: Can you run DaemonSets on EKS Fargate?
**A:** No. DaemonSets are not supported on Fargate because there are no customer-managed nodes. Use sidecars or node-based workloads.

**Code:**
```text
DaemonSet replacement on Fargate -> sidecar container per pod
```

## Q41: What is a Fargate Profile in EKS?
**A:** Specifies which pods (namespace/labels) run on Fargate. Pods matching selectors are scheduled onto Fargate.

**Code:**
```bash
aws eks create-fargate-profile --cluster-name demo --fargate-profile-name fp --pod-execution-role-arn <arn> --selectors namespace=apps
```

## Q42: What is pod execution role in EKS Fargate?
**A:** IAM role used by Fargate infrastructure to pull images, write logs, etc., for EKS pods.

**Code:**
```text
Fargate pod execution role -> ECR/CloudWatch permissions
```

## Q43: How is EKS Fargate different from ECS Fargate?
**A:** ECS uses task definitions/services. EKS uses Kubernetes pods/deployments and Fargate profiles. Both are serverless compute for containers.

**Code:**
```text
ECS: task def + service
EKS: pod spec + fargate profile
```

## Q44: Can Fargate access EFS?
**A:** Yes. ECS and EKS on Fargate support EFS for persistent shared storage.

**Code:**
```json
"efsVolumeConfiguration":{"fileSystemId":"fs-123","transitEncryption":"ENABLED"}
```

## Q45: What are Fargate limitations?
**A:** No privileged containers, no daemonsets (EKS), limited host access/customization, no GPUs, specific CPU/memory combos, cold-start overhead possible.

**Code:**
```text
Need GPU/custom kernel/host daemon -> not Fargate
```

## Q46: How do you handle compliance on Fargate?
**A:** Use isolated tasks, least-privilege IAM, private networking, KMS encryption, image scanning, CloudTrail, Config, and audit logs.

**Code:**
```text
Fargate task isolation + IAM + private subnets + CloudTrail
```

## Q47: How do you encrypt Fargate ephemeral storage?
**A:** Fargate ephemeral storage is encrypted; you can configure KMS key options per platform capabilities. Also encrypt EFS/S3/RDS data.

**Code:**
```text
Use KMS for secrets, logs, EFS, and supported storage encryption
```

## Q48: How do you monitor Fargate?
**A:** CloudWatch metrics/logs, Container Insights, ECS task metadata, X-Ray/OpenTelemetry, ALB metrics.

**Code:**
```bash
aws cloudwatch get-metric-statistics --namespace ECS/ContainerInsights --metric-name CpuUtilized ...
```

## Q49: What is Container Insights for Fargate?
**A:** Collects CPU/memory/network/storage metrics at cluster/service/task/container levels for ECS/EKS including Fargate.

**Code:**
```text
Enable: aws ecs put-account-setting --name containerInsights --value enabled
```

## Q50: How to right-size Fargate tasks?
**A:** Profile CPU/memory usage under load, adjust task size to avoid throttling/OOM while minimizing waste, use load tests.

**Code:**
```text
Observe p95 CPU/memory -> choose smallest valid combo with headroom
```

## Q51: What causes OOM on Fargate?
**A:** App memory usage exceeds task/container memory allocation. Fix by increasing memory, fixing leaks, setting JVM/runtime limits.

**Code:**
```text
Exit code 137 / OutOfMemoryError
```

## Q52: How do you control costs on Fargate?
**A:** Right-size CPU/memory, use Spot for tolerant workloads, scale down off-hours, reduce log/storage waste, use Savings Plans for compute.

**Code:**
```text
Compute Savings Plans can apply to Fargate usage
```

## Q53: What are Fargate Savings Plans?
**A:** Commit to consistent compute spend ($/hr) for 1 or 3 years to get lower Fargate pricing.

**Code:**
```text
Savings Plans: flexible discount across Fargate/Lambda/EC2 (compute plans)
```

## Q54: How does Fargate pricing work?
**A:** Pay for vCPU and memory resources allocated per task/pod from start to stop (per-second billing with minimum).

**Code:**
```text
Cost = vCPU-hours * vCPU rate + GB-hours * memory rate
```

## Q55: How to reduce Fargate startup latency?
**A:** Use smaller images, minimize layers, keep images in same region ECR, pre-warm via min tasks, avoid heavy bootstrap, use SOCI/lazy loading where applicable.

**Code:**
```bash
docker image ls --format '{{.Repository}}:{{.Tag}} {{.Size}}'
```

## Q56: What is SOCI for Fargate?
**A:** Seekable OCI enables lazy loading of container images so tasks can start before full image download completes (supported scenarios).

**Code:**
```text
Large image -> SOCI index -> faster task startup
```

## Q57: How do you patch Fargate workloads?
**A:** Patch by rebuilding images with updated base packages and redeploying new task definition revisions. No host patching by user.

**Code:**
```text
New base image -> build -> push -> deploy new revision
```

## Q58: Who patches Fargate infrastructure?
**A:** AWS manages and patches underlying infrastructure. Customers patch container images and application dependencies.

**Code:**
```text
Shared responsibility: AWS infra, you container/app
```

## Q59: How do you use custom domains with Fargate apps?
**A:** Put ALB/NLB/API Gateway/CloudFront in front and map Route 53 records to it.

**Code:**
```bash
aws route53 change-resource-record-sets --hosted-zone-id Z123 ...
```

## Q60: Can Fargate run multiple containers per task?
**A:** Yes. Use sidecars for proxies, log routers, or config agents. Containers share task network in awsvpc.

**Code:**
```json
"containerDefinitions":[{"name":"app"...},{"name":"log-router"...}]
```

## Q61: What is a sidecar pattern on Fargate?
**A:** An auxiliary container in same task/pod (Envoy, Fluent Bit, OTEL collector) supporting main app.

**Code:**
```text
[app] + [fluent-bit sidecar] in one task
```

## Q62: How do you set task-level CPU/memory vs container-level?
**A:** Task-level is required for Fargate. Container-level limits/reservations can also be set but must fit task allocation.

**Code:**
```json
"cpu":"1024","memory":"2048","containerDefinitions":[{"cpu":512,"memory":1024,...}]
```

## Q63: What is soft limit memoryReservation?
**A:** In ECS, `memoryReservation` is soft limit; `memory` is hard limit. On Fargate follow valid task/container settings.

**Code:**
```json
"memoryReservation":512, "memory":1024
```

## Q64: How to handle secrets rotation with Fargate?
**A:** Use Secrets Manager rotation and redeploy/restart tasks or fetch secrets dynamically in app. Avoid baking secrets into images.

**Code:**
```text
Secrets Manager rotation -> app reads latest on startup/refresh
```

## Q65: What is the difference between Fargate and Lambda?
**A:** Lambda runs functions per invocation with runtime limits and event model. Fargate runs containers continuously or on demand with full process control and any language/runtime.

**Code:**
```text
HTTP API long-running/custom runtime -> Fargate
Short event handler -> Lambda
```

## Q66: What is the difference between Fargate and App Runner?
**A:** App Runner is higher-level PaaS for web apps/containers. Fargate gives lower-level ECS/EKS control over networking, scaling, sidecars, orchestration.

**Code:**
```text
Need simplest container web deploy -> App Runner
Need ECS/EKS control -> Fargate
```

## Q67: How do you connect Fargate tasks to RDS?
**A:** Place tasks in private subnets, allow SG inbound on DB port from task SG, use Secrets Manager for creds, TLS where possible.

**Code:**
```text
sg-task -> outbound 5432 allowed; sg-rds inbound 5432 from sg-task
```

## Q68: How to access DynamoDB from Fargate privately?
**A:** Use DynamoDB gateway VPC endpoint or public endpoint with NAT. Grant task role DynamoDB permissions.

**Code:**
```text
Private subnet + DynamoDB gateway endpoint + IAM task role
```

## Q69: Can Fargate tasks be in public subnet?
**A:** Yes, with assign public IP enabled and IGW route. Usually not recommended for production; prefer private subnets + ALB.

**Code:**
```json
"assignPublicIp":"ENABLED"
```

## Q70: How do you implement service-to-service auth on Fargate?
**A:** Use mTLS via service mesh (App Mesh), JWT/OAuth, security groups, and IAM (for AWS APIs).

**Code:**
```text
App Mesh + mTLS between ECS services
```

## Q71: What is App Mesh with Fargate?
**A:** Adds Envoy sidecar to tasks for traffic routing, retries, observability, and mTLS. Supported on ECS Fargate.

**Code:**
```text
[app] + [envoy] + [xray/otel optional]
```

## Q72: How to enable Fargate task metadata?
**A:** Use task metadata endpoint v4 inside container for task/container/network metadata.

**Code:**
```bash
echo $ECS_CONTAINER_METADATA_URI_V4
curl $ECS_CONTAINER_METADATA_URI_V4/task
```

## Q73: How do you perform rolling restarts on Fargate?
**A:** Force new deployment on ECS service; ECS replaces tasks while honoring deployment config.

**Code:**
```bash
aws ecs update-service --cluster demo --service web --force-new-deployment
```

## Q74: What happens during Fargate deployment?
**A:** New tasks launched, health checks pass, tasks registered to LB, old tasks drained and stopped per deployment settings.

**Code:**
```text
start new -> healthy -> drain old -> stop old
```

## Q75: How to use capacity provider with Fargate?
**A:** Set service capacity provider strategy with FARGATE and/or FARGATE_SPOT base/weight.

**Code:**
```json
"capacityProviderStrategy":[{"capacityProvider":"FARGATE","base":1,"weight":1}]
```

## Q76: What is `base` in capacity provider strategy?
**A:** Minimum number of tasks to run on specified provider.

**Code:**
```text
base=2 on FARGATE means first 2 tasks on FARGATE
```

## Q77: What is `weight` in capacity provider strategy?
**A:** Relative proportion of tasks beyond base across providers.

**Code:**
```text
weights 1:3 => ~25% FARGATE, ~75% FARGATE_SPOT
```

## Q78: How to troubleshoot CannotPullContainerError on Fargate?
**A:** Check task execution role ECR permissions, image URI, subnet routing/NAT, VPC endpoints, S3 endpoint for ECR layers, DNS settings.

**Code:**
```text
Need: ecr:GetAuthorizationToken, ecr:BatchCheckLayerAvailability, ecr:GetDownloadUrlForLayer, ecr:BatchGetImage
```

## Q79: How to troubleshoot ResourceInitializationError?
**A:** Often secrets/log config/IAM/network issue during setup. Check execution role access to Secrets Manager/SSM/KMS and CloudWatch logs permissions.

**Code:**
```text
Check: secrets valueFrom ARN, KMS decrypt permission, VPC endpoint for secretsmanager
```

## Q80: How to troubleshoot stuck provisioning?
**A:** Check ENI creation limits/IP availability in subnets, service-linked roles, subnet config, and AWS service health.

**Code:**
```bash
aws ec2 describe-subnets --subnet-ids subnet-1 --query 'Subnets[0].AvailableIpAddressCount'
```

## Q81: Why can Fargate task fail to start in private subnet?
**A:** No route to ECR/CloudWatch endpoints or NAT, missing VPC endpoints, DNS disabled in VPC, SG blocks HTTPS to endpoints.

**Code:**
```text
Private subnet needs NAT or VPC endpoints for image pull/logs
```

## Q82: How do you use FireLens on Fargate?
**A:** Add FireLens log router container and set app container log driver to `awsfirelens` with options for destination.

**Code:**
```json
{"name":"log_router","image":"amazon/aws-for-fluent-bit","firelensConfiguration":{"type":"fluentbit"}}
```

## Q83: Can you mount config files in Fargate?
**A:** You can bake into image, use env vars/secrets, use EFS files, or init sidecar patterns. No direct ConfigMap like Kubernetes native in ECS.

**Code:**
```text
Config options: env vars, Secrets Manager, SSM, EFS, image build
```

## Q84: How do you set ulimits on Fargate?
**A:** Set ulimits in container definition where supported (e.g., nofile).

**Code:**
```json
"ulimits":[{"name":"nofile","softLimit":10240,"hardLimit":10240}]
```

## Q85: How to enable health-check grace period in ECS Fargate?
**A:** Set service healthCheckGracePeriodSeconds to allow app startup before ALB health failures trigger replacement.

**Code:**
```bash
aws ecs create-service ... --health-check-grace-period-seconds 90
```

## Q86: What is the max task count consideration?
**A:** Depends on service quotas, subnet IPs, ENI limits, and scaling policies. Plan subnet CIDR size for task ENIs.

**Code:**
```text
Each awsvpc task consumes one ENI/private IP in subnet
```

## Q87: How to plan subnet size for Fargate?
**A:** Estimate max concurrent tasks per subnet plus overhead; use sufficiently large CIDRs (/24 gives ~251 usable IPs per subnet).

**Code:**
```text
100 tasks * 2 AZs = 50 ENIs/AZ => /26 may be tight, /24 safer
```

## Q88: How do you use CloudWatch alarms for Fargate?
**A:** Alarm on CPU/memory, ALB 5xx, running task count, log error patterns; trigger SNS or autoscaling actions.

**Code:**
```bash
aws cloudwatch put-metric-alarm --metric-name CPUUtilization --namespace AWS/ECS ...
```

## Q89: Can you run GPU workloads on Fargate?
**A:** No. GPU workloads require EC2/EKS node types with GPU support.

**Code:**
```text
GPU inference/training -> EC2 GPU instances
```

## Q90: How do you secure images for Fargate?
**A:** Use private ECR, scan images, immutable tags, minimal base images, non-root user, SBOM/signing, CI vulnerability gates.

**Code:**
```dockerfile
USER 1000
```

## Q91: What is a common production Fargate architecture?
**A:** Route53 -> ALB (public) -> ECS Fargate services (private subnets, multi-AZ) -> RDS/ElastiCache, with CloudWatch logs/alarms and CI/CD.

**Code:**
```text
Users -> ALB -> Fargate tasks (AZ-a/AZ-b) -> RDS Multi-AZ
```

## Q92: What are key Fargate interview trade-offs?
**A:** Simplicity/isolation vs less host control; faster ops vs potentially higher cost; easy scaling vs networking/IP planning and image startup considerations.

**Code:**
```text
Trade-off: no servers to manage, but less low-level tuning
```
## Q93: How does Fargate work with AWS Batch?
**A:** AWS Batch can use Fargate/Fargate Spot as compute environment for batch jobs, removing need to manage EC2 for containerized batch workloads.

**Code:**
```text
AWS Batch job queue -> Fargate compute environment -> container job
```

## Q94: How does Fargate handle service discovery?
**A:** In ECS, use Cloud Map or Service Connect. In EKS, use Kubernetes DNS/services; with Fargate pods networking follows VPC CNI patterns.

**Code:**
```text
api.local -> Cloud Map records -> task IPs
```

## Q95: What is the Fargate task lifecycle?
**A:** PROVISIONING -> PENDING -> ACTIVATING/RUNNING -> DEACTIVATING -> STOPPING -> STOPPED (simplified). Failures can happen at provisioning/image pull/startup.

**Code:**
```bash
aws ecs describe-tasks --cluster demo --tasks <id> --query 'tasks[0].lastStatus'
```

## Q96: How do you enforce no-public-IP policy for Fargate?
**A:** Launch in private subnets, set assignPublicIp DISABLED, use SCP/Config rules/IaC checks to prevent public subnet deployments.

**Code:**
```json
"assignPublicIp":"DISABLED"
```

## Q97: How do you handle long-running jobs on Fargate?
**A:** ECS Fargate supports long-running tasks/services; ensure appropriate timeout/retry/checkpoint logic and avoid relying on ephemeral storage for durability.

**Code:**
```text
Long-running worker -> heartbeat + checkpoint to S3/DynamoDB
```

## Q98: Can Fargate tasks use ARM64?
**A:** Yes. Fargate supports ARM-based (Graviton) and x86 architectures; choose matching image and task definition runtime platform.

**Code:**
```json
"runtimePlatform": {"cpuArchitecture":"ARM64","operatingSystemFamily":"LINUX"}
```

## Q99: What is runtimePlatform in task definition?
**A:** Specifies OS family and CPU architecture for the task (e.g., LINUX/X86_64 or LINUX/ARM64).

**Code:**
```json
"runtimePlatform": {"operatingSystemFamily":"LINUX","cpuArchitecture":"X86_64"}
```

## Q100: What are top Fargate production best practices?
**A:** Private subnets, least-privilege roles, right-size tasks, health checks, multi-AZ, autoscaling, Spot for tolerant workloads, immutable scanned images, centralized logs/metrics/alerts, and IaC.

**Code:**
```text
IaC + private networking + least privilege + observability + multi-AZ
```
