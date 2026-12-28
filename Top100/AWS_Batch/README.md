# AWS Batch Interview Questions and Answers

## Q1: What is AWS Batch?
**A:** AWS Batch is a fully managed service to run batch computing jobs at any scale. It dynamically provisions compute (EC2, Spot, Fargate) based on job requirements.

**Code:**
```bash
aws batch describe-job-queues
```

## Q2: When should you use AWS Batch?
**A:** For batch/parallel workloads like ETL, media processing, ML preprocessing, simulations, report generation, and queue-based compute jobs.

**Code:**
```text
Large parallel file processing -> AWS Batch
```

## Q3: What are core AWS Batch components?
**A:** Jobs, job definitions, job queues, compute environments, and scheduling.

**Code:**
```text
Job Definition -> Submit Job -> Job Queue -> Compute Environment
```

## Q4: What is a job in AWS Batch?
**A:** A unit of work submitted to a queue (containerized command/script with parameters, retries, dependencies).

**Code:**
```bash
aws batch submit-job --job-name myjob --job-queue my-queue --job-definition my-job-def
```

## Q5: What is a job definition?
**A:** Template for jobs: container image, vCPU/memory, command, env vars, IAM role, retry strategy, timeout, mount points.

**Code:**
```bash
aws batch register-job-definition --job-definition-name my-job-def --type container --container-properties '{"image":"busybox","vcpus":1,"memory":512,"command":["echo","hello"]}'
```

## Q6: What is a job queue?
**A:** Queue where jobs wait to be scheduled. It is connected to one or more compute environments with priority/order.

**Code:**
```bash
aws batch create-job-queue --job-queue-name my-queue --state ENABLED --priority 1 --compute-environment-order order=1,computeEnvironment=my-ce
```

## Q7: What is a compute environment?
**A:** Resource pool used to run jobs. Types: managed/unmanaged and EC2/Spot/Fargate/Fargate Spot.

**Code:**
```bash
aws batch create-compute-environment --compute-environment-name my-ce --type MANAGED --compute-resources type=EC2,minvCpus=0,maxvCpus=256,instanceTypes=m5,subnets=subnet-a,securityGroupIds=sg-1,instanceRole=ecsInstanceRole
```

## Q8: Managed vs unmanaged compute environment?
**A:** Managed: AWS provisions/scales compute. Unmanaged: you manage your own ECS compute resources.

**Code:**
```text
Use MANAGED for most cases
```

## Q9: What compute types does AWS Batch support?
**A:** EC2 On-Demand, EC2 Spot, Fargate, Fargate Spot, and EKS-based compute environments (context-specific).

**Code:**
```text
Fargate for serverless batch; EC2 for GPU/custom AMI
```

## Q10: How does AWS Batch scheduling work?
**A:** Scheduler evaluates runnable jobs in queues by priority and job requirements, then places them on available compute.

**Code:**
```text
Higher-priority queue jobs scheduled before lower priority
```

## Q11: What is job priority?
**A:** Queue-level priority (integer) used by scheduler when multiple queues share compute environment.

**Code:**
```text
Queue A priority 100 > Queue B priority 10
```

## Q12: What is a job dependency?
**A:** A job can depend on other jobs completing successfully before it runs.

**Code:**
```json
"dependsOn":[{"jobId":"abcd-1234"}]
```

## Q13: What is an array job?
**A:** A job that runs many copies (child jobs) with same definition but different index. Useful for parallel processing.

**Code:**
```bash
aws batch submit-job --job-name arr --job-queue my-queue --job-definition my-job-def --array-properties size=100
```

## Q14: How to use AWS_BATCH_JOB_ARRAY_INDEX?
**A:** Inside container, read env var to process specific shard/input.

**Code:**
```bash
#!/bin/bash
echo "Processing index $AWS_BATCH_JOB_ARRAY_INDEX"
```

## Q15: What is job retry strategy?
**A:** Defines how many automatic retries for failed jobs and optional retry conditions.

**Code:**
```json
"retryStrategy":{"attempts":3}
```

