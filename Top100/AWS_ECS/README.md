# AWS ECS Interview Questions and Answers


## Q1: What is Amazon ECS?
**A:** Amazon Elastic Container Service (ECS) is a fully managed container orchestration service to run, stop, and manage Docker containers on a cluster. It integrates with AWS IAM, VPC, ALB/NLB, ECR, CloudWatch, and CloudTrail.

**Code:**
```bash
aws ecs list-clusters
```

## Q2: What are ECS launch types?
**A:** ECS supports EC2 launch type (you manage EC2 instances) and Fargate launch type (serverless, AWS manages infrastructure). External launch type is used for ECS Anywhere.

**Code:**
```text
Launch types: EC2 | FARGATE | EXTERNAL
```

## Q3: What is an ECS cluster?
**A:** A logical grouping of tasks or services. For EC2 launch type it also groups container instances; for Fargate it is just a logical boundary.

**Code:**
```bash
aws ecs create-cluster --cluster-name demo-cluster
```

## Q4: What is a task definition?
**A:** A JSON blueprint describing how to run containers: image, CPU/memory, ports, env vars, volumes, logging, IAM roles, networking mode, and constraints.

**Code:**
```json
{
  "family": "app",
  "networkMode": "awsvpc",
  "containerDefinitions": [{"name":"web","image":"nginx","essential":true}]
}
```

## Q5: What is an ECS task?
**A:** A running instantiation of a task definition. It is the smallest deployable unit in ECS (one or more containers).

**Code:**
```bash
aws ecs run-task --cluster demo --task-definition app:1
```

## Q6: What is an ECS service?
**A:** A service maintains desired number of tasks, restarts failed tasks, integrates with load balancers, and supports rolling/blue-green deployments.

**Code:**
```bash
aws ecs create-service --cluster demo --service-name web --task-definition app:1 --desired-count 2
```

## Q7: Difference between task and service?
**A:** A task is a single running copy. A service manages long-running tasks, desired count, replacement, load balancing, and deployments.

**Code:**
```text
Task = one run
Service = controller for N long-running tasks
```

## Q8: What is ECS Agent?
**A:** The ECS container agent runs on EC2 container instances, communicates with ECS control plane, starts/stops tasks, and reports status/metrics.

**Code:**
```bash
sudo systemctl status ecs
```

## Q9: What is a container instance?
**A:** An EC2 instance registered to an ECS cluster running the ECS agent and Docker/container runtime, capable of running ECS tasks.

**Code:**
```bash
aws ecs list-container-instances --cluster demo
```

## Q10: What is awsvpc network mode?
**A:** Each task gets its own ENI and private IP. Required for Fargate and recommended for EC2. Provides security-group-level isolation per task.

**Code:**
```json
"networkMode": "awsvpc"
```

## Q11: What other network modes exist?
**A:** `bridge` (Docker bridge, dynamic host port mapping), `host` (uses host network directly), `none` (no external networking), `awsvpc` (task ENI).

**Code:**
```text
bridge | host | awsvpc | none
```

## Q12: How does ECS integrate with ALB?
**A:** Service registers task IPs/ports with target group. ALB routes requests and performs health checks. With awsvpc, targets are task IPs.

**Code:**
```bash
aws elbv2 describe-target-health --target-group-arn <arn>
```

## Q13: Difference between ALB and NLB for ECS?
**A:** ALB is L7 (HTTP/HTTPS, path/host routing). NLB is L4 (TCP/UDP/TLS, very low latency, static IP). Choose based on protocol and routing needs.

**Code:**
```text
ALB -> HTTP APIs/microservices
NLB -> TCP/gRPC/low-latency/static IP
```

## Q14: What is ECS service discovery?
**A:** Uses AWS Cloud Map to register task IPs in DNS/namespace so services can discover each other by name.

**Code:**
```bash
aws servicediscovery list-namespaces
```

## Q15: What is AWS Cloud Map?
**A:** A service discovery service for cloud resources. ECS can auto-register/deregister task instances with Cloud Map namespaces/services.

**Code:**
```text
service.namespace -> task IP records
```

## Q16: What is the task execution role?
**A:** IAM role used by ECS agent to pull images from ECR, push logs to CloudWatch, and fetch secrets from SSM/Secrets Manager.

**Code:**
```json
"executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole"
```

## Q17: What is the task role?
**A:** IAM role assumed by application code inside the container to access AWS APIs (S3, DynamoDB, SQS etc.). Follows least privilege.

