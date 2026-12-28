# AWS RDS Interview Questions and Answers

## Q1: What is Amazon RDS?
**A:** Amazon Relational Database Service is a managed service for relational databases. It automates provisioning, patching, backups, recovery, and monitoring.

**Code:**
```bash
aws rds describe-db-instances
```

## Q2: Which engines does RDS support?
**A:** Aurora (MySQL/PostgreSQL compatible), PostgreSQL, MySQL, MariaDB, Oracle, SQL Server.

**Code:**
```text
RDS engines: Aurora, Postgres, MySQL, MariaDB, Oracle, SQL Server
```

## Q3: What is a DB instance?
**A:** An isolated database environment in the cloud running a chosen engine with configured compute, storage, networking, and security.

**Code:**
```bash
aws rds create-db-instance --db-instance-identifier mydb --engine postgres --db-instance-class db.t3.micro --allocated-storage 20 --master-username admin --master-user-password 'Passw0rd!'
```

## Q4: What is Multi-AZ in RDS?
**A:** High-availability deployment where RDS maintains a synchronous standby in another AZ and performs automatic failover.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --multi-az --apply-immediately
```

## Q5: Multi-AZ vs Read Replica?
**A:** Multi-AZ is for HA/failover (standby not for reads in standard Multi-AZ). Read replica is for read scaling/DR and can be queried (engine dependent).

**Code:**
```text
HA -> Multi-AZ
Read scaling -> Read Replica
```

## Q6: What is a Read Replica?
**A:** An asynchronously replicated copy of a primary DB used for read scaling and sometimes cross-region DR.

**Code:**
```bash
aws rds create-db-instance-read-replica --db-instance-identifier mydb-replica --source-db-instance-identifier mydb
```

## Q7: Can read replicas be promoted?
**A:** Yes. A read replica can be promoted to standalone primary (breaks replication). Useful for DR/migration.

**Code:**
```bash
aws rds promote-read-replica --db-instance-identifier mydb-replica
```

## Q8: What is RDS storage type?
**A:** General Purpose SSD (gp2/gp3), Provisioned IOPS SSD (io1/io2), and magnetic (legacy). Choice affects latency/IOPS/cost.

**Code:**
```text
gp3 default balanced; io1/io2 for high consistent IOPS
```

## Q9: What is storage autoscaling?
**A:** RDS can automatically increase allocated storage when free space is low, up to a max limit.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --max-allocated-storage 1000 --apply-immediately
```

