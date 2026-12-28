# AWS EC2 Interview Questions and Answers

## Q1: What is Amazon EC2?
**A:** Amazon Elastic Compute Cloud (EC2) provides resizable virtual servers (instances) in AWS. You choose AMI, instance type, storage, network, and security settings.

**Code:**
```bash
aws ec2 describe-instances
```

## Q2: What is an AMI?
**A:** An Amazon Machine Image is a template containing OS, application server, and applications used to launch EC2 instances.

**Code:**
```bash
aws ec2 describe-images --owners self
```

## Q3: What are EC2 instance types?
**A:** Families optimized for different workloads: general purpose (T,M), compute optimized (C), memory optimized (R,X), storage optimized (I,D,H), accelerated (P,G,Inf).

**Code:**
```text
c7g = compute optimized Graviton
r6i = memory optimized Intel
```

## Q4: What is the difference between On-Demand, Reserved, and Spot?
**A:** On-Demand: pay per use, no commitment. Reserved/Savings Plans: commitment for discount. Spot: spare capacity at big discount but interruptible.

**Code:**
```text
Steady baseline -> Reserved/Savings Plan
Spiky fault-tolerant -> Spot
```

## Q5: What is a Spot Instance interruption?
**A:** AWS can reclaim Spot capacity with a 2-minute interruption notice. Handle by checkpointing, graceful shutdown, and using fleets/ASG.

**Code:**
```text
Interruption notice via instance metadata/EventBridge
```

## Q6: What is EC2 user data?
**A:** Script/config passed at launch to bootstrap instance (install packages, start agents). Runs once by default at first boot (cloud-init behavior).

**Code:**
```bash
#!/bin/bash
yum update -y
yum install -y nginx
systemctl start nginx
```

## Q7: What is instance metadata service (IMDS)?
**A:** Metadata endpoint at 169.254.169.254 providing instance identity, role credentials, user data, tags (if enabled). IMDSv2 is token-based and more secure.

