# AWS EKS Interview Questions and Answers

## Q1: What is Amazon EKS?
**A:** Amazon Elastic Kubernetes Service is a managed Kubernetes service that runs the Kubernetes control plane for you across multiple AZs, handling availability and scalability.

**Code:**
```bash
aws eks list-clusters
```

## Q2: What problem does EKS solve?
**A:** It reduces operational burden of managing Kubernetes control plane (etcd, API server, upgrades, HA) while letting you run standard Kubernetes workloads.

**Code:**
```text
You manage worker nodes/workloads; AWS manages control plane
```

## Q3: EKS vs self-managed Kubernetes on EC2?
**A:** EKS manages control plane HA/patching; self-managed gives full control but requires operating etcd/control plane, upgrades, backups.

**Code:**
```text
Need less control-plane ops -> EKS
Need full control/customization -> self-managed
```

## Q4: What are EKS main components?
**A:** Managed control plane, worker compute (managed node groups, self-managed nodes, Fargate), networking (VPC CNI), add-ons, IAM integration.

**Code:**
```text
Control plane + data plane + add-ons + IAM + VPC
```

## Q5: What is an EKS cluster?
**A:** A logical Kubernetes cluster with AWS-managed control plane endpoint and associated networking/IAM configuration.

**Code:**
```bash
aws eks create-cluster --name demo --role-arn <cluster-role-arn> --resources-vpc-config subnetIds=subnet-a,subnet-b,securityGroupIds=sg-1
```

## Q6: What is EKS managed node group?
**A:** AWS-managed lifecycle for EC2 worker nodes in an ASG, including provisioning, updates, and draining during upgrades.

**Code:**
```bash
aws eks create-nodegroup --cluster-name demo --nodegroup-name ng1 --subnets subnet-a subnet-b --node-role <node-role> --scaling-config minSize=2,maxSize=5,desiredSize=2
```

## Q7: Self-managed nodes vs managed node groups?
**A:** Managed node groups simplify provisioning/upgrades. Self-managed nodes give maximum customization (custom AMI/bootstrap).

**Code:**
```text
Standard workloads -> managed node group
Special AMI/bootstrap -> self-managed
```

## Q8: What is Fargate profile in EKS?
**A:** Selector-based config that schedules matching pods onto Fargate (serverless) instead of EC2 nodes.

**Code:**
```bash
aws eks create-fargate-profile --cluster-name demo --fargate-profile-name fp --pod-execution-role-arn <arn> --selectors namespace=apps
```

## Q9: What is EKS Anywhere?
**A:** Option to create and operate Kubernetes clusters on-premises using EKS-compatible tooling.

**Code:**
```text
EKS in AWS; EKS Anywhere on-prem
```

## Q10: What is EKS Hybrid Nodes?
**A:** Capability to connect on-premises/edge machines as nodes to an EKS cluster (feature-specific).

**Code:**
```text
Use when extending EKS management to non-AWS infrastructure
```

## Q11: What IAM role is needed for EKS cluster?
**A:** Cluster IAM role allows EKS control plane to make AWS API calls (e.g., manage ENIs, describe resources).

**Code:**
```text
Trust principal: eks.amazonaws.com
```

## Q12: What IAM role is needed for worker nodes?
**A:** Node instance role grants permissions for kubelet to join cluster, pull from ECR, write logs, and use CNI as needed.

**Code:**
```text
Common policies: AmazonEKSWorkerNodePolicy, AmazonEKS_CNI_Policy, AmazonEC2ContainerRegistryReadOnly
```

## Q13: What is IRSA?
**A:** IAM Roles for Service Accounts lets Kubernetes service accounts assume IAM roles via OIDC federation, giving pod-level AWS permissions.

**Code:**
```bash
aws eks describe-cluster --name demo --query "cluster.identity.oidc.issuer"
```

## Q14: Why use IRSA instead of node role?
**A:** IRSA gives least-privilege per workload/pod. Node role grants permissions to all pods on node (over-privileged).

**Code:**
```text
Pod A needs S3 only -> IRSA role for Pod A only
```

## Q15: How does IRSA work?
**A:** EKS cluster has OIDC provider. ServiceAccount annotated with role ARN gets projected token; SDK uses web identity token to assume role.