## Q10: What is automated backup?
**A:** RDS automatic daily snapshots and transaction logs enabling point-in-time recovery within retention period.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --backup-retention-period 7 --preferred-backup-window 03:00-04:00
```

## Q11: What is point-in-time recovery (PITR)?
**A:** Restore DB to a specific time within backup retention using automated backups and transaction logs.

**Code:**
```bash
aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier mydb --target-db-instance-identifier mydb-pitr --restore-time 2026-12-28T10:30:00Z
```

## Q12: What is a DB snapshot?
**A:** Manual snapshot stored until you delete it. Useful for long-term backup and migration.

**Code:**
```bash
aws rds create-db-snapshot --db-instance-identifier mydb --db-snapshot-identifier mydb-snap-1
```

## Q13: Automated backup vs manual snapshot?
**A:** Automated backups are managed and expire by retention period. Manual snapshots persist until explicitly deleted.

**Code:**
```text
Automated: PITR window
Manual: kept until deleted
```

## Q14: What is RDS Multi-AZ DB cluster?
**A:** Deployment with one writer and two readable standby instances in different AZs (engine/feature specific), offering faster failover and read capability.

**Code:**
```text
Multi-AZ DB cluster: 1 writer + 2 reader standbys
```

## Q15: What is RDS Proxy?
**A:** A managed database proxy that pools and shares connections, improves failover behavior, and reduces connection stress on DB.

**Code:**
```bash
aws rds describe-db-proxies
```

## Q16: Why use RDS Proxy?
**A:** Helps Lambda/high-concurrency apps avoid connection storms, improves failover times, centralizes auth/Secrets Manager integration.

**Code:**
```text
Many Lambda connections -> RDS Proxy -> RDS
```

## Q17: How does RDS handle failover?
**A:** In Multi-AZ, AWS detects failure and promotes standby; endpoint DNS flips to new primary. Apps should retry connections.

**Code:**
```text
App connects to DB endpoint DNS, not hardcoded IP
```

## Q18: What is RDS parameter group?
**A:** Collection of engine configuration parameters applied to DB instances. Static params may require reboot.

**Code:**
```bash
aws rds modify-db-parameter-group --db-parameter-group-name mypg --parameters "ParameterName=max_connections,ParameterValue=200,ApplyMethod=pending-reboot"
```

## Q19: What is option group?
**A:** RDS feature config for engine-specific options (e.g., Oracle options, SQL Server features).

**Code:**
```bash
aws rds describe-option-groups
```

## Q20: What is a subnet group?
**A:** Defines which subnets in VPC RDS can use for DB deployment (should include multiple AZs).

**Code:**
```bash
aws rds create-db-subnet-group --db-subnet-group-name mydb-subnets --db-subnet-group-description "db subnets" --subnet-ids subnet-a subnet-b
```

## Q21: Can RDS be public?
**A:** Yes if `PubliclyAccessible` is true and subnet/IGW/SG allow it. Usually keep RDS private for security.

**Code:**
```text
Best practice: PubliclyAccessible=false in private subnets
```

## Q22: How to secure RDS?
**A:** Private subnets, SG restrictions, IAM auth (supported engines), KMS encryption, SSL/TLS, Secrets Manager, no public access, auditing.

**Code:**
```text
App SG -> DB SG port 5432 only
```

## Q23: What is IAM DB authentication?
**A:** Allows using IAM tokens instead of DB password for supported engines. Tokens are short-lived.

**Code:**
```bash
aws rds generate-db-auth-token --hostname mydb.abc.us-east-1.rds.amazonaws.com --port 5432 --username appuser
```

## Q24: What is encryption at rest in RDS?
**A:** Uses KMS to encrypt DB storage, snapshots, read replicas, and backups. Must be enabled at creation (or via snapshot copy).

**Code:**
```bash
aws rds create-db-instance ... --storage-encrypted --kms-key-id <kms-arn>
```

## Q25: How to encrypt an unencrypted RDS instance?
**A:** Take snapshot, copy snapshot with encryption, restore new encrypted DB instance, cut over.

**Code:**
```text
unencrypted DB -> snapshot -> encrypted snapshot copy -> restore encrypted DB
```

## Q26: What is SSL/TLS for RDS?
**A:** Encrypts data in transit between client and DB. Clients should verify server certificate.

**Code:**
```bash
psql "host=mydb.abc.rds.amazonaws.com sslmode=verify-full sslrootcert=global-bundle.pem dbname=app user=appuser"
```

## Q27: What is Performance Insights?
**A:** RDS feature for visualizing DB load, wait events, top SQL, helping identify bottlenecks.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --enable-performance-insights --performance-insights-retention-period 7
```

## Q28: What is Enhanced Monitoring?
**A:** Provides OS-level metrics (CPU, memory, file system, processes) from agent on RDS host at finer granularity.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --monitoring-interval 30 --monitoring-role-arn <role>
```

## Q29: CloudWatch metrics vs Enhanced Monitoring?
**A:** CloudWatch gives hypervisor-level metrics. Enhanced Monitoring gives OS/process-level metrics from inside instance.

**Code:**
```text
Need process list/memory detail -> Enhanced Monitoring
```

## Q30: What is RDS event subscription?
**A:** Sends RDS events (failover, backup, maintenance) via SNS.

**Code:**
```bash
aws rds create-event-subscription --subscription-name db-events --sns-topic-arn <sns> --source-type db-instance
```

## Q31: What is maintenance window?
**A:** Weekly time window when RDS may apply pending maintenance/patches (may cause downtime depending on engine/Multi-AZ).

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --preferred-maintenance-window Mon:03:00-Mon:04:00
```

