# AWS CloudWatch Interview Questions and Answers

## Q1: What is Amazon CloudWatch?
**A:** Amazon CloudWatch is an AWS monitoring and observability service for metrics, logs, alarms, dashboards, events, and insights across AWS resources and applications.

**Code:**
```bash
aws cloudwatch list-metrics --namespace AWS/EC2
```

## Q2: What are CloudWatch metrics?
**A:** Time-ordered data points representing a variable over time (e.g., CPUUtilization). Metrics have namespace, name, dimensions, timestamp, value, and unit.

**Code:**
```bash
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-123 --start-time 2026-12-28T00:00:00Z --end-time 2026-12-28T01:00:00Z --period 300 --statistics Average
```

## Q3: What is a namespace in CloudWatch?
**A:** A container for metrics (e.g., `AWS/EC2`, `AWS/RDS`, `ECS/ContainerInsights`). Custom metrics use custom namespaces.

**Code:**
```text
Namespace: MyApp/Orders
```

## Q4: What is a dimension?
**A:** A name/value pair that uniquely identifies a metric (e.g., InstanceId=i-123). Dimensions filter and aggregate metrics.

**Code:**
```text
Metric: CPUUtilization, Dimensions: InstanceId=i-123
```

## Q5: What is metric resolution?
**A:** Standard resolution stores data at 1-minute granularity. High-resolution custom metrics can be stored at 1-second granularity.

**Code:**
```bash
aws cloudwatch put-metric-data --namespace MyApp --metric-name Latency --value 120 --storage-resolution 1
```

## Q6: What is a CloudWatch alarm?
**A:** An alarm watches a metric or metric math expression and performs actions when it crosses a threshold for specified periods.

**Code:**
```bash
aws cloudwatch put-metric-alarm --alarm-name HighCPU --metric-name CPUUtilization --namespace AWS/EC2 --statistic Average --period 300 --threshold 80 --comparison-operator GreaterThanThreshold --dimensions Name=InstanceId,Value=i-123 --evaluation-periods 2 --alarm-actions <sns-arn>
```

## Q7: What are alarm states?
**A:** `OK` (within threshold), `ALARM` (breached), `INSUFFICIENT_DATA` (not enough data to evaluate).

**Code:**
```text
OK -> ALARM -> OK
```

## Q8: What are evaluation periods and datapoints to alarm?
**A:** Evaluation periods are how many recent periods to check. Datapoints to alarm (M of N) allows alarm if M out of last N periods breach, reducing noise.

**Code:**
```text
3 out of 5 periods > 80% => ALARM
```

## Q9: What actions can alarms trigger?
**A:** SNS notifications, Auto Scaling actions, EC2 actions (stop/terminate/reboot/recover), Systems Manager OpsItems/Incidents (integrations).

**Code:**
```text
ALARM -> SNS -> Lambda/PagerDuty/Email
```

## Q10: What is metric math?
**A:** Allows creating new time series from existing metrics using expressions (e.g., error rate = errors/requests*100).

**Code:**
```text
m1 = errors, m2 = requests, e1 = (m1/m2)*100
```

## Q11: What is a composite alarm?
**A:** An alarm based on the alarm states of other alarms using AND/OR/NOT logic, reducing alarm noise.

**Code:**
```text
ALARM if HighCPU AND HighMemory
```

## Q12: What is CloudWatch Logs?
**A:** A service to collect, store, search, and analyze log files from EC2, Lambda, ECS, CloudTrail, Route53, custom apps, etc.

**Code:**
```bash
aws logs describe-log-groups
```

## Q13: What is a log group?
**A:** A collection of log streams sharing retention, permissions, and settings. Usually represents an application/component.

**Code:**
```bash
aws logs create-log-group --log-group-name /myapp/prod/api
```

## Q14: What is a log stream?
**A:** A sequence of log events from the same source within a log group (e.g., one container instance/task).