**Code:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: s3-reader
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123:role/s3-reader-role
```

## Q16: What is EKS Pod Identity?
**A:** Newer simplified mechanism for pod-to-AWS IAM permissions without managing OIDC annotations the same way; uses EKS Pod Identity agent/association.

**Code:**
```bash
aws eks create-pod-identity-association --cluster-name demo --namespace default --service-account app --role-arn <role>
```

## Q17: IRSA vs EKS Pod Identity?
**A:** Pod Identity simplifies setup and cross-cluster reuse patterns; IRSA is mature OIDC-based approach. Choose based on cluster/version/operational needs.

**Code:**
```text
Prefer Pod Identity for newer simplified IAM mapping (where supported)
```

## Q18: What is aws-auth ConfigMap?
**A:** Legacy mechanism to map IAM users/roles to Kubernetes RBAC in EKS (especially for node bootstrap and admin access).

**Code:**
```bash
kubectl -n kube-system get configmap aws-auth -o yaml
```

## Q19: What are EKS access entries?
**A:** Newer EKS API-based access management for cluster authz principals, reducing reliance on aws-auth ConfigMap.

**Code:**
```bash
aws eks create-access-entry --cluster-name demo --principal-arn <iam-arn>
```

## Q20: How do you authenticate to EKS cluster?
**A:** IAM authenticates identity; Kubernetes RBAC authorizes actions. kubectl uses aws eks get-token or exec plugin.

**Code:**
```bash
aws eks update-kubeconfig --name demo --region us-east-1
kubectl get svc
```

## Q21: What is VPC CNI in EKS?
**A:** Amazon VPC CNI plugin assigns VPC IP addresses to pods, enabling native VPC networking/performance and SG integration.

**Code:**
```bash
aws eks describe-addon --cluster-name demo --addon-name vpc-cni
```

## Q22: Why do pods get VPC IPs in EKS?
**A:** With VPC CNI, pods are first-class in VPC network, simplifying routing, security groups, and observability.

**Code:**
```text
Pod IP is from VPC subnet CIDR
```

## Q23: What is prefix delegation?
**A:** VPC CNI feature that assigns /28 prefixes to nodes to increase pod IP density and speed allocation.

**Code:**
```text
ENABLE_PREFIX_DELEGATION=true
```

## Q24: What is security groups for pods?
**A:** EKS feature allowing SGs assigned directly to pods (via ENI trunking/branch interfaces) for fine-grained network controls.

**Code:**
```text
Pod-level SG: allow DB port only from checkout pods
```

## Q25: What is kube-proxy in EKS?
**A:** Kubernetes network proxy running on nodes to implement Service routing. Managed as EKS add-on or self-managed.

**Code:**
```bash
aws eks describe-addon --cluster-name demo --addon-name kube-proxy
```

## Q26: What is CoreDNS in EKS?
**A:** Cluster DNS service resolving service names to ClusterIP/pod records. Runs as deployment in kube-system.

**Code:**
```bash
kubectl -n kube-system get deploy coredns
```

## Q27: What are EKS add-ons?
**A:** Managed lifecycle for operational components like VPC CNI, CoreDNS, kube-proxy, EBS CSI, Pod Identity Agent.

**Code:**
```bash
aws eks list-addons --cluster-name demo
```

## Q28: Why use managed add-ons?
**A:** Simplifies install/update/compatibility management and integrates with EKS console/API.

**Code:**
```bash
aws eks update-addon --cluster-name demo --addon-name vpc-cni --addon-version <ver>
```

## Q29: How do upgrades work in EKS?
**A:** Upgrade control plane first, then add-ons, then data plane (node groups/Fargate). Test in staging and follow version skew rules.

**Code:**
```bash
aws eks update-cluster-version --name demo --kubernetes-version 1.31
```

## Q30: What is Kubernetes version skew?
**A:** Supported version difference between control plane and kubelet/components. Keep components within supported skew.

**Code:**
```text
Upgrade control plane before nodes; don't skip supported practices
```

## Q31: What is EKS cluster endpoint access?
**A:** Cluster API endpoint can be public, private, or both. Controls where kubectl/API calls come from.

**Code:**
```bash
aws eks update-cluster-config --name demo --resources-vpc-config endpointPublicAccess=true,endpointPrivateAccess=true
```

## Q32: Private endpoint only means what?
**A:** Kubernetes API is reachable only from within VPC/connected networks (VPN/DX). More secure for production.

**Code:**
```text
Private-only endpoint -> access via bastion/SSM/VPN
```

## Q33: How does EKS control plane HA work?
**A:** AWS runs control plane across multiple AZs and manages etcd/availability automatically.

**Code:**
```text
Managed multi-AZ control plane
```

## Q34: What is an EKS node group AMI type?
**A:** Specifies OS/arch for managed nodes (AL2, AL2023, Bottlerocket, Windows etc., depending on support).

**Code:**
```bash
aws eks create-nodegroup ... --ami-type AL2023_x86_64_STANDARD
```

## Q35: What is Bottlerocket for EKS?
**A:** Minimal container-focused OS with atomic updates and reduced attack surface.

**Code:**
```text
Use Bottlerocket for secure, minimal worker nodes
```

## Q36: How do you update managed node groups?
**A:** Trigger rolling update; EKS cordons/drains nodes respecting PDBs and replaces with new AMI/launch template version.

**Code:**
```bash
aws eks update-nodegroup-version --cluster-name demo --nodegroup-name ng1
```

## Q37: What is a launch template with EKS node group?
**A:** Customizes node settings (instance type, disk, labels, taints, user data) while still using managed node group.

**Code:**
```bash
aws eks create-nodegroup ... --launch-template id=lt-123,version=1
```

## Q38: How to scale EKS workloads?
**A:** Use HPA/VPA/KEDA for pods and Cluster Autoscaler/Karpenter for nodes.

**Code:**
```bash
kubectl autoscale deploy web --cpu-percent=60 --min=2 --max=20
```

## Q39: What is Cluster Autoscaler in EKS?
**A:** Automatically adjusts node group size based on pending pods and underutilized nodes.

**Code:**
```text
Pending pod unschedulable -> add node
```

## Q40: What is Karpenter?
**A:** Open-source node provisioning for Kubernetes that launches right-sized nodes quickly based on pending pod requirements.

**Code:**
```text
Karpenter provisions nodes directly (not only fixed ASG sizes)
```

## Q41: Cluster Autoscaler vs Karpenter?
**A:** CA scales predefined node groups/ASGs. Karpenter can choose/provision capacity more flexibly and consolidate nodes efficiently.

**Code:**
```text
Need dynamic instance selection/consolidation -> Karpenter
```

## Q42: How to expose an app in EKS?
**A:** Use Service (ClusterIP/NodePort/LoadBalancer) or Ingress/Gateway with AWS Load Balancer Controller.

**Code:**
```yaml
kind: Service
spec:
  type: LoadBalancer