## Q32: How do minor version upgrades work?
**A:** Can be automatic (Auto Minor Version Upgrade) or manual. Apply during maintenance window; Multi-AZ reduces downtime impact.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --auto-minor-version-upgrade --apply-immediately
```

## Q33: What is blue/green deployment in RDS?
**A:** Creates staging (green) copy for changes/upgrades; when ready, switchover promotes green with minimal downtime.

**Code:**
```bash
aws rds create-blue-green-deployment --blue-green-deployment-name mybg --source arn:aws:rds:...:db:mydb --target-engine-version 16.3
```

## Q34: What is RDS Custom?
**A:** Managed RDS for Oracle/SQL Server where you get OS/DB access for customization while retaining some managed benefits.

**Code:**
```text
Need OS access/custom patches on Oracle -> RDS Custom
```

## Q35: When choose RDS vs EC2 self-managed DB?
**A:** RDS for managed operations. EC2 for full OS/engine control, unsupported engines/features, or special customizations.

**Code:**
```text
Need full DB/OS control -> EC2
Need less ops overhead -> RDS
```

## Q36: What is Aurora?
**A:** AWS cloud-native relational DB compatible with MySQL/PostgreSQL, with distributed storage, fast replication, and high performance.

**Code:**
```text
Aurora: shared cluster storage, fast failover, up to 15 replicas
```

## Q37: Aurora vs standard RDS?
**A:** Aurora has distributed storage, faster failover/replication, more replicas, and different pricing/performance model. Standard RDS uses engine-native replication/storage.

**Code:**
```text
Need higher scale/read replicas/fast failover -> Aurora
```

## Q38: What is an Aurora cluster?
**A:** Cluster volume shared storage plus primary writer instance and optional reader instances.

**Code:**
```bash
aws rds describe-db-clusters
```

## Q39: What is Aurora Global Database?
**A:** Cross-region Aurora deployment with fast local reads and disaster recovery; typically one primary region, secondary regions with replicas.

**Code:**
```text
Primary us-east-1, secondary eu-west-1 for DR/low-latency reads
```

## Q40: What is Aurora Serverless v2?
**A:** Auto-scaling Aurora capacity in ACUs based on load, useful for variable workloads.

**Code:**
```text
Capacity scales up/down automatically between min/max ACUs
```

## Q41: What is RDS connection limit?
**A:** Max connections depend on instance class/engine/parameter settings. Exhaustion causes app connection errors.

**Code:**
```sql
SHOW max_connections;
```

## Q42: How to handle too many connections?
**A:** Use pooling (RDS Proxy/app pool), reduce idle connections, right-size DB, tune max_connections carefully, optimize slow queries.

**Code:**
```text
App connection pool max 20 per pod * 50 pods = 1000 connections (too high)
```

## Q43: What is slow query log?
**A:** Engine log capturing slow SQL statements for performance tuning (enabled via parameter group).

**Code:**
```sql
-- MySQL params: slow_query_log=1, long_query_time=1
```

## Q44: How to optimize RDS performance?
**A:** Use Performance Insights, proper indexes, query tuning, right instance/storage, read replicas, caching, connection pooling.

**Code:**
```text
High DBLoad + wait io/sql -> tune queries/indexes/storage
```

## Q45: What is failover time affected by?
**A:** DNS propagation in clients, connection handling, crash recovery, engine type, Multi-AZ configuration, and app retry logic.

**Code:**
```text
Implement retries with exponential backoff on DB reconnect
```

## Q46: What are RDS endpoints?
**A:** DNS endpoints for connecting: instance endpoint, cluster endpoints (Aurora writer/reader), proxy endpoints, custom endpoints.

**Code:**
```text
Writer endpoint for writes, reader endpoint for read scaling
```

## Q47: What is a custom endpoint in Aurora?
**A:** Named endpoint mapping to selected subset of instances (e.g., analytics replicas).

**Code:**
```bash
aws rds create-db-cluster-endpoint --db-cluster-endpoint-identifier analytics --db-cluster-identifier myaurora --endpoint-type READER --static-members aurora-replica-2
```

## Q48: What is cross-region read replica?
**A:** Read replica in another region for DR/read locality. Replication is async and may lag.

**Code:**
```bash
aws rds create-db-instance-read-replica --db-instance-identifier mydb-eu --source-db-instance-identifier arn:aws:rds:us-east-1:123:db:mydb --region eu-west-1
```

## Q49: How to do cross-region disaster recovery?
**A:** Use cross-region read replicas/Aurora global DB, cross-region snapshot copy, tested restore runbooks, Route53 failover.

**Code:**
```text
Replicate -> monitor lag -> promote during DR drill
```

## Q50: What is RDS backup retention period?
**A:** Number of days automated backups are retained (0 disables automated backups; max varies by engine/config).

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --backup-retention-period 14
```

