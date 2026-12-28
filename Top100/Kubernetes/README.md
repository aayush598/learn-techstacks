# Kubernetes Interview Questions and Answers

## Q1: What is Kubernetes?
**A:** Kubernetes (K8s) is an open-source container orchestration platform for automating deployment, scaling, networking, and management of containerized applications. It groups containers into logical units for easy management and discovery.

**Code:**
```bash
kubectl version --short
kubectl cluster-info
```

## Q2: Why is Kubernetes needed?
**A:** It solves container management at scale: automated scheduling, self-healing, rolling updates, service discovery, secret/config management, scaling, and declarative desired-state reconciliation.

## Q3: What is a Kubernetes cluster?
**A:** A cluster is a set of machines (nodes) running Kubernetes. It has a control plane (manages state) and worker nodes (run application Pods).

## Q4: What are the main control plane components?
**A:** `kube-apiserver` (API front end), `etcd` (consistent key-value store), `kube-scheduler` (assigns Pods to nodes), `kube-controller-manager` (runs controllers), and `cloud-controller-manager` (cloud integrations).

## Q5: What is the role of kube-apiserver?
**A:** It exposes the Kubernetes API, validates and processes REST requests, authenticates/authorizes, persists cluster state to etcd, and is the central communication hub.

**Code:**
```bash
kubectl get --raw=/healthz
kubectl api-resources
```

## Q6: What is etcd?
**A:** etcd is a distributed, strongly consistent key-value store used by Kubernetes to store all cluster state (objects, configs, status). Only the API server talks to etcd directly.

## Q7: What does the kube-scheduler do?
**A:** It watches for unscheduled Pods and selects the best node based on resource requests, constraints, affinity/anti-affinity, taints/tolerations, topology, and scoring plugins.

## Q8: What does kube-controller-manager do?
**A:** It runs controllers that reconcile actual state to desired state: Node, ReplicaSet, Deployment, Job, EndpointSlice, ServiceAccount, etc.

## Q9: What are node components?
**A:** `kubelet` (runs Pods on node), `kube-proxy` (service networking rules), and a container runtime (containerd, CRI-O).

## Q10: What is kubelet?
**A:** An agent on each node that ensures containers described in PodSpecs are running and healthy. It reports node/Pod status to the API server.

## Q11: What is kube-proxy?
**A:** It maintains network rules on nodes to implement Services (ClusterIP/NodePort/LoadBalancer) using iptables, IPVS, or nftables modes.

## Q12: What is a Pod?
**A:** The smallest deployable unit in Kubernetes. A Pod contains one or more tightly coupled containers sharing network namespace (IP/ports), storage volumes, and lifecycle.

**Code:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    ports:
    - containerPort: 80
```

## Q13: Why can a Pod have multiple containers?
**A:** For sidecar/helper patterns: log shipper, proxy, init data, service mesh sidecar. Containers in a Pod are co-located and co-scheduled.

## Q14: What is a Namespace?
**A:** A logical cluster partition for resource isolation, naming scope, quotas, and RBAC boundaries.

**Code:**
```bash
kubectl create namespace dev
kubectl get pods -n dev
```

## Q15: What is a Deployment?
**A:** A controller that manages stateless Pods via ReplicaSets, supporting declarative updates, rolling updates, rollbacks, and scaling.

**Code:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
      - name: web
        image: nginx:1.27
```

## Q16: What is a ReplicaSet?
**A:** It ensures a specified number of Pod replicas are running. Deployments usually manage ReplicaSets; you rarely create ReplicaSets directly.

## Q17: Difference between Deployment and ReplicaSet?
**A:** ReplicaSet maintains replica count. Deployment adds rollout strategy, revision history, rollback, and declarative updates on top of ReplicaSets.

## Q18: What is a StatefulSet?
**A:** A workload controller for stateful apps. It provides stable network identity, stable persistent storage, ordered deployment/scaling, and ordered rolling updates.