**Code:**
```text
Log group: /ecs/app
  Log stream: ecs/app/abcd1234
```

## Q15: What is a log event?
**A:** A record with timestamp and raw message. CloudWatch Logs stores events in streams.

**Code:**
```json
{"timestamp": 1766908800000, "message": "ERROR payment failed"}
```

## Q16: How do you push logs to CloudWatch?
**A:** Use CloudWatch Agent, AWS SDK/PutLogEvents, Lambda automatic logs, ECS awslogs/FireLens, or service integrations.

**Code:**
```bash
aws logs put-log-events --log-group-name /myapp --log-stream-name s1 --log-events timestamp=1766908800000,message=hello
```

## Q17: What is CloudWatch Agent?
**A:** Agent installed on EC2/on-prem servers to collect system metrics (memory/disk) and logs and send to CloudWatch.

**Code:**
```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

## Q18: Why use CloudWatch Agent?
**A:** EC2 default metrics don't include memory, disk usage, or app logs. Agent collects these custom/system-level signals.

**Code:**
```text
Default EC2: CPU, network
Agent adds: mem_used_percent, disk_used_percent, logs
```

## Q19: What is a metric filter?
**A:** Scans log events for patterns and creates CloudWatch metrics from matching logs (e.g., count ERROR occurrences).

**Code:**
```bash
aws logs put-metric-filter --log-group-name /myapp --filter-name ErrorCount --filter-pattern "ERROR" --metric-transformations metricName=Errors,metricNamespace=MyApp,metricValue=1
```

## Q20: What is a subscription filter?
**A:** Real-time delivery of log events to destinations like Kinesis Data Streams, Kinesis Firehose, or Lambda.

**Code:**
```bash
aws logs put-subscription-filter --log-group-name /myapp --filter-name ToLambda --filter-pattern "" --destination-arn <lambda-arn>
```

## Q21: Difference between metric filter and subscription filter?
**A:** Metric filter turns log patterns into metrics. Subscription filter streams log events to another service for processing.

**Code:**
```text
Metric filter -> CloudWatch metric/alarm
Subscription filter -> Lambda/Kinesis/Firehose
```

## Q22: What is CloudWatch Logs Insights?
**A:** Interactive log analytics with query language to search and visualize logs across log groups.

**Code:**
```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

## Q23: What is a CloudWatch dashboard?
**A:** Customizable visual view of metrics, alarms, logs, and text across resources/regions.

**Code:**
```bash
aws cloudwatch put-dashboard --dashboard-name ops --dashboard-body file://dashboard.json
```

## Q24: What are CloudWatch Events / EventBridge?
**A:** EventBridge (evolved from CloudWatch Events) routes events from AWS services, SaaS, or custom apps to targets based on rules.

**Code:**
```bash
aws events put-rule --name ec2-stop --event-pattern '{"source":["aws.ec2"],"detail-type":["EC2 Instance State-change Notification"]}'
```

## Q25: Difference between CloudWatch Events and EventBridge?
**A:** EventBridge is the newer, superset service with partner integrations, custom event buses, schema registry. CloudWatch Events is legacy name/API compatibility.

**Code:**
```text
Use EventBridge for new event-driven architectures
```

## Q26: What is a CloudWatch anomaly detector?
**A:** Uses ML to model expected metric behavior and create alarms when metric deviates from band.

**Code:**
```bash
aws cloudwatch put-anomaly-detector --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-123 --stat AWS/EC2
```

## Q27: What is CloudWatch Synthetics?
**A:** Canaries that monitor endpoints/APIs/UI workflows by running scripted checks on schedule.

**Code:**
```bash
aws synthetics create-canary --name api-canary ...
```

## Q28: What are CloudWatch canaries?
**A:** Node.js/Python scripts running on schedule to simulate user behavior, measure latency, capture screenshots, and alert on failures.

**Code:**
```text
Canary every 5 min -> GET /health -> alarm if fail
```