## Q51: What happens when you delete RDS instance?
**A:** You can choose final snapshot or skip it. Automated backups are deleted unless retained per options; manual snapshots remain.

**Code:**
```bash
aws rds delete-db-instance --db-instance-identifier mydb --final-db-snapshot-identifier mydb-final
```

## Q52: What is deletion protection?
**A:** Prevents accidental DB deletion until disabled.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --deletion-protection --apply-immediately
```

## Q53: How do you monitor free storage?
**A:** Use CloudWatch `FreeStorageSpace` metric and set alarm before out-of-storage condition.

**Code:**
```text
Alarm if FreeStorageSpace < 10 GB
```

## Q54: What happens when RDS runs out of storage?
**A:** DB can become unavailable or enter storage-full state; writes fail. Enable autoscaling and alarms.

**Code:**
```text
storage-full -> increase storage / enable autoscaling
```

## Q55: What is replica lag?
**A:** Delay between primary writes and replica applying them (async replication). Monitor `ReplicaLag` metric.

**Code:**
```text
High ReplicaLag => stale reads on replica
```

## Q56: Causes of replica lag?
**A:** Heavy write load, long-running queries on replica, insufficient replica compute/storage, network issues.

**Code:**
```text
Tune slow queries, scale replica, reduce write spikes
```

## Q57: How to scale reads?
**A:** Use read replicas/Aurora readers, route read traffic, cache with ElastiCache, optimize queries.

**Code:**
```text
App: writes -> primary, reads -> reader endpoint
```

## Q58: How to scale writes?
**A:** Vertical scale, optimize queries/indexes, partition/shard at app level, or choose engine/architecture designed for higher write throughput (Aurora).

**Code:**
```text
Writes don't scale by adding normal read replicas
```

## Q59: What is RDS storage autoscaling limit?
**A:** `MaxAllocatedStorage` caps automatic growth to control cost.

**Code:**
```bash
--max-allocated-storage 2000
```

## Q60: What is a DB engine version upgrade risk?
**A:** Compatibility issues, deprecated params/features, query plan changes. Test in staging and use blue/green where possible.

**Code:**
```text
Test upgrade on snapshot-restored staging DB first
```

## Q61: How to test major version upgrade?
**A:** Restore snapshot to test instance, run upgrade, validate app/tests/performance, then plan production cutover.

**Code:**
```text
snapshot restore -> upgrade test -> app regression tests
```

## Q62: What is RDS log export?
**A:** Publish engine logs to CloudWatch Logs (error, slow query, audit/general depending on engine).

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --cloudwatch-logs-export-configuration '{"EnableLogTypes":["postgresql","upgrade"]}'
```

## Q63: How to audit RDS access?
**A:** Use CloudTrail for API actions, DB engine audit logs, IAM auth logs, CloudWatch logs, Performance Insights.

**Code:**
```text
Who changed DB config -> CloudTrail
Who queried table -> DB audit logs
```

## Q64: What is RDS in private subnet architecture?
**A:** DB in private subnets, no IGW route, only app tier SG can connect. Admin access via bastion/SSM/Client VPN.

**Code:**
```text
App subnet -> DB subnet (3306/5432 allowed from app SG)
```

## Q65: Can Lambda connect to RDS?
**A:** Yes. Put Lambda in VPC subnets with SG access to DB; use RDS Proxy for connection pooling.

**Code:**
```text
Lambda (VPC) -> RDS Proxy -> RDS private endpoint
```

## Q66: What is Secrets Manager integration with RDS?
**A:** Store and rotate DB credentials automatically; apps/proxy fetch secrets securely.

**Code:**
```bash
aws secretsmanager create-secret --name rds/mydb --secret-string '{"username":"admin","password":"..."}'
```

## Q67: How to rotate RDS credentials?
**A:** Use Secrets Manager rotation Lambda/managed rotation, update clients to fetch secrets dynamically.

**Code:**
```text
Rotation: create new creds -> test -> switch -> retire old
```

## Q68: What is parameter static vs dynamic?
**A:** Dynamic parameters apply immediately or pending reboot depending; static params require DB reboot.

**Code:**
```text
max_connections often static (engine dependent)
```