## Q19: Difference between Deployment and StatefulSet?
**A:** Deployment is for stateless apps with interchangeable Pods. StatefulSet gives stable pod names (`app-0`), per-pod PVCs, and ordered operations for databases/queues.

## Q20: What is a DaemonSet?
**A:** Ensures one Pod runs on every (or selected) node. Used for node agents like log collectors, monitoring, CNI, storage daemons.

**Code:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels: {app: node-agent}
  template:
    metadata:
      labels: {app: node-agent}
    spec:
      containers:
      - name: agent
        image: busybox
        command: ["sh","-c","sleep 3600"]
```

## Q21: What is a Job?
**A:** A controller that runs Pods to completion. It retries failed Pods and tracks successful completions.

**Code:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: backup
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: backup
        image: busybox
        command: ["sh","-c","echo backup done"]
```

## Q22: What is a CronJob?
**A:** A Job scheduler that creates Jobs on a cron schedule.

**Code:**
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: task
            image: busybox
            command: ["sh","-c","date"]
```

## Q23: What is a Service?
**A:** A stable virtual endpoint (IP/DNS) that load-balances traffic to matching Pods. It decouples consumers from ephemeral Pod IPs.

## Q24: What are Service types?
**A:** `ClusterIP` (internal default), `NodePort` (exposes on node port), `LoadBalancer` (provisions external LB), `ExternalName` (DNS CNAME alias).

## Q25: What is ClusterIP?
**A:** Exposes Service on an internal cluster IP. Accessible only within the cluster.

**Code:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  type: ClusterIP
  selector: {app: web}
  ports:
  - port: 80
    targetPort: 8080
```

## Q26: What is NodePort?
**A:** Exposes Service on each node's IP at a static port (default range 30000-32767). Also creates a ClusterIP.

## Q27: What is a LoadBalancer Service?
**A:** Requests an external load balancer from the cloud provider and routes external traffic to the Service.

## Q28: What is Headless Service?
**A:** A Service with `clusterIP: None`. DNS returns Pod IPs directly, useful for StatefulSets and client-side discovery.

## Q29: What is Ingress?
**A:** An API object that manages external HTTP/HTTPS routing to Services using rules (host/path). Requires an Ingress controller.

**Code:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ing
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 80
```

## Q30: Difference between Ingress and LoadBalancer Service?
**A:** LoadBalancer exposes one Service with one external LB (costly per service). Ingress provides L7 routing (host/path/TLS) to many Services through one entry point.

## Q31: What is Gateway API?
**A:** The newer Kubernetes API for service networking (GatewayClass, Gateway, HTTPRoute). It is more expressive, role-oriented, and extensible than Ingress.

## Q32: What is a ConfigMap?
**A:** Stores non-sensitive configuration as key-value pairs or files, injectable into Pods as env vars or volumes.

**Code:**
```bash
kubectl create configmap app-config --from-literal=MODE=prod
```

## Q33: What is a Secret?
**A:** Stores sensitive data (passwords, tokens, keys). Base64-encoded in etcd by default; should be protected with encryption at rest and RBAC.

**Code:**
```bash
kubectl create secret generic db-secret --from-literal=PASSWORD='s3cr3t'
```

## Q34: How do you consume ConfigMap/Secret in Pods?
**A:** As environment variables (`envFrom`, `valueFrom`) or mounted as files via volumes.

## Q35: What is a Volume?
**A:** A storage abstraction in a Pod. Volumes outlive container restarts and can be shared among Pod containers.

## Q36: What is a PersistentVolume (PV)?
**A:** A cluster storage resource provisioned by admins or dynamically. It has lifecycle independent of Pods.

## Q37: What is a PersistentVolumeClaim (PVC)?
**A:** A user's request for storage (size, access mode, storage class). Kubernetes binds it to a suitable PV.

**Code:**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 5Gi
```

## Q38: What is a StorageClass?
**A:** Defines storage "profiles" for dynamic provisioning (provisioner, parameters, reclaim policy). Enables on-demand PV creation.

