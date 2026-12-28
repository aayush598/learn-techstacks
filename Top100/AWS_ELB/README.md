# AWS ELB Interview Questions and Answers


## Q1: What is AWS ELB?
**A:** Elastic Load Balancing automatically distributes incoming traffic across multiple targets (EC2, containers, IPs, Lambda) in one or more AZs, improving availability and fault tolerance.

**Code:**
```bash
aws elbv2 describe-load-balancers
```

## Q2: What types of load balancers does AWS offer?
**A:** Application Load Balancer (ALB, L7), Network Load Balancer (NLB, L4), Gateway Load Balancer (GWLB, L3 for appliances), and Classic Load Balancer (legacy).

**Code:**
```text
ALB=HTTP/HTTPS, NLB=TCP/UDP/TLS, GWLB=appliances, CLB=legacy
```

## Q3: When should you use ALB?
**A:** For HTTP/HTTPS workloads needing path/host routing, redirects, fixed responses, WebSockets, HTTP/2, gRPC, Lambda targets, and WAF integration.

**Code:**
```text
/api/* -> api-tg
/images/* -> images-tg
```

## Q4: When should you use NLB?
**A:** For ultra-low latency, high throughput, TCP/UDP/TLS traffic, static/Elastic IPs, preserving source IP, and private link scenarios.

**Code:**
```text
Use NLB for gaming, IoT, TLS passthrough, static IP requirements
```

## Q5: When should you use GWLB?
**A:** To deploy, scale, and manage third-party virtual appliances like firewalls, IDS/IPS, deep packet inspection. It uses GENEVE encapsulation on port 6081.

**Code:**
```text
Client -> GWLB endpoint -> firewall appliances -> application
```

## Q6: What is a target group?
**A:** A logical group of targets (instances, IPs, Lambda, ALB) that a load balancer routes requests to. Health checks are configured per target group.

**Code:**
```bash
aws elbv2 create-target-group --name web-tg --protocol HTTP --port 80 --vpc-id vpc-123
```

## Q7: What target types are supported?
**A:** `instance` (EC2 instance ID), `ip` (private IP addresses), `lambda` (Lambda function, ALB only), and `alb` (ALB as target of NLB).

**Code:**
```text
target-type: instance | ip | lambda | alb
```

## Q8: What is a listener?
**A:** A process that checks for connection requests using configured protocol/port. Listener rules define how requests are routed to target groups.

**Code:**
```bash
aws elbv2 create-listener --load-balancer-arn <lb-arn> --protocol HTTPS --port 443 --default-actions Type=forward,TargetGroupArn=<tg>
```

## Q9: What is a listener rule?
**A:** Conditions and actions for routing requests. Conditions include host-header, path-pattern, HTTP headers/method, query string, source IP.

**Code:**
```bash
aws elbv2 create-rule --listener-arn <arn> --priority 10 --conditions Field=path-pattern,Values='/api/*' --actions Type=forward,TargetGroupArn=<tg>
```

## Q10: What is cross-zone load balancing?
**A:** Distributes traffic across targets in all enabled AZs evenly. ALB has it enabled by default; NLB/GWLB disabled by default (can enable, may incur inter-AZ charges).