## Q69: What is DB instance class?
**A:** Compute/memory size for RDS instance (e.g., db.m6g.large). Affects performance and max connections.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --db-instance-class db.m6g.large --apply-immediately
```

## Q70: What is downtime during instance class change?
**A:** Single-AZ usually downtime. Multi-AZ can reduce downtime by modifying standby then failover (behavior varies).

**Code:**
```text
Use Multi-AZ and maintenance window for class changes
```

## Q71: What is RDS read replica use for reporting?
**A:** Offload heavy analytical/reporting queries from primary to replica to protect OLTP workload.

**Code:**
```text
Primary: OLTP writes/reads
Replica: BI/reporting queries
```

## Q72: What is a maintenance action apply immediately?
**A:** Applies modification now instead of next maintenance window; may cause downtime.

**Code:**
```bash
--apply-immediately
```

## Q73: How to share RDS snapshot cross-account?
**A:** Share manual snapshot with target account (and KMS key access if encrypted), then restore in target account.

**Code:**
```bash
aws rds modify-db-snapshot-attribute --db-snapshot-identifier mydb-snap --attribute-name restore --values-to-add 123456789012
```

## Q74: How to copy snapshot cross-region?
**A:** Copy manual/automated snapshot to another region, optionally re-encrypt with region KMS key.

**Code:**
```bash
aws rds copy-db-snapshot --source-db-snapshot-identifier arn:aws:rds:us-east-1:123:snapshot:mydb-snap --target-db-snapshot-identifier mydb-snap-eu --region eu-west-1
```

## Q75: What is RDS certificate rotation?
**A:** AWS may update CA certificates. Update client trust stores and rotate DB CA certificate before expiry.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --ca-certificate-identifier rds-ca-rsa2048-g1 --apply-immediately
```

## Q76: What is backtrack (Aurora MySQL)?
**A:** Aurora MySQL feature to rewind DB to previous point quickly without restoring snapshot (when enabled).

**Code:**
```text
Backtrack window configured; useful for user error recovery
```

## Q77: What is clone in Aurora?
**A:** Fast copy-on-write clone of Aurora cluster for testing/dev without full data copy initially.

**Code:**
```bash
aws rds restore-db-cluster-to-point-in-time --source-db-cluster-identifier prod --db-cluster-identifier prod-clone --restore-type copy-on-write --use-latest-restorable-time
```

## Q78: How does RDS billing work?
**A:** Pay for instance hours, storage GB-month, provisioned IOPS, backup storage beyond free quota, data transfer, and optional features.

**Code:**
```text
Cost drivers: instance class + storage type/size + Multi-AZ + backups
```

## Q79: What is storage-full RDS incident response?
**A:** Check FreeStorageSpace alarm, increase allocated storage, enable autoscaling, clean up temp/log data, archive old data.

**Code:**
```bash
aws rds modify-db-instance --db-instance-identifier mydb --allocated-storage 200 --apply-immediately
```

## Q80: How to prevent accidental deletion/overwrites?
**A:** Use deletion protection, least-privilege IAM, snapshots/backups, blue/green for changes, and change management.

**Code:**
```text
DeletionProtection + IAM deny rds:DeleteDBInstance in prod
```

## Q81: What is RDS local timezone/clock?
**A:** RDS uses UTC by default. Set app to handle time zones; DB parameter/engine behavior may vary.

**Code:**
```text
Store timestamps in UTC; convert in application/UI
```

## Q82: How to connect privately from on-prem?
**A:** Use VPN or Direct Connect to VPC, route to private subnets, and allow DB SG from on-prem CIDR.

**Code:**
```text
On-prem -> DX/VPN -> VPC private subnet -> RDS endpoint
```

## Q83: What are top RDS interview troubleshooting metrics?
**A:** CPUUtilization, FreeStorageSpace, FreeableMemory, DatabaseConnections, Read/WriteIOPS, Read/WriteLatency, ReplicaLag.

**Code:**
```text
High CPU + high connections + slow queries => tune/pool/scale
```

## Q84: What is max storage threshold?
**A:** RDS storage autoscaling grows until MaxAllocatedStorage. Set appropriately to avoid runaway cost.

**Code:**
```text
Allocated 100GB, max 1000GB
```