## Q29: What is CloudWatch RUM?
**A:** Real User Monitoring collects client-side performance and errors from web applications.

**Code:**
```text
Browser app -> CloudWatch RUM -> latency/errors/sessions dashboard
```

## Q30: What is CloudWatch Evidently?
**A:** Feature experimentation and launch service for A/B testing and feature flags with metrics.

**Code:**
```text
Feature flag rollout 10% -> measure conversion/errors
```

## Q31: What is CloudWatch ServiceLens?
**A:** Integrates metrics, logs, and traces (X-Ray) to provide service-level observability.

**Code:**
```text
Service map + traces + correlated logs/metrics
```

## Q32: What is Container Insights?
**A:** Collects and aggregates metrics/logs for ECS, EKS, Kubernetes, and containerized apps.

**Code:**
```bash
aws ecs put-account-setting --name containerInsights --value enabled
```

## Q33: What is Lambda Insights?
**A:** Enhanced monitoring for Lambda functions (CPU, memory, cold starts, init duration) as a Lambda extension layer.

**Code:**
```text
Enable Lambda Insights layer + CloudWatchLambdaInsightsExecutionRolePolicy
```

## Q34: What is Contributor Insights?
**A:** Analyzes logs to find top contributors (top IPs, top URLs, top users causing errors/throttles).

**Code:**
```sql
# rule identifies top-n contributors from log fields
```

## Q35: What is cross-account observability?
**A:** CloudWatch feature to monitor and troubleshoot apps spanning multiple AWS accounts from a central monitoring account.

**Code:**
```text
Monitoring account <-> source accounts (metrics/logs/traces)
```

## Q36: What is CloudWatch cross-region dashboard?
**A:** Dashboards can display metrics from multiple regions in one view.

**Code:**
```text
Widget: us-east-1 ALB latency + eu-west-1 ALB latency
```

## Q37: What is Embedded Metric Format (EMF)?
**A:** JSON log format that lets you publish custom metrics asynchronously via logs without separate PutMetricData calls.

**Code:**
```json
{"_aws":{"Timestamp":1766908800000,"CloudWatchMetrics":[{"Namespace":"MyApp","Dimensions":[["Service"]],"Metrics":[{"Name":"Latency","Unit":"Milliseconds"}]}]},"Service":"checkout","Latency":120}
```

## Q38: Why use EMF?
**A:** Lower latency/cost overhead in high-volume environments (especially Lambda/ECS), automatic dimensions, and no throttling from PutMetricData bursts.

**Code:**
```text
Structured log -> CloudWatch extracts metric automatically
```

## Q39: What is PutMetricData?
**A:** API to publish custom metric data points to CloudWatch.

**Code:**
```bash
aws cloudwatch put-metric-data --namespace MyApp --metric-name Orders --value 1 --unit Count
```

## Q40: What are CloudWatch custom metrics?
**A:** Metrics you publish for app-specific data (queue depth, business KPIs, latency) not provided by AWS by default.

**Code:**
```bash
aws cloudwatch put-metric-data --namespace MyApp --metric-name ActiveUsers --value 42
```

## Q41: How long are metrics retained?
**A:** High-resolution (<60s) retained 3 hours at original resolution, then aggregated: 1-min for 15 days, 5-min for 63 days, 1-hour for 455 days (15 months).

**Code:**
```text
1s -> 3h; 1m -> 15d; 5m -> 63d; 1h -> 15 months
```

## Q42: Can you delete CloudWatch metrics?
**A:** No manual delete for individual metrics. Metrics expire automatically when no new data is published.

**Code:**
```text
Stop publishing -> metric ages out by retention policy
```

## Q43: What is log retention?
**A:** How long log events are kept in a log group. Can be set from 1 day to infinite; default is never expire.

**Code:**
```bash
aws logs put-retention-policy --log-group-name /myapp --retention-in-days 30
```