```

## Q43: What is AWS Load Balancer Controller?
**A:** Controller that provisions ALB/NLB for Kubernetes Ingress/Service resources.

**Code:**
```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system ...
```

## Q44: Ingress vs Service type LoadBalancer in EKS?
**A:** LoadBalancer creates one LB per service (often NLB). Ingress with ALB controller can route many services via one ALB.

**Code:**
```text
Many HTTP routes -> Ingress ALB
Single TCP service -> NLB Service
```

## Q45: How does ALB Ingress work?
**A:** Controller watches Ingress, creates ALB, listeners, rules, target groups, and registers pod IPs (IP mode) or node ports.

**Code:**
```yaml
annotations:
  kubernetes.io/ingress.class: alb
```

## Q46: What is target type ip in EKS?
**A:** ALB registers pod IPs directly as targets, reducing extra hop and supporting Fargate pods.

**Code:**
```yaml
alb.ingress.kubernetes.io/target-type: ip
```

## Q47: How to use NLB with EKS?
**A:** Create Service type LoadBalancer with NLB annotations; AWS Load Balancer Controller provisions NLB.

**Code:**
```yaml
service.beta.kubernetes.io/aws-load-balancer-type: "external"
service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"
```

## Q48: How to store persistent data in EKS?
**A:** Use CSI drivers: EBS CSI for block volumes, EFS CSI for shared filesystem, FSx CSI for specialized workloads.

**Code:**
```bash
aws eks create-addon --cluster-name demo --addon-name aws-ebs-csi-driver
```

## Q49: What is EBS CSI driver?
**A:** CSI driver enabling Kubernetes PVs backed by EBS volumes.

**Code:**
```yaml
kind: StorageClass
provisioner: ebs.csi.aws.com
```

## Q50: EBS vs EFS in EKS?
**A:** EBS is block storage (generally one AZ, RWO). EFS is shared NFS (multi-AZ, RWX) for multiple pods/nodes.

**Code:**
```text
Single pod DB volume -> EBS
Shared uploads across pods -> EFS
```

## Q51: What is EFS CSI driver?
**A:** CSI driver for mounting EFS file systems in EKS pods, supports shared access.

**Code:**
```yaml
provisioner: efs.csi.aws.com
```

## Q52: How to secure EKS API access?
**A:** Use private endpoint, restrict public CIDRs, IAM auth, RBAC least privilege, audit logs, and network controls.

**Code:**
```bash
aws eks update-cluster-config --name demo --resources-vpc-config publicAccessCidrs='["203.0.113.10/32"]'
```

## Q53: How to secure pod traffic in EKS?
**A:** Use NetworkPolicies (with Calico/Cilium), security groups for pods, mTLS via mesh, least-privilege SGs.

**Code:**
```yaml
kind: NetworkPolicy
# deny/allow pod ingress/egress
```

## Q54: How to manage secrets in EKS?
**A:** Kubernetes Secrets (encrypt etcd), plus external managers: Secrets Manager/SSM via CSI Secrets Store driver or External Secrets.

**Code:**
```text
Secrets Store CSI -> mount secret from Secrets Manager
```

## Q55: What is envelope encryption in EKS?
**A:** EKS can use AWS KMS to encrypt Kubernetes secrets at rest in etcd.

**Code:**
```bash
aws eks create-cluster ... --encryption-config '[{"resources":["secrets"],"provider":{"keyArn":"arn:aws:kms:..."}}]'
```

## Q56: How to enable control plane logs?
**A:** Enable EKS control plane logging types to CloudWatch: api, audit, authenticator, controllerManager, scheduler.

**Code:**
```bash
aws eks update-cluster-config --name demo --logging '{"clusterLogging":[{"types":["api","audit","authenticator"],"enabled":true}]}'
```

## Q57: What logs are most useful for security?
**A:** Audit and authenticator logs help detect unauthorized access and API activity.

**Code:**
```text
audit: who did what
authenticator: IAM/K8s auth attempts
```

## Q58: How to monitor EKS?
**A:** CloudWatch Container Insights, Prometheus/Grafana, control plane logs, GuardDuty for EKS, CloudTrail for API calls.

**Code:**
```text
Metrics + logs + traces + audit
```

## Q59: What is GuardDuty EKS protection?
**A:** Detects suspicious activity using EKS audit logs/runtime signals (depending on feature) like crypto mining, suspicious exec, privilege escalation.

**Code:**
```bash
aws guardduty list-detectors
```

## Q60: What is EKS runtime monitoring?
**A:** GuardDuty feature using security agent to monitor runtime behaviors in EKS workloads.

**Code:**
```text
Runtime alerts: suspicious process/network behavior in pod
```

## Q61: How do you patch EKS nodes?
**A:** Use managed node group rolling updates, Bottlerocket updates, or replace nodes. For self-managed, roll ASG with new AMI.

**Code:**
```bash
aws eks update-nodegroup-version --cluster-name demo --nodegroup-name ng1 --force
```

## Q62: How to handle pod disruption during upgrades?
**A:** Use PodDisruptionBudgets, multiple replicas, readiness probes, graceful shutdown, and surge capacity.

**Code:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
spec:
  minAvailable: 1
```