## Q85: What is option for SQL Server native backup/restore?
**A:** RDS SQL Server supports native backup/restore via S3 integration option.

**Code:**
```text
Use SQLSERVER_BACKUP_RESTORE option group
```

## Q86: How do you choose RDS instance class?
**A:** Based on CPU/memory, connections, workload pattern, benchmark/perf insights, and cost; start small and load test.

**Code:**
```text
Use Performance Insights + CloudWatch to right-size
```

## Q87: What is standby replica readable?
**A:** Standard Multi-AZ standby is not readable. Multi-AZ DB cluster has readable standbys. Read replicas are readable.

**Code:**
```text
Need read + HA in cluster design -> Aurora/Multi-AZ DB cluster
```

## Q88: What happens during RDS failover?
**A:** Primary becomes unavailable, standby promoted, DNS endpoint updated. Clients must reconnect; transactions in-flight may fail.

**Code:**
```text
Retry logic required on app side
```

## Q89: How to design RDS for HA?
**A:** Multi-AZ, automated backups, proper SG/subnets, monitoring/alarms, tested failover, app retries, and maintenance planning.

**Code:**
```text
Multi-AZ + backups + alarms + DNS endpoint + retries
```

## Q90: Best practices for RDS?
**A:** Private networking, least privilege, encryption at rest/in transit, automated backups, Multi-AZ for prod, Performance Insights, parameter tuning, connection pooling, deletion protection.

**Code:**
```text
Prod baseline: Multi-AZ + encrypted + private + backups + alarms
```

## Q91: What is a common RDS production architecture?
**A:** App in private subnets across AZs -> RDS Multi-AZ primary, read replica for reads/reporting, RDS Proxy for Lambda, CloudWatch alarms, Secrets Manager.

**Code:**
```text
App ASG/ECS -> RDS Proxy -> RDS Multi-AZ; Read Replica for BI
```
## Q92: What is RDS event notification for failover?
**A:** Subscribe to RDS event categories so operations get notified on failover, failure, maintenance, or backup events via SNS.

**Code:**
```bash
aws rds create-event-subscription --subscription-name failover-alerts --sns-topic-arn <sns> --source-type db-instance --event-categories failover failure
```

## Q93: How to use query plan analysis?
**A:** Use `EXPLAIN`/`EXPLAIN ANALYZE` and Performance Insights to understand slow SQL, missing indexes, and bad plans.

**Code:**
```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 42;
```

## Q94: What is connection pooling at app side?
**A:** Reuse DB connections instead of opening per request. Use pools like HikariCP/pgbouncer/RDS Proxy depending on architecture.

**Code:**
```text
HikariCP pool size 20 -> stable DB connections
```

## Q95: What is read-after-write consistency issue with replicas?
**A:** Replicas are async; recent writes on primary may not appear immediately on replica. Read from primary for critical read-after-write paths.

**Code:**
```text
Write order -> read same order from primary (not replica) immediately
```

## Q96: What is Multi-AZ failover impact on app?
**A:** Brief interruption and DNS endpoint change to standby; in-flight transactions can fail. Apps must retry and handle transient errors.

**Code:**
```text
Retry policy: retry on DB connection errors/timeouts
```

## Q97: How do you migrate to RDS with minimal downtime?
**A:** Use AWS DMS for continuous replication, validate, perform cutover during low traffic window.

**Code:**
```text
Source DB -> DMS full load + CDC -> RDS target -> cutover
```

## Q98: What is DB subnet group requirement?
**A:** Must include subnets in at least two AZs for Multi-AZ/HA deployment options.

**Code:**
```bash
aws rds describe-db-subnet-groups --db-subnet-group-name mydb-subnets
```

## Q99: What is IAM policy for RDS admin least privilege?
**A:** Grant only required rds actions/resources (e.g., describe/modify specific DB) and separate prod/non-prod permissions.

**Code:**
```json
{"Effect":"Allow","Action":["rds:DescribeDBInstances"],"Resource":"*"}
```

## Q100: RDS interview one-line summary?
**A:** RDS is managed relational DB; design for HA (Multi-AZ), durability (backups/PITR), security (private/KMS/TLS/IAM), performance (indexes/PI/pooling), and operations (alarms/patching).

**Code:**
```text
HA + Backup + Security + Performance + Observability
```