## Q44: How do you export CloudWatch logs to S3?
**A:** Create export task for log group/range to S3 bucket (batch, not real-time). For real-time use subscription filters to Firehose.

**Code:**
```bash
aws logs create-export-task --log-group-name /myapp --from 1766900000000 --to 1766903600000 --destination my-bucket --destination-prefix logs
```

## Q45: Real-time logs to S3: how?
**A:** Use subscription filter to Kinesis Data Firehose, then Firehose delivers to S3 (also OpenSearch/Redshift/Splunk).

**Code:**
```text
CloudWatch Logs -> subscription filter -> Firehose -> S3
```

## Q46: What is CloudWatch Live Tail?
**A:** Real-time view of incoming log events in console/CLI for debugging.

**Code:**
```bash
aws logs start-live-tail --log-group-identifiers arn:aws:logs:...:log-group:/myapp
```

## Q47: What is a log anomaly detector?
**A:** CloudWatch Logs capability that uses ML to detect unusual log patterns.

**Code:**
```text
Logs anomaly detector -> baseline normal patterns -> alert on anomalies
```

## Q48: How to monitor EC2 memory/disk?
**A:** Install CloudWatch Agent; default EC2 metrics do not include memory or disk utilization.

**Code:**
```text
CloudWatch Agent config -> mem_used_percent, disk_used_percent
```

## Q49: How to monitor application logs on EC2?
**A:** Configure CloudWatch Agent with log file paths and target log group.

**Code:**
```json
{"logs":{"logs_collected":{"files":{"collect_list":[{"file_path":"/var/log/app.log","log_group_name":"/myapp/app"}]}}}}
```

## Q50: What is detailed monitoring in EC2?
**A:** Sends EC2 metrics at 1-minute intervals instead of default 5-minute basic monitoring (extra cost).

**Code:**
```bash
aws ec2 monitor-instances --instance-ids i-123
```

## Q51: What is basic monitoring?
**A:** Default EC2 monitoring with metrics at 5-minute intervals at no extra charge.

**Code:**
```text
Basic: 5-min periods; Detailed: 1-min periods
```

## Q52: How to monitor RDS with CloudWatch?
**A:** Use RDS metrics (CPUUtilization, FreeStorageSpace, DatabaseConnections, ReadIOPS) and Enhanced Monitoring/Performance Insights for deeper DB metrics.

**Code:**
```bash
aws cloudwatch list-metrics --namespace AWS/RDS --dimensions Name=DBInstanceIdentifier,Value=mydb
```

## Q53: How to monitor Lambda?
**A:** Use CloudWatch metrics (Invocations, Errors, Duration, Throttles, ConcurrentExecutions), logs, and Lambda Insights.

**Code:**
```text
Errors/Invocations ratio -> failure rate alarm
```

## Q54: How to monitor ECS with CloudWatch?
**A:** Enable Container Insights, use ECS service metrics (CPU/Memory), task-level metrics, and awslogs/FireLens for logs.

**Code:**
```text
Namespace: ECS/ContainerInsights
```

## Q55: How to monitor EKS with CloudWatch?
**A:** Use Container Insights for EKS, control plane logs, Fluent Bit for logs, and CloudWatch agent/prometheus integration.

**Code:**
```bash
aws eks update-cluster-config --name demo --logging '{"clusterLogging":[{"types":["api","audit"],"enabled":true}]}'
```

## Q56: How to monitor ALB with CloudWatch?
**A:** Monitor RequestCount, TargetResponseTime, HTTPCode_ELB_5XX, HealthyHostCount, UnHealthyHostCount, ActiveConnectionCount.

**Code:**
```text
Alarm when HTTPCode_ELB_5XX_Count > threshold
```

## Q57: How to monitor SQS with CloudWatch?
**A:** Monitor ApproximateNumberOfMessagesVisible, AgeOfOldestMessage, NumberOfMessagesSent/Deleted.