**Code:**
```json
"taskRoleArn": "arn:aws:iam::123456789012:role/myAppTaskRole"
```

## Q18: Difference between task role and task execution role?
**A:** Execution role is for ECS agent infrastructure actions. Task role is for your application permissions.

**Code:**
```text
Execution role: pull image, send logs, read secret
Task role: app calls S3/DynamoDB/etc.
```

## Q19: How do you pass secrets to ECS tasks?
**A:** Use Secrets Manager or SSM Parameter Store references in task definition `secrets`; injected as environment variables at task start.

**Code:**
```json
"secrets":[{"name":"DB_PASS","valueFrom":"arn:aws:ssm:...:parameter/dbpass"}]
```

## Q20: How do you store container logs?
**A:** Commonly `awslogs` driver to CloudWatch Logs. Also FireLens for Fluent Bit/Fluentd routing to S3/OpenSearch/etc.

**Code:**
```json
"logConfiguration":{"logDriver":"awslogs","options":{"awslogs-group":"/ecs/app","awslogs-region":"us-east-1","awslogs-stream-prefix":"ecs"}}
```

## Q21: What is FireLens?
**A:** An ECS log routing feature using Fluent Bit/Fluentd sidecar to send logs to multiple destinations with flexible filtering/transform.

**Code:**
```text
App container -> FireLens (Fluent Bit) -> CloudWatch/S3/OpenSearch
```

## Q22: What is ECS capacity provider?
**A:** Manages infrastructure capacity for services/tasks. For EC2 it manages ASG scaling; for Fargate uses FARGATE/FARGATE_SPOT.

**Code:**
```bash
aws ecs create-capacity-provider --name cp1 --auto-scaling-group-provider ...
```

## Q23: What is FARGATE_SPOT?
**A:** Fargate Spot runs tasks on spare capacity at lower cost but can be interrupted with 2-minute notice. Good for fault-tolerant workloads.

**Code:**
```json
"capacityProviderStrategy":[{"capacityProvider":"FARGATE_SPOT","weight":1}]
```

## Q24: When use EC2 vs Fargate?
**A:** EC2 for control, custom AMIs, GPUs, lower steady-state cost with reservations. Fargate for serverless ops, isolation, bursty workloads, simpler management.

**Code:**
```text
Need node control/GPU/daemon -> EC2
Need no server management -> Fargate
```

## Q25: What is ECS Service Auto Scaling?
**A:** Adjusts service desired count using target tracking, step scaling, or scheduled scaling based on CloudWatch metrics.

**Code:**
```bash
aws application-autoscaling register-scalable-target --service-namespace ecs ...
```

## Q26: Which metrics are used for ECS scaling?
**A:** Common: `ECSServiceAverageCPUUtilization`, `ECSServiceAverageMemoryUtilization`, ALB `RequestCountPerTarget`, or custom CloudWatch metrics.

**Code:**
```text
Target tracking: keep average CPU at 60%
```

## Q27: What is target tracking scaling?
**A:** Auto scaling policy that adjusts tasks to keep a metric near target value, similar to thermostat.

**Code:**
```json
{"TargetValue":60.0,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"}}
```

## Q28: What is rolling deployment in ECS?
**A:** New task definition tasks start while old tasks drain/stop according to minimum healthy percent and maximum percent settings.

**Code:**
```json
"deploymentConfiguration":{"minimumHealthyPercent":50,"maximumPercent":200}
```

## Q29: What is minimumHealthyPercent?
**A:** Lower bound on number of healthy tasks during deployment as percent of desired count. Protects availability.

**Code:**
```text
desired=4, minHealthy=50% => at least 2 healthy during deploy
```

## Q30: What is maximumPercent?
**A:** Upper bound on total tasks (old+new) during deployment. Controls rollout speed/capacity overhead.

**Code:**
```text
desired=4, max=200% => up to 8 tasks temporarily
```

## Q31: What is blue/green deployment in ECS?
**A:** Uses CodeDeploy to shift traffic between old (blue) and new (green) target groups with hooks, alarms, and automatic rollback.

**Code:**
```text
ALB listener -> Blue TG (v1) / Green TG (v2)
```

## Q32: How do ECS health checks work?
**A:** Container health check (Dockerfile/ task def) indicates container health. ALB target group health check determines traffic routing.