**Code:**
```bash
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

## Q8: IMDSv1 vs IMDSv2?
**A:** IMDSv1 is unauthenticated GET. IMDSv2 requires session token (PUT then GET), mitigating SSRF credential theft risks.

**Code:**
```bash
aws ec2 modify-instance-metadata-options --instance-id i-123 --http-tokens required --http-endpoint enabled
```

## Q9: What is a security group?
**A:** Stateful virtual firewall at instance/ENI level. Controls inbound/outbound rules by protocol, port, CIDR, or SG reference.

**Code:**
```bash
aws ec2 authorize-security-group-ingress --group-id sg-123 --protocol tcp --port 22 --cidr 203.0.113.10/32
```

## Q10: Security group vs NACL?
**A:** SG is stateful, instance-level, allow rules only. NACL is stateless, subnet-level, allow and deny rules, evaluated in order.

**Code:**
```text
Need explicit deny -> NACL
Need stateful instance firewall -> SG
```

## Q11: What is a key pair?
**A:** Public/private key pair used for SSH (Linux) or to decrypt Windows password. AWS stores public key; you keep private key.

**Code:**
```bash
aws ec2 create-key-pair --key-name mykey --query 'KeyMaterial' --output text > mykey.pem
chmod 400 mykey.pem
```

## Q12: What is an Elastic IP?
**A:** A static public IPv4 address you allocate and associate with an instance/ENI. Remains yours until released.

**Code:**
```bash
aws ec2 allocate-address --domain vpc
```

## Q13: What happens to public IP on stop/start?
**A:** Default auto-assigned public IPv4 changes after stop/start. EIP remains same.

**Code:**
```text
Auto public IP: changes on stop/start
EIP: persistent
```

## Q14: What is an ENI?
**A:** Elastic Network Interface is a virtual NIC with private IPs, SGs, MAC, optional EIP. Can be attached to instances (based on limits).

**Code:**
```bash
aws ec2 create-network-interface --subnet-id subnet-1 --description "app nic"
```

## Q15: What is placement group?
**A:** Controls instance placement: Cluster (low latency/high throughput), Spread (distinct hardware), Partition (isolated partitions for large distributed systems).

**Code:**
```bash
aws ec2 create-placement-group --group-name pg1 --strategy cluster
```

## Q16: When use cluster placement group?
**A:** For HPC/low-latency tightly coupled workloads in same AZ. Risk: correlated failure if hardware issue.

**Code:**
```text
HPC/ML training low-latency node-to-node -> cluster
```

## Q17: When use spread placement group?
**A:** For small number of critical instances that must be on distinct racks/hardware.

**Code:**
```text
Few critical masters -> spread
```

## Q18: What is EBS?
**A:** Elastic Block Store provides persistent block storage volumes for EC2. Attached over network within same AZ.

**Code:**
```bash
aws ec2 create-volume --availability-zone us-east-1a --size 100 --volume-type gp3
```

## Q19: What is instance store?
**A:** Ephemeral storage physically attached to host. Very fast but data lost on stop/terminate/hardware failure.

**Code:**
```text
Use for cache/temp/scratch, not durable data
```

## Q20: EBS vs instance store?
**A:** EBS is durable and detachable; survives stop/start. Instance store is ephemeral and ultra-low latency local disk.

**Code:**
```text
DB data -> EBS/EFS
Temporary buffer -> instance store
```

## Q21: What are EBS volume types?
**A:** gp3/gp2 general SSD, io2/io1 provisioned IOPS SSD, st1 throughput HDD, sc1 cold HDD.

**Code:**
```text
gp3: balanced default
io2: latency-sensitive DB
```

## Q22: What is gp3?
**A:** General purpose SSD with baseline performance and independent provisioning of IOPS/throughput beyond baseline.

**Code:**
```bash
aws ec2 create-volume --volume-type gp3 --iops 3000 --throughput 125 --size 200 --availability-zone us-east-1a
```

## Q23: What is io2 Block Express?
**A:** High-performance EBS SSD for mission-critical workloads with very high IOPS/throughput and low latency (supported instances).

**Code:**
```text
Use for critical databases needing very high IOPS
```

## Q24: Can EBS attach to multiple instances?
**A:** Standard EBS attaches to one instance at a time. io1/io2 Multi-Attach supports attaching to multiple Nitro instances in same AZ for clustered apps.

**Code:**
```text
Multi-Attach: special clustered FS/app required
```

## Q25: What is EBS snapshot?
**A:** Point-in-time incremental backup of EBS volume stored in S3 (managed by AWS). Used for backup/restore/copy/AMI creation.

**Code:**
```bash
aws ec2 create-snapshot --volume-id vol-123 --description "backup"
```

## Q26: Are EBS snapshots incremental?
**A:** Yes. First is full baseline; subsequent snapshots store changed blocks only.

**Code:**
```text
Snapshot2 stores only blocks changed since Snapshot1
```

## Q27: What is EBS encryption?
**A:** Encrypts data at rest, in transit between instance and volume, and snapshots created from it using KMS keys.

**Code:**
```bash
aws ec2 create-volume --encrypted --kms-key-id <kms-arn> --volume-type gp3 --size 100 --availability-zone us-east-1a
```

## Q28: How to encrypt existing unencrypted EBS?
**A:** Create snapshot, copy snapshot with encryption enabled, create new encrypted volume from encrypted snapshot, replace volume.

**Code:**
```text
unencrypted vol -> snapshot -> encrypted snapshot copy -> encrypted vol
```

## Q29: What is EC2 Auto Scaling?
**A:** Automatically adjusts number of EC2 instances in an Auto Scaling Group based on policies, health checks, and schedules.

**Code:**
```bash
aws autoscaling describe-auto-scaling-groups
```

## Q30: What is an Auto Scaling Group (ASG)?
**A:** Logical group of EC2 instances with min/max/desired capacity and scaling policies across AZs.

**Code:**
```bash
aws autoscaling create-auto-scaling-group --auto-scaling-group-name app-asg --min-size 2 --max-size 10 --desired-capacity 2 --launch-template LaunchTemplateId=lt-123 --vpc-zone-identifier "subnet-a,subnet-b"
```

## Q31: What is a launch template?
**A:** Versioned template defining instance config (AMI, type, SG, IAM role, user data). Preferred over launch config.

**Code:**
```bash
aws ec2 create-launch-template --launch-template-name app-lt --launch-template-data '{"ImageId":"ami-123","InstanceType":"t3.micro"}'
```

## Q32: Launch template vs launch configuration?
**A:** Launch template supports versions, multiple instance types, Spot options, newer features. Launch config is legacy.

**Code:**
```text
Use launch templates for all new ASGs
```

## Q33: What scaling policies exist?
**A:** Target tracking, step scaling, simple scaling, scheduled scaling, predictive scaling.

**Code:**
```text
Target tracking: keep CPU at 50%
```

## Q34: What is target tracking scaling?
**A:** Adjusts capacity to keep selected metric around target value (like thermostat).

**Code:**
```bash
aws autoscaling put-scaling-policy --policy-name cpu50 --auto-scaling-group-name app-asg --policy-type TargetTrackingScaling --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50.0}'
```

## Q35: What is predictive scaling?
**A:** Uses historical metrics and ML forecasts to scale proactively before expected load.

**Code:**
```text
Predict daily traffic spike at 9 AM -> scale out at 8:50 AM
```

## Q36: What is EC2 health check in ASG?
**A:** ASG can use EC2 status checks and/or ELB health checks to replace unhealthy instances.

**Code:**
```bash
aws autoscaling update-auto-scaling-group --auto-scaling-group-name app-asg --health-check-type ELB --health-check-grace-period 300
```

## Q37: What is lifecycle hook?
**A:** Pauses instance launch/terminate to perform custom actions (install agent, drain logs) before completing transition.

**Code:**
```bash
aws autoscaling put-lifecycle-hook --lifecycle-hook-name install --auto-scaling-group-name app-asg --lifecycle-transition autoscaling:EC2_INSTANCE_LAUNCHING --heartbeat-timeout 300 --default-result CONTINUE
```

## Q38: What is instance warm-up?
**A:** Time for new instance to become ready; prevents scaling policies from overreacting to startup metrics.

**Code:**
```text
Set instance warm-up so new instances aren't counted prematurely
```

## Q39: What is termination policy?
**A:** Rules ASG uses to choose which instance to terminate (AZ balance, oldest launch template, closest to next billing hour in legacy cases, etc.).

**Code:**
```text
Default tries to keep AZs balanced then uses configured policy
```

## Q40: What is an EC2 status check?
**A:** System status checks (host/hardware/network issues) and instance status checks (OS, kernel, networking config inside VM).

**Code:**
```bash
aws ec2 describe-instance-status --instance-ids i-123
```

## Q41: What to do on system status check failure?
**A:** Stop/start to move to new host (for EBS-backed), or wait for AWS host recovery; use CloudWatch recover action.

**Code:**
```text
System impaired -> stop/start or auto-recover
```

## Q42: What to do on instance status check failure?
**A:** Troubleshoot OS boot, filesystem, kernel, network config, CPU/memory exhaustion; check system logs/console screenshot.

**Code:**
```bash
aws ec2 get-console-output --instance-id i-123
```

## Q43: What is EC2 Hibernate?
**A:** Saves instance RAM contents to root EBS volume and stops instance. On start, RAM is restored for faster resume.

**Code:**
```bash
aws ec2 stop-instances --instance-ids i-123 --hibernate
```

## Q44: When use hibernation?
**A:** For long-running apps with long init/caches where preserving in-memory state speeds restart. Requires encrypted root EBS and supported config.

**Code:**
```text
Use for pre-warmed app state; root EBS must be encrypted
```

## Q45: Stop vs terminate EC2?
**A:** Stop shuts down instance (EBS data persists, can restart). Terminate deletes instance (instance-store data lost; EBS depends on delete-on-termination).

**Code:**
```text
Stop = pause EBS-backed instance
Terminate = delete instance
```

## Q46: What is termination protection?
**A:** Setting that prevents accidental API/console termination until disabled.

**Code:**
```bash
aws ec2 modify-instance-attribute --instance-id i-123 --disable-api-termination
```

## Q47: What is EC2 Nitro System?
**A:** AWS modern hypervisor/platform providing better performance, security isolation, and features (ENA, NVMe, IMDSv2 enhancements).

**Code:**
```text
Nitro: nearly all modern instance types
```

## Q48: What is ENA?
**A:** Elastic Network Adapter provides enhanced networking with high bandwidth and low latency on supported instances.

**Code:**
```bash
aws ec2 describe-instances --instance-ids i-123 --query 'Reservations[0].Instances[0].EnaSupport'
```

## Q49: What is enhanced networking?
**A:** High-performance networking using ENA or legacy Intel VF. Reduces jitter and increases PPS/bandwidth.

**Code:**
```text
Enable ENA driver + ENA support on AMI/instance
```

## Q50: What is EFA?
**A:** Elastic Fabric Adapter for HPC/ML workloads requiring low-latency OS-bypass networking for tightly coupled inter-node communication.

**Code:**
```text
HPC MPI workloads -> EFA + cluster placement group
```

## Q51: What is Dedicated Host?
**A:** Physical server dedicated to you for licensing/compliance needs. You control instance placement on host.

**Code:**
```bash
aws ec2 allocate-hosts --instance-type m5.large --availability-zone us-east-1a --quantity 1
```

## Q52: Dedicated Host vs Dedicated Instance?
**A:** Dedicated Instance runs on hardware dedicated to your account but you don't control socket/core visibility/placement like Dedicated Host.

**Code:**
```text
BYOL per-socket licensing -> Dedicated Host
```

## Q53: What is Capacity Reservation?
**A:** Reserve EC2 capacity in a specific AZ for On-Demand instances, ensuring availability.

**Code:**
```bash
aws ec2 create-capacity-reservation --instance-type m5.large --instance-platform Linux/UNIX --availability-zone us-east-1a --instance-count 2
```

## Q54: What is Savings Plan?
**A:** Flexible pricing model committing to $/hr spend for 1/3 years across EC2/Fargate/Lambda (Compute SP) or EC2 family/region (EC2 SP).

**Code:**
```text
Compute Savings Plan: most flexible discount
```

## Q55: Reserved Instances vs Savings Plans?
**A:** RIs are tied to instance attributes (standard) with some flexibility options; Savings Plans are spend-commitment based and easier to manage.

**Code:**
```text
Prefer Savings Plans for flexibility
```

## Q56: What is EC2 Instance Connect?
**A:** Browser/CLI method to push temporary SSH public key and connect to instance. Requires IAM permissions and agent/support on AMI.

**Code:**
```bash
aws ec2-instance-connect send-ssh-public-key --instance-id i-123 --instance-os-user ec2-user --ssh-public-key file://key.pub
```

## Q57: What is SSM Session Manager?
**A:** Secure shell/access to instances without opening SSH port 22, using IAM and SSM Agent.

**Code:**
```bash
aws ssm start-session --target i-123
```

## Q58: Why prefer Session Manager over SSH?
**A:** No inbound SSH port, IAM-based auth, audit logs in CloudTrail/CloudWatch/S3, no key management hassle.

**Code:**
```text
Close port 22; use SSM Session Manager
```

## Q59: What is EC2 IAM instance profile?
**A:** Container for IAM role attached to EC2 instance. Apps use instance metadata credentials automatically.

**Code:**
```bash
aws ec2 associate-iam-instance-profile --instance-id i-123 --iam-instance-profile Name=MyRoleProfile
```

## Q60: Best practice for EC2 credentials?
**A:** Never hardcode keys. Attach IAM role (instance profile) and let SDK use temporary credentials.

**Code:**
```text
SDK -> IMDS role credentials -> temporary STS creds
```

## Q61: What is an EC2 launch with multiple NICs used for?
**A:** Network appliances, management/data plane separation, multi-homed instances.

**Code:**
```text
eth0 management subnet, eth1 data subnet
```

## Q62: What is source/destination check?
**A:** ENI setting that ensures instance is source/dest of traffic. Disable for NAT/firewall/router appliances.

**Code:**
```bash
aws ec2 modify-network-interface-attribute --network-interface-id eni-123 --no-source-dest-check
```

## Q63: How to resize an EC2 instance?
**A:** Stop instance (EBS-backed), change instance type, start instance. Ensure compatibility and limits.

**Code:**
```bash
aws ec2 stop-instances --instance-ids i-123
aws ec2 modify-instance-attribute --instance-id i-123 --instance-type "{\"Value\": \"m6i.large\"}"
aws ec2 start-instances --instance-ids i-123
```

## Q64: What is EC2 serial console?
**A:** Text-based console access for troubleshooting boot/network issues when SSH/SSM unavailable (supported instances/OS).

**Code:**
```bash
aws ec2 enable-serial-console-access
```

## Q65: What is AWS Systems Manager Patch Manager?
**A:** Automates OS patching for managed instances based on patch baselines and maintenance windows.

**Code:**
```bash
aws ssm describe-instance-patch-states --instance-ids i-123
```

## Q66: What is a golden AMI?
**A:** Hardened, preconfigured AMI used as standard base image for consistent and secure deployments.

**Code:**
```text
Base OS + agents + hardening + CIS controls -> golden AMI
```

## Q67: How to create custom AMI?
**A:** Configure instance, clean sensitive data, create image (EBS snapshot-backed). Use Image Builder for automation.

**Code:**
```bash
aws ec2 create-image --instance-id i-123 --name "my-golden-ami" --no-reboot
```

## Q68: What is EC2 Image Builder?
**A:** Service to automate creation, testing, and distribution of secure AMIs/container images.

**Code:**
```text
Recipe + pipeline -> test -> distribute AMI across regions/accounts
```

## Q69: What is VM Import/Export?
**A:** Import on-prem VM images to EC2 AMIs or export EC2 instances back to VM formats (supported cases).

**Code:**
```text
On-prem VMware VM -> import -> EC2 AMI
```

## Q70: What is tenancy?
**A:** Default shared tenancy, dedicated instance, or dedicated host tenancy determines hardware isolation.

**Code:**
```text
tenancy: default | dedicated | host
```

## Q71: How to monitor EC2?
**A:** CloudWatch metrics (CPU, network, status checks), detailed monitoring, CloudWatch Agent (memory/disk/logs), CloudTrail for API audits.

**Code:**
```bash
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization ...
```

## Q72: What is CPU credit in T instances?
**A:** Burstable T-family instances earn/spend CPU credits. If credits exhausted, CPU is baseline-limited unless unlimited mode enabled.

**Code:**
```text
T3/T4g: CPUCreditBalance low -> throttling risk
```

## Q73: Unlimited vs standard mode for burstable instances?
**A:** Standard throttles at baseline when credits exhausted. Unlimited can burst beyond credits with additional charges.

**Code:**
```bash
aws ec2 modify-instance-credit-specification --instance-credit-specification InstanceId=i-123,CpuCredits=unlimited
```

## Q74: What is EC2 fleet?
**A:** Launch/manage mix of instance types and purchase options (On-Demand/Spot) to meet target capacity with allocation strategies.

**Code:**
```bash
aws ec2 create-fleet --cli-input-json file://fleet.json
```

## Q75: Spot Fleet vs EC2 Fleet?
**A:** EC2 Fleet is newer and supports On-Demand+Spot and broader use; Spot Fleet is older focused on Spot.

**Code:**
```text
Prefer EC2 Fleet for mixed capacity strategies
```

## Q76: What are Spot allocation strategies?
**A:** capacity-optimized, price-capacity-optimized, lowest-price, diversified etc., to balance cost and interruption risk.

**Code:**
```text
price-capacity-optimized is common default choice
```

## Q77: How to handle Spot interruption in app?
**A:** Catch SIGTERM/interruption notice, drain connections, checkpoint state, use stateless workers, and spread across pools.

**Code:**
```bash
curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/spot/instance-action
```

## Q78: What is EC2 instance recovery?
**A:** CloudWatch alarm action can recover instance when system status check fails, preserving instance properties.

**Code:**
```text
CloudWatch alarm -> Recover this instance
```

## Q79: What is bare metal instance?
**A:** Instance type giving direct access to underlying hardware (no virtualization layer for some use cases), useful for specialized workloads/licensing.

**Code:**
```text
Example: m5.metal
```

## Q80: What is outpost EC2?
**A:** EC2 capacity running on AWS Outposts in your on-premises data center for low-latency/local data residency needs.

**Code:**
```text
AWS Outposts extends AWS infrastructure on-prem
```

## Q81: How to secure EC2?
**A:** Least-privilege IAM, no public SSH, SSM, patching, encrypted EBS, IMDSv2, hardened AMIs, SG minimal rules, monitoring/logging.

**Code:**
```text
IMDSv2 + SSM + encrypted volumes + minimal SG
```

## Q82: How to restrict SSH access?
**A:** Allow port 22 only from trusted IPs/VPN/bastion or eliminate SSH and use SSM Session Manager.

**Code:**
```bash
aws ec2 revoke-security-group-ingress --group-id sg-123 --protocol tcp --port 22 --cidr 0.0.0.0/0
```

## Q83: What is bastion host?
**A:** A hardened jump server in public subnet used to access private instances. Prefer SSM to reduce attack surface.

**Code:**
```text
Admin -> Bastion (public) -> Private EC2
```

## Q84: What is EC2 networking bandwidth limit?
**A:** Depends on instance type/size. Also ENA/EFA capabilities vary. Check instance specs.

**Code:**
```text
Network performance: Up to 25 Gbps (example varies by type)
```

## Q85: How do you troubleshoot EC2 can't connect?
**A:** Check SG/NACL, route table/IGW, instance state, OS firewall, correct key/user, public IP/DNS, port listener, CPU hang.

**Code:**
```bash
aws ec2 describe-security-groups --group-ids sg-123
```

## Q86: Why no internet from private EC2?
**A:** No NAT gateway/route, or missing VPC endpoints for AWS services. Also check SG/NACL/DNS.

**Code:**
```text
Private subnet route 0.0.0.0/0 -> NAT Gateway
```

## Q87: What is EC2 Auto Recovery vs ASG replacement?
**A:** Recovery keeps same instance ID/EIP/private IP (where possible). ASG replacement launches a new instance.

**Code:**
```text
Need same instance identity -> recovery
Need fleet elasticity -> ASG
```

## Q88: What is maintenance event for EC2?
**A:** Scheduled AWS event (host maintenance/retirement) requiring action like stop/start or reboot depending on event.

**Code:**
```bash
aws ec2 describe-instance-status --include-all-instances --query 'InstanceStatuses[*].Events'
```

## Q89: How to migrate instance to another AZ?
**A:** Create AMI or snapshot, copy/launch new instance in target AZ/subnet, move EIP/DNS, update app config.

**Code:**
```text
Snapshot volume in AZ-a -> create volume in AZ-b -> attach to new instance
```

## Q90: How to share AMI across accounts?
**A:** Modify AMI launch permissions and share associated snapshots/KMS key permissions if encrypted.

**Code:**
```bash
aws ec2 modify-image-attribute --image-id ami-123 --launch-permission "Add=[{UserId=123456789012}]"
```

## Q91: What are EC2 tags used for?
**A:** Organization, cost allocation, automation, access control (ABAC), and operations filtering.

**Code:**
```bash
aws ec2 create-tags --resources i-123 --tags Key=Env,Value=prod Key=Owner,Value=platform
```

## Q92: What is ABAC with EC2 tags?
**A:** Attribute-based access control uses tags in IAM policies to allow actions only on matching tagged resources.

**Code:**
```json
{"Condition":{"StringEquals":{"ec2:ResourceTag/Env":"dev"}}}
```

## Q93: How to enforce mandatory tags?
**A:** Use AWS Organizations SCPs, IAM policy conditions, Tag Policies, Config rules, or IaC validation.

**Code:**
```text
Deny ec2:RunInstances unless required tags present
```

## Q94: What is EC2 console output/screenshot?
**A:** Diagnostic tools to view boot logs or screenshot for unreachable instances.

**Code:**
```bash
aws ec2 get-console-screenshot --instance-id i-123
```

## Q95: Best practices for EC2?
**A:** Use IMDSv2, IAM roles, private subnets, SSM, Auto Scaling across AZs, encrypted EBS, golden AMIs, patching, monitoring, backups, right-sizing.

**Code:**
```text
Production: Multi-AZ ASG + ALB + IMDSv2 + SSM + EBS encryption
```
## Q96: What is CloudWatch detailed monitoring cost trade-off?
**A:** Detailed monitoring gives 1-minute EC2 metrics for faster detection but increases cost. Use for critical workloads; basic 5-minute may suffice for non-critical.

**Code:**
```text
Critical ASG -> 1-min metrics; Dev test box -> 5-min
```

## Q97: How do you back up EC2 instances?
**A:** Use EBS snapshots, AWS Backup plans, or AMIs. For app-consistent backups coordinate with filesystem/database quiesce.

**Code:**
```bash
aws backup start-backup-job --backup-vault-name Default --resource-arn arn:aws:ec2:...:volume/vol-123 --iam-role-arn <role>
```

## Q98: What is instance metadata tag access?
**A:** You can enable instance tags in IMDS so apps can read tags securely from metadata without EC2 DescribeTags permission.

**Code:**
```bash
aws ec2 modify-instance-metadata-options --instance-id i-123 --instance-metadata-tags enabled
```

## Q99: What is an EC2 capacity block?
**A:** Capacity Blocks for ML reserve GPU capacity for a future time window (useful for short ML training runs).

**Code:**
```text
Reserve GPU capacity for scheduled ML training job
```

## Q100: Common EC2 interview design scenario?
**A:** For a web app: ALB in public subnets, EC2 in private subnets in ASG across AZs, EBS encrypted, IAM role, IMDSv2, SSM access, CloudWatch alarms, backups.

**Code:**
```text
User -> Route53/ALB -> ASG EC2 (private AZ-a/b) -> RDS Multi-AZ
```