**Code:**
```text
Queue backlog alarm: ApproximateNumberOfMessagesVisible > 1000
```

## Q58: What is CloudWatch alarm for Auto Scaling?
**A:** Target tracking/step scaling uses CloudWatch alarms to scale EC2/ASG/ECS desired capacity based on metrics.

**Code:**
```text
CPU > 70% for 3 periods -> scale out
```

## Q59: What is EC2 recover action?
**A:** CloudWatch alarm action can recover an impaired EC2 instance on new hardware while keeping instance ID/IP/EBS (supported instance types).

**Code:**
```text
StatusCheckFailed_System -> recover action
```

## Q60: What is an SNS action in alarm?
**A:** When alarm state changes, CloudWatch publishes message to SNS topic which can fan out to email, Lambda, SMS, SQS, PagerDuty etc.

**Code:**
```text
Alarm -> SNS topic -> Lambda incident handler
```

## Q61: How to create alarm on log errors?
**A:** Create metric filter for ERROR pattern, publish custom metric, then create alarm on that metric.

**Code:**
```text
Log "ERROR" -> metric filter Errors=1 -> alarm if Errors >= 5 in 1 min
```

## Q62: What is CloudWatch metric stream?
**A:** Near-real-time continuous stream of CloudWatch metrics to destinations like Kinesis Firehose (S3, Splunk, Datadog, New Relic).

**Code:**
```bash
aws cloudwatch create-metric-stream --name all-metrics --firehose-arn <arn> --role-arn <role> --output-format opentelemetry0.7
```

## Q63: When use metric streams?
**A:** When you need low-latency metric export to third-party observability platforms without polling GetMetricData APIs.

**Code:**
```text
CloudWatch metrics -> Metric Stream -> Firehose -> Datadog/S3
```

## Q64: What is CloudWatch Logs data protection?
**A:** Detects and masks sensitive data (PII, credentials) in logs using data identifiers and audit findings.

**Code:**
```bash
aws logs put-data-protection-policy --log-group-identifier /myapp --policy-document file://policy.json
```

## Q65: How to reduce CloudWatch costs?
**A:** Set log retention, avoid high-cardinality custom metrics, use EMF, filter noisy logs, use metric streams selectively, avoid unnecessary detailed monitoring, use infrequent access log class.

**Code:**
```text
Set retention 30 days instead of never expire
```

## Q66: What is CloudWatch Logs Infrequent Access?
**A:** A cheaper log class for logs accessed infrequently (no some features like subscription filters/live tail depending on class capabilities).

**Code:**
```bash
aws logs create-log-group --log-group-name /archive --log-group-class INFREQUENT_ACCESS
```

## Q67: What are CloudWatch pricing components?
**A:** Metrics (custom/high-res), alarms, dashboards, API requests, logs ingestion/storage/query, events, canaries, RUM, Evidently, etc.

**Code:**
```text
Cost drivers: log ingestion GB + storage + Insights scanned GB
```

## Q68: How to query logs across accounts?
**A:** Use CloudWatch cross-account observability and Logs Insights across linked source accounts.

**Code:**
```text
Monitoring account runs Logs Insights on source account log groups
```

## Q69: What is `stats` in Logs Insights?
**A:** Aggregation function for grouping/counting/summing/avg over query results.

**Code:**
```sql
fields @timestamp, status
| stats count() as requests by status
```

## Q70: How to find slowest Lambda invocations?
**A:** Use Logs Insights on Lambda log group to parse/report duration.

**Code:**
```sql
filter @type = "REPORT"
| stats avg(@duration), max(@duration), pct(@duration,95) by bin(5m)
```

## Q71: How to detect throttles in ECS/Lambda?
**A:** Monitor Throttles metrics and create alarms. For Lambda also check ConcurrentExecutions and account concurrency.

**Code:**
```text
Lambda metric Throttles > 0 -> alarm
```