## Q39: What are access modes?
**A:** `ReadWriteOnce` (RWO) one node read-write, `ReadOnlyMany` (ROX) many nodes read-only, `ReadWriteMany` (RWX) many nodes read-write, `ReadWriteOncePod` (RWOP) one pod.

## Q40: What is PV reclaim policy?
**A:** What happens after PVC deletion: `Retain` (keep data/manual reclaim), `Delete` (delete backing storage), `Recycle` (deprecated).

## Q41: What is a liveness probe?
**A:** Checks if a container is alive. On failure, kubelet restarts the container. Used to recover from deadlocks.

## Q42: What is a readiness probe?
**A:** Checks if a container can serve traffic. On failure, Pod is removed from Service endpoints but not restarted.

## Q43: What is a startup probe?
**A:** Checks if an app has started. Until it succeeds, liveness/readiness probes are disabled. Useful for slow-starting apps.

**Code:**
```yaml
livenessProbe:
  httpGet: {path: /healthz, port: 8080}
  initialDelaySeconds: 10
readinessProbe:
  httpGet: {path: /ready, port: 8080}
  periodSeconds: 5
```

## Q44: Difference between liveness and readiness probes?
**A:** Liveness failure restarts container. Readiness failure stops traffic to Pod but keeps it running.

## Q45: What are resource requests and limits?
**A:** Requests are guaranteed minimum resources used for scheduling. Limits are maximum allowed. CPU is throttled at limit; memory over limit triggers OOMKill.

**Code:**
```yaml
resources:
  requests: {cpu: "250m", memory: "256Mi"}
  limits: {cpu: "500m", memory: "512Mi"}
```

## Q46: What is QoS class?
**A:** Kubernetes assigns QoS based on requests/limits: `Guaranteed` (requests=limits for all containers), `Burstable` (some requests/limits), `BestEffort` (none). Affects eviction priority.

## Q47: What happens when a node runs out of memory?
**A:** Kubelet evicts Pods based on QoS and usage. BestEffort evicted first, then Burstable exceeding requests, then Guaranteed.

## Q48: What is a rolling update?
**A:** Deployment strategy that gradually replaces old Pods with new ones, maintaining availability. Controlled by `maxSurge` and `maxUnavailable`.

## Q49: What is maxSurge and maxUnavailable?
**A:** `maxSurge`: extra Pods allowed above desired count during update. `maxUnavailable`: Pods that can be unavailable during update.

## Q50: How do you rollback a Deployment?
**A:** Use rollout undo to revert to previous or specific revision.

**Code:**
```bash
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web --to-revision=2
```

## Q51: What is a blue-green deployment?
**A:** Run two environments (blue=current, green=new). Switch traffic after validation. Fast rollback by switching back.

## Q52: What is a canary deployment?
**A:** Release new version to a small traffic subset, monitor metrics, then gradually increase. Limits blast radius.

## Q53: What is HPA?
**A:** Horizontal Pod Autoscaler automatically scales Pod replicas based on metrics (CPU, memory, custom/external metrics).

**Code:**
```bash
kubectl autoscale deployment web --cpu-percent=70 --min=2 --max=10
```

## Q54: What is VPA?
**A:** Vertical Pod Autoscaler recommends or adjusts Pod CPU/memory requests/limits based on usage. Can conflict with HPA on same metric.

## Q55: What is Cluster Autoscaler?
**A:** Adds/removes worker nodes when Pods are unschedulable due to insufficient resources or nodes are underutilized.

## Q56: What is KEDA?
**A:** Kubernetes Event-Driven Autoscaling scales workloads based on external event sources (queue length, Kafka lag, Prometheus metrics), including scale to zero.

## Q57: What is a label?
**A:** Key-value metadata attached to objects for identification and selection.

**Code:**
```bash
kubectl get pods -l app=web,env=prod
```

## Q58: What is an annotation?
**A:** Key-value metadata for non-identifying information (build info, owners, tooling config). Not used for selection.