**Code:**
```json
"healthCheck":{"command":["CMD-SHELL","curl -f http://localhost/ || exit 1"],"interval":30}
```

## Q33: Difference between container health check and ALB health check?
**A:** Container health affects task status/replacement by ECS. ALB health affects whether target receives traffic.

**Code:**
```text
Container HC -> ECS task health
ALB HC -> load balancer routing
```

## Q34: What is a deployment circuit breaker?
**A:** ECS feature that detects failed deployments and can stop rollout and optionally roll back to last completed deployment.

**Code:**
```json
"deploymentCircuitBreaker":{"enable":true,"rollback":true}
```

## Q35: What is ECS Exec?
**A:** Allows secure interactive shell/command execution into running ECS containers using SSM Session Manager for debugging.

**Code:**
```bash
aws ecs execute-command --cluster demo --task <id> --container web --interactive --command "/bin/sh"
```

## Q36: How do you secure ECS tasks?
**A:** Use awsvpc, least-privilege IAM, private subnets, security groups, secrets manager, image scanning, read-only root FS, non-root user, patch images.

**Code:**
```json
"readonlyRootFilesystem": true
```

## Q37: How does ECS pull images from ECR?
**A:** Task execution role grants ECR permissions. Agent pulls image using those credentials; in private subnets use NAT or ECR VPC endpoints.

**Code:**
```text
ECR perms: ecr:GetAuthorizationToken, BatchGetImage, GetDownloadUrlForLayer
```

## Q38: What is ECR image scanning?
**A:** Scans container images for CVEs. Can be basic or enhanced (Inspector). Results guide patching.

**Code:**
```bash
aws ecr start-image-scan --repository-name app --image-id imageTag=latest
```

## Q39: What is the difference between ECR public and private?
**A:** Private repos are IAM-controlled in your account. Public ECR hosts publicly pullable images.

**Code:**
```bash
aws ecr describe-repositories
```

## Q40: What is a task placement strategy (EC2)?
**A:** Controls how tasks are placed: `spread` (by AZ/instanceId), `binpack` (pack by CPU/memory to save cost), `random`.

**Code:**
```json
"placementStrategy":[{"type":"spread","field":"attribute:ecs.availability-zone"}]
```

## Q41: What is a task placement constraint?
**A:** Rules limiting where tasks run: `distinctInstance`, `memberOf` (cluster query language).

**Code:**
```json
"placementConstraints":[{"type":"distinctInstance"}]
```

## Q42: What is binpack strategy?
**A:** Places tasks on instances with least available CPU/memory that still fits, maximizing utilization and reducing instance count.

**Code:**
```json
{"type":"binpack","field":"memory"}
```

## Q43: What is spread strategy?
**A:** Distributes tasks across specified values (e.g., AZ) to improve availability.

**Code:**
```json
{"type":"spread","field":"attribute:ecs.availability-zone"}
```

## Q44: What is ECS Anywhere?
**A:** Run ECS tasks on your on-premises servers or VMs by registering them as EXTERNAL instances with ECS control plane.

**Code:**
```bash
aws ecs create-cluster --cluster-name onprem --settings name=containerInsights,value=enabled
```

## Q45: How do you handle persistent storage in ECS?
**A:** Use EFS for shared persistent storage (works with Fargate), bind mounts/host volumes for EC2, or external DB/S3 for data.

**Code:**
```json
"volumes":[{"name":"data","efsVolumeConfiguration":{"fileSystemId":"fs-123"}}]
```

## Q46: Can Fargate use EBS?
**A:** EBS is not a general shared mount for Fargate tasks; Fargate supports ephemeral storage and EFS. (ECS on EC2 supports Docker volumes/EBS patterns differently.)

**Code:**
```text
Fargate persistent shared storage -> EFS
```

## Q47: What is ephemeral storage in Fargate?
**A:** Task-local storage for scratch space. Default 20 GiB, can be increased (up to configured limit). Data lost when task stops.

**Code:**
```json
"ephemeralStorage":{"sizeInGiB":100}
```

## Q48: How do you update an ECS service?
**A:** Register new task definition revision and update service to use it; ECS performs deployment based on deployment config.

**Code:**
```bash
aws ecs update-service --cluster demo --service web --task-definition app:2
```

## Q49: What is service connect?
**A:** ECS Service Connect provides service-to-service communication with built-in discovery, traffic telemetry, and client-side networking using Envoy.