## Q63: What is CNI IP exhaustion?
**A:** Pods fail to get IPs when subnet IPs are exhausted. Mitigate with larger subnets, prefix delegation, secondary CIDRs, or custom networking.

**Code:**
```text
InsufficientFreeAddressesInSubnet -> pod pending
```

## Q64: What is EKS custom networking?
**A:** VPC CNI can assign pod IPs from secondary pod-specific subnets different from node subnet.

**Code:**
```text
Nodes in small subnet; pods use larger secondary CIDR subnets
```

## Q65: What is prefix mode?
**A:** VPC CNI assigns /28 prefixes per ENI slot, increasing pod density.

**Code:**
```bash
kubectl set env daemonset aws-node -n kube-system ENABLE_PREFIX_DELEGATION=true
```

## Q66: How to troubleshoot pending pods in EKS?
**A:** Check scheduler events, node capacity, taints/tolerations, affinity, IP availability, PDBs, PVC binding.

**Code:**
```bash
kubectl describe pod <pod>
kubectl get events --sort-by=.lastTimestamp
```

## Q67: How to troubleshoot ImagePullBackOff in EKS?
**A:** Check image name/tag, ECR permissions (node role/IRSA not needed for pull; node role usually), VPC endpoints/NAT, image architecture.

**Code:**
```bash
kubectl describe pod <pod> | grep -i -A5 Events
```