## Q59: What is a selector?
**A:** A query used to select objects by labels. Services, ReplicaSets, and Deployments use selectors to target Pods.

## Q60: What are taints and tolerations?
**A:** Taints on nodes repel Pods; tolerations on Pods allow scheduling onto tainted nodes. Used for dedicated nodes, special hardware, or eviction behavior.

**Code:**
```bash
kubectl taint nodes node1 gpu=true:NoSchedule
```

## Q61: What is node affinity?
**A:** Scheduling rules that attract Pods to nodes based on node labels. Supports required (hard) and preferred (soft) rules.

## Q62: What is pod affinity/anti-affinity?
**A:** Rules to co-locate or spread Pods relative to other Pods' labels/topology. Useful for latency or high availability.

## Q63: What is a PodDisruptionBudget (PDB)?
**A:** Limits voluntary disruptions (drain, upgrade) to ensure minimum available Pods.

**Code:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels: {app: web}
```

## Q64: What is RBAC?
**A:** Role-Based Access Control restricts Kubernetes API actions by roles/cluster roles and bindings to users/groups/service accounts.

## Q65: Difference between Role and ClusterRole?
**A:** Role is namespace-scoped. ClusterRole is cluster-scoped or reusable across namespaces for cluster resources/non-namespaced objects.

## Q66: What is a ServiceAccount?
**A:** An identity for processes running in Pods to access the Kubernetes API or external systems (via workload identity).

## Q67: What is a NetworkPolicy?
**A:** Controls Pod ingress/egress traffic at IP/port level. Requires a CNI that enforces policies (Calico, Cilium).

**Code:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web
spec:
  podSelector: {matchLabels: {app: api}}
  ingress:
  - from:
    - podSelector: {matchLabels: {app: web}}
```

## Q68: What is CNI?
**A:** Container Network Interface plugin provides Pod networking (IP assignment, routes, network policies). Examples: Calico, Cilium, Flannel.

## Q69: What is a sidecar container?
**A:** A helper container in the same Pod providing supporting functionality (proxy, log shipping, config reload). Kubernetes also supports native sidecar init containers.

## Q70: What is an init container?
**A:** Containers that run to completion before app containers start. Used for setup, waiting for dependencies, or permissions.

## Q71: What is a static Pod?
**A:** A Pod managed directly by kubelet from a manifest file on the node, not by the API server scheduler. Used for control plane components.

## Q72: What is kubeconfig?
**A:** A file containing clusters, users, contexts, and credentials used by kubectl to connect to clusters.

**Code:**
```bash
kubectl config get-contexts
kubectl config use-context dev-cluster
```

## Q73: What is kubectl apply vs create?
**A:** `create` creates new resources (fails if exists). `apply` declaratively creates or updates based on manifest (preferred for GitOps/automation).

## Q74: What is the difference between imperative and declarative management?
**A:** Imperative tells Kubernetes what to do now (`run`, `scale`). Declarative declares desired state in manifests (`apply -f`), and Kubernetes reconciles.

## Q75: How does Kubernetes DNS work?
**A:** CoreDNS provides cluster DNS. Services get DNS names like `svc.namespace.svc.cluster.local`. Pods can resolve Services by name.

## Q76: What is an EndpointSlice?
**A:** Scalable object storing network endpoints for a Service. Replaces older Endpoints for large clusters.

## Q77: What is pod eviction?
**A:** Kubelet evicts Pods when node resources are under pressure. API-initiated eviction (drain) respects PDBs.

## Q78: What is cordon and drain?
**A:** `cordon` marks node unschedulable. `drain` evicts Pods safely (respecting PDBs) and cordons node for maintenance.

**Code:**
```bash
kubectl cordon node1
kubectl drain node1 --ignore-daemonsets --delete-emptydir-data
```

## Q79: What is a Helm chart?
**A:** A package of templated Kubernetes manifests with values for configurable deployment. Helm manages releases, upgrades, and rollbacks.