## Q16: What is exit code based retry?
**A:** Use evaluateOnExit rules to retry or exit based on container exit reason/code.

**Code:**
```json
"retryStrategy":{"attempts":3,"evaluateOnExit":[{"onStatusReason":"Host EC2*","action":"RETRY"},{"onExitCode":"137","action":"RETRY"}]}
```

## Q17: What is job timeout?
**A:** Maximum duration a job can run before AWS Batch terminates it.

**Code:**
```json
"timeout":{"attemptDurationSeconds":3600}
```

## Q18: What is job state lifecycle?
**A:** SUBMITTED, PENDING, RUNNABLE, STARTING, RUNNING, SUCCEEDED, FAILED.

**Code:**
```bash
aws batch describe-jobs --jobs <job-id>
```

## Q19: Difference between PENDING and RUNNABLE?
**A:** PENDING may be waiting on dependencies/evaluations. RUNNABLE is ready to be placed on compute but waiting for capacity.

**Code:**
```text
Dependency unmet -> PENDING
No capacity yet -> RUNNABLE
```

## Q20: Why job stuck in RUNNABLE?
**A:** No compute capacity, invalid compute env, insufficient instance types, subnet/IP issues, maxvCpus too low, AMI/launch issues.

**Code:**
```bash
aws batch describe-compute-environments --compute-environments my-ce
```

## Q21: How to debug failed job?
**A:** Check job status reason, CloudWatch logs, exit code, container image/command, IAM permissions, vCPU/memory sizing.

**Code:**
```bash
aws batch describe-jobs --jobs <job-id> --query 'jobs[0].{status:status,reason:statusReason,container:container}'
```

## Q22: How do logs work in AWS Batch?
**A:** Batch jobs send container stdout/stderr to CloudWatch Logs (awslogs driver) by default in most setups.

**Code:**
```bash
aws logs get-log-events --log-group-name /aws/batch/job --log-stream-name <stream>
```

## Q23: How to set environment variables in job?
**A:** Define in job definition or override at submit time.

**Code:**
```json
"environment":[{"name":"ENV","value":"prod"}]
```

## Q24: How to pass parameters to jobs?
**A:** Use parameters/ref placeholders in job definition command and pass values on submit.

**Code:**
```bash
aws batch register-job-definition --job-definition-name p --type container --parameters '{"input":"s3://b/in.csv"}' --container-properties '{"image":"busybox","vcpus":1,"memory":256,"command":["sh","-c","echo Ref::input"]}'
```

## Q25: What are job overrides?
**A:** Submit-time overrides for command, environment, resource requirements, etc.

**Code:**
```bash
aws batch submit-job --job-name t --job-queue my-queue --job-definition my-job-def --container-overrides command='["echo","override"]'
```

## Q26: What is vCPU and memory in Batch?
**A:** Resource requests for job container. Scheduler uses them to place jobs on compute.

**Code:**
```json
"resourceRequirements":[{"type":"VCPU","value":"2"},{"type":"MEMORY","value":"4096"}]
```

## Q27: What is fair-share scheduling?
**A:** Scheduling policy to distribute compute across share identifiers (teams/projects) to prevent one group from monopolizing.

**Code:**
```text
Team A and Team B get fair share of cluster capacity
```

## Q28: What is a scheduling policy?
**A:** Configuration for fair share behavior attached to job queue.

**Code:**
```bash
aws batch create-scheduling-policy --name fair --fairshare-policy computeReservation=20,shareDecaySeconds=3600
```

## Q29: What is share identifier?
**A:** Label on job used by fair-share scheduler to attribute usage to a user/team/project.

**Code:**
```bash
aws batch submit-job ... --share-identifier team-a
```

## Q30: Can AWS Batch use Spot Instances?
**A:** Yes. Managed EC2 compute environments can use Spot for cost savings with interruption handling.

**Code:**
```text
Use Spot for fault-tolerant, retryable batch jobs
```

## Q31: How to handle Spot interruptions in Batch?
**A:** Use retries, checkpointing, short job chunks, and mixed On-Demand/Spot strategies.