**Code:**
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn <arn> --attributes Key=load_balancing.cross_zone.enabled,Value=true
```

## Q11: What is an ALB health check?
**A:** ALB periodically sends requests to targets (protocol, path, port). Targets must return configured success codes to be considered healthy.

**Code:**
```text
HealthCheckPath: /health
Healthy threshold: 3, Unhealthy: 2, Timeout: 5s, Interval: 30s
```

## Q12: Difference between ALB and NLB health checks?
**A:** ALB supports HTTP/HTTPS health checks with status codes. NLB supports TCP, HTTP, HTTPS health checks; can use same or different protocol from traffic.

**Code:**
```text
ALB: GET /health -> 200
NLB: TCP connect to port or HTTP check
```

## Q13: What is connection draining / deregistration delay?
**A:** Time to complete in-flight requests before deregistering a target. Prevents abrupt request failures during deployments/scale-in.

**Code:**
```bash
aws elbv2 modify-target-group-attributes --target-group-arn <arn> --attributes Key=deregistration_delay.timeout_seconds,Value=60
```

## Q14: What is sticky session?
**A:** Session affinity routes a client to the same target. ALB uses application-based or duration-based cookies; NLB supports source-IP stickiness.

**Code:**
```bash
aws elbv2 modify-target-group-attributes --target-group-arn <arn> --attributes Key=stickiness.enabled,Value=true
```

## Q15: What are ALB sticky session types?
**A:** Application cookie (app-generated, named) and load balancer generated cookie (`AWSALB`). Duration-based cookies control stickiness period.

**Code:**
```text
AWSALB cookie: LB-generated stickiness
App cookie: application controls cookie name/value
```

## Q16: How does ALB support HTTPS?
**A:** Attach ACM certificate to HTTPS listener, configure SSL policy, optionally redirect HTTP to HTTPS.

**Code:**
```bash
aws elbv2 create-listener --load-balancer-arn <arn> --protocol HTTPS --port 443 --certificates CertificateArn=<acm-arn> --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 --default-actions Type=forward,TargetGroupArn=<tg>
```

## Q17: What is SSL termination?
**A:** Load balancer decrypts TLS traffic and forwards plain HTTP to targets, reducing target CPU overhead. Can also re-encrypt to targets if needed.

**Code:**
```text
Client --HTTPS--> ALB --HTTP--> EC2 (termination)
Client --HTTPS--> ALB --HTTPS--> EC2 (end-to-end)
```

## Q18: What is SNI on ALB?
**A:** Server Name Indication allows multiple TLS certificates on one HTTPS listener. ALB selects certificate based on requested hostname.

**Code:**
```bash
aws elbv2 add-listener-certificates --listener-arn <arn> --certificates CertificateArn=<arn2>
```

## Q19: Can NLB handle TLS?
**A:** Yes. NLB supports TLS listeners, TLS termination, certificates via ACM, and SNI. Also supports TLS passthrough via TCP listener.

**Code:**
```text
TLS listener: NLB terminates TLS
TCP listener: passthrough to backend
```

## Q20: What is a static IP on NLB?
**A:** NLB can be assigned one Elastic IP per enabled AZ, providing fixed IP addresses useful for firewall allowlists and DNS A records.

**Code:**
```bash
aws elbv2 create-load-balancer --name my-nlb --type network --subnet-mappings SubnetId=subnet-1,AllocationId=eipalloc-1
```

## Q21: How does ALB route based on path?
**A:** Listener rules match path patterns like `/api/*` or `/images/*` and forward to different target groups.

**Code:**
```text
Path /api/* -> api-targets
Path /*     -> web-targets
```

## Q22: How does ALB route based on host?
**A:** Host-header condition routes requests by domain name (e.g., `api.example.com`, `app.example.com`) to different target groups on same ALB.

**Code:**
```text
Host: api.example.com -> api-tg
Host: www.example.com -> web-tg
```

## Q23: What actions can ALB listener rules perform?
**A:** Forward, redirect, fixed-response, authenticate-cognito, authenticate-oidc.

**Code:**
```json
{"Type":"redirect","RedirectConfig":{"Protocol":"HTTPS","Port":"443","StatusCode":"HTTP_301"}}
```

## Q24: How do you redirect HTTP to HTTPS on ALB?
**A:** Create HTTP:80 listener with redirect action to HTTPS:443.

**Code:**
```json
{"Type":"redirect","RedirectConfig":{"Protocol":"HTTPS","Port":"443","StatusCode":"HTTP_301"}}
```

## Q25: What is a fixed response action?
**A:** ALB returns a static response (status code and optional body/content-type) without forwarding to targets. Useful for maintenance or blocking.

**Code:**
```json
{"Type":"fixed-response","FixedResponseConfig":{"StatusCode":"503","ContentType":"text/plain","MessageBody":"Maintenance"}}
```

## Q26: How does ALB integrate with Cognito/OIDC?
**A:** ALB can authenticate users at the edge using Cognito user pools or OIDC providers before forwarding requests to targets.

**Code:**
```text
User -> ALB -> Cognito/OIDC login -> ALB forwards authenticated request
```

## Q27: What is Lambda as ALB target?
**A:** ALB can invoke Lambda functions synchronously for HTTP requests. Useful for serverless web endpoints without API Gateway.

**Code:**
```bash
aws elbv2 register-targets --target-group-arn <tg> --targets Id=arn:aws:lambda:...:function:myfn
```

## Q28: What is slow start mode?
**A:** ALB gradually ramps up traffic to newly registered healthy targets, preventing overload before caches/warmup complete.

**Code:**
```bash
aws elbv2 modify-target-group-attributes --target-group-arn <arn> --attributes Key=slow_start.duration_seconds,Value=120
```

## Q29: What is least outstanding requests algorithm?
**A:** ALB routing algorithm that sends requests to target with fewest in-flight requests. Useful when targets have varying capacity/latency.

**Code:**
```bash
aws elbv2 modify-target-group-attributes --target-group-arn <arn> --attributes Key=load_balancing.algorithm.type,Value=least_outstanding_requests
```

## Q30: What routing algorithms does ALB support?
**A:** Round robin (default) and least outstanding requests.

**Code:**
```text
round_robin | least_outstanding_requests
```

## Q31: What routing algorithm does NLB use?
**A:** Flow hash algorithm based on protocol, source/dest IP, source/dest port, and TCP sequence number.

**Code:**
```text
NLB selects target by flow hash tuple
```

## Q32: What is preserve client IP?
**A:** NLB can preserve source client IP for instance/ip targets (configurable). ALB adds `X-Forwarded-For` header instead.

**Code:**
```text
ALB: check X-Forwarded-For
NLB: source IP preserved to target
```

## Q33: What is X-Forwarded-For?
**A:** HTTP header added by ALB/proxies containing original client IP chain.

**Code:**
```text
X-Forwarded-For: client-ip, proxy1, proxy2
```

## Q34: What is X-Forwarded-Proto?
**A:** Header indicating original protocol used by client (http/https) before load balancer termination.

**Code:**
```text
X-Forwarded-Proto: https
```

## Q35: What is idle timeout?
**A:** Time load balancer waits for activity on a connection. ALB default 60s (configurable). NLB has fixed 350s for TCP idle timeout.

**Code:**
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn <arn> --attributes Key=idle_timeout.timeout_seconds,Value=120
```

## Q36: How to handle WebSockets with ELB?
**A:** ALB and NLB support WebSockets. ALB natively handles WebSocket upgrades over HTTP/HTTPS.

**Code:**
```text
Client --WebSocket--> ALB --WebSocket--> target
```

## Q37: How to handle gRPC with ALB?
**A:** ALB supports gRPC routing over HTTP/2. Use gRPC target groups and health checks.

**Code:**
```bash
aws elbv2 create-target-group --name grpc-tg --protocol HTTP --protocol-version GRPC --port 50051 --vpc-id vpc-123
```

## Q38: What is an internal load balancer?
**A:** Load balancer with private IPs only, accessible within VPC/private networks. Scheme is `internal`.

**Code:**
```bash
aws elbv2 create-load-balancer --name internal-alb --scheme internal --subnets subnet-a subnet-b
```

## Q39: What is an internet-facing load balancer?
**A:** Has public DNS name and routes internet traffic to targets in public/private subnets (targets usually private).

**Code:**
```text
scheme: internet-facing
```

## Q40: What are security groups for ALB?
**A:** ALB security group controls inbound client traffic and outbound to targets. Targets should allow inbound only from ALB SG.

**Code:**
```text
ALB SG: allow 443 from 0.0.0.0/0
App SG: allow 8080 from sg-alb
```

## Q41: Does NLB use security groups?
**A:** NLB supports security groups (newer capability). Previously NLB did not; targets had to allow client/source IPs. Check current config.

**Code:**
```bash
aws elbv2 create-load-balancer --type network --security-groups sg-123 ...
```

## Q42: What is access logging?
**A:** ELB can store detailed request logs to S3. Useful for auditing, troubleshooting, and analytics.

**Code:**
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn <arn> --attributes Key=access_logs.s3.enabled,Value=true Key=access_logs.s3.bucket,Value=my-logs
```

## Q43: What fields are in ALB access logs?
**A:** Include timestamp, client IP, target IP, request path, status code, latency, user agent, TLS params, trace ID, etc.

**Code:**
```text
http 2026-12-28T12:00:00Z app/my-alb/... 1.2.3.4:1234 10.0.1.10:8080 ... 200 ... "GET / HTTP/1.1"
```

## Q44: How do you monitor ELB?
**A:** Use CloudWatch metrics (RequestCount, TargetResponseTime, HTTPCode_ELB_5XX, HealthyHostCount), access logs, and CloudTrail for API calls.

**Code:**
```bash
aws cloudwatch get-metric-statistics --namespace AWS/ApplicationELB --metric-name RequestCount ...
```

## Q45: Key ALB metrics?
**A:** `RequestCount`, `TargetResponseTime`, `HTTPCode_Target_2XX/4XX/5XX`, `HTTPCode_ELB_5XX`, `ActiveConnectionCount`, `HealthyHostCount`, `UnHealthyHostCount`.

**Code:**
```text
High 5XX + low HealthyHostCount => backend issue
```

## Q46: Key NLB metrics?
**A:** `ActiveFlowCount`, `NewFlowCount`, `ProcessedBytes`, `HealthyHostCount`, `UnHealthyHostCount`, `TCP_Target_Reset_Count`.

**Code:**
```text
TCP_Target_Reset_Count spikes => targets resetting connections
```

## Q47: What is ELB 4XX vs 5XX?
**A:** `HTTPCode_ELB_4XX` are client-side errors returned by LB (bad request). `HTTPCode_ELB_5XX` indicate LB-side issues (no healthy targets, TLS error).

**Code:**
```text
ELB_502: bad gateway from target / LB couldn't parse response
```

## Q48: Common ALB 502/503/504 causes?
**A:** 502 bad target response. 503 no healthy targets or capacity issue. 504 target timeout.

**Code:**
```text
504 => target took longer than idle timeout/response window
```

## Q49: How does ELB provide high availability?
**A:** Deploy across multiple AZs, register targets in multiple AZs, use health checks to route only to healthy targets.

**Code:**
```text
ALB nodes in subnet-AZ1 and subnet-AZ2 -> targets in AZ1/AZ2
```

## Q50: What happens if an AZ fails?
**A:** ELB stops routing to unhealthy AZ targets; cross-zone behavior and healthy targets in other AZs continue serving if configured.

**Code:**
```text
AZ1 unhealthy targets removed, AZ2 healthy targets serve traffic
```

## Q51: What is AWS WAF integration?
**A:** WAF can be attached to ALB (and CloudFront/API Gateway) to block/filter malicious requests using web ACL rules.

**Code:**
```bash
aws wafv2 associate-web-acl --web-acl-arn <acl-arn> --resource-arn <alb-arn>
```

## Q52: What is AWS Shield with ELB?
**A:** Shield Standard protects against common DDoS at no extra cost. Shield Advanced provides enhanced protection and response for ELB/other resources.

**Code:**
```text
Shield Standard: automatic L3/L4 protection
```

## Q53: What is deletion protection?
**A:** Prevents accidental deletion of load balancer when enabled.

**Code:**
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn <arn> --attributes Key=deletion_protection.enabled,Value=true
```

## Q54: What is desync mitigation mode?
**A:** ALB setting to control how it handles requests that don't follow HTTP specs (desync attacks). Modes include monitor/defensive/strictest.

**Code:**
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn <arn> --attributes Key=routing.http.desync_mitigation_mode,Value=defensive
```

## Q55: What is drop invalid header fields?
**A:** ALB attribute to drop HTTP headers with invalid characters before forwarding to targets.

**Code:**
```bash
... Key=routing.http.drop_invalid_header_fields.enabled,Value=true
```

## Q56: What is an ALB target group for IP targets used for?
**A:** Route to on-prem servers, containers with dynamic ports/IPs, or resources outside instance IDs (e.g., ECS awsvpc tasks, EKS pods).

**Code:**
```text
On-prem via VPN/DX: register private IPs in target group
```

## Q57: Can ALB target on-premises servers?
**A:** Yes, using IP target type with connectivity via VPN/Direct Connect and proper routing/security.

**Code:**
```bash
aws elbv2 register-targets --target-group-arn <arn> --targets Id=10.0.5.10,Port=80
```

## Q58: What is a Gateway Load Balancer endpoint?
**A:** GWLBe is a VPC endpoint that sends traffic to GWLB for inspection by appliance fleet.

**Code:**
```text
VPC A route: 0.0.0.0/0 -> GWLBe -> GWLB -> Firewall fleet
```

## Q59: How does GWLB work?
**A:** Traffic is routed to GWLB endpoint, GWLB forwards packets to appliance targets via GENEVE, appliance inspects and returns, GWLB forwards to destination.

**Code:**
```text
Ingress -> GWLBe -> GWLB -> appliance -> GWLB -> app
```

## Q60: What is GENEVE protocol?
**A:** Network virtualization encapsulation protocol used by GWLB to preserve original packet and metadata to appliances (port 6081).

**Code:**
```text
Original packet encapsulated in GENEVE tunnel
```

## Q61: Difference between CLB and ALB?
**A:** CLB is legacy (L4/L7 basic). ALB is modern L7 with advanced routing, WebSocket/HTTP2, containers/Lambda targets, better metrics.

**Code:**
```text
Prefer ALB/NLB; CLB only for legacy cases
```

## Q62: Difference between ALB and NLB?
**A:** ALB: L7, HTTP routing, WAF, auth, headers. NLB: L4, extreme performance, static IP, TCP/UDP, TLS passthrough.

**Code:**
```text
Need content routing -> ALB
Need static IP/TCP performance -> NLB
```

## Q63: Can you attach Elastic IP to ALB?
**A:** No. ALB does not support EIPs. Use NLB for static EIPs, or put NLB/Global Accelerator in front if needed.

**Code:**
```text
Static public IP requirement -> NLB / Global Accelerator
```

## Q64: How to get static IP for an ALB-based app?
**A:** Use AWS Global Accelerator fronting ALB, or NLB with ALB target type, or CloudFront in front.

**Code:**
```text
CloudFront -> ALB (static anycast via CF) 
```

## Q65: What is NLB with ALB target?
**A:** NLB can forward to an ALB target group, combining static IP/TCP entry of NLB with L7 routing features of ALB.

**Code:**
```bash
aws elbv2 create-target-group --name alb-tg --protocol TCP --port 80 --target-type alb --vpc-id vpc-123
```

## Q66: What is health check grace period?
**A:** For Auto Scaling attached to ELB, grace period delays health-check-based replacement until instance/app startup completes.

**Code:**
```bash
aws autoscaling create-auto-scaling-group ... --health-check-grace-period 300
```

## Q67: How does ELB work with Auto Scaling?
**A:** ASG registers/deregisters instances with target group. ELB health checks can be used by ASG to replace unhealthy instances.

**Code:**
```text
ASG -> attaches target group -> scales instances -> ELB routes to healthy
```

## Q68: What is unhealthy target behavior?
**A:** Load balancer stops sending new requests to unhealthy targets but may allow in-flight requests depending on deregistration; resumes when healthy.

**Code:**
```text
HealthyHostCount drops -> investigate target health reason
```

## Q69: How to troubleshoot unhealthy targets?
**A:** Check target group health reason, security groups/NACLs, app listening port, health check path/status code, instance CPU/app logs.

**Code:**
```bash
aws elbv2 describe-target-health --target-group-arn <arn>
```

## Q70: Common health check failure reasons?
**A:** Timeout, connection refused, wrong path/port, 404/401 response, security group blocking, app overloaded.

**Code:**
```text
Target.FailedHealthChecks: Health checks failed with these codes: [404]
```

## Q71: What is deregistration of targets?
**A:** Removing target from target group. ELB stops new requests and waits deregistration delay for in-flight requests.

**Code:**
```bash
aws elbv2 deregister-targets --target-group-arn <arn> --targets Id=i-123
```

## Q72: What is pre-warming in CLB era?
**A:** Legacy concern for sudden traffic spikes. ALB/NLB scale automatically; for extreme spikes contact AWS/support patterns or pre-scale tests.

**Code:**
```text
Modern ELB scales automatically; still test large spikes
```

## Q73: How do you secure ALB?
**A:** Use HTTPS, modern TLS policy, WAF, SG restrictions, drop invalid headers, desync mitigation, auth actions, private targets, access logs.

**Code:**
```text
HTTPS + WAF + least-privilege SG + access logs
```

## Q74: What is mutual TLS (mTLS) on ALB?
**A:** ALB can verify client certificates for HTTPS listeners using trust store, enabling mutual authentication.

**Code:**
```text
Client cert <-> ALB verifies against trust store -> forwards to target
```

## Q75: What is mTLS passthrough on NLB?
**A:** NLB can pass TLS through to targets so targets perform certificate validation (TCP passthrough).

**Code:**
```text
NLB TCP:443 -> target handles TLS/mTLS
```

## Q76: How to use weighted target groups on ALB?
**A:** Forward action can include multiple target groups with weights for blue/green or canary routing.

**Code:**
```json
{"Type":"forward","ForwardConfig":{"TargetGroups":[{"TargetGroupArn":"tg-blue","Weight":90},{"TargetGroupArn":"tg-green","Weight":10}]}}
```

## Q77: How to do blue/green with ALB?
**A:** Create two target groups, shift listener rule weights gradually, monitor metrics, rollback by changing weights.

**Code:**
```text
90/10 canary -> 50/50 -> 0/100
```

## Q78: What is ALB request tracing?
**A:** ALB can inject `X-Amzn-Trace-Id` header for tracing requests across systems.

**Code:**
```text
X-Amzn-Trace-Id: Root=1-...
```

## Q79: What is IPv6 support in ELB?
**A:** ALB/NLB support dualstack mode (IPv4+IPv6) in dualstack VPC subnets. DNS returns A and AAAA records.

**Code:**
```bash
aws elbv2 set-ip-address-type --load-balancer-arn <arn> --ip-address-type dualstack
```

## Q80: How does ELB integrate with ECS?
**A:** ECS service registers task ENIs/IPs with target group. Dynamic port mapping (bridge) or awsvpc IP targets supported.

**Code:**
```text
ECS service + ALB target group -> automatic task registration
```

## Q81: How does ELB integrate with EKS?
**A:** AWS Load Balancer Controller provisions ALB/NLB from Ingress/Service annotations and manages target groups (instance/IP/pod mode).

**Code:**
```text
K8s Ingress -> AWS LBC -> ALB
```

## Q82: What is pod mode (IP targets) in EKS?
**A:** ALB routes directly to Pod IPs (VPC CNI) instead of node NodePort, reducing hops and preserving source/context.

**Code:**
```text
target-type=ip -> ALB -> Pod IP
```

## Q83: What is connection idle behavior for NLB?
**A:** NLB has fixed idle timeout for TCP flows (350 seconds). Use keepalives or app-level pings for long-lived idle connections.

**Code:**
```text
TCP keepalive < 350s for long idle sessions
```

## Q84: What are NLB zonal DNS names?
**A:** NLB provides regional and zonal DNS names; zonal can be used to keep traffic in a specific AZ.

**Code:**
```text
my-nlb-...elb.us-east-1.amazonaws.com
us-east-1a.my-nlb-...
```

## Q85: How to reduce inter-AZ data transfer costs?
**A:** Disable cross-zone load balancing when appropriate and keep traffic zonal; balance against uneven load risk.

**Code:**
```text
Cross-zone off: AZ-local routing, but uneven AZ load possible
```

## Q86: What is target group health check grace for containers?
**A:** Allow startup time; configure health check interval/thresholds and ECS healthCheckGracePeriodSeconds to avoid premature task kills.

**Code:**
```bash
aws ecs create-service ... --health-check-grace-period-seconds 60
```

## Q87: What is the difference between listener and rule priority?
**A:** Default listener action applies when no rule matches. Rules are evaluated by priority (lowest number first) for matching conditions.

**Code:**
```text
Priority 1 evaluated before Priority 100
```

## Q88: How do you handle maintenance page?
**A:** Use ALB fixed-response rule/action or redirect to maintenance page; or lower DNS/traffic via routing.

**Code:**
```json
{"Type":"fixed-response","FixedResponseConfig":{"StatusCode":"503","MessageBody":"Back soon"}}
```

## Q89: What is target fail-open/fail-on-deregistration behavior?
**A:** When targets deregister, ELB drains in-flight requests per deregistration delay; no new requests sent. Ensure app handles SIGTERM.

**Code:**
```text
Deregister -> draining -> in-flight complete -> closed
```

## Q90: How to choose ELB type quickly?
**A:** HTTP/HTTPS advanced routing/WAF/auth -> ALB. TCP/UDP/static IP/ultra performance -> NLB. Security appliance chain -> GWLB.

**Code:**
```text
L7=ALB, L4=NLB, appliances=GWLB
```

## Q91: What is AWS Global Accelerator vs ELB?
**A:** Global Accelerator provides two static anycast IPs and routes users to optimal regional endpoint over AWS backbone. ELB distributes traffic within region.

**Code:**
```text
Global Accelerator (global) -> ALB/NLB (regional)
```

## Q92: What is PrivateLink with NLB?
**A:** NLB can front a service exposed via AWS PrivateLink endpoint services for private cross-VPC/account access.

**Code:**
```bash
aws ec2 create-vpc-endpoint-service-configuration --network-load-balancer-arns <nlb-arn>
```

## Q93: How do you log and audit ELB config changes?
**A:** Use CloudTrail for API calls (CreateLoadBalancer, ModifyListener etc.) and Config rules for compliance.

**Code:**
```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceType,AttributeValue=AWS::ElasticLoadBalancingV2::LoadBalancer
```

## Q94: What is TLS policy?
**A:** A predefined set of ciphers/protocols used by HTTPS/TLS listeners. Choose modern policy (TLS 1.2/1.3) and disable weak ciphers.

**Code:**
```text
ELBSecurityPolicy-TLS13-1-2-2021-06
```

## Q95: How to test ELB failover?
**A:** Register targets in multiple AZs, simulate target failure/stop instance, verify health check removal and continued traffic to healthy AZs.

**Code:**
```bash
aws ec2 stop-instances --instance-ids i-123
```

## Q96: What happens when all targets are unhealthy?
**A:** ALB may return 503 (no healthy targets). NLB behavior depends; connections may fail/reset. Monitor HealthyHostCount.

**Code:**
```text
HealthyHostCount=0 -> 503 from ALB
```

## Q97: Best practices for ELB?
**A:** Multi-AZ, health checks on deep endpoint, least-privilege SGs, HTTPS/TLS modern policies, access logs, deletion protection, autoscaling, proper timeouts, WAF for ALB.

**Code:**
```text
Deep health check: /health checks DB dependency readiness carefully
```
## Q98: How does ALB handle HTTP/2?
**A:** ALB supports HTTP/2 on the client side for HTTPS listeners. It can translate to HTTP/1.1 to targets by default; configure target group protocol version where supported.

**Code:**
```text
Client --HTTP/2--> ALB --HTTP/1.1--> targets
```

## Q99: What is ALB target group stickiness with app cookie?
**A:** Application-based stickiness uses a cookie named by your app. LB also generates its own cookie to map to target but app cookie controls session logic.

**Code:**
```bash
aws elbv2 modify-target-group-attributes --target-group-arn <arn> --attributes Key=stickiness.type,Value=app_cookie Key=stickiness.app_cookie.cookie_name,Value=myappsession
```

## Q100: What are common ELB design interview points?
**A:** Choose right LB type, multi-AZ, health checks, TLS, security groups, logging/metrics, autoscaling, blue/green, failure modes (503/504), cost (LCU/NLCU, cross-zone), and private/public placement.

**Code:**
```text
Design: Route53 -> CloudFront/WAF -> ALB (public) -> ASG/ECS targets (private)
```