## Q80: What is Kustomize?
**A:** A Kubernetes-native configuration customization tool using overlays/patches without templating. Built into `kubectl apply -k`.

## Q81: What is a Custom Resource Definition (CRD)?
**A:** Extends Kubernetes API with custom resource types. Controllers/operators act on CRDs to manage complex applications.

## Q82: What is an Operator?
**A:** A controller that encodes domain operational knowledge for an application (install, upgrade, backup, failover) using CRDs.

## Q83: What is admission controller?
**A:** API server plugins that intercept requests after authn/authz but before persistence. Mutating admission can modify objects; validating admission can reject them.

## Q84: What is Pod Security Admission?
**A:** Built-in admission controller enforcing Pod Security Standards (`privileged`, `baseline`, `restricted`) at namespace level.

## Q85: What is a LimitRange?
**A:** Namespace-level policy setting default/min/max resource requests and limits for Pods/containers.

## Q86: What is a ResourceQuota?
**A:** Namespace-level limit on aggregate resource consumption (CPU, memory, object counts).

**Code:**
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "20"
    requests.cpu: "10"
```

## Q87: How do you troubleshoot a Pod in CrashLoopBackOff?
**A:** Check events, logs (current/previous), describe pod, inspect exit code, command/args, probes, config, and resource limits.

**Code:**
```bash
kubectl describe pod mypod
kubectl logs mypod --previous
kubectl get events --sort-by=.lastTimestamp
```

## Q88: How do you troubleshoot Pending Pods?
**A:** Check scheduler events: insufficient CPU/memory, node selector/affinity mismatch, taints, PVC binding issues, quota limits.

## Q89: What is ImagePullBackOff?
**A:** Kubernetes cannot pull container image. Causes: wrong image/tag, private registry auth missing, network/DNS issue, rate limits.

## Q90: What is a multi-container Pod pattern?
**A:** Common patterns: sidecar (augment), ambassador (proxy outbound), adapter (normalize output), init (setup).

## Q91: What is container runtime?
**A:** Software that runs containers (containerd, CRI-O). Kubernetes communicates via CRI. Docker Engine support was removed in favor of CRI runtimes.

## Q92: What is the difference between Docker and Kubernetes?
**A:** Docker builds/runs containers. Kubernetes orchestrates many containers across many machines with scheduling, scaling, healing, and networking.

## Q93: What is a Service Mesh?
**A:** Infrastructure layer (Istio, Linkerd) for service-to-service communication providing mTLS, retries, traffic routing, observability via sidecar or ambient proxies.

## Q94: What is etcd backup and why important?
**A:** Backing up etcd snapshots protects cluster state. Without it, control plane state loss can require cluster rebuild.

**Code:**
```bash
ETCDCTL_API=3 etcdctl snapshot save snapshot.db
```

## Q95: What is a Kubernetes context?
**A:** A named combination of cluster, user, and namespace in kubeconfig for quick switching.

## Q96: How do you perform zero-downtime deployments?
**A:** Use rolling updates, readiness probes, proper termination grace period, preStop hooks, PDBs, and ensure app handles SIGTERM.

## Q97: What is terminationGracePeriodSeconds?
**A:** Time Kubernetes waits after SIGTERM before SIGKILL. Allows app to finish in-flight requests and shut down gracefully.

## Q98: What is a Pod priority and preemption?
**A:** PriorityClass assigns importance. Scheduler can preempt (evict) lower-priority Pods to place higher-priority pending Pods.

## Q99: What is GitOps in Kubernetes?
**A:** Managing cluster state via Git as source of truth. Tools like Argo CD/Flux reconcile cluster to Git manifests automatically.

## Q100: What are common Kubernetes security best practices?
**A:** Use RBAC least privilege, Pod Security Standards, non-root containers, read-only root FS, drop capabilities, NetworkPolicies, Secrets encryption, image scanning, signed images, audit logs, and regular patching.

**Code:**
```yaml
securityContext:
  runAsNonRoot: true
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```