**Code:**
```json
"retryStrategy":{"attempts":5}
```

## Q32: What is allocation strategy?
**A:** For EC2 compute env: BEST_FIT, BEST_FIT_PROGRESSIVE, SPOT_CAPACITY_OPTIMIZED, SPOT_PRICE_CAPACITY_OPTIMIZED etc.

**Code:**
```text
SPOT_PRICE_CAPACITY_OPTIMIZED recommended for Spot
```

## Q33: What is minvCpus/maxvCpus?
**A:** Scaling bounds for managed compute environment. minvCpus keeps baseline capacity; maxvCpus caps scale.

**Code:**
```text
minvCpus=0 saves cost when idle
```

## Q34: How does Batch scale to zero?
**A:** With managed CE minvCpus 0, AWS Batch can scale down instances when no runnable jobs.

**Code:**
```text
No jobs -> no instances (after cooldown/scale down)
```

## Q35: What is the role of ECS in AWS Batch?
**A:** AWS Batch uses ECS to run containerized jobs on EC2/Fargate compute (Batch orchestrates scheduling on top).

**Code:**
```text
Batch = job scheduler/orchestrator; ECS = container execution
```

## Q36: What is EKS compute environment in Batch?
**A:** Allows running Batch jobs on Amazon EKS clusters.

**Code:**
```text
Use when standardizing on Kubernetes/EKS
```

## Q37: Fargate vs EC2 for Batch?
**A:** Fargate: no server management, good for simple jobs. EC2: GPU, custom AMIs, large instance choices, often cheaper at scale.

**Code:**
```text
GPU ML batch -> EC2
Simple container job -> Fargate
```

## Q38: Can Batch run GPU jobs?
**A:** Yes with EC2 GPU instance types in compute environment and appropriate container image/drivers.

**Code:**
```json
"resourceRequirements":[{"type":"GPU","value":"1"}]
```

## Q39: How to request GPU in job definition?
**A:** Use resourceRequirements GPU count and compatible image.

**Code:**
```json
"resourceRequirements":[{"type":"VCPU","value":"4"},{"type":"MEMORY","value":"16384"},{"type":"GPU","value":"1"}]
```

## Q40: What IAM role for Batch job container?
**A:** Job role provides AWS permissions to app code (S3, DynamoDB etc.).

**Code:**
```json
"jobRoleArn":"arn:aws:iam::123:role/batch-job-role"
```

## Q41: What IAM role for ECS instance in Batch EC2?
**A:** Instance role allows ECS agent on EC2 to register/communicate and pull required resources.

**Code:**
```text
ecsInstanceRole with ECS container instance permissions
```

## Q42: What is execution role in Batch (Fargate)?
**A:** Role for pulling image and logging/secrets access, similar to ECS task execution role.

**Code:**
```json
"executionRoleArn":"arn:aws:iam::123:role/ecsTaskExecutionRole"
```

## Q43: How to access S3 from Batch job?
**A:** Give job role S3 permissions and use AWS SDK/CLI inside container.

**Code:**
```bash
aws s3 cp s3://mybucket/input.csv /tmp/input.csv
```

## Q44: How to mount EFS in AWS Batch?
**A:** Configure volumes and mountPoints in job definition with EFS volume configuration.

**Code:**
```json
"volumes":[{"name":"efs","efsVolumeConfiguration":{"fileSystemId":"fs-123"}}]
```

## Q45: How to use local scratch space?
**A:** Use container ephemeral storage or instance-attached storage; for large scratch choose suitable EC2 instance types.

**Code:**
```text
Use /tmp for scratch, copy outputs to S3
```

## Q46: What is multi-node parallel job?
**A:** Job spanning multiple instances/nodes for tightly coupled HPC/MPI workloads (EC2 managed).

**Code:**
```json
"nodeProperties":{"numNodes":2,...}
```

## Q47: Single-node vs multi-node job?
**A:** Single-node for independent container tasks. Multi-node for distributed HPC where nodes coordinate.

**Code:**
```text
MPI simulation -> multi-node
```