## Q72: CloudWatch vs CloudTrail?
**A:** CloudWatch monitors performance/operational data (metrics/logs/alarms). CloudTrail records API activity/audit events (who did what).

**Code:**
```text
CPU high -> CloudWatch
Who stopped EC2 instance -> CloudTrail
```

## Q73: How to create alert for root login?
**A:** Use CloudTrail log delivered to CloudWatch Logs, metric filter for root sign-in event, alarm + SNS.

**Code:**
```text
Filter pattern for Root user ConsoleLogin -> metric -> alarm
```

## Q74: How to monitor API latency?
**A:** Publish custom latency metric (EMF/PutMetricData) or use ALB TargetResponseTime/ApiGateway Latency metrics.

**Code:**
```text
Metric: Latency p95, Alarm when > 500ms
```

## Q75: What is percentile statistic (p95/p99)?
**A:** Percentile stats show value below which a percentage of observations fall. Useful for latency SLOs.

**Code:**
```text
p99 latency = 800ms means 99% requests <= 800ms
```

## Q76: Can CloudWatch alarms evaluate percentiles?
**A:** Yes, alarms can use extended statistics like p95, p99.

**Code:**
```bash
--extended-statistic p95
```

## Q77: How to monitor disk inodes?
**A:** CloudWatch Agent can collect disk metrics including inodes used/free on supported platforms.

**Code:**
```text
Agent metric: disk_inodes_used / disk_inodes_free
```

## Q78: What is a heartbeat alarm?
**A:** Alarm on missing data points (e.g., metric not reported) to detect crashed agents/instances.

**Code:**
```text
Treat missing data as breaching -> alarm when heartbeat stops
```

## Q79: How to treat missing data in alarms?
**A:** Options: missing, breaching, notBreaching, ignore. Choose based on metric semantics.

**Code:**
```text
Heartbeat metric: treat missing as breaching
Sparse error metric: treat missing as notBreaching
```

## Q80: What is metric ID in alarm?
**A:** Short identifier for metrics/expressions in metric math alarms (e.g., m1, e1).

**Code:**
```text
m1 raw metric, e1 expression used for alarm
```

## Q81: How to monitor billing?
**A:** Enable billing alerts and use AWS/Billing EstimatedCharges metric in us-east-1.

**Code:**
```bash
aws cloudwatch put-metric-alarm --namespace AWS/Billing --metric-name EstimatedCharges --dimension Name=Currency,Value=USD --statistic Maximum --period 21600 --threshold 100 --comparison-operator GreaterThanThreshold ...
```

## Q82: What is CloudWatch Application Signals?
**A:** Feature for automatic instrumentation and SLO monitoring of applications on AWS (APM-style signals).

**Code:**
```text
Application Signals -> service SLOs, latency/error metrics
```

## Q83: How to monitor custom business KPIs?
**A:** Publish metrics via EMF/PutMetricData (orders placed, payment failures) and build dashboards/alarms.

**Code:**
```bash
aws cloudwatch put-metric-data --namespace Shop --metric-name OrdersPlaced --value 1 --unit Count
```

## Q84: How to mask sensitive log data?
**A:** Use CloudWatch Logs data protection policies to audit and mask sensitive patterns.

**Code:**
```text
Mask credit card/email/SSN patterns before broad access
```

## Q85: How to centralize logs from multiple services?
**A:** Standardize log groups, use subscription filters/Firehose to central S3/OpenSearch, or cross-account observability.

**Code:**
```text
All accounts -> central monitoring account / S3 lake
```

## Q86: What is CloudWatch agent procstat?
**A:** Collects metrics for individual processes (CPU/memory/pid count) matching patterns.

**Code:**
```json
{"metrics":{"metrics_collected":{"procstat":[{"pattern":"nginx","measurement":["cpu_usage","memory_rss"]}]}}}
```