**Code:**
```text
Client task -> Service Connect proxy -> target service
```

## Q50: Difference between Service Connect and App Mesh?
**A:** Service Connect is ECS-native simplified service networking. App Mesh is a full service mesh with broader Envoy-based features and more config complexity.

**Code:**
```text
Simple ECS networking/observability -> Service Connect
Full mesh policies/routing -> App Mesh
```

## Q51: What is ECS App Mesh integration?
**A:** Adds Envoy sidecar for traffic control, mTLS, retries, and observability across services.

**Code:**
```text
Task: [app container] + [envoy sidecar]
```

## Q52: How do you manage environment-specific config?
**A:** Use task definition env vars for non-sensitive values, SSM/Secrets Manager for sensitive values, and separate task defs/services per env.

**Code:**
```json
"environment":[{"name":"APP_ENV","value":"prod"}]
```

## Q53: How does ECS handle task failure?
**A:** Service scheduler replaces failed tasks to maintain desired count. Standalone tasks do not get replaced unless run by scheduler/service.

**Code:**
```text
Service task dies -> service launches replacement
```

## Q54: What is desired count?
**A:** Number of task copies a service should keep running.

**Code:**
```bash
aws ecs update-service --cluster demo --service web --desired-count 4
```

## Q55: What is a standalone task?
**A:** Task started with RunTask/StartTask not managed by a service. Useful for one-off/batch jobs.

**Code:**
```bash
aws ecs run-task --launch-type FARGATE ...
```

## Q56: How to run scheduled tasks in ECS?
**A:** Use EventBridge Scheduler/Rules to run ECS tasks on cron/rate schedules.

**Code:**
```bash
aws events put-rule --schedule-expression "rate(5 minutes)" --name ecs-rule
```

## Q57: What is EventBridge integration with ECS?
**A:** EventBridge can invoke RunTask on schedule or on event pattern (e.g., S3 upload).

**Code:**
```text
S3 event -> EventBridge rule -> ECS RunTask
```

## Q58: How do you debug failing ECS tasks?
**A:** Check task stopped reason, container exit code, CloudWatch logs, task definition, IAM, image pull, ENI/security group, health checks.

**Code:**
```bash
aws ecs describe-tasks --cluster demo --tasks <task-id>
```

## Q59: Common task stop reasons?
**A:** Image pull error, OOM, health check failure, cannot pull secrets, insufficient resources, application exit/crash.

**Code:**
```text
Essential container exited -> task stopped
```

## Q60: What is OOM in ECS?
**A:** Container exceeded memory limit and was killed. Fix by right-sizing memory, fixing leaks, or optimizing app.

**Code:**
```text
Exit code 137 often indicates OOM kill
```

## Q61: How to choose CPU/memory for tasks?
**A:** Start with profiling/load tests, set requests/limits appropriately (EC2) or valid Fargate combos, monitor CloudWatch metrics, then tune.

**Code:**
```text
Fargate valid combo example: 0.5 vCPU / 1-4 GB
```

## Q62: What are Fargate CPU/memory combinations?
**A:** Fargate requires specific valid pairs (e.g., 256 CPU with 512-2048 MB). Invalid combos are rejected.

**Code:**
```text
256 (.25 vCPU): 512,1024,2048 MB
```

## Q63: What is ECS tagging?
**A:** Metadata key-values on clusters, services, tasks, task defs for cost allocation, access control, automation.

**Code:**
```bash
aws ecs tag-resource --resource-arn <arn> --tags key=env,value=prod
```

## Q64: How to implement least privilege for ECS?
**A:** Separate task roles per service, minimal IAM actions/resources, no wildcard in prod, use condition keys, scoped execution role.

**Code:**
```json
{"Effect":"Allow","Action":["s3:GetObject"],"Resource":["arn:aws:s3:::my-bucket/*"]}
```

## Q65: What is the ECS metadata endpoint?
**A:** Endpoint inside task providing task/container metadata (IDs, IPs, stats). Useful for logging/observability.

**Code:**
```bash
curl $ECS_CONTAINER_METADATA_URI_V4
```

## Q66: How do you collect metrics from ECS?
**A:** Use CloudWatch Container Insights, service/task metrics, Prometheus/OpenTelemetry sidecar, and ALB metrics.

**Code:**
```bash
aws cloudwatch list-metrics --namespace ECS/ContainerInsights
```