## Q48: How to submit many similar jobs?
**A:** Use array jobs or loop submissions with different parameters/share identifiers.

**Code:**
```bash
for f in a b c; do aws batch submit-job --job-name p-$f ...; done
```

## Q49: How to control concurrency?
**A:** Use queue priority, fair-share scheduling policy, compute environment maxvCpus, and job dependencies.

**Code:**
```text
Limit maxvCpus to cap concurrent capacity
```

## Q50: What is job queue state?
**A:** ENABLED or DISABLED. Disabled queue stops accepting/scheduling as configured.

**Code:**
```bash
aws batch update-job-queue --job-queue my-queue --state DISABLED
```

## Q51: What is compute environment state?
**A:** ENABLED or DISABLED. DISABLED prevents new jobs placed but may let existing run depending on action.

**Code:**
```bash
aws batch update-compute-environment --compute-environment my-ce --state DISABLED
```

## Q52: How to safely decommission compute environment?
**A:** Disable CE, drain/running jobs complete, then update queue to remove CE and delete CE.

**Code:**
```text
Disable -> wait for no running jobs -> delete
```

## Q53: How to handle idempotent jobs?
**A:** Design job to be safe on retry (check output exists, use deterministic writes, transaction/checkpoint markers).

**Code:**
```text
If output already in S3 and valid -> exit success
```

## Q54: Why idempotency matters in Batch?
**A:** Retries, Spot interruptions, and transient failures can rerun jobs.

**Code:**
```text
Retry may process same input twice
```

## Q55: What is a dead-letter strategy for batch?
**A:** Send failed job metadata/events to SQS/SNS via EventBridge for inspection/replay.

**Code:**
```text
Batch job FAILED event -> EventBridge -> SQS DLQ
```

## Q56: How to capture job failure events?
**A:** Use EventBridge rule on AWS Batch job state change events.

**Code:**
```json
{"source":["aws.batch"],"detail-type":["Batch Job State Change"],"detail":{"status":["FAILED"]}}
```

## Q57: How to trigger Batch jobs on schedule?
**A:** Use EventBridge Scheduler/rule to call SubmitJob.

**Code:**
```bash
aws events put-rule --name nightly-batch --schedule-expression "cron(0 2 * * ? *)"
```

## Q58: How to trigger Batch from S3 upload?
**A:** S3 event -> EventBridge/Lambda -> SubmitJob with S3 object parameter.

**Code:**
```text
S3 PutObject -> Lambda -> aws batch submit-job
```

## Q59: What is container image best practice for Batch?
**A:** Small, deterministic, versioned image; include needed tools; handle signals; log to stdout/stderr.

**Code:**
```dockerfile
FROM python:3.12-slim
COPY app.py /app.py
ENTRYPOINT ["python","/app.py"]
```

## Q60: How to pass S3 input/output pattern?
**A:** Job reads input from S3, processes locally, writes output to S3, exits with status code.

**Code:**
```bash
aws s3 cp s3://in/file /tmp/file && ./process /tmp/file && aws s3 cp /tmp/out s3://out/file
```

## Q61: How to handle secrets in Batch?
**A:** Use Secrets Manager/SSM parameter store, inject as env vars or fetch at runtime with IAM permissions.

**Code:**
```json
"secrets":[{"name":"DB_PASS","valueFrom":"arn:aws:ssm:...:parameter/db"}]
```

## Q62: How to set networking for Batch compute?
**A:** Provide subnets and security groups. For private subnets, ensure NAT/endpoints for ECR/S3/CloudWatch as needed.

**Code:**
```text
Private subnet jobs need ECR/S3/Logs access path
```

## Q63: What is allocate public IP in Fargate Batch?
**A:** Controls whether Fargate job gets public IP. Usually false in private subnets.

**Code:**
```json
"networkConfiguration":{"assignPublicIp":"DISABLED"}
```

## Q64: How to choose instance types?
**A:** Let Batch choose optimal or specify families. For Spot use diversified/flexible types.

**Code:**
```text
instanceTypes=["m6i","m5","c6i"] for flexibility
```