## Q87: How to set up alerting escalation?
**A:** Alarm -> SNS -> Lambda/incident tool; use composite alarms and severity-based SNS topics/on-call routing.

**Code:**
```text
P1 alarms -> PagerDuty, P2 -> Slack/email
```

## Q88: Best practices for CloudWatch?
**A:** Define SLO-based alarms, use M-of-N alarms, set log retention, use structured logs/EMF, dashboards per service, least-privilege IAM, cross-account observability, automate with IaC.

**Code:**
```text
SLO metric -> alarm -> runbook -> automation
```
## Q89: How to monitor NAT Gateway?
**A:** Use CloudWatch metrics like ActiveConnectionCount, BytesIn/Out, PacketsDropCount, ErrorPortAllocation.

**Code:**
```bash
aws cloudwatch list-metrics --namespace AWS/NATGateway
```

## Q90: How to monitor API Gateway in CloudWatch?
**A:** Use metrics such as Count, Latency, IntegrationLatency, 4XXError, 5XXError; enable execution/access logs.

**Code:**
```text
Alarm: ApiGateway 5XXError > 1% for 5 minutes
```

## Q91: How to monitor DynamoDB?
**A:** Monitor ConsumedReadCapacityUnits, ConsumedWriteCapacityUnits, ThrottledRequests, SuccessfulRequestLatency, SystemErrors.

**Code:**
```text
ThrottledRequests > 0 -> check capacity/hot partition
```

## Q92: How to monitor S3 via CloudWatch?
**A:** Use storage metrics (BucketSizeBytes, NumberOfObjects) and request metrics (4xxErrors, 5xxErrors, AllRequests, FirstByteLatency) when enabled.

**Code:**
```bash
aws s3api put-bucket-metrics-configuration --bucket my-bucket --id EntireBucket --metrics-configuration Id=EntireBucket
```

## Q93: What are CloudWatch alarms for ASG scaling?
**A:** Alarms can trigger scale-out/in policies based on CPU, ALB request count per target, or custom metrics.

**Code:**
```text
TargetTracking: ASGAverageCPUUtilization = 60
```

## Q94: How to debug missing logs?
**A:** Check IAM permissions, log group/stream names, agent config, network endpoint access, time sync, and throttling/errors.

**Code:**
```bash
sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

## Q95: What is log group encryption?
**A:** CloudWatch Logs log groups can be encrypted with AWS KMS keys for data at rest.

**Code:**
```bash
aws logs associate-kms-key --log-group-name /myapp --kms-key-id arn:aws:kms:...:key/...
```

## Q96: How to give least privilege for CloudWatch agent?
**A:** Attach managed `CloudWatchAgentServerPolicy` and only required extra permissions for config/SSM/log groups.

**Code:**
```text
Use IAM role with CloudWatchAgentServerPolicy on EC2
```

## Q97: What is `metric` vs `log` vs `trace`?
**A:** Metrics are numeric time series, logs are discrete event records, traces show request flow across services. Together they provide observability.

**Code:**
```text
Metric: latency=200ms; Log: "DB timeout"; Trace: API->Svc->DB span
```

## Q98: How does CloudWatch integrate with X-Ray?
**A:** ServiceLens links CloudWatch metrics/logs with X-Ray traces for end-to-end request analysis.

**Code:**
```text
Alarm on latency -> open ServiceLens -> inspect X-Ray trace
```

## Q99: What is CloudWatch Internet Monitor?
**A:** Monitors internet availability and performance for your application traffic to help detect internet issues affecting users.

**Code:**
```bash
aws internetmonitor list-monitors
```

## Q100: What are common CloudWatch interview best practices?
**A:** Monitor golden signals (latency, traffic, errors, saturation), use structured logs, set actionable alarms, use dashboards/runbooks, control retention/cost, and automate via IaC.

**Code:**
```text
Golden signals + actionable alarms + runbooks + IaC
```