## Q67: What is Container Insights?
**A:** CloudWatch feature collecting ECS/EKS/container metrics and logs (CPU, memory, network, disk, task counts).

**Code:**
```text
Enable cluster setting: containerInsights=enabled
```

## Q68: How do ECS and ECR work together?
**A:** Build image, push to ECR repo, reference ECR image URI in task definition, ECS pulls at task launch.

**Code:**
```bash
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/app:1.0
```

## Q69: How do you use private subnets for ECS tasks?
**A:** Place tasks in private subnets, use ALB in public subnets, NAT/VPC endpoints for outbound/AWS services, restrict SGs.

**Code:**
```text
Internet -> ALB (public) -> Tasks (private) -> NAT/ECR endpoint
```

## Q70: What VPC endpoints are useful for ECS/Fargate?
**A:** ECR API/DKR, S3 (gateway), CloudWatch Logs, Secrets Manager, SSM, STS to avoid NAT dependency.

**Code:**
```text
com.amazonaws.region.ecr.api (Interface endpoint)
```

## Q71: How does security group work with awsvpc tasks?
**A:** Each task ENI gets SGs. You can allow ALB SG to task port only, providing fine-grained network control.

**Code:**
```text
Inbound: allow TCP 8080 from sg-alb
```

## Q72: Can multiple containers run in one ECS task?
**A:** Yes. They share network (awsvpc), can share volumes, and have dependent startup ordering. Use for sidecars.

**Code:**
```json
"containerDefinitions":[{"name":"app"...},{"name":"envoy"...}]
```

## Q73: What is dependsOn in task definition?
**A:** Defines container startup/shutdown dependency and condition (START, COMPLETE, SUCCESS, HEALTHY).

**Code:**
```json
"dependsOn":[{"containerName":"envoy","condition":"HEALTHY"}]
```

## Q74: What is essential container?
**A:** If an essential container stops, the task stops. Non-essential can stop without stopping whole task.

**Code:**
```json
"essential": true
```

## Q75: What is a service quota in ECS?
**A:** Account/region limits like number of clusters/services/tasks. Can request increases via Service Quotas.

**Code:**
```bash
aws service-quotas list-service-quotas --service-code ecs
```

## Q76: How do you perform canary release on ECS?
**A:** Use CodeDeploy blue/green with weighted traffic shifting (e.g., 10% then 100%) and CloudWatch alarms for rollback.

**Code:**
```text
10% traffic to green -> monitor -> 100%
```

## Q77: What alarms trigger ECS rollback?
**A:** CloudWatch alarms on 5xx, latency, unhealthy hosts, or custom app metrics tied to CodeDeploy deployment group.

**Code:**
```text
Alarm: ALB TargetResponseTime > threshold -> rollback
```

## Q78: What is task protection?
**A:** Protects specific tasks from scale-in deployments/Auto Scaling termination while doing long work.

**Code:**
```bash
aws ecs update-task-protection --cluster demo --tasks <id> --protection-enabled
```

## Q79: How to handle graceful shutdown?
**A:** Handle SIGTERM in app, set `stopTimeout`, deregister from LB, finish in-flight requests, then exit.

**Code:**
```json
"stopTimeout": 30
```

## Q80: What is deregistration delay?
**A:** ALB target group setting that waits before fully deregistering target, allowing in-flight requests to complete.

**Code:**
```text
deregistration_delay.timeout_seconds = 30
```

## Q81: How to do cross-region DR for ECS?
**A:** Replicate images to another region ECR, IaC for clusters/services, multi-region DB strategy, Route 53 failover/latency routing.

**Code:**
```text
Route 53 failover -> ALB us-east-1 / ALB eu-west-1
```

## Q82: How do you cost optimize ECS?
**A:** Right-size tasks, use Fargate Spot/EC2 Spot, binpack on EC2, scale to zero where possible, turn off idle envs, use Savings Plans/RI for EC2.

**Code:**
```text
Compute Optimizer + CloudWatch utilization -> right-size
```

## Q83: Difference between ECS and EKS?
**A:** ECS is AWS-native simpler orchestrator. EKS is managed Kubernetes with Kubernetes ecosystem/portability but more operational complexity.

**Code:**
```text
Need K8s portability/ecosystem -> EKS
Need simpler AWS-native -> ECS
```

## Q84: Difference between ECS and Lambda?
**A:** ECS runs containers continuously/long-running with more control. Lambda is function-based, event-driven, short-lived, per-invocation scaling.