## Q65: What is BEST_FIT_PROGRESSIVE?
**A:** Allocation strategy that picks lowest-cost/fit instances progressively and is good for On-Demand/resilience.

**Code:**
```text
Use for On-Demand diversified capacity
```

## Q66: What is SPOT_CAPACITY_OPTIMIZED?
**A:** Chooses Spot pools with lowest interruption risk.

**Code:**
```text
Recommended for Spot compute environments
```

## Q67: What is job role vs execution role in Batch?
**A:** Job role: app permissions. Execution role (Fargate): pull image, push logs, access secrets.

**Code:**
```text
App reads S3 -> job role
Pull from ECR -> execution role
```

## Q68: How to monitor Batch?
**A:** CloudWatch metrics, job state change events, logs, and Batch console/API describe commands.

**Code:**
```bash
aws batch list-jobs --job-queue my-queue --job-status RUNNING
```

## Q69: How to get failed job reason?
**A:** `describe-jobs` shows statusReason and container reason/exitCode.

**Code:**
```bash
aws batch describe-jobs --jobs <id> --query 'jobs[0].statusReason'
```

## Q70: What does exit code 137 often mean?
**A:** Container killed (often OOM). Increase memory or fix leak.

**Code:**
```text
Exit 137 -> out of memory / SIGKILL
```

## Q71: How to right-size Batch jobs?
**A:** Run sample jobs, monitor CPU/memory/runtime, then adjust vCPU/memory and parallelism.

**Code:**
```text
Over-provisioned memory wastes cost; under-provisioned causes OOM
```

## Q72: How to reduce Batch costs?
**A:** Use Spot, right-size resources, scale to zero, use array jobs efficiently, compress/optimize data movement, short-lived compute.

**Code:**
```text
minvCpus=0 + Spot + right-sized jobs
```

## Q73: What is runtime platform for Fargate Batch?
**A:** Allows selecting OS/CPU architecture (X86_64/ARM64).

**Code:**
```json
"runtimePlatform":{"operatingSystemFamily":"LINUX","cpuArchitecture":"ARM64"}
```

## Q74: Can Batch use ARM64?
**A:** Yes on supported Fargate/Graviton EC2 types and compatible image builds.

**Code:**
```bash
docker buildx build --platform linux/arm64 ...
```

## Q75: How to ensure deterministic builds?
**A:** Pin base image versions, lock dependencies, use immutable tags/digests.

**Code:**
```dockerfile
FROM python:3.12.2-slim
```

## Q76: What is AWS Batch on EKS?
**A:** Run Batch jobs on EKS using Kubernetes namespaces/permissions and EKS compute environment.

**Code:**
```text
Batch manages jobs while EKS provides Kubernetes runtime
```

## Q77: How to isolate environments in Batch?
**A:** Separate queues/compute environments/accounts per env; tag resources; least-privilege IAM.

**Code:**
```text
dev-queue/dev-ce vs prod-queue/prod-ce
```

## Q78: What is job tagging?
**A:** Apply tags to jobs/definitions/CEs for cost allocation and access control.

**Code:**
```bash
aws batch tag-resource --resource-arn <arn> --tags env=prod,team=data
```

## Q79: What is compute reservation in fair-share?
**A:** Reserves portion of capacity for share identifiers to avoid starvation.

**Code:**
```text
computeReservation=20
```

## Q80: What is shareDecaySeconds?
**A:** Controls how quickly historical usage decays in fair-share calculations.

**Code:**
```text
Shorter decay = recent usage matters more
```

## Q81: How to run dependent workflow?
**A:** Use job dependencies for simple chains or Step Functions for complex orchestration/retries/branching.

**Code:**
```text
Simple DAG -> Batch dependencies
Complex workflow -> Step Functions + Batch
```

## Q82: Batch vs Step Functions?
**A:** Batch executes compute jobs. Step Functions orchestrates workflows/state machines. Often used together.

**Code:**
```text
Step Functions submits Batch job and waits for completion
```

## Q83: Batch vs Lambda?
**A:** Lambda for short event functions (limited runtime/resources). Batch for long-running/heavy compute/containerized jobs.