## Q68: How to troubleshoot node NotReady?
**A:** Check node status/conditions, kubelet, instance health, network, disk pressure, CNI, security groups.

**Code:**
```bash
kubectl describe node <node>
```

## Q69: How to access private EKS cluster?
**A:** Use VPN/Direct Connect, bastion host, SSM-enabled admin instance in VPC, or connected network route to private endpoint.

**Code:**
```bash
aws ssm start-session --target i-123
# then kubectl from that instance
```

## Q70: How to use kubectl from CI/CD?
**A:** Use IAM role/OIDC federation for CI runner, aws eks update-kubeconfig, and least-privilege Kubernetes RBAC.

**Code:**
```bash
aws eks update-kubeconfig --name demo --role-arn arn:aws:iam::123:role/ci-eks-role
```

## Q71: What is EKS Blueprints/Terraform modules?
**A:** Reference patterns/IaC modules to provision EKS clusters and add-ons consistently.

**Code:**
```text
Use IaC (Terraform/CDK) for repeatable EKS environments
```

## Q72: What is EKS add-on compatibility?
**A:** Add-on versions must be compatible with Kubernetes cluster version. Check supported versions before upgrade.

**Code:**
```bash
aws eks describe-addon-versions --addon-name vpc-cni --kubernetes-version 1.31
```

## Q73: How to implement multi-tenancy in EKS?
**A:** Use namespaces, RBAC, quotas, LimitRanges, NetworkPolicies, separate node groups/Fargate profiles, and sometimes separate clusters for hard isolation.

**Code:**
```yaml
kind: ResourceQuota
metadata: {namespace: team-a}
```

## Q74: Soft vs hard multi-tenancy?
**A:** Soft: shared cluster with logical isolation. Hard: stronger isolation, often separate clusters/accounts for untrusted tenants.

**Code:**
```text
Untrusted tenants -> separate clusters/accounts
```

## Q75: How to manage costs in EKS?
**A:** Right-size pods/nodes, use Spot, Karpenter consolidation, HPA, scale to zero non-prod, split by namespace labels for cost allocation, monitor idle resources.

**Code:**
```text
Kubecost/CloudWatch + Spot + rightsizing
```

## Q76: Can you use Spot in EKS?
**A:** Yes for managed node groups/self-managed/Karpenter with interruption handling, diverse instance types, and resilient workloads.

**Code:**
```text
Use multiple instance types/AZs for Spot resilience
```

## Q77: How to handle Spot interruption in EKS?
**A:** Use AWS Node Termination Handler or Karpenter interruption handling to cordon/drain nodes on interruption notice.

**Code:**
```text
Interruption notice -> cordon + drain -> reschedule pods
```

## Q78: How to deploy stateful apps on EKS?
**A:** Use StatefulSets, EBS/EFS CSI, proper backup/restore, anti-affinity, and readiness/liveness tuned carefully.

**Code:**
```yaml
kind: StatefulSet
# stable identity + pvc templates
```

## Q79: What is EKS MNG max unavailable?
**A:** Update setting controlling how many nodes can be unavailable during node group update.

**Code:**
```bash
aws eks update-nodegroup-config --cluster-name demo --nodegroup-name ng1 --update-config maxUnavailable=1
```

## Q80: How to use private ECR images in EKS?
**A:** Nodes/pods pull via IAM permissions; ensure ECR access policy and network path (NAT or ECR endpoints).

**Code:**
```text
Node role needs ECR read; private subnet needs ECR endpoints/NAT
```

## Q81: What VPC endpoints help private EKS nodes?
**A:** ECR API/DKR, S3, STS, EC2, CloudWatch Logs, EKS (as needed) to reduce NAT dependency.

**Code:**
```text
Interface endpoints for ECR/STS/Logs; S3 gateway endpoint
```

## Q82: How to rotate certificates/creds?
**A:** EKS manages control plane certs; use IAM roles (temp creds) for workloads; rotate external secrets regularly.

**Code:**
```text
Prefer IAM roles over static AWS keys
```

## Q83: What is envelope encryption impact?
**A:** Secrets are encrypted in etcd using KMS key. KMS availability/permissions become important.

**Code:**
```text
KMS key disabled/broken policy -> secret operations may fail
```