**Code:**
```text
Long-running API/container -> ECS
Short event function -> Lambda
```

## Q85: How does ECS integrate with IAM for security?
**A:** IAM controls who can call ECS APIs; task roles grant app permissions; execution role grants agent permissions; IRSA-like equivalent not needed because task role is native.

**Code:**
```text
Principal permissions + taskRoleArn + executionRoleArn
```

## Q86: What is a revision of task definition?
**A:** Immutable versioned snapshot. Updating creates new revision (family:1, family:2). Services can roll back by using older revision.

**Code:**
```bash
aws ecs list-task-definitions --family-prefix app
```

## Q87: Can you update a task definition in place?
**A:** No. Task definitions are immutable; you register a new revision.

**Code:**
```bash
aws ecs register-task-definition --cli-input-json file://taskdef.json
```

## Q88: How do you mount secrets as files?
**A:** Use ECS task definition secrets with supported mechanisms/volumes or fetch at startup; commonly env injection. For file-based needs, use sidecar/bootstrap script.

**Code:**
```bash
# bootstrap example
aws secretsmanager get-secret-value --secret-id mysecret --query SecretString --output text > /tmp/secret
```

## Q89: What is the default ECS scheduler?
**A:** Service scheduler maintains desired count and placement for services; also supports daemon scheduling strategy for one task per instance.

**Code:**
```text
Scheduling strategies: REPLICA | DAEMON
```

## Q90: What is DAEMON scheduling strategy?
**A:** Runs exactly one task per active container instance that meets constraints. Useful for monitoring/log agents on EC2.

**Code:**
```bash
aws ecs create-service --scheduling-strategy DAEMON ...
```

## Q91: How do you ensure high availability in ECS?
**A:** Run tasks across multiple AZs, use ALB health checks, minimum healthy percent, autoscaling, circuit breaker, multi-AZ dependencies.

**Code:**
```text
2+ AZs, desired>=2, spread by AZ
```

## Q92: How do you perform load testing for ECS?
**A:** Use tools like k6/JMeter/Locust, monitor CPU/memory/latency/throttling, validate autoscaling policies and ALB target health.

**Code:**
```bash
k6 run loadtest.js
```

## Q93: What is the role of CloudWatch alarms in ECS?
**A:** Trigger scaling, notify operators, or drive deployment rollback based on metrics/log patterns.

**Code:**
```bash
aws cloudwatch put-metric-alarm --alarm-name HighCPU ...
```

## Q94: How do you troubleshoot image pull errors?
**A:** Check ECR permissions, image URI/tag, NAT/VPC endpoints, subnet route, task execution role, and DockerHub rate limits if using public images.

**Code:**
```text
CannotPullContainerError: check execution role + network path
```

## Q95: What is `awsvpcConfiguration`?
**A:** Network config for tasks using awsvpc: subnets, security groups, assign public IP setting.

**Code:**
```json
"awsvpcConfiguration":{"subnets":["subnet-a"],"securityGroups":["sg-a"],"assignPublicIp":"DISABLED"}
```

## Q96: How do you use capacity provider strategy in service?
**A:** Define providers with base/weight so ECS distributes tasks across FARGATE and FARGATE_SPOT or EC2 providers.

**Code:**
```json
[{"capacityProvider":"FARGATE","weight":1,"base":1},{"capacityProvider":"FARGATE_SPOT","weight":3}]
```

## Q97: What does base and weight mean?
**A:** Base sets minimum tasks on a provider. Weight sets relative proportion for remaining tasks.

**Code:**
```text
base=1 on FARGATE, weights FARGATE:1 FARGATE_SPOT:3
```

## Q98: What is lifecycle hook in ECS EC2 ASG integration?
**A:** Capacity provider uses ASG lifecycle hooks to manage instance scale-in protection while tasks are running.

**Code:**
```text
ASG scale-in blocked while ECS tasks protected
```

## Q99: How do you patch ECS EC2 instances?
**A:** Use Bottlerocket/ECS-optimized AMI updates, ASG instance refresh, or replace instances; drain tasks before termination.

**Code:**
```bash
aws autoscaling start-instance-refresh --auto-scaling-group-name ecs-asg
```

## Q100: What is Bottlerocket?
**A:** A minimal, secure Linux OS purpose-built for containers, often used for ECS/EKS nodes.

**Code:**
```text
Bottlerocket -> reduced attack surface, atomic updates
```