**Code:**
```text
10-minute+ heavy ETL -> Batch
```

## Q84: Batch vs ECS service?
**A:** ECS service runs long-running apps. Batch runs finite jobs to completion with scheduling/retries/queues.

**Code:**
```text
Web API -> ECS Service; nightly job -> Batch
```

## Q85: How to handle large input fan-out?
**A:** Use array jobs where each index processes one object/key list shard.

**Code:**
```text
1000 files -> array size 1000 or chunked indexes
```

## Q86: How to avoid throttling AWS APIs in jobs?
**A:** Use backoff/retry, stagger jobs, cache credentials, use S3 batch patterns efficiently.

**Code:**
```text
Exponential backoff on ThrottlingException
```

## Q87: How to secure Batch?
**A:** Private subnets, least-privilege roles, scan images, no secrets in image, encrypted data, VPC endpoints, audit with CloudTrail.

**Code:**
```text
Job role least privilege + private subnet + ECR scanned image
```

## Q88: How to use ECR with Batch?
**A:** Store job image in ECR and grant Batch execution/instance roles pull access.

**Code:**
```text
image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/job:1.0
```

## Q89: What happens if command exits non-zero?
**A:** Job is marked FAILED unless retry policy applies.

**Code:**
```bash
sh -c 'exit 1'  # fails job
```

## Q90: How to make retries safe with side effects?
**A:** Use idempotency keys, output markers, atomic writes, and cleanup logic.

**Code:**
```text
Write to s3://out/tmp then atomic rename/copy marker
```

## Q91: What is propagation of tags?
**A:** Enable propagateTags so job tags propagate to ECS tasks where supported.

**Code:**
```bash
aws batch submit-job ... --propagate-tags
```

## Q92: How to debug no logs?
**A:** Check log configuration, execution role permissions, CloudWatch log group, VPC endpoint for logs, container stdout/stderr.

**Code:**
```text
Fargate Batch needs logs permissions in execution role
```

## Q93: How to test Batch job locally?
**A:** Run same container with Docker locally using same command/env/mounts.

**Code:**
```bash
docker run --rm -e INPUT=s3://b/in myjob:1.0
```

## Q94: What is best production pattern for Batch?
**A:** Managed CE, minvCpus 0, right-sized jobs, retries with idempotency, CloudWatch alerts, EventBridge failure routing, private networking, IaC.

**Code:**
```text
EventBridge schedule -> Batch queue -> Spot CE -> S3 output + CloudWatch alerts
```
## Q95: What is an unrunnable job reason?
**A:** Batch may show reasons like missing permissions, invalid image, insufficient resources, or misconfigured CE/queue.

**Code:**
```bash
aws batch describe-jobs --jobs <id> --query 'jobs[0].container.reason'
```

## Q96: How to handle time zone in scheduled Batch jobs?
**A:** EventBridge cron uses UTC unless scheduler time zone features are configured. Prefer explicit UTC schedules.

**Code:**
```text
cron(0 2 * * ? *) = 02:00 UTC
```

## Q97: How to limit blast radius of bad batch job?
**A:** Use maxvCpus caps, queue isolation, small concurrency, retries with backoff, alarms, and kill switch (disable queue).

**Code:**
```bash
aws batch update-job-queue --job-queue risky-queue --state DISABLED
```

## Q98: Can Batch run Windows containers?
**A:** Supported in specific EC2-based configurations (not general Fargate Linux assumptions). Check engine/platform support.

**Code:**
```text
Use compatible compute environment and Windows container image
```

## Q99: How to pass large payloads to jobs?
**A:** Don't pass huge command args; store payload in S3/DynamoDB and pass reference/key.

**Code:**
```bash
aws batch submit-job ... --parameters s3key=input/big.json
```

## Q100: AWS Batch interview summary?
**A:** Batch is for managed containerized batch jobs: define job def, queue, compute env; focus on retries/idempotency, sizing, Spot cost, observability, IAM, and networking.

**Code:**
```text
Queue + CE + JobDef + idempotent retryable jobs
```