## Q84: What is CloudTrail role in EKS?
**A:** Audits AWS API calls like UpdateClusterConfig, CreateNodegroup, IAM changes related to cluster.

**Code:**
```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventSource,AttributeValue=eks.amazonaws.com
```

## Q85: How to handle multi-cluster strategy?
**A:** Separate clusters by env/team/compliance/blast radius; use GitOps and centralized observability.

**Code:**
```text
Prod and dev separate clusters/accounts
```

## Q86: EKS best practices summary?
**A:** Private endpoint, IRSA/Pod Identity, managed add-ons, least privilege RBAC, network policies, observability, PDBs, multi-AZ, IaC, regular upgrades.

**Code:**
```text
Secure + observable + automated + multi-AZ + least privilege
```
## Q87: How to troubleshoot IRSA issues?
**A:** Verify OIDC provider exists, service account annotation/association, trust policy conditions (namespace:sa, aud), and pod token mount.

**Code:**
```bash
kubectl describe sa app -n default
aws iam get-role --role-name app-role
```

## Q88: What is aws-node DaemonSet?
**A:** It runs VPC CNI plugin components on nodes to manage pod networking/IP allocation.

**Code:**
```bash
kubectl -n kube-system get ds aws-node
```

## Q89: How to check CNI logs?
**A:** Inspect aws-node pods logs on affected nodes.

**Code:**
```bash
kubectl -n kube-system logs ds/aws-node -c aws-node --tail=100
```

## Q90: What is CoreDNS scaling issue symptom?
**A:** DNS timeouts/slow resolution under load; fix by scaling CoreDNS, NodeLocal DNSCache, or optimizing requests.

**Code:**
```bash
kubectl -n kube-system get deploy coredns
```

## Q91: How to secure EKS nodes?
**A:** Use minimal OS (Bottlerocket), patch regularly, restrict SSH (prefer SSM), least-privilege IAM, and hardened AMIs.

**Code:**
```text
No SSH keys + SSM Session Manager + IMDSv2
```

## Q92: What is IMDS on EKS nodes?
**A:** Nodes and sometimes pods can access instance metadata. Harden with IMDSv2 and hop limit settings; use IRSA/Pod Identity for pod AWS creds.

**Code:**
```bash
aws ec2 modify-instance-metadata-options --instance-id i-123 --http-tokens required --http-put-response-hop-limit 2
```

## Q93: Why set IMDS hop limit carefully in EKS?
**A:** Too permissive can expose node role credentials to pods. Too restrictive can break some components. Configure per security guidance.

**Code:**
```text
Use IRSA/Pod Identity so pods don't need node role creds
```

## Q94: What is EKS logging cost concern?
**A:** Control plane logs and container logs can be high volume. Enable needed log types, set retention, and filter.

**Code:**
```bash
aws logs put-retention-policy --log-group-name /aws/eks/demo/cluster --retention-in-days 30
```

## Q95: How to do blue/green cluster upgrade?
**A:** Create new cluster/version, deploy apps via GitOps, test, shift traffic at DNS/LB, then retire old cluster.

**Code:**
```text
Route53 weighted records: old 90 / new 10 -> 0 / 100
```

## Q96: In-place vs blue/green EKS upgrade?
**A:** In-place is simpler/faster. Blue/green reduces risk and enables easy rollback but costs more and needs data/traffic strategy.

**Code:**
```text
Critical platform -> blue/green preferred
```

## Q97: What is K8s NetworkPolicy requirement in EKS?
**A:** EKS VPC CNI alone doesn't enforce Kubernetes NetworkPolicy; use Calico/Cilium or other policy engine.

**Code:**
```bash
kubectl get pods -n calico-system
```

## Q98: How to expose private internal services?
**A:** Use internal NLB/ALB annotations for private load balancers.

**Code:**
```yaml
service.beta.kubernetes.io/aws-load-balancer-scheme: "internal"
```

## Q99: What is EKS Auto Mode (concept)?
**A:** AWS offering that further automates compute management/operations for EKS (feature evolution). Understand trade-offs and control needs.

**Code:**
```text
More automation vs less low-level control (evaluate per workload)
```

## Q100: EKS production best practices?
**A:** Multi-AZ, private endpoint, IRSA/Pod Identity, managed add-ons, RBAC least privilege, NetworkPolicies, PDBs, autoscaling, observability, IaC, and tested upgrades.

**Code:**
```text
Secure-by-default + automate everything + test failure modes
```
