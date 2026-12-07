# Kubernetes Deep-Dive for Senior Engineers

Estimated reading time: ~2 hours. Audience: engineers who already run services in production and want a precise mental model of Kubernetes, its failure modes, and its operational trade-offs, not a "hello pod".

## Table of Contents

1. [Mental Model: Declarative State and Reconciliation](#1-mental-model-declarative-state-and-reconciliation)
2. [Cluster Architecture](#2-cluster-architecture)
3. [The API, Objects, and kubectl](#3-the-api-objects-and-kubectl)
4. [Pods in Depth](#4-pods-in-depth)
5. [Workload Controllers](#5-workload-controllers)
6. [Scheduling and Resource Management](#6-scheduling-and-resource-management)
7. [Autoscaling and Availability](#7-autoscaling-and-availability)
8. [Networking](#8-networking)
9. [Configuration and Secrets](#9-configuration-and-secrets)
10. [Storage](#10-storage)
11. [Security](#11-security)
12. [Observability and Debugging](#12-observability-and-debugging)
13. [Packaging and Delivery: Helm, Kustomize, GitOps](#13-packaging-and-delivery-helm-kustomize-gitops)
14. [Extending Kubernetes: CRDs and Operators](#14-extending-kubernetes-crds-and-operators)
15. [Cluster Operations](#15-cluster-operations)
16. [Multi-Tenancy and Cost](#16-multi-tenancy-and-cost)
17. [Production Readiness Checklist](#17-production-readiness-checklist)
18. [Common Pitfalls and Troubleshooting](#18-common-pitfalls-and-troubleshooting)
19. [Cheat Sheet](#19-cheat-sheet)

Conventions:

- Examples target Kubernetes 1.30+ (API groups and fields shown are stable unless marked otherwise). Check your cluster's version with `kubectl version` and the deprecation guide before copying manifests.
- Image names, registries, hostnames, and secrets are placeholders. Replace image tags with versions you have vetted, ideally pinned by digest.
- Commands prefixed with `$` run in your shell. Output follows without a prefix.
- "Controller" means a control loop, not necessarily one binary.

---

## 1. Mental Model: Declarative State and Reconciliation

### 1.1 What Kubernetes is

Kubernetes is a **distributed system for running a desired state** across a pool of machines. You do not tell it "start this container on node 3". You declare "I want 5 replicas of this pod template, with these resources, reachable at this name", and a set of independent control loops continuously drive the actual state toward that declaration.

Three ideas explain most of its behavior:

1. **Declarative API**: you submit objects (JSON/YAML) describing intent. The API server stores them. Nothing runs yet.
2. **Reconciliation loops (controllers)**: each controller watches some objects, compares `spec` (desired) with `status` (observed), and takes the smallest action to converge. They are level-triggered, not edge-triggered. They act on the current state, not on the history of events, so a missed event does not matter as long as the next resync sees the difference.
3. **A single source of truth**: all state lives in the API server (backed by etcd). Components never talk to each other directly. They read and write objects through the API.

Consequences you will meet in production:

- **Eventual consistency**: after `kubectl apply`, nothing is "done". Rollouts, endpoints, and DNS converge over seconds.
- **Self-healing is a side effect of reconciliation**: delete a pod owned by a Deployment and a new one appears because the ReplicaSet controller sees `replicas: 3` but only 2 pods.
- **Everything is replaceable**: pods and nodes are cattle. Identity comes from labels and names of Services, not IPs or hostnames.
- **Controllers fight**: two controllers (or a human and a controller) managing the same field produce flapping. Know who owns what field (server-side apply tracks field ownership).

### 1.2 The reconciliation loop in pseudo-code

```text
loop forever:
    desired = read spec from API
    actual  = read status / observe the world
    if desired != actual:
        take one step toward desired      # create, delete, update
        write status back to API
    (re-queue with backoff on error)
```

Real controllers use informers (a local cache fed by a **watch** stream) and work queues with rate limiting, so they do not hammer the API server.

### 1.3 Spec, status, metadata

Every object has the same skeleton:

```yaml
apiVersion: apps/v1          # API group/version
kind: Deployment             # type
metadata:
  name: api
  namespace: shop
  labels: { app: api }       # identifying, selectable key/values
  annotations: {}            # non-identifying metadata (tools, hints)
  ownerReferences: []        # garbage collection links (set by controllers)
  finalizers: []             # block deletion until cleanup is done
spec: {}                     # desired state (you write this)
status: {}                   # observed state (controllers write this)
```

- **`resourceVersion`** is an opaque version used for optimistic concurrency (a write with a stale version fails with 409 Conflict) and for watches.
- **`generation` vs `status.observedGeneration`**: `generation` increments when `spec` changes; a controller sets `observedGeneration` after processing it. If they differ, the controller has not yet seen your change. This is how `kubectl rollout status` knows when to trust status.
- **Finalizers**: when you delete an object with finalizers, it gets a `deletionTimestamp` but stays until each finalizer is removed by its owner. A stuck finalizer is the classic cause of namespaces stuck in `Terminating`.

### 1.4 Kubernetes is not a PaaS

It gives you primitives (scheduling, networking, storage abstractions, an extensible API). It does not give you CI/CD, logging, metrics, a service mesh, secret management, or a developer experience. Those come from the ecosystem, and assembling them is the real work. Decide early which platform concerns you build and which you buy (managed Kubernetes, managed observability, an internal developer platform).

---

## 2. Cluster Architecture

### 2.1 Overview

```text
                        +-------------------- Control Plane ---------------------+
 kubectl / CI / UIs --> | kube-apiserver  <-->  etcd (state)                      |
                        |      ^   ^   ^                                          |
                        |      |   |   +-- kube-scheduler (assigns pods to nodes) |
                        |      |   +------ kube-controller-manager (core loops)   |
                        |      +---------- cloud-controller-manager (LB, nodes)   |
                        +--------|------------------------------------------------+
                                 | watch / status updates
          +----------------------+-----------------------+
          |                      |                       |
   +------v------+        +------v------+         +------v------+
   | Node        |        | Node        |         | Node        |
   | kubelet     |        | kubelet     |         | kubelet     |
   | kube-proxy* |        | kube-proxy* |         | kube-proxy* |
   | CRI runtime |        | CRI runtime |         | CRI runtime |
   | CNI plugin  |        | CNI plugin  |         | CNI plugin  |
   | [pods]      |        | [pods]      |         | [pods]      |
   +-------------+        +-------------+         +-------------+
   * some CNIs (Cilium) replace kube-proxy
```

### 2.2 Control plane components

**kube-apiserver**: the only component that talks to etcd, and the front door for everything. It handles:

- Authentication (client certs, OIDC, service account tokens, webhook), authorization (RBAC, Node, webhook), and admission (mutating then validating webhooks, built-in admission plugins, ValidatingAdmissionPolicy).
- Validation, defaulting, and versioned conversion of objects.
- Persistence to etcd and **watch** streams for clients.
- It is stateless and horizontally scalable behind a load balancer. API Priority and Fairness (APF) protects it from noisy clients by queuing and shedding requests per flow.

**etcd**: a consistent, distributed key-value store (Raft consensus). Holds all cluster state.

- Needs a quorum: 3 members tolerate 1 failure, 5 tolerate 2. Even numbers add no fault tolerance.
- Latency-sensitive: needs fast disks (SSD/NVMe) and low network latency between members. Slow `fsync` is the number one cause of control plane instability.
- Default size limit 2 GB (`--quota-backend-bytes`), commonly raised to 8 GB. Exceeding it makes etcd read-only (alarm `NOSPACE`). Compaction and defragmentation keep it healthy.
- Back it up (`etcdctl snapshot save`). Managed Kubernetes services handle this for you.

**kube-scheduler**: watches for pods with no `spec.nodeName`, then picks a node in two phases: **filter** (drop nodes that cannot run the pod: insufficient resources, taints, affinity, volume topology) and **score** (rank the remaining nodes). It writes the choice by creating a `Binding`. It does not start anything.

**kube-controller-manager**: a bundle of core controllers in one process: Deployment, ReplicaSet, StatefulSet, DaemonSet, Job, CronJob, Node (health and eviction), EndpointSlice, ServiceAccount, Namespace, PersistentVolume binding, garbage collector, HPA, and more. Uses leader election, so only one replica is active.

**cloud-controller-manager**: the cloud-specific loops: node lifecycle (delete Node objects of terminated VMs), routes, and Service `type: LoadBalancer` provisioning.

### 2.3 Node components

- **kubelet**: the node agent. Watches pods bound to its node, asks the container runtime (via CRI) to create sandboxes and containers, mounts volumes, runs probes, reports status and node conditions (`Ready`, `MemoryPressure`, `DiskPressure`, `PIDPressure`), and enforces eviction under resource pressure. It also runs **static pods** from manifest files on disk, which is how kubeadm runs the control plane itself.
- **Container runtime**: containerd or CRI-O, via the Container Runtime Interface. Docker Engine is not used directly since dockershim was removed in 1.24, but OCI images built with Docker run unchanged.
- **kube-proxy**: programs Service virtual IPs on each node using iptables (default for many), IPVS, or nftables. Cilium and some other CNIs can replace it with eBPF.
- **CNI plugin**: sets up pod networking (IP assignment, routes, optional policy enforcement).
- **CSI node plugin**: attaches and mounts storage for pods.

### 2.4 What happens on `kubectl apply -f deployment.yaml`

1. kubectl sends the object to the API server (HTTPS, authenticated).
2. API server: authN -> authZ (RBAC) -> mutating admission (defaults, sidecar injection) -> schema validation -> validating admission (policies) -> persists to etcd.
3. The **Deployment controller** sees a new Deployment, and creates a **ReplicaSet**.
4. The **ReplicaSet controller** sees `replicas: 3` with 0 pods, and creates 3 **Pod** objects (no node assigned).
5. The **scheduler** sees unscheduled pods, filters and scores nodes, and binds each pod to a node.
6. The **kubelet** on each chosen node sees a pod bound to it, pulls images, sets up network (CNI) and volumes (CSI), and starts containers via the runtime. It reports `status` back.
7. The **EndpointSlice controller** adds ready pod IPs to the Service's endpoints. **kube-proxy**/CNI updates node rules. Traffic flows.

Each step is a separate controller reacting to a watch event. When something is stuck, ask "which step has not happened?", and look at `kubectl describe` events for that object. A pod stuck `Pending` with no node is a scheduler problem; with a node but `ContainerCreating`, it is kubelet/CNI/CSI/image-pull.

### 2.5 High availability and topologies

- **Control plane**: 3 (or 5) control plane nodes, with a load-balanced API endpoint. etcd either stacked on the control plane nodes (simpler) or external (isolates failure domains).
- **Zones**: spread control plane and workers across at least 3 availability zones. etcd latency across zones is usually acceptable within one region, but not across regions.
- **Managed services (EKS, GKE, AKS)**: the provider runs the control plane (and etcd), you own workers, networking choices, add-ons, and upgrades of node pools. Strongly preferred unless you have a specific reason to self-host (on-prem, air-gapped, strict control).
- **Many small clusters vs one big one**: blast radius, upgrade risk, and tenant isolation argue for multiple clusters (per environment, per region, sometimes per team). Operational overhead argues for fewer. A common middle path: separate clusters for prod and non-prod, per region, with namespaces for team separation.
- **Cluster limits** (upstream tested): 5,000 nodes, 150,000 pods, 110 pods per node (default `maxPods`). Practical limits are lower and depend on API server sizing, etcd, and controller churn.

### 2.6 Local and dev clusters

- **kind** (Kubernetes in Docker): fast, multi-node, CI friendly.
- **minikube**, **k3d/k3s**, **Docker Desktop**, **Rancher Desktop**: single-node convenience.
- **Tilt**, **Skaffold**, **Telepresence**: inner-loop tooling (live update, port-forward, remote debugging).

```bash
$ cat <<'EOF' | kind create cluster --name dev --config -
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
$ kubectl cluster-info --context kind-dev
```

---

## 3. The API, Objects, and kubectl

### 3.1 API structure

- Resources are grouped: core (`v1`: Pod, Service, ConfigMap, Secret, Namespace, Node, PersistentVolume(Claim)), `apps/v1` (Deployment, StatefulSet, DaemonSet, ReplicaSet), `batch/v1` (Job, CronJob), `networking.k8s.io/v1` (Ingress, NetworkPolicy), `rbac.authorization.k8s.io/v1`, `autoscaling/v2`, `policy/v1` (PodDisruptionBudget), `storage.k8s.io/v1`, `gateway.networking.k8s.io` (Gateway API, installed as CRDs), and many more via CRDs.
- Versions mature `v1alpha1` -> `v1beta1` -> `v1`. Alpha is off by default and may vanish; since 1.24 new beta **APIs** are off by default (beta *feature gates* for existing APIs are still on by default), and beta APIs can be removed after deprecation; GA is stable. **Watch deprecations on upgrade**: removed APIs (for example `extensions/v1beta1` Ingress, `policy/v1beta1` PodSecurityPolicy) make old manifests fail. Scan with `kubent`, `pluto`, or `kubectl convert`.
- Discover what exists:

```bash
$ kubectl api-resources --namespaced=true
$ kubectl api-versions
$ kubectl explain deployment.spec.strategy --recursive   # in-cluster schema docs
$ kubectl explain pod.spec.containers.securityContext
```

`kubectl explain` is the fastest way to confirm a field name, type, and semantics for your cluster version.

### 3.2 Namespaces

Namespaces partition names, RBAC, quotas, and policies. They are **not** network or security isolation by themselves.

- Cluster-scoped objects (Node, PersistentVolume, StorageClass, Namespace, CRDs, ClusterRole) are not namespaced.
- Default namespaces: `default`, `kube-system` (cluster components), `kube-public`, `kube-node-lease`.
- Cross-namespace service DNS: `<svc>.<namespace>.svc.cluster.local`.
- Deleting a namespace deletes everything in it. Protect production with RBAC and policy, not hope.

### 3.3 Labels, selectors, annotations

Labels are the glue. Services select pods by labels. Deployments select ReplicaSets by labels. NetworkPolicies, affinity rules, and monitoring selectors all use them.

```yaml
metadata:
  labels:
    app.kubernetes.io/name: api
    app.kubernetes.io/instance: api-prod
    app.kubernetes.io/version: "1.4.2"
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: shop
    app.kubernetes.io/managed-by: helm
    team: payments
```

Selector types:

- Equality: `app=api,tier=backend`
- Set-based: `env in (prod,staging),tier notin (cache)`, `partition`, `!deprecated`

```bash
$ kubectl get pods -l 'app=api,env in (prod,staging)' -o wide
$ kubectl get pods --show-labels
```

Rules of thumb:

- A Deployment's `spec.selector` is **immutable**. Choose stable labels (`app.kubernetes.io/name`), and never include the version in the selector.
- Two Deployments whose selectors overlap will fight over pods. Keep selectors distinct.
- Annotations carry non-selectable data: `kubectl.kubernetes.io/last-applied-configuration`, ingress controller settings, Prometheus scrape hints, change-cause, links to runbooks.

### 3.4 kubectl essentials

```bash
# Context and namespace
$ kubectl config get-contexts
$ kubectl config use-context prod-eu
$ kubectl config set-context --current --namespace=shop

# Read
$ kubectl get pods,svc,deploy -n shop -o wide
$ kubectl get pod api-7c9f -o yaml
$ kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP
$ kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
$ kubectl get events --sort-by=.lastTimestamp -n shop
$ kubectl describe pod api-7c9f
$ kubectl top pods --containers      # needs metrics-server

# Write
$ kubectl apply -f manifests/                   # client-side apply
$ kubectl apply --server-side -f manifests/     # server-side apply (field ownership)
$ kubectl diff -f manifests/                    # preview changes; use in CI
$ kubectl apply --dry-run=server -f x.yaml      # validate against the live API and admission
$ kubectl delete -f manifests/
$ kubectl patch deploy api -p '{"spec":{"replicas":5}}'
$ kubectl scale deploy/api --replicas=5
$ kubectl set image deploy/api api=registry.example.com/team/api:1.4.3
$ kubectl edit deploy api                        # last resort in prod; not tracked in Git

# Rollouts
$ kubectl rollout status deploy/api
$ kubectl rollout history deploy/api
$ kubectl rollout undo deploy/api [--to-revision=3]
$ kubectl rollout restart deploy/api             # rolling restart (changes pod template annotation)

# Interact
$ kubectl logs -f deploy/api --all-containers --since=10m
$ kubectl logs api-7c9f --previous               # logs of the last crashed container
$ kubectl exec -it api-7c9f -c api -- sh
$ kubectl port-forward svc/api 8080:80
$ kubectl cp shop/api-7c9f:/app/log.txt ./log.txt
$ kubectl debug -it api-7c9f --image=nicolaka/netshoot --target=api
$ kubectl auth can-i create deployments -n shop --as=system:serviceaccount:shop:ci
```

### 3.5 Server-side apply and field ownership

Client-side `apply` stores the last-applied manifest in an annotation and computes a three-way merge in the client. **Server-side apply (SSA)** moves merging to the API server, which tracks *which manager owns which field* (`metadata.managedFields`). Benefits:

- Multiple actors (Helm, an HPA, a GitOps controller, a human) can manage different fields of the same object without clobbering each other.
- Conflicts are explicit: applying a field owned by another manager fails unless you pass `--force-conflicts`.
- Declarative removal: fields you stop sending are removed only if you owned them.

The classic example: if your manifest sets `spec.replicas: 3` while an HPA also manages replicas, every apply resets the replica count. Omit `replicas` from the Deployment when an HPA is in charge.

### 3.6 A first complete example

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
---
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: shop
  labels: { app.kubernetes.io/name: api }
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels: { app.kubernetes.io/name: api }
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 }
  template:
    metadata:
      labels: { app.kubernetes.io/name: api }
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: api
          image: registry.example.com/team/api:1.4.2
          ports:
            - { name: http, containerPort: 8080 }
          env:
            - name: LOG_LEVEL
              value: info
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits:   { memory: 512Mi }
          readinessProbe:
            httpGet: { path: /readyz, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /livez, port: http }
            periodSeconds: 10
            failureThreshold: 3
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: [ALL] }
---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: shop
spec:
  selector: { app.kubernetes.io/name: api }
  ports:
    - { name: http, port: 80, targetPort: http }
```

```bash
$ kubectl apply -f namespace.yaml -f deployment.yaml -f service.yaml
$ kubectl -n shop rollout status deploy/api
$ kubectl -n shop port-forward svc/api 8080:80 &
$ curl -s localhost:8080/readyz
```

---

## 4. Pods in Depth

### 4.1 What a pod is

A pod is the smallest deployable unit: one or more containers that **share a network namespace** (one IP, one port space, reach each other over `localhost`), can share volumes, and are **scheduled together onto one node**. Under the hood, a "pause" (sandbox) container holds the namespaces, and the others join them. Pods are ephemeral: a pod is never "restarted" as a whole. A new pod with a new name and IP replaces it. Only containers inside a pod restart in place.

Use multiple containers in one pod only when they are tightly coupled (share lifecycle and local resources): sidecars (log shippers, proxies), adapters, and init helpers. Do **not** put a web app and its database in one pod, since they scale and fail independently.

### 4.2 Pod lifecycle

Phases (coarse): `Pending` -> `Running` -> `Succeeded` / `Failed` (or `Unknown`). Finer detail is in `status.conditions` (`PodScheduled`, `Initialized`, `ContainersReady`, `Ready`) and container states (`Waiting` with a reason such as `ContainerCreating`, `ImagePullBackOff`, `CrashLoopBackOff`; `Running`; `Terminated` with an exit code and reason such as `OOMKilled`, `Error`, `Completed`).

Startup sequence:

1. Scheduled to a node.
2. Volumes attach and mount, the sandbox and network are created (CNI), and image pull secrets resolve.
3. **Init containers** run one at a time, in order, each to completion. Any failure restarts the pod's init sequence (per `restartPolicy`).
4. App containers start (in parallel unless using native sidecars, see 4.5). `postStart` hooks run.
5. **Startup probe** (if defined) gates the other probes. Then liveness and readiness probes begin.
6. When all containers are ready, the pod becomes `Ready`, and is added to Service endpoints.

Termination sequence (the part that causes dropped requests):

1. Pod is marked `Terminating` (deletionTimestamp set). In parallel: the pod is removed from EndpointSlices, **and** the kubelet runs `preStop` hooks and sends `SIGTERM`.
2. The app gets `terminationGracePeriodSeconds` (default 30 s) to exit.
3. After the grace period, `SIGKILL`.

The race: endpoint removal propagates asynchronously to kube-proxy, ingress controllers, and service meshes, so for a short window traffic still arrives at a pod that has already received SIGTERM. The standard mitigation is a short `preStop` sleep so the app keeps serving while the removal propagates:

```yaml
lifecycle:
  preStop:
    sleep: { seconds: 10 }     # native sleep action (1.30+); older: exec ["sleep","10"] (needs a sleep binary)
terminationGracePeriodSeconds: 45   # must exceed preStop + app drain time
```

The application should, on SIGTERM, fail readiness, stop accepting new connections, finish in-flight work, and exit with 0.

### 4.3 Probes

Three distinct probes, three distinct purposes:

- **Startup probe**: "has the app finished starting?" Disables the other two until it succeeds. Use for slow-starting apps (JVM, large caches) instead of a huge `initialDelaySeconds`.
- **Readiness probe**: "should this pod receive traffic right now?" Failure removes the pod from Service endpoints but does **not** restart it. Use for dependency readiness, warm-up, and temporary overload or drain.
- **Liveness probe**: "is this process stuck beyond recovery?" Failure makes the kubelet **restart the container**. Use sparingly, and only for deadlocks the app cannot fix itself.

Mechanisms: `httpGet`, `tcpSocket`, `exec`, `grpc`.

```yaml
startupProbe:
  httpGet: { path: /startupz, port: http }
  periodSeconds: 5
  failureThreshold: 60          # up to 5 minutes to start
readinessProbe:
  httpGet: { path: /readyz, port: http }
  periodSeconds: 5
  timeoutSeconds: 2
  successThreshold: 1
  failureThreshold: 3
livenessProbe:
  httpGet: { path: /livez, port: http }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

Hard-won rules:

- **Liveness must not check dependencies.** If the database blips and every pod's liveness probe fails, Kubernetes restarts the whole fleet, turning a dependency blip into an outage (a restart storm). Liveness checks only "my process is healthy". Readiness may reflect dependencies (but beware cascading unreadiness: all pods unready means zero endpoints, which can be worse than serving errors).
- Do not use the same endpoint and thresholds for liveness and readiness.
- Keep probe handlers cheap and independent of the request-serving thread pool, or they time out under load and trigger restarts exactly when you can least afford it.
- `exec` probes spawn a process each period, which is expensive at scale.
- Probe timeouts that are too tight combine with CPU throttling to cause false failures.

### 4.4 Restart policy and CrashLoopBackOff

`restartPolicy`: `Always` (default; Deployments require it), `OnFailure`, `Never` (Jobs use the latter two). Restarts back off exponentially (10 s, 20 s, 40 s, ... capped at 5 minutes), which is the `CrashLoopBackOff` state. The backoff resets after the container runs successfully for 10 minutes.

Debug a crash loop:

```bash
$ kubectl describe pod api-7c9f          # events, last state, exit code, reason
$ kubectl logs api-7c9f --previous       # the crashed instance's output
$ kubectl get pod api-7c9f -o jsonpath='{.status.containerStatuses[0].lastState}'
```

Common exit reasons: `OOMKilled` (137, memory limit), exit 1 (app error, bad config), 126/127 (bad command), 139 (segfault), `Error` during init (a failing init container), liveness probe killing a slow starter.

### 4.5 Init containers and sidecars

**Init containers** run before app containers: wait for a dependency, run migrations (with care), fetch config, set file permissions.

```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ["sh", "-c", "until nc -z db.shop.svc 5432; do echo waiting; sleep 2; done"]
```

**Native sidecars** (GA in 1.33, beta and on by default since 1.29): an init container with `restartPolicy: Always` starts before the app containers, keeps running alongside them, is shut down *after* them, and does not block Job completion. This fixes classic sidecar problems: a proxy that is not ready when the app starts, a sidecar that dies before the app finishes draining, and Jobs that never complete because the sidecar keeps running.

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: registry.example.com/platform/shipper:2.1
      restartPolicy: Always          # makes it a sidecar
      volumeMounts: [{ name: logs, mountPath: /var/log/app }]
  containers:
    - name: app
      image: registry.example.com/team/app:1.0
      volumeMounts: [{ name: logs, mountPath: /var/log/app }]
  volumes:
    - { name: logs, emptyDir: {} }
```

### 4.6 Ephemeral containers

For debugging pods that lack tools (distroless images), add a temporary container to a running pod without restarting it:

```bash
$ kubectl debug -it pod/api-7c9f --image=busybox:1.36 --target=api --share-processes
$ kubectl debug node/worker-1 -it --image=ubuntu    # a privileged pod on a node with the host FS at /host
$ kubectl debug api-7c9f --copy-to=api-debug --container=api --image=registry.example.com/team/api:debug
```

Ephemeral containers cannot be removed or restarted and have no probes or resources; they exist until the pod is deleted.

### 4.7 Resources, QoS, and eviction

Per-container `requests` and `limits` for `cpu`, `memory`, `ephemeral-storage`, and extended resources (`nvidia.com/gpu`).

- **Requests**: used by the scheduler (sum of requests must fit within node allocatable) and as CPU weight under contention.
- **Limits**: enforced at runtime. A CPU limit is a CFS quota (throttling). A memory limit triggers the OOM killer for that container.
- CPU units: `1` = one core, `250m` = 0.25 core. Memory: `Mi`, `Gi` (binary) or `M`, `G` (decimal). Beware `m` vs `M` typos: `512m` for memory means 0.512 bytes.

**QoS classes** (derived, not set):

- `Guaranteed`: every container has requests == limits for both CPU and memory.
- `Burstable`: at least one request or limit set, not Guaranteed.
- `BestEffort`: nothing set.

Under node memory pressure the kubelet evicts BestEffort first, then Burstable pods exceeding their requests, and Guaranteed last. The kernel OOM killer also weighs `oom_score_adj` by QoS.

Practical guidance:

- **Always set memory requests, and set memory limits equal to requests** for predictable behaviour (memory is incompressible. Overcommit leads to OOM kills).
- **Set CPU requests; CPU limits are debatable.** Limits cause throttling that creates tail latency even when the node is idle. Many latency-sensitive teams set CPU requests only (and rely on the fair share), while keeping limits for batch or untrusted workloads. If you set limits, match runtime parallelism (`GOMAXPROCS`, JVM `ActiveProcessorCount`) and watch `container_cpu_cfs_throttled_periods_total`.
- Set `ephemeral-storage` requests and limits for apps that write logs or temp data, since exceeding a limit evicts the pod.
- Use `LimitRange` for namespace defaults and `ResourceQuota` to cap totals (Section 16).
- Right-size using real data (VPA recommendations in `Off` mode, Prometheus histograms), not guesses.

```yaml
resources:
  requests: { cpu: 500m, memory: 512Mi, ephemeral-storage: 1Gi }
  limits:   { memory: 512Mi, ephemeral-storage: 2Gi }
```

In-place pod resize (beta in 1.33) lets you change a running container's CPU and memory without restart for supported runtimes. Until it is widespread in your fleet, resource changes mean a rollout.

### 4.8 Pod networking and DNS basics

- Each pod gets one IP (dual-stack optionally). Pods communicate pod-to-pod without NAT across the whole cluster. This is the core Kubernetes network model, implemented by the CNI plugin.
- `dnsPolicy: ClusterFirst` (default) points the pod at CoreDNS. `ndots:5` in `resolv.conf` means any name with fewer than 5 dots is tried against search domains first, generating several failed lookups for external names like `api.example.com`. Use FQDNs with a trailing dot (`api.example.com.`), lower `ndots` via `dnsConfig`, or enable node-local DNS cache for chatty workloads.
- `hostNetwork: true` shares the node's network namespace (needed for some agents and CNIs; avoid for apps).
- `hostPort` is similarly discouraged. Use Services or Ingress.

### 4.9 Downward API and service account

Expose pod metadata to the app without calling the API:

```yaml
env:
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
  - name: POD_IP
    valueFrom: { fieldRef: { fieldPath: status.podIP } }
  - name: MEMORY_LIMIT
    valueFrom: { resourceFieldRef: { containerName: app, resource: limits.memory } }
```

Each pod runs as a ServiceAccount (default: `default` in its namespace). A short-lived, audience-bound token is projected into `/var/run/secrets/kubernetes.io/serviceaccount/`. Set `automountServiceAccountToken: false` for pods that do not call the Kubernetes API.

---

## 5. Workload Controllers

You rarely create bare Pods. Controllers create and manage them.

### 5.1 ReplicaSet

Maintains N identical pods matching a selector. You almost never create one directly; Deployments manage ReplicaSets for you.

### 5.2 Deployment

For stateless workloads. Provides declarative rolling updates, rollback, scaling, and pause/resume. Each change to the pod template (image, env, resources, labels, annotations) creates a new ReplicaSet; the controller shifts replicas from the old to the new.

```yaml
spec:
  replicas: 6
  minReadySeconds: 10          # a new pod must be Ready this long to count as available
  progressDeadlineSeconds: 600 # report failure if no progress in 10 min
  revisionHistoryLimit: 5      # old ReplicaSets kept for rollback
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2              # extra pods above replicas during rollout (number or %)
      maxUnavailable: 0        # never drop below desired capacity
```

How to think about the knobs:

- `maxUnavailable: 0, maxSurge: 25%`: capacity never dips, but you need headroom on the cluster for surge pods.
- `maxUnavailable: 25%, maxSurge: 0`: no extra capacity needed, but reduced capacity during rollout.
- `Recreate` strategy: kills all old pods first (downtime). Use when two versions cannot coexist (for example exclusive schema or single-writer access).
- A rollout only progresses as new pods become **Ready**, so readiness probes and `minReadySeconds` are your rollout safety net. A rollout with a broken image stalls at the first new pod instead of taking everything down. That is the main reason correct readiness probes matter.
- `kubectl rollout status` returns non-zero when `progressDeadlineSeconds` is exceeded, so use it as a CI gate. It does **not** roll back automatically, so you must run `rollout undo` (or use progressive delivery tooling).

Changing the pod template triggers a rollout, so a ConfigMap change does not (Section 9.4).

### 5.3 StatefulSet

For workloads needing stable identity and storage: databases, queues, clustered systems (Kafka, ZooKeeper, etcd, Elasticsearch).

Guarantees:

- **Stable names**: `db-0`, `db-1`, `db-2`.
- **Stable network identity** via a **headless Service** (`clusterIP: None`): each pod gets a DNS name `db-0.db.shop.svc.cluster.local`.
- **Stable storage**: `volumeClaimTemplates` create one PVC per pod (`data-db-0`), which stays bound to that ordinal across rescheduling.
- **Ordered operations**: create/scale up in order `0..N-1`, scale down and update in reverse (configurable via `podManagementPolicy: Parallel`).

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: db, namespace: shop }
spec:
  serviceName: db                  # the headless service
  replicas: 3
  podManagementPolicy: OrderedReady
  updateStrategy:
    type: RollingUpdate
    rollingUpdate: { partition: 0 }   # canary: set to N-1 to update only the highest ordinal
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  selector:
    matchLabels: { app.kubernetes.io/name: db }
  template:
    metadata:
      labels: { app.kubernetes.io/name: db }
    spec:
      terminationGracePeriodSeconds: 120
      containers:
        - name: db
          image: postgres:16.4
          ports: [{ name: pg, containerPort: 5432 }]
          env:
            - name: PGDATA                  # subdirectory: the volume root contains lost+found
              value: /var/lib/postgresql/data/pgdata
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: db-credentials, key: password } }
          volumeMounts: [{ name: data, mountPath: /var/lib/postgresql/data }]
          resources:
            requests: { cpu: "1", memory: 2Gi }
            limits:   { memory: 2Gi }
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: [ReadWriteOnce]
        storageClassName: fast-ssd
        resources: { requests: { storage: 100Gi } }
---
apiVersion: v1
kind: Service
metadata: { name: db, namespace: shop }
spec:
  clusterIP: None
  selector: { app.kubernetes.io/name: db }
  ports: [{ name: pg, port: 5432 }]
```

Notes on this example: the `shop` namespace from Section 3.6 enforces Pod Security `restricted`, so the stock Postgres image would also need a `securityContext` (non-root UID, `fsGroup`, dropped capabilities, seccomp) to be admitted; add it, or use an operator that does. `db-credentials` is the Secret from Section 9.3.

Cautions:

- StatefulSet gives *identity and storage plumbing*, not *data replication or failover*. That is the application's (or an operator's) job. For production databases, prefer a managed service or a mature operator (CloudNativePG, Strimzi, Percona, Vitess) over hand-rolled StatefulSets.
- Deleting a StatefulSet does not delete PVCs by default (use the retention policy deliberately).
- A pod on a failed node is **not** rescheduled automatically until the node is confirmed gone, to avoid two pods with the same identity writing the same disk (at-most-one semantics). Node shutdown handling and the out-of-service taint help (`node.kubernetes.io/out-of-service`).
- RWO volumes are zonal. A pod can only reschedule within the volume's zone (use `volumeBindingMode: WaitForFirstConsumer` so the volume is provisioned where the pod lands).

### 5.4 DaemonSet

Runs one pod per node (or per matching node): log collectors, node exporters, CNI/CSI agents, security agents.

```yaml
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate: { maxUnavailable: 10% }
  template:
    spec:
      tolerations:
        - operator: Exists          # run on tainted nodes too (control plane, GPU)
      priorityClassName: system-node-critical
      hostPID: false
      containers:
        - name: agent
          image: registry.example.com/platform/agent:3.2
          resources:
            requests: { cpu: 50m, memory: 64Mi }
```

DaemonSet pods consume resources on **every** node, so a 100 MB agent on 1,000 nodes costs 100 GB of memory. Set requests carefully, and count them in capacity planning.

### 5.5 Job and CronJob

**Job**: runs pods to completion.

```yaml
apiVersion: batch/v1
kind: Job
metadata: { name: migrate }
spec:
  backoffLimit: 3                   # retries before marking failed
  activeDeadlineSeconds: 900        # overall timeout
  ttlSecondsAfterFinished: 3600     # auto-cleanup
  completions: 1
  parallelism: 1
  template:
    spec:
      restartPolicy: Never          # or OnFailure
      containers:
        - name: migrate
          image: registry.example.com/team/api:1.4.2
          command: ["/server", "migrate", "up"]
```

- Patterns: single run, fixed completion count with parallelism, work-queue (`completions` unset), and **indexed Jobs** (`completionMode: Indexed`, each pod gets `JOB_COMPLETION_INDEX`) for sharded batch work.
- `podFailurePolicy` lets you fail fast on non-retriable exit codes and ignore disruptions (preemption, node drain) in the backoff count.
- Jobs are at-least-once. Make tasks idempotent.

**CronJob**: creates Jobs on a schedule.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: nightly-report }
spec:
  schedule: "0 2 * * *"
  timeZone: "Etc/UTC"                # stable since 1.27; otherwise controller-manager's TZ
  concurrencyPolicy: Forbid          # Allow | Forbid | Replace
  startingDeadlineSeconds: 300       # skip if missed by more than this
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: registry.example.com/team/report:2.0
```

- Missed schedules: if more than 100 runs are missed, the CronJob stops scheduling. `startingDeadlineSeconds` bounds the counting window.
- Always set `concurrencyPolicy: Forbid` unless overlapping runs are safe, and a `ttlSecondsAfterFinished` to avoid accumulating thousands of pods.

### 5.6 Choosing a controller

- Stateless service, interchangeable replicas: **Deployment**.
- Needs stable identity or per-replica storage: **StatefulSet** (or a database operator).
- One per node: **DaemonSet**.
- Run to completion: **Job**; on a schedule: **CronJob**.
- Singleton with leader election: a Deployment with replicas > 1 plus lease-based leader election (`coordination.k8s.io/Lease`) beats `replicas: 1`, which gives you downtime on every rollout and node failure.

---

## 6. Scheduling and Resource Management

### 6.1 How the scheduler decides

For each unscheduled pod, the scheduler runs a framework of plugins:

1. **Filter** (hard constraints): enough allocatable CPU/memory/ephemeral storage/extended resources (sum of requests), node selectors and affinity, taints and tolerations, volume zone and attachment limits, host ports, topology spread constraints marked `DoNotSchedule`.
2. **Score** (soft preferences): spreading, image locality, preferred affinity, balanced resource allocation, topology spread with `ScheduleAnyway`.
3. **Bind**: write `spec.nodeName`.

If nothing passes the filters, the pod stays `Pending`, and `kubectl describe pod` shows events like `0/12 nodes are available: 3 node(s) had untolerated taint {...}, 9 Insufficient memory.` Read that message. It tells you exactly which filter eliminated how many nodes.

Node **allocatable** = capacity minus `kube-reserved`, `system-reserved`, and eviction thresholds. The scheduler uses allocatable, so an 8 GiB node does not offer 8 GiB. Scheduling is based on **requests**, not actual usage: a node can look idle while being "full" for scheduling, and the reverse can happen when pods have no requests.

### 6.2 Node selection tools

**nodeSelector**: simplest, exact label match.

```yaml
nodeSelector:
  node.kubernetes.io/instance-type: m6i.2xlarge
  disktype: ssd
```

**Node affinity**: expressive version of nodeSelector.

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:    # hard
      nodeSelectorTerms:
        - matchExpressions:
            - { key: topology.kubernetes.io/zone, operator: In, values: [us-east-1a, us-east-1b] }
    preferredDuringSchedulingIgnoredDuringExecution:   # soft, weighted
      - weight: 50
        preference:
          matchExpressions:
            - { key: node-pool, operator: In, values: [spot] }
```

"IgnoredDuringExecution" means that running pods are not evicted if node labels later change.

**Pod affinity and anti-affinity**: place pods relative to other pods.

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels: { app.kubernetes.io/name: api }
        topologyKey: kubernetes.io/hostname     # at most one api pod per node
```

Hard anti-affinity per hostname caps replicas at the node count and can strand pods `Pending` during surges. It is also expensive for the scheduler on big clusters. Prefer **topology spread constraints** for spreading.

**Topology spread constraints**: distribute pods evenly across failure domains.

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels: { app.kubernetes.io/name: api }
    matchLabelKeys: [pod-template-hash]     # evaluate per ReplicaSet during rollouts
  - maxSkew: 2
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels: { app.kubernetes.io/name: api }
```

`maxSkew` is the permitted difference in matching pod counts between the most and least populated domain. A zone-level `DoNotSchedule` plus a host-level `ScheduleAnyway` is a robust default for stateless services. Note that topology spread is evaluated only at scheduling time. Scale-downs and node churn can unbalance; the **descheduler** can rebalance.

**Taints and tolerations**: nodes repel pods unless the pod tolerates the taint. Opposite of affinity: affinity attracts pods to nodes, taints keep pods away from nodes.

```bash
$ kubectl taint nodes gpu-1 dedicated=gpu:NoSchedule
```

```yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: gpu
    effect: NoSchedule
```

Effects: `NoSchedule` (do not place new pods), `PreferNoSchedule` (soft), `NoExecute` (also evict running pods that do not tolerate, optionally after `tolerationSeconds`). Built-in taints: `node.kubernetes.io/not-ready`, `unreachable` (pods get a default 300 s toleration before eviction), `disk-pressure`, `memory-pressure`, `unschedulable` (cordon).

To dedicate nodes to a workload, you need *both* a taint (repel others) and affinity/nodeSelector (attract yours).

### 6.3 Priority and preemption

`PriorityClass` gives pods an integer priority. When a high-priority pod cannot be scheduled, the scheduler may **preempt** (evict) lower-priority pods to make room.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: business-critical }
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority     # or Never
description: "Revenue-impacting services"
```

Use a small number of classes (for example critical, default, batch, best-effort/overprovisioning). Built-ins: `system-cluster-critical` and `system-node-critical`. Pods that preempt have no disruption-budget guarantees, so use priority classes with care.

**Overprovisioning pattern**: run low-priority "pause" pods that reserve spare capacity. Real pods preempt them instantly, and the evicted placeholders trigger the cluster autoscaler to add nodes in the background. This hides node provisioning latency.

### 6.4 ResourceQuota and LimitRange

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: { name: team-a, namespace: team-a }
spec:
  hard:
    requests.cpu: "40"
    requests.memory: 80Gi
    limits.memory: 120Gi
    pods: "200"
    persistentvolumeclaims: "20"
    requests.storage: 2Ti
    services.loadbalancers: "2"
---
apiVersion: v1
kind: LimitRange
metadata: { name: defaults, namespace: team-a }
spec:
  limits:
    - type: Container
      default:        { memory: 512Mi }
      defaultRequest: { cpu: 100m, memory: 256Mi }
      max:            { memory: 8Gi }
```

Once a quota covers `requests.cpu`, every pod in that namespace **must** specify requests, or creation is rejected. A LimitRange supplies defaults so that developers do not hit that error.

### 6.5 Node pressure and eviction

The kubelet watches `memory.available`, `nodefs.available`, `imagefs.available`, `pid.available`. Crossing a **soft** threshold (with grace period) or **hard** threshold triggers eviction of pods, ranked by QoS and by usage over requests. Evicted pods show `Evicted` status, and a Deployment replaces them elsewhere.

Be aware of the difference between **eviction** (kubelet, resource pressure, ignores PDBs for hard thresholds) and **disruption** via the Eviction API (drains, autoscaler; respects PDBs).

### 6.6 Node lifecycle operations

```bash
$ kubectl cordon node-1                  # mark unschedulable
$ kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data --timeout=10m
$ kubectl uncordon node-1
```

`drain` uses the Eviction API and honors PodDisruptionBudgets, so a too-strict PDB (for example `maxUnavailable: 0`) blocks drains and therefore upgrades. Pods with local `emptyDir` data need `--delete-emptydir-data`. Standalone pods (no controller) are not recreated.

---

## 7. Autoscaling and Availability

### 7.1 Horizontal Pod Autoscaler (HPA)

Scales replicas based on metrics. Every 15 s the controller computes:

`desiredReplicas = ceil(currentReplicas * currentMetricValue / targetMetricValue)`

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: api, namespace: shop }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: 3
  maxReplicas: 30
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 65 }   # % of the pod's CPU *request*
    - type: Pods
      pods:
        metric: { name: http_requests_per_second }
        target: { type: AverageValue, averageValue: "100" }
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - { type: Percent, value: 100, periodSeconds: 60 }
        - { type: Pods, value: 4, periodSeconds: 60 }
      selectPolicy: Max
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - { type: Percent, value: 10, periodSeconds: 60 }
```

Critical details:

- **Utilization is relative to the CPU request.** No request means no CPU-based HPA. A pod with a 100m request at 80m usage is 80%, even on a 64-core node.
- The metric is averaged across pods (readiness-aware: unready and starting pods are handled specially to avoid over-scaling during startup).
- Multiple metrics: the HPA computes a desired count per metric and takes the **largest**.
- **Metrics sources**: `metrics-server` (resource metrics: CPU/memory), a custom metrics adapter (Prometheus adapter) for `Pods`/`Object` metrics, and external metrics (queue depth, SQS length) via adapters or KEDA.
- Scale-down stabilization (default 300 s) prevents flapping. Scale-up reacts faster by default.
- Do not scale on memory for most apps. Memory rarely decreases when load drops (GC, caches), so it ratchets up.
- Remove `spec.replicas` from the Deployment manifest when an HPA manages it.
- CPU-based scaling reacts *after* load rises. With slow startup, you need headroom (a lower target, higher `minReplicas`, or predictive and scheduled scaling).

### 7.2 KEDA

Event-driven autoscaling on top of HPA: scales on queue length, Kafka lag, cron schedules, Prometheus queries, and about 60 other scalers, including **scale to zero** (which the plain HPA cannot do by default).

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: worker, namespace: shop }
spec:
  scaleTargetRef: { name: worker }
  minReplicaCount: 0
  maxReplicaCount: 50
  triggers:
    - type: kafka
      metadata:
        bootstrapServers: kafka.shop.svc:9092
        consumerGroup: worker
        topic: orders
        lagThreshold: "100"
```

### 7.3 Vertical Pod Autoscaler (VPA)

Recommends (or applies) CPU/memory requests from observed usage. Modes: `Off` (recommend only; the safest and most useful), `Initial` (set at pod creation), `Auto`/`Recreate` (evict and recreate with new values; in-place resizing arrives with newer versions). Do not combine VPA-managed CPU/memory with an HPA scaling on the same resource. Use VPA in `Off` mode as a rightsizing report even if you apply changes through Git.

### 7.4 Cluster autoscaling: Cluster Autoscaler and Karpenter

- **Cluster Autoscaler (CA)**: scales node groups (ASG/MIG/VMSS). Adds nodes when pods are unschedulable due to resources, removes nodes that are underutilized (below a threshold for 10 min by default) when their pods can be rescheduled elsewhere. Works per node group with fixed instance shapes.
- **Karpenter** (AWS-origin, with other providers emerging): provisions right-sized nodes directly from pending pod requirements across many instance types, and consolidates (replaces/removes) nodes to cut cost. Faster and more flexible than group-based scaling.
- Pods blocking scale-down: pods with local storage, restrictive PDBs, `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` annotation, or pods not managed by a controller.
- Scale-up latency (minutes: node provisioning, boot, join, image pull) is why you combine HPA with headroom and overprovisioning pods.

### 7.5 PodDisruptionBudget (PDB)

Limits **voluntary** disruptions (drains, autoscaler consolidation, upgrades) of a set of pods. It does not protect against node crashes or OOM kills.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: api, namespace: shop }
spec:
  maxUnavailable: 1               # or minAvailable: 80% (not both)
  selector:
    matchLabels: { app.kubernetes.io/name: api }
  unhealthyPodEvictionPolicy: AlwaysAllow   # let broken pods be evicted rather than blocking drains
```

- Every multi-replica production workload should have a PDB.
- `minAvailable == replicas` or `maxUnavailable: 0` blocks all voluntary disruption, so node upgrades stall. Avoid unless you handle that intentionally.
- Single-replica workloads with a PDB are undrainable. Run at least 2 replicas.

### 7.6 Availability design recap

- ≥ 2-3 replicas spread across zones (topology spread), plus a PDB.
- Correct readiness probes and graceful termination (Section 4.2).
- Resource requests that reflect reality, so pods are not overcommitted on a node.
- Surge capacity for rolling updates and for zone loss: if you run in 3 zones and want to survive losing one, provision for 150% of steady-state load.
- Dependencies (DNS, ingress controllers, CNI, admission webhooks) are single points of failure: run them HA, with PDBs and priority classes, and set webhook `failurePolicy` thoughtfully.

---

## 8. Networking

### 8.1 The Kubernetes network model

Four requirements, implemented by the CNI plugin:

1. Every pod has its own IP.
2. Pods can reach all other pods (on any node) without NAT.
3. Agents on a node (kubelet, system daemons) can reach all pods on that node.
4. Service IPs are virtual and implemented by the node's dataplane (kube-proxy or eBPF).

**CNI plugins** (choose deliberately; changing later is painful): 

- **Cilium**: eBPF dataplane, can replace kube-proxy, rich NetworkPolicy (L3-L7, DNS-aware), Hubble observability, optional encryption and cluster mesh.
- **Calico**: BGP or overlay (VXLAN/IPIP), mature policy engine, eBPF mode available.
- **Cloud-native CNIs** (AWS VPC CNI, Azure CNI, GKE VPC-native): pods get real VPC IPs, with good performance and integration but IP-address exhaustion risks (plan CIDRs, consider prefix delegation or custom networking).
- **Flannel**: simple overlay, no NetworkPolicy support on its own.

Overlay networks (VXLAN) encapsulate traffic and add overhead and MTU concerns. Routed or VPC-native networking avoids both.

**CIDR planning**: pod CIDR, service CIDR, and node network must not overlap each other or any network you need to reach (VPN, peered VPCs, on-prem). These are very hard to change after cluster creation.

### 8.2 Services

A Service gives a stable virtual IP and DNS name to a dynamic set of pods selected by labels.

```yaml
apiVersion: v1
kind: Service
metadata: { name: api, namespace: shop }
spec:
  type: ClusterIP
  selector: { app.kubernetes.io/name: api }
  ports:
    - name: http
      port: 80            # service port
      targetPort: http    # container port (name or number)
      protocol: TCP
  sessionAffinity: None
  internalTrafficPolicy: Cluster   # or Local
```

Types:

- **ClusterIP** (default): virtual IP reachable only inside the cluster.
- **NodePort**: also opens a port (30000-32767) on every node. Building block for load balancers. Rarely used directly in production.
- **LoadBalancer**: provisions a cloud load balancer pointing at nodes (or pods directly, depending on the provider). Costs money per Service. Consolidate behind an Ingress or Gateway.
- **ExternalName**: a DNS CNAME to an external hostname. No proxying.
- **Headless** (`clusterIP: None`): no virtual IP. DNS returns the pod IPs directly (A records per pod). Used by StatefulSets and client-side load balancing (gRPC).

**EndpointSlices** hold the actual pod IPs and readiness for a Service (they replaced the monolithic Endpoints object for scale). A pod appears only when Ready. Services with no ready pods have no endpoints, and connections are refused or time out.

How a Service works (iptables mode): kube-proxy writes NAT rules so traffic to `ClusterIP:port` is DNAT-ed to a randomly chosen ready pod IP. There is no actual process listening on the ClusterIP. That is why you cannot `ping` a Service IP (ICMP is not handled) while TCP works. IPVS mode uses kernel IPVS for better scaling with many Services; eBPF replacements avoid the iptables rule explosion entirely.

Behavioral notes:

- **Load balancing is per connection, not per request.** Long-lived HTTP/2 or gRPC connections stick to one pod, so load stays unbalanced after scale-out. Use a headless Service with client-side balancing, an L7 proxy/mesh (Envoy, Linkerd), or recycle connections (`MaxConnectionAge` in gRPC).
- `externalTrafficPolicy: Local` (NodePort/LoadBalancer) preserves the client source IP and avoids a second hop but only routes to nodes with local pods, so health checks and spread matter.
- `sessionAffinity: ClientIP` gives crude stickiness.
- `trafficDistribution: PreferClose` (newer versions) and topology-aware routing prefer endpoints in the same zone, cutting cross-AZ cost and latency.

### 8.3 Service discovery and DNS

CoreDNS runs in `kube-system` and serves:

- `<service>.<namespace>.svc.cluster.local` -> ClusterIP (A/AAAA)
- Headless: -> all ready pod IPs
- `<pod-name>.<service>.<namespace>.svc.cluster.local` for StatefulSet pods
- SRV records for named ports: `_http._tcp.api.shop.svc.cluster.local`

Inside the same namespace, `api` is enough; across namespaces use `api.shop`. Environment variables (`API_SERVICE_HOST`) are injected for Services that existed when the pod started; do not rely on them. Use DNS.

DNS is a frequent hotspot:

- CoreDNS must be scaled with the cluster (the `dns-autoscaler` or HPA), and monitored (`coredns_dns_request_duration_seconds`).
- `ndots:5` multiplies lookups for external names (Section 4.8). NodeLocal DNSCache runs a per-node cache and avoids conntrack-related UDP DNS drops.
- Applications that cache DNS forever (older JVM settings) will keep dead IPs after pod churn.

### 8.4 Ingress and Gateway API

**Ingress** exposes HTTP(S) routes from outside to Services. It needs an **ingress controller** (ingress-nginx, Traefik, HAProxy, cloud-provider controllers, Istio, Contour, Envoy-based). The Ingress resource is only configuration, and the controller implements it.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  namespace: shop
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
spec:
  ingressClassName: nginx
  tls:
    - hosts: [api.example.com]
      secretName: api-example-com-tls     # often issued by cert-manager
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /v1
            pathType: Prefix
            backend:
              service: { name: api, port: { name: http } }
```

Note: the community **ingress-nginx** project was announced for retirement (best-effort maintenance ended March 2026, repository archived), so do not start new platforms on it. Verify current status, and prefer Gateway API implementations (Envoy Gateway, Cilium, Istio, Traefik, NGINX Gateway Fabric) or another maintained controller.

Ingress limitations: HTTP(S) only, behavior beyond basics lives in controller-specific annotations (non-portable), and no clean role separation.

**Gateway API** is the successor: expressive, role-oriented (infrastructure provider -> `GatewayClass`, cluster operator -> `Gateway`, app developer -> `HTTPRoute`/`GRPCRoute`/`TCPRoute`), portable features (header matching, weighted traffic splitting, redirects, rewrites, cross-namespace references with `ReferenceGrant`). It is the direction for new platforms. Core resources (GatewayClass, Gateway, HTTPRoute) are GA.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: public, namespace: infra }
spec:
  gatewayClassName: envoy
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs: [{ name: wildcard-example-com }]
      allowedRoutes:
        namespaces: { from: Selector, selector: { matchLabels: { expose: public } } }
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: api, namespace: shop }
spec:
  parentRefs: [{ name: public, namespace: infra }]
  hostnames: [api.example.com]
  rules:
    - matches: [{ path: { type: PathPrefix, value: /v1 } }]
      backendRefs:
        - { name: api-stable, port: 80, weight: 90 }
        - { name: api-canary, port: 80, weight: 10 }
```

**TLS automation**: cert-manager issues and renews certificates (ACME/Let's Encrypt, Vault, private CAs) from `Certificate`/`Issuer` resources or by annotating Ingress/Gateway.

### 8.5 NetworkPolicy

By default **every pod can talk to every pod**. NetworkPolicy adds L3/L4 allow-lists, **enforced only if your CNI supports it** (Calico, Cilium, and others do; plain Flannel does not, and the objects silently do nothing).

Semantics:

- A pod is **non-isolated** until some policy selects it for a direction (ingress/egress). Once selected, only what is explicitly allowed is permitted in that direction.
- Policies are additive allow-lists, with no deny rules. (Cilium and Calico provide richer, extended policy CRDs.)

Pattern: default-deny plus explicit allows.

```yaml
# 1. Default deny all ingress and egress in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: shop }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# 2. Allow DNS egress for everyone
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-dns, namespace: shop }
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: kube-system }
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
# 3. api accepts traffic from the ingress controller; talks only to db
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: api, namespace: shop }
spec:
  podSelector:
    matchLabels: { app.kubernetes.io/name: api }
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: ingress-nginx }
      ports: [{ protocol: TCP, port: 8080 }]
  egress:
    - to:
        - podSelector:
            matchLabels: { app.kubernetes.io/name: db }
      ports: [{ protocol: TCP, port: 5432 }]
```

Gotchas: forgetting DNS egress breaks everything after default-deny; policies match **pod IPs**, so traffic hairpinned through a node-level load balancer or SNAT may not match the source you expect; egress to external CIDRs needs `ipBlock`; cluster-wide policies and FQDN-based egress need CNI-specific CRDs.

### 8.6 Service mesh (when and why)

A mesh (Istio, Linkerd, Cilium service mesh) adds a data plane (sidecar proxies or per-node/ambient proxies) that provides mutual TLS between services, L7 traffic management (retries, timeouts, circuit breaking, canary splitting), and uniform telemetry.

- Worth it when you need zero-trust mTLS everywhere, uniform L7 policy and observability across polyglot services, or advanced traffic shifting.
- Costs: extra latency and memory per pod (sidecars; ambient/ztunnel modes reduce this), operational complexity, upgrade coordination, and harder debugging.
- Alternatives: application-level TLS and client libraries, Gateway API for edge routing, CNI-level (Cilium) mTLS and policy.
- Start without one. Adopt when a concrete requirement appears.

### 8.7 Debugging network problems

```bash
# 1. Does the Service have endpoints?
$ kubectl get endpointslices -l kubernetes.io/service-name=api -n shop
$ kubectl get pods -l app.kubernetes.io/name=api -n shop -o wide      # all Ready? right labels?
# 2. Do selector labels match pods? (most common bug)
$ kubectl get svc api -n shop -o jsonpath='{.spec.selector}'
# 3. Test from inside the cluster
$ kubectl run tmp --rm -it --image=nicolaka/netshoot --restart=Never -- bash
  # curl -sv http://api.shop.svc.cluster.local/readyz ; dig api.shop.svc.cluster.local ; nslookup kubernetes.default
# 4. Is targetPort right? Is the app bound to 0.0.0.0 (not 127.0.0.1)?
$ kubectl exec -n shop deploy/api -- ss -tlnp
# 5. Is a NetworkPolicy blocking? (Hubble, calicoctl, or temporarily test in a scratch namespace)
# 6. DNS healthy?
$ kubectl -n kube-system logs deploy/coredns --tail=50
```

Symptom to cause map:

- `Connection refused`: reached a pod but nothing listens on that port (wrong `targetPort`, app bound to localhost, app not up).
- `Connection timed out`: no route or packets dropped (NetworkPolicy, security group, no endpoints, node firewall).
- `no endpoints available for service`: selector mismatch or no ready pods.
- `Could not resolve host`: CoreDNS down or overloaded, wrong namespace in name, NetworkPolicy blocking DNS.
- `502/503/504` from an ingress: upstream has no ready pods, readiness flapping, timeouts shorter than request time, pod killed mid-request during rollout (graceful shutdown!).

---

## 9. Configuration and Secrets

### 9.1 Principles

- One image across all environments. Environment differences (URLs, feature flags, credentials, limits) come from configuration injected at deploy time (twelve-factor).
- Separate **non-sensitive config** (ConfigMap) from **sensitive** data (Secret or an external secret manager).
- Config belongs in Git (reviewed, versioned). Secrets do not belong in Git in plain text.

### 9.2 ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: api-config, namespace: shop }
data:
  LOG_LEVEL: info
  FEATURE_X: "true"
  app.yaml: |
    server:
      port: 8080
    cache:
      ttl: 60s
binaryData: {}
immutable: false
```

Consumption:

```yaml
containers:
  - name: api
    envFrom:
      - configMapRef: { name: api-config }          # all keys as env vars
    env:
      - name: DB_HOST
        valueFrom:
          configMapKeyRef: { name: api-config, key: DB_HOST, optional: false }
    volumeMounts:
      - { name: cfg, mountPath: /etc/api, readOnly: true }
volumes:
  - name: cfg
    configMap:
      name: api-config
      items: [{ key: app.yaml, path: app.yaml }]
```

### 9.3 Secrets

A Secret is like a ConfigMap with different handling: values are base64-encoded (**encoding, not encryption**), kept in tmpfs on nodes when mounted, subject to separate RBAC, and optionally encrypted at rest in etcd.

```yaml
apiVersion: v1
kind: Secret
metadata: { name: db-credentials, namespace: shop }
type: Opaque
stringData:                # convenience: you write plain text, the API stores base64
  username: app
  password: change-me      # placeholder; never commit real values
```

Types: `Opaque`, `kubernetes.io/tls` (cert + key), `kubernetes.io/dockerconfigjson` (image pull credentials), `kubernetes.io/basic-auth`, `kubernetes.io/ssh-auth`, `kubernetes.io/service-account-token`.

Security reality:

- Anyone who can `get` secrets in a namespace, or can create a pod there (which can mount any secret in that namespace), can read them. Treat RBAC for Secrets and pod creation as sensitive.
- Enable **encryption at rest** for etcd (`EncryptionConfiguration` with a KMS provider on self-managed clusters; managed services offer envelope encryption with cloud KMS).
- Prefer **volume mounts over env vars** for secrets: env vars leak through `kubectl describe`/`exec`, crash dumps, and child processes; mounted files update live and have file permissions (`defaultMode`).
- Do not commit Secret manifests. Use one of:
  - **External Secrets Operator** or **Secrets Store CSI Driver**: sync from AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, Vault.
  - **Sealed Secrets** or **SOPS** (with Flux/Argo plugins): encrypted secrets safe to commit.
  - **Vault Agent injector / CSI**: dynamic, short-lived credentials.
- Best of all: avoid static secrets with **workload identity** (IRSA/EKS Pod Identity, GKE Workload Identity, Azure Workload Identity): pods assume cloud IAM roles via their ServiceAccount token, with no keys to leak.

### 9.4 Config updates and rollouts

- **Mounted ConfigMap/Secret files** update eventually (kubelet sync period plus cache TTL, typically within a minute or so). Exception: `subPath` mounts never update.
- **Env vars** are fixed at container start. A change requires a restart.
- Changing a ConfigMap does **not** trigger a Deployment rollout. Patterns to force one:
  - Helm: annotate the pod template with a checksum of the ConfigMap: `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}`
  - Kustomize: `configMapGenerator` appends a content hash to the name, so a change to the data means a new name, which means a rollout (and instant rollback).
  - Tools like Reloader watch for changes and restart workloads.
- `immutable: true` on ConfigMaps/Secrets protects against accidental edits and reduces API server watch load at scale. Create a new object and roll to it instead.
- Apps that hot-reload files must handle partial or atomic-swap semantics (mounted files are symlink swaps).

### 9.5 Image pull secrets and registries

```bash
$ kubectl create secret docker-registry regcred \
    --docker-server=registry.example.com --docker-username=ci --docker-password="$TOKEN" -n shop
```

```yaml
spec:
  imagePullSecrets: [{ name: regcred }]    # or attach to the ServiceAccount
```

Cloud-provider node identity (ECR, GAR, ACR) removes the need for pull secrets. Set `imagePullPolicy: IfNotPresent` for tagged immutable images (the default for non-`latest` tags), and pin by digest for reproducibility. The `latest` tag defaults to `Always` pull and has ambiguous contents, so avoid it.

---

## 10. Storage

### 10.1 Concepts

- **Volume**: a directory accessible to containers in a pod, with a lifetime tied to the pod (for ephemeral types) or beyond it (persistent types).
- **PersistentVolume (PV)**: a cluster-level storage resource (provisioned by an admin or dynamically).
- **PersistentVolumeClaim (PVC)**: a namespaced *request* for storage (size, access mode, class). A claim binds to a volume.
- **StorageClass**: describes a "kind" of storage (provisioner, parameters, reclaim policy, binding mode, expansion).
- **CSI (Container Storage Interface)**: the plugin standard. Drivers (EBS, EFS, Persistent Disk, Azure Disk/Files, Ceph/Rook, Longhorn, OpenEBS, NetApp) provision, attach, mount, snapshot, and resize volumes.

### 10.2 Ephemeral volume types

- `emptyDir`: scratch space for the pod's lifetime (node disk, or `medium: Memory` for tmpfs; memory-backed counts against the container's memory limit). Survives container restarts, not pod deletion. Use `sizeLimit`.
- `configMap`, `secret`, `downwardAPI`, `projected` (combine several sources, including service account tokens).
- **Generic ephemeral volumes**: per-pod PVC created with the pod and deleted with it.
- `hostPath`: node directory. Dangerous (breaks isolation and portability). Allowed only for node agents and blocked by Pod Security Standards above `privileged`.
- `image` volumes (newer versions): mount an OCI image's content read-only.

### 10.3 Dynamic provisioning

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: { name: fast-ssd }
provisioner: ebs.csi.aws.com
parameters: { type: gp3, iops: "6000", throughput: "250", encrypted: "true" }
reclaimPolicy: Delete                      # or Retain
volumeBindingMode: WaitForFirstConsumer    # provision in the zone where the pod is scheduled
allowVolumeExpansion: true
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data, namespace: shop }
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: fast-ssd
  resources: { requests: { storage: 50Gi } }
```

```yaml
# in the pod spec
volumes:
  - name: data
    persistentVolumeClaim: { claimName: data }
containers:
  - name: app
    volumeMounts: [{ name: data, mountPath: /var/lib/app }]
```

Key settings:

- **`volumeBindingMode: WaitForFirstConsumer`** is nearly always correct for zonal block storage. `Immediate` provisions before scheduling, possibly in a zone where no suitable node exists, leaving the pod unschedulable.
- **`reclaimPolicy`**: `Delete` removes the backing volume when the PVC is deleted (default for dynamic classes; deleting a namespace or Helm release can destroy data). `Retain` keeps it for manual recovery. Use `Retain` (or snapshots and backups) for important data.
- **Access modes**: `ReadWriteOnce` (one node; a single node may host several pods), `ReadWriteOncePod` (exactly one pod, strictest and safest), `ReadOnlyMany`, `ReadWriteMany` (needs NFS/EFS/CephFS and similar file systems).
- **Expansion**: edit the PVC's `requests.storage` upward (shrinking is not supported). The driver and filesystem may need an online or offline resize.
- Block volumes (EBS-like) are tied to a zone and attach to one node at a time: a pod rescheduled to a different zone cannot use it, and force-detach delays slow failover.

### 10.4 Snapshots, backup, and restore

`VolumeSnapshot` and `VolumeSnapshotClass` (CSI snapshot controller) create point-in-time snapshots, which you can restore into new PVCs through `dataSource`.

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata: { name: db-2026-12-06, namespace: shop }
spec:
  volumeSnapshotClassName: csi-snap
  source: { persistentVolumeClaimName: data-db-0 }
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data-restore, namespace: shop }
spec:
  storageClassName: fast-ssd
  dataSource: { name: db-2026-12-06, kind: VolumeSnapshot, apiGroup: snapshot.storage.k8s.io }
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 100Gi } }
```

Crash-consistent snapshots of databases may need application quiescing, or use the database's own backup tooling (`pg_basebackup`, WAL archiving to object storage). For cluster-level backup of objects plus volumes, use **Velero** (or a cloud-native equivalent). A backup you have never restored is not a backup, so rehearse restores into a scratch cluster.

### 10.5 Stateful workloads: honest guidance

- Prefer **managed data services** (RDS, Cloud SQL, managed Kafka and similar) for primary data stores unless you have the expertise and a reason.
- If you run databases in-cluster: use a mature **operator** (CloudNativePG, Percona, Zalando Postgres Operator, Strimzi, Vitess), local or high-performance NVMe storage with replication at the application layer, anti-affinity across zones/nodes, PDBs, tuned `terminationGracePeriodSeconds`, and tested failover and restore.
- Local PVs and `hostPath`-backed storage tie data to a node: replication is mandatory, and node loss means rebuilding replicas.

---

## 11. Security

### 11.1 Layers

Authentication -> authorization -> admission -> runtime hardening -> network segmentation -> supply chain -> audit and detection. Weakness in any layer is a path in.

### 11.2 Authentication

- Humans: OIDC integrated with your IdP (SSO, MFA, short-lived tokens) via cloud IAM integration (EKS access entries/IAM authenticator, GKE IAM, AKS Entra ID) or direct OIDC flags. Avoid long-lived client certificates and shared kubeconfigs with static admin credentials.
- Workloads: **ServiceAccount tokens**, which are bound (audience, pod, expiry) and projected. Legacy auto-generated, non-expiring token Secrets are disabled in modern versions. Do not create them.
- Anonymous access: keep it disabled (`--anonymous-auth=false`) except health endpoints where required.

### 11.3 RBAC

Role-based access: **who** (subject: User, Group, ServiceAccount) can do **what** (verbs on resources) **where** (namespace or cluster).

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: deployer, namespace: shop }
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: ci-deployer, namespace: shop }
subjects:
  - kind: ServiceAccount
    name: ci
    namespace: shop
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: deployer
```

- `Role`/`RoleBinding` are namespaced; `ClusterRole`/`ClusterRoleBinding` are cluster-wide. A `RoleBinding` can reference a `ClusterRole` to reuse a permission set within one namespace (the usual way to apply the built-in `view`, `edit`, `admin`).
- RBAC is **additive only**. There are no deny rules.
- Dangerous permissions (privilege-escalation paths): `*` verbs/resources, `secrets` (get/list/watch; `list` returns values), `pods/exec`, `pods` create (can mount secrets, run privileged if allowed), `serviceaccounts/token` create, `nodes/proxy`, `roles`/`rolebindings` create/bind/escalate, `impersonate`, and `cluster-admin` bindings. Review them.
- Audit: `kubectl auth can-i --list --as=system:serviceaccount:shop:ci -n shop`, `kubectl-who-can`, `rbac-tool`, `rakkess`.
- Give each workload its own ServiceAccount with minimum permissions. Most apps need none: set `automountServiceAccountToken: false`.

### 11.4 Pod Security

PodSecurityPolicy was removed in 1.25. Use **Pod Security Admission (PSA)** with the three Pod Security Standards:

- `privileged`: unrestricted (system components only).
- `baseline`: blocks known privilege escalations (hostNetwork/PID/IPC, privileged containers, hostPath, dangerous capabilities).
- `restricted`: current hardening best practice: non-root, no privilege escalation, drop ALL capabilities, seccomp `RuntimeDefault` or `Localhost`, restricted volume types.

Apply per namespace with labels, in modes `enforce`, `audit`, `warn`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

Roll out by setting `warn` and `audit` first, fixing violations, then `enforce`.

**securityContext** (the knobs that satisfy `restricted`):

```yaml
spec:
  securityContext:                 # pod-level
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001                 # volume ownership for mounted volumes
    fsGroupChangePolicy: OnRootMismatch
    seccompProfile: { type: RuntimeDefault }
  containers:
    - name: app
      securityContext:             # container-level
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: { drop: [ALL] }       # add back only what you need, e.g. NET_BIND_SERVICE
```

Also consider **user namespaces** (`hostUsers: false`; GA path in newer versions) so container root maps to an unprivileged host UID, and sandboxed runtimes (gVisor, Kata) via `RuntimeClass` for untrusted code.

### 11.5 Admission control and policy

Admission controllers intercept API writes: mutating (change objects) then validating (accept/reject).

- **ValidatingAdmissionPolicy** (GA in 1.30): in-process CEL expressions, with no webhook to run or fail. Ideal for simple rules.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata: { name: require-resource-requests }
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: "object.spec.template.spec.containers.all(c, has(c.resources.requests) && has(c.resources.requests.memory))"
      message: "every container must set a memory request"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata: { name: require-resource-requests }
spec:
  policyName: require-resource-requests
  validationActions: [Deny]
  matchResources:
    namespaceSelector: { matchLabels: { policy: enforced } }
```

- **Policy engines**: Kyverno (YAML-native policies: validate, mutate, generate, verify images) and OPA Gatekeeper (Rego/constraint templates). Typical policies: no `latest` tags, only approved registries, required labels, signed images only, deny privileged, require resources and probes.
- **Webhook risk**: a validating or mutating webhook that is down and `failurePolicy: Fail` can block all pod creation (including system pods). Scope with `namespaceSelector`/`objectSelector`, exclude `kube-system` and the webhook's own namespace, run the webhook HA, and set short `timeoutSeconds`.

### 11.6 Supply chain

- Build minimal images, scan in CI and in-registry (Trivy, Grype, Snyk), rebuild regularly.
- **Sign** images (Cosign/Sigstore) and **verify at admission** (Kyverno `verifyImages`, policy-controller, Ratify). Pin by digest.
- Generate and store SBOMs and SLSA provenance.
- Restrict registries to a trusted allow-list. Mirror public images internally.
- Protect the CI/CD path: its credentials can deploy to the cluster, which makes them as sensitive as cluster-admin. Prefer pull-based GitOps, so the cluster pulls from Git and CI has no cluster credentials.

### 11.7 Node and cluster hardening

- Keep Kubernetes, the container runtime, kernel, and node OS patched; use immutable, container-optimized node OSes (Bottlerocket, Flatcar, Talos, COS) with automated replacement over in-place patching.
- Restrict access to the API server (private endpoint, authorized networks, bastion/SSO-gated access).
- Restrict kubelet (`--anonymous-auth=false`, webhook authorization), protect the etcd client port, and block pod access to cloud metadata endpoints (`169.254.169.254`) by NetworkPolicy or IMDSv2 hop-limit plus workload identity.
- Enable **audit logging** and ship to a SIEM. Alert on `exec`/`attach` to prod pods, creation of privileged pods, RBAC changes, and secret reads.
- **Runtime detection**: Falco or Tetragon (eBPF) for suspicious process, file, and network behaviour.
- Benchmarks: CIS Kubernetes Benchmark via `kube-bench`; cluster scanners like `kubescape`, `kube-linter`, `Polaris`.
- Segment with NetworkPolicy (Section 8.5), and consider separate clusters or node pools for different trust levels. Namespaces alone are a soft boundary.

---

## 12. Observability and Debugging

### 12.1 The three pillars on Kubernetes

**Metrics**:

- `metrics-server`: lightweight CPU/memory for `kubectl top` and HPA (not a monitoring system).
- **Prometheus** (or a compatible managed service) with `kube-state-metrics` (object state: desired vs. available replicas, pod phases, restarts), `node-exporter` (host), cAdvisor/kubelet (container usage), and application `/metrics`. The Prometheus Operator's `ServiceMonitor`/`PodMonitor`/`PrometheusRule` CRDs make scrape and alert config declarative.
- Dashboards: Grafana. Start from the kube-prometheus-stack mixins.

**Logs**: containers write to stdout/stderr, and the runtime stores them on the node (`/var/log/pods`, rotated by the kubelet via `containerLogMaxSize`/`containerLogMaxFiles`). An agent DaemonSet (Fluent Bit, Vector, OpenTelemetry Collector, Promtail/Alloy) ships them to a backend (Loki, Elasticsearch/OpenSearch, cloud logging). `kubectl logs` reads only what is still on the node, and logs vanish with the node, so ship them off. Structured JSON logs with trace IDs, one line per event.

**Traces**: OpenTelemetry SDKs plus a Collector (DaemonSet or Deployment), exporting to Tempo, Jaeger, or a vendor. Propagate W3C `traceparent`.

### 12.2 What to alert on (symptom-based)

Page on user-visible symptoms (error rate, latency SLO burn rate, saturation). Use cause-based alerts for tickets and diagnosis:

- `kube_deployment_status_replicas_available < kube_deployment_spec_replicas` for a sustained period
- `kube_pod_container_status_restarts_total` increasing; `CrashLoopBackOff` and `ImagePullBackOff` waiting reasons
- `kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}`
- CPU throttling ratio: `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total`
- Pending pods older than N minutes; HPA at `maxReplicas`; unschedulable pods
- Node `NotReady`, disk/memory/PID pressure; PV usage above 80-85% (`kubelet_volume_stats_used_bytes`)
- Certificate expiry (`certmanager_certificate_expiration_timestamp_seconds`; control plane certs on self-managed clusters)
- Control plane: API server error rate and latency (`apiserver_request_duration_seconds`), etcd leader changes, fsync and commit latency, `etcd_mvcc_db_total_size_in_bytes`, controller work queue depth

### 12.3 The debugging flow

Work top-down, and read events before guessing.

```bash
# 1. What is wrong? (state)
$ kubectl get pods -n shop -o wide
$ kubectl get events -n shop --sort-by=.lastTimestamp | tail -30

# 2. Why? (describe shows Events and conditions)
$ kubectl describe pod api-7c9f -n shop
$ kubectl describe node worker-3           # conditions, allocatable vs. requested, taints, events

# 3. What did the app say?
$ kubectl logs api-7c9f -n shop --all-containers --previous --timestamps

# 4. Look inside
$ kubectl exec -it api-7c9f -n shop -- sh
$ kubectl debug -it api-7c9f -n shop --image=nicolaka/netshoot --target=api

# 5. Look at the controller chain
$ kubectl rollout status deploy/api -n shop
$ kubectl get rs -n shop                     # old vs. new ReplicaSets
$ kubectl describe rs api-5d8c -n shop       # why can't it create pods? (quota, admission, PSA)
```

### 12.4 Pod state to cause map

- **Pending, no node assigned**: unschedulable (resources, taints, affinity, topology spread, PVC unbound, quota). Read the `FailedScheduling` event.
- **Pending with `ContainerCreating`**: image pull, volume attach/mount failure (`FailedMount`, `FailedAttachVolume`: multi-attach error for RWO volumes after a node failure), CNI problems (`FailedCreatePodSandBox`), missing ConfigMap/Secret.
- **`ImagePullBackOff` / `ErrImagePull`**: wrong image name or tag, no auth (`imagePullSecrets`), registry rate limits, network egress to the registry blocked, architecture mismatch.
- **`CreateContainerConfigError`**: a referenced ConfigMap/Secret/key does not exist.
- **`CrashLoopBackOff`**: the container starts and exits. Read `--previous` logs and the exit code.
- **`OOMKilled`**: memory limit too low or a leak. Compare usage with limits.
- **`Evicted`**: node pressure. Check requests, ephemeral storage, and node disk.
- **Running but not Ready**: failing readiness probe. Check the probe path and port, app startup time (use a startup probe), and dependencies.
- **Terminating forever**: finalizer, a stuck volume unmount, a node `NotReady`, or an app ignoring SIGTERM. `kubectl delete pod --grace-period=0 --force` removes only the API object, not the process, and can create duplicate StatefulSet pods, so use it deliberately.
- **Namespace stuck Terminating**: remaining objects with finalizers (often CRD instances, or an unavailable aggregated API/webhook). Find with `kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n <ns> --ignore-not-found`.
- **Deployment rollout stalled**: new pods not Ready, quota exhausted, PDB, `maxUnavailable: 0` plus no surge capacity, or admission denials (shown on the ReplicaSet's events).

### 12.5 Node-level debugging

```bash
$ kubectl debug node/worker-3 -it --image=ubuntu:24.04      # host filesystem under /host
  # chroot /host; journalctl -u kubelet -n 200; crictl ps; crictl logs <id>; df -h; df -i
$ kubectl get --raw /api/v1/nodes/worker-3/proxy/stats/summary | jq '.node'
$ kubectl top node
```

`crictl` talks to the CRI runtime directly. Useful when the API server is unreachable or when diagnosing kubelet-runtime issues.

### 12.6 Control plane and API debugging

- `kubectl get --raw '/readyz?verbose'` and `kubectl get --raw '/livez?verbose'` for API server health (quote the URL, since zsh treats `?` as a glob).
- `kubectl get --raw /metrics | grep apiserver_` (with permissions).
- Use `-v=6` (or `-v=8` to see HTTP bodies) on kubectl to see exact requests and responses.
- Slow API: check APF queueing (`apiserver_flowcontrol_*`), expensive LIST calls without pagination or resourceVersion from badly written controllers, large etcd objects, and webhooks with long timeouts.

---

## 13. Packaging and Delivery: Helm, Kustomize, GitOps

### 13.1 Raw manifests, Kustomize, or Helm

- **Raw YAML**: fine for a few objects. Duplication grows quickly across environments.
- **Kustomize** (built into `kubectl -k`): template-free overlays. A base plus per-environment patches. Easy to reason about and diff. Weak at conditionals and loops.
- **Helm**: a package manager with Go templates, values, dependencies, versioned releases, hooks, and a chart ecosystem (most third-party software ships as charts). Powerful and easy to over-engineer: heavily templated YAML is hard to review.

Rule of thumb: consume third-party software through Helm charts (pin versions, review rendered output). For your own services, use either a small, opinionated internal chart (one chart for many services via values) or Kustomize overlays. Pick one per team.

### 13.2 Kustomize example

```text
deploy/
  base/
    kustomization.yaml
    deployment.yaml
    service.yaml
  overlays/
    staging/
      kustomization.yaml
    prod/
      kustomization.yaml
      replica-patch.yaml
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: [deployment.yaml, service.yaml]
labels:
  - pairs: { app.kubernetes.io/part-of: shop }
    includeSelectors: false
configMapGenerator:
  - name: api-config
    literals: [LOG_LEVEL=info]
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop-prod
resources: [../../base]
images:
  - name: registry.example.com/team/api
    newTag: 1.4.2                        # or: digest: sha256:...
patches:
  - path: replica-patch.yaml
    target: { kind: Deployment, name: api }
configMapGenerator:
  - name: api-config
    behavior: merge
    literals: [LOG_LEVEL=warn]
```

```bash
$ kubectl kustomize deploy/overlays/prod        # render and review
$ kubectl apply -k deploy/overlays/prod
$ kubectl diff -k deploy/overlays/prod
```

### 13.3 Helm essentials

Chart layout:

```text
mychart/
  Chart.yaml          # name, version (chart), appVersion, dependencies
  values.yaml         # defaults
  values.schema.json  # JSON-schema validation of values
  templates/
    _helpers.tpl
    deployment.yaml
    service.yaml
    NOTES.txt
```

```yaml
# templates/deployment.yaml (excerpt)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "mychart.fullname" . }}
  labels: {{- include "mychart.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels: {{- include "mychart.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
      labels: {{- include "mychart.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          resources: {{- toYaml .Values.resources | nindent 12 }}
```

```bash
$ helm lint mychart/
$ helm template api mychart/ -f values-prod.yaml | kubectl apply --dry-run=server -f -
$ helm upgrade --install api mychart/ -n shop --create-namespace -f values-prod.yaml --atomic --timeout 5m
$ helm diff upgrade api mychart/ -f values-prod.yaml      # plugin: preview
$ helm history api -n shop
$ helm rollback api 3 -n shop
$ helm get values api -n shop --all
```

Helm caveats:

- `--atomic` rolls back on failed upgrade; `--wait` waits for readiness.
- CRDs in a chart's `crds/` directory are installed once and **never upgraded or deleted** by Helm. Manage CRD lifecycle explicitly.
- Release state is stored as Secrets in the namespace (`sh.helm.release.v1.*`). Large releases can hit object size limits.
- Mixing `helm install` by hand with GitOps controllers causes drift. Let one system own each release.
- Always review `helm template` output in code review for third-party charts, and pin chart versions.

### 13.4 GitOps

**Principle**: Git is the source of truth for desired cluster state. A controller **inside** the cluster pulls from Git and reconciles. CI builds and tests, but does not hold cluster credentials.

Benefits: auditable (every change is a commit and a PR), reproducible, easy rollback (`git revert`), drift detection and self-heal, and a smaller credential attack surface.

**Argo CD** and **Flux** are the two main tools.

Argo CD `Application`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: api-prod
  namespace: argocd
spec:
  project: shop
  source:
    repoURL: https://git.example.com/platform/deploy.git
    targetRevision: main
    path: overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-prod
  syncPolicy:
    automated:
      prune: true          # delete resources removed from Git
      selfHeal: true       # revert manual drift
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
    retry:
      limit: 5
      backoff: { duration: 10s, factor: 2, maxDuration: 3m }
```

Flux equivalent: `GitRepository` + `Kustomization` (or `HelmRelease`) custom resources.

Design decisions:

- **Repo layout**: separate application source repos from a deployment/config repo (or a directory per environment). Promote by PR from staging to prod paths, not by rebuilding.
- **Image updates**: CI commits the new tag/digest to the config repo (or use Argo CD Image Updater / Flux image automation).
- **Environments**: directories per environment (preferred over long-lived branches), with Kustomize overlays or Helm values per environment.
- **App of apps / ApplicationSet**: generate many Applications (per cluster or per team) from templates.
- **Secrets**: use External Secrets/SOPS/Sealed Secrets (Section 9.3). Never plain secrets in Git.
- **Ordering and health**: sync waves/hooks (Argo) and `dependsOn` (Flux) for CRDs before CRs, namespaces before workloads.
- `prune` plus `selfHeal` are powerful and dangerous: a mistaken delete in Git removes production resources (protect PVC/namespace deletion with `Prune=false` annotations and `reclaimPolicy: Retain`).

### 13.5 Progressive delivery

Rolling updates are all-or-nothing in practice (they gate on readiness, not on business metrics). Progressive delivery adds traffic-aware canaries with automated analysis and rollback.

- **Argo Rollouts**: a `Rollout` resource replaces `Deployment`, with canary and blue/green strategies, traffic shifting via Gateway API/Istio/NGINX/SMI, and `AnalysisTemplate`s that query Prometheus or other sources.
- **Flagger**: wraps an existing Deployment, creating primary/canary copies and shifting traffic with a mesh or ingress, and judging by metrics.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: api, namespace: shop }
spec:
  replicas: 6
  selector: { matchLabels: { app.kubernetes.io/name: api } }
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - analysis:
            templates: [{ templateName: error-rate }]
        - setWeight: 50
        - pause: { duration: 10m }
  template:
    metadata: { labels: { app.kubernetes.io/name: api } }
    spec:
      containers:
        - name: api
          image: registry.example.com/team/api:1.4.3
```

Canary caveats: both versions must be compatible with shared state (database schema, message formats, caches). Use expand-and-contract migrations (add columns first; remove only after all versions stop using them), and treat feature flags as the complement of canaries.

### 13.6 CI pipeline outline

1. Lint and unit test; build the image with a cache; scan; sign; push by immutable tag.
2. Validate manifests: `kubeconform` (schema), `kube-linter`/`Polaris`/`kubescape` (best practices), `conftest` or Kyverno CLI (policy), `kubectl diff --server-side` against a staging cluster.
3. Update the config repo (PR) with the new image digest.
4. GitOps controller applies to staging, runs smoke tests and analysis, and promotion to production is by PR/approval or automated policy.
5. Post-deploy checks (SLO burn, error budget) gate or auto-roll back.

---

## 14. Extending Kubernetes: CRDs and Operators

### 14.1 Custom Resource Definitions

A CRD adds a new resource type to the API, served and stored like built-ins (RBAC, watch, `kubectl`, GitOps all work for free).

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backups.data.example.com
spec:
  group: data.example.com
  scope: Namespaced
  names: { kind: Backup, plural: backups, singular: backup, shortNames: [bk] }
  versions:
    - name: v1
      served: true
      storage: true
      subresources: { status: {} }
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [schedule, target]
              properties:
                schedule: { type: string }
                target:   { type: string }
                retentionDays: { type: integer, minimum: 1, default: 7 }
            status:
              type: object
              properties:
                lastSuccess: { type: string, format: date-time }
                phase: { type: string }
      additionalPrinterColumns:
        - { name: Schedule, type: string, jsonPath: .spec.schedule }
        - { name: Phase, type: string, jsonPath: .status.phase }
```

```yaml
apiVersion: data.example.com/v1
kind: Backup
metadata: { name: orders-db, namespace: shop }
spec: { schedule: "0 3 * * *", target: db, retentionDays: 14 }
```

Design points: always define a structural schema (validation plus pruning), use CEL `x-kubernetes-validations` for cross-field rules, separate `spec` and `status` (status subresource), version carefully (conversion webhooks when changing storage versions), and keep objects small (etcd limit about 1.5 MiB per object).

### 14.2 Operators

An **operator** is a CRD plus a controller encoding operational knowledge: installing, configuring, scaling, upgrading, backing up, and failing over a complex application. Kubebuilder and operator-sdk (Go), Kopf (Python), kube-rs (Rust), and Metacontroller scaffold them.

Controller structure:

```go
// Reconcile is called with the name of an object that changed (or periodically).
func (r *BackupReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    var bk datav1.Backup
    if err := r.Get(ctx, req.NamespacedName, &bk); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)   // deleted: nothing to do
    }
    if !bk.DeletionTimestamp.IsZero() {
        return r.finalize(ctx, &bk)                         // cleanup, then remove finalizer
    }
    // 1. Read observed state; 2. Compute desired child objects (CronJob, PVC...)
    // 3. Create/update them with an ownerReference so GC cleans up; 4. Update .status
    return ctrl.Result{RequeueAfter: 5 * time.Minute}, nil
}
```

Principles for correct controllers:

- **Idempotent**: running `Reconcile` twice has the same effect as once.
- **Level-based**: derive actions from current state, not from the event that triggered you.
- Use **ownerReferences** so children are garbage collected; **finalizers** for external cleanup.
- Use **leader election** and rate-limited work queues; handle conflicts with retries.
- Write meaningful `status.conditions` (`type`, `status`, `reason`, `message`, `observedGeneration`).
- Emit Events for humans.

When evaluating third-party operators: check maturity (Operator Capability Levels), upgrade and backup story, resource footprint, how it handles the operator itself being down (managed workloads should keep running), and CRD upgrade procedure.

### 14.3 Other extension points

- **Admission webhooks** and ValidatingAdmissionPolicy: enforce and mutate.
- **Aggregated API servers**: serve additional APIs from your own server (metrics-server does this).
- **Scheduler plugins / multiple schedulers**: gang scheduling (Volcano, Kueue for batch queues), custom placement.
- **Device plugins and Dynamic Resource Allocation (DRA)**: expose GPUs, FPGAs, NICs.
- **CSI, CNI, CRI**: storage, network, and runtime plugins.
- **kubectl plugins**: any executable named `kubectl-<name>` on `PATH` (Krew is the plugin manager).

---

## 15. Cluster Operations

### 15.1 Versioning and upgrades

- Kubernetes releases roughly three minor versions per year; each minor is supported for about 14 months. **You must keep moving.** Falling more than a few versions behind makes upgrades riskier and eventually loses security patches.
- **Version skew policy**: kubelet may be up to 3 minor versions older than the API server (n-3 in recent releases), kubectl within one minor of the API server, and control plane components must be upgraded in the right order (API server first, then controller-manager/scheduler, then kubelets). Skipping minors on the control plane is not supported. Upgrade one minor at a time.
- Typical sequence: read release notes and the deprecation guide, scan manifests for removed APIs (`kubent`/`pluto`), upgrade in staging, upgrade add-ons for compatibility (CNI, CSI, ingress, cert-manager, operators), upgrade the control plane, then node pools.
- **Node upgrade strategies**: in-place (cordon, drain, upgrade, uncordon) or, preferably, **replace** (surge new nodes on the new version, drain and delete old ones). Blue/green node pools allow quick rollback.
- Drains require sane PDBs, and enough capacity for evicted pods to reschedule. Stateful workloads need extra care (one at a time, verify replicas catch up).
- Managed services automate much of this, but you still own add-on compatibility, workload readiness, and PDB sanity.

### 15.2 etcd operations (self-managed)

```bash
$ ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    snapshot save /backup/etcd-$(date +%F-%H%M).db
$ etcdctl snapshot status /backup/etcd-2026-12-06-0200.db -w table
$ etcdctl endpoint health --cluster ; etcdctl endpoint status --cluster -w table
$ etcdctl defrag --cluster        # after compaction, one member at a time
```

- Snapshot on a schedule, ship off-cluster, and **test restores** (a restore creates a new cluster identity).
- Watch DB size, `fsync` duration, leader changes, and peer round-trip time. Dedicated fast disks.
- Restoring etcd restores *object state*, not volume data or external resources. Pair with Velero and application backups.

### 15.3 Certificates and credentials

Control plane certificates (kubeadm) expire after one year by default, and a lapse takes the cluster down. `kubeadm certs check-expiration` and `kubeadm certs renew all` (upgrades renew them too). Also track kubelet client/serving certs (rotation enabled), webhook serving certs (cert-manager), and ServiceAccount signing keys.

### 15.4 Add-ons you need to own

CNI, CoreDNS (and NodeLocal DNSCache), metrics-server, CSI drivers and snapshot controller, ingress or Gateway controller, cert-manager, an autoscaler (Cluster Autoscaler/Karpenter), an observability stack, a policy engine, an external secrets integration, and backup tooling. Each has its own upgrade lifecycle and version compatibility matrix. Keep an inventory with owners. Treat "platform add-ons" as a product.

### 15.5 Node management

- Use **node pools** by purpose (general, memory-optimized, GPU, spot/preemptible, system). Taint special pools.
- **Spot/preemptible nodes** cut costs 60-90% but can vanish with about 2 minutes' notice: run only interruption-tolerant workloads there (stateless, multi-replica, checkpointing batch), handle termination notices (aws-node-termination-handler, native graceful node shutdown), and diversify instance types.
- Configure **graceful node shutdown** (`shutdownGracePeriod`) so kubelets evict pods during OS shutdown.
- Reserve resources for the system (`kube-reserved`, `system-reserved`) so a busy pod cannot starve the kubelet.
- Limit pods per node by IP and resource capacity (`maxPods`), and watch CNI IP exhaustion.
- Prefer immutable node images built from a pipeline, with automatic max node lifetime (for example replace nodes every 7-14 days) to ensure patching and clear drift.

### 15.6 Disaster recovery

Decide RTO/RPO per workload tier, then pick a strategy:

- **Rebuild from Git**: with GitOps and infrastructure-as-code, a new cluster can be recreated and reconciled in minutes to hours. Stateless workloads recover automatically. This is the highest-leverage DR investment.
- **Stateful data**: replicate or back up at the data layer (database replication across zones/regions, object storage versioning, Velero plus volume snapshots).
- **Multi-region**: active/active or active/passive across clusters, with global load balancing, data replication, and DNS or anycast failover. Practice failover regularly (game days), since untested failover does not work.
- Keep the *control tools* (Git, CI, registry, secret store, DNS) outside the blast radius of the cluster they manage.

---

## 16. Multi-Tenancy and Cost

### 16.1 Tenancy models

- **Cluster per tenant**: strongest isolation, highest overhead and cost.
- **Namespace per tenant/team** on a shared cluster: efficient, but isolation is only as strong as the policy layered on top.
- **Virtual clusters** (vcluster, Capsule, Kamaji, HNC for hierarchy): per-tenant control plane or tenancy abstractions on shared nodes.

For soft multi-tenancy (teams within one company), namespace per team with these guardrails is the standard baseline:

- RBAC scoped to the namespace (groups from the IdP), no cluster-wide permissions.
- `ResourceQuota` and `LimitRange` per namespace; priority classes by tier.
- Pod Security `restricted`; admission policies (registries, labels, resources, no privileged, no hostPath).
- Default-deny NetworkPolicy with explicit allows.
- Dedicated node pools (taints) for sensitive or noisy tenants.
- Per-tenant observability views and cost allocation labels.
- Restrict who can create Services of type LoadBalancer/NodePort, Ingress hosts (avoid hostname hijacking), and CRDs.

For hostile multi-tenancy (running untrusted code), use sandboxed runtimes (gVisor/Kata), separate node pools or clusters, strict egress controls, and assume container escapes are possible.

### 16.2 Cost control

Typical waste, in order of size:

1. **Over-requested resources**: requests far above real usage reserve nodes that sit idle. Right-size using VPA recommendations or observed p95/p99 usage. This is often the biggest lever (30-60% savings).
2. **Idle environments**: scale non-prod to zero outside business hours (KEDA cron, `kube-downscaler`, or cluster scheduling).
3. **Poor bin-packing / node shapes**: use autoscaling with consolidation (Karpenter), mix instance sizes, and pick shapes matching your CPU:memory ratio.
4. **On-demand where spot would do**: move stateless and batch workloads to spot.
5. **Cross-AZ data transfer**: topology-aware routing, zone-aware client config, and keeping chatty services in the same zone when SLOs allow.
6. **Orphans**: unattached PVs/disks, unused load balancers, old snapshots, leftover namespaces.
7. **Over-retained logs and metrics**: reduce cardinality and retention.

Tooling: OpenCost/Kubecost (allocation by namespace/label), cloud billing exports with tags, Goldilocks (VPA-based rightsizing report). Enforce consistent labels (`team`, `cost-center`, `app`) through admission policy so cost is attributable.

---

## 17. Production Readiness Checklist

### Workload

- Image pinned (tag plus digest), from an approved registry, scanned and signed; no `latest`.
- ≥ 2 replicas (3 for critical), spread across zones with topology spread constraints; a PDB.
- Resource **requests set** (memory request = limit; CPU limit decision made deliberately), based on measured usage.
- Readiness, liveness, and startup probes defined correctly (liveness does not check dependencies).
- Graceful shutdown: handles SIGTERM, `preStop` delay, `terminationGracePeriodSeconds` > drain time; tested under load during a rollout.
- Rolling update strategy tuned (`maxUnavailable`, `maxSurge`, `minReadySeconds`); `progressDeadlineSeconds` set; rollback tested.
- Runs as non-root with `readOnlyRootFilesystem`, dropped capabilities, seccomp `RuntimeDefault`, no privilege escalation; dedicated ServiceAccount with minimal RBAC; token automount off unless needed.
- Config from ConfigMaps; secrets from a secret manager or workload identity; ConfigMap changes trigger rollouts (checksum annotation or hashed names).
- Structured logs to stdout; metrics endpoint; trace propagation; dashboards and SLO-based alerts exist and have been exercised.
- HPA (or KEDA) with sensible min/max and behavior; `replicas` omitted from manifests when an HPA owns it.
- NetworkPolicy: default deny plus explicit allows (and DNS).
- Labels: standard `app.kubernetes.io/*` plus `team`/`cost-center`; owner and runbook annotations.

### Platform

- Managed control plane (or documented HA self-managed) across ≥ 3 zones; etcd backups tested.
- Upgrade cadence defined and exercised; deprecated API scan in CI.
- Add-ons inventoried with owners; CoreDNS scaled, NodeLocal DNS considered; ingress/Gateway HA; cert-manager healthy.
- Autoscaling for nodes with headroom or overprovisioning; node pools by purpose; graceful node shutdown; max node lifetime.
- Pod Security Admission enforced; admission policies for baseline rules; image signature verification.
- RBAC reviewed, no standing cluster-admin for humans (break-glass only), SSO-based access, audit logs shipped and alerted on.
- Resource quotas and limit ranges per namespace; priority classes defined.
- GitOps in place, with drift detection; secrets handled via External Secrets/SOPS; CI has no standing cluster credentials.
- DR plan: rebuild-from-Git rehearsed, data backup restores rehearsed, RTO/RPO documented.
- Cost visibility by team; regular right-sizing review.

---

## 18. Common Pitfalls and Troubleshooting

**Missing or wrong requests.** No requests means BestEffort QoS, bad scheduling, and first to be evicted. Requests far above usage waste money; far below cause noisy-neighbour OOMs and throttling. Measure and tune.

**Memory limit lower than the runtime's heap settings.** JVM `-Xmx` or Node's default heap exceeds the container limit, so the kernel OOM-kills it (exit 137) without a Java/Node error. Size the runtime off the limit (`MaxRAMPercentage`, `--max-old-space-size`, `GOMEMLIMIT`).

**CPU limits causing latency.** Throttling shows up as p99 spikes at low average CPU. Check `container_cpu_cfs_throttled_*`, raise or remove limits for latency-critical services.

**Liveness probe restarts under load.** Probe times out when the app is busy, the kubelet kills it, capacity drops, the remaining pods get more load, and they die too (death spiral). Make liveness trivial and independent, with generous timeouts and thresholds, or omit it.

**Probes hitting dependencies.** A shared database blip marks every pod unready or unhealthy simultaneously. Keep liveness local; for readiness, consider degrading gracefully instead of failing.

**Dropped requests during deploys.** No `preStop` delay, app exits immediately on SIGTERM, or readiness not removed. Add the delay, drain connections, and set `terminationGracePeriodSeconds` appropriately. Also check ingress/mesh idle timeouts versus upstream keep-alive (a classic cause of sporadic 502s: the upstream closes an idle keep-alive connection that the proxy reuses).

**Rollout "succeeds" but the app is broken.** Readiness probe is too weak (always 200). Make readiness reflect true ability to serve, and add smoke tests plus canary analysis.

**Selector mismatch.** A Service selector or NetworkPolicy label does not match pods, giving empty endpoints. Always verify with `kubectl get endpointslices` and `--show-labels`.

**Immutable field errors.** Deployment selector, Job template, StatefulSet `volumeClaimTemplates`, and Service `clusterIP` cannot be updated. Delete and recreate (with `--cascade=orphan` to keep pods when safe), or plan for blue/green.

**`latest` tag and `imagePullPolicy`.** Non-deterministic deployments and surprise upgrades on pod restart. Pin tags or digests.

**ConfigMap change not applied.** Env vars never refresh; mounted files refresh slowly (never with `subPath`); no rollout is triggered. Use checksum annotations or generated hashed names.

**PVC stuck Pending or multi-attach errors.** Wrong StorageClass, `Immediate` binding in the wrong zone, quota, driver issues, or an RWO volume still attached to a dead node (wait for detach, or use the force-detach/out-of-service taint procedure). Check `kubectl describe pvc` and CSI controller logs.

**Data loss from reclaim policy.** Deleting a PVC/namespace/Helm release with `reclaimPolicy: Delete` destroys the volume. Use `Retain` for critical data, snapshots, and backups; protect with admission policies.

**DNS issues under load.** CoreDNS saturated, `ndots:5` amplification, conntrack races on UDP. Scale CoreDNS, deploy NodeLocal DNSCache, use FQDNs with trailing dots, and reduce lookups.

**Unbalanced gRPC/HTTP2 load.** Connection-level balancing pins clients to old pods after scale-out. Use headless services with client-side balancing, a mesh/L7 proxy, or connection max age.

**`kubectl delete --force` misuse.** Removes the API object without confirming the process stopped, which can leave duplicates, especially for StatefulSets. Only after confirming the node is down or fenced.

**Webhooks taking down the cluster.** A down admission webhook with `failurePolicy: Fail` blocks pod creation everywhere. Exclude system namespaces and the webhook's own namespace, run HA, and keep timeouts short.

**Namespace stuck Terminating.** Finalizers on remaining resources, or an unavailable API service (often a stale metrics or webhook APIService). Fix the dependency rather than editing finalizers away blindly.

**Noisy `Evicted` pods.** Evicted pods linger as `Failed` objects until cleaned (the pod GC threshold). Investigate the node-pressure cause; clean with `kubectl delete pod --field-selector=status.phase==Failed`.

**IP exhaustion.** Cloud CNIs consume subnet IPs per pod. Plan CIDRs generously, use prefix delegation or secondary CIDRs, and monitor available IPs.

**Too many Services of type LoadBalancer.** Cost and quota. Consolidate behind a shared Ingress/Gateway.

**Using the cluster as a pet.** Hand-edited resources, `kubectl edit` in prod, snowflake nodes. Drive everything from Git, and make nodes replaceable.

**Skipping upgrades.** Falling behind means bigger, riskier jumps and lost security fixes. Upgrade regularly, one minor at a time.

**Treating namespaces as security boundaries.** Without RBAC, quotas, PSA, NetworkPolicy, and admission policy, namespaces isolate only names.

**Secrets in Git or in env vars everywhere.** Use external secret managers and workload identity. Rotate anything that has ever leaked.

---

## 19. Cheat Sheet

### 19.1 kubectl

```bash
# Context
kubectl config get-contexts | use-context NAME | set-context --current --namespace=NS
kubectl get ns ; kubectl api-resources ; kubectl explain RESOURCE.field

# Inspect
kubectl get pods -A -o wide --show-labels
kubectl get pod NAME -o yaml
kubectl describe pod NAME ; kubectl describe node NAME
kubectl get events -n NS --sort-by=.lastTimestamp
kubectl top pods -A --sort-by=memory ; kubectl top nodes

# Logs / exec / network
kubectl logs -f POD -c CONTAINER --previous --since=1h --tail=200
kubectl logs -l app=api --all-containers --prefix
kubectl exec -it POD -- sh
kubectl port-forward svc/NAME LOCAL:REMOTE
kubectl debug -it POD --image=nicolaka/netshoot --target=CONTAINER
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- sh

# Change
kubectl apply -f DIR/ [--server-side] ; kubectl diff -f DIR/
kubectl delete -f FILE ; kubectl delete pod -l app=api
kubectl scale deploy/NAME --replicas=N
kubectl set image deploy/NAME CONTAINER=IMAGE:TAG
kubectl rollout status|history|undo|restart deploy/NAME
kubectl label|annotate RESOURCE NAME key=value [--overwrite]
kubectl cordon|drain|uncordon NODE
kubectl taint nodes NODE key=value:NoSchedule        # remove with key=value:NoSchedule-

# Access and policy
kubectl auth can-i VERB RESOURCE [-n NS] [--as=USER]
kubectl auth can-i --list -n NS
kubectl create role|rolebinding|clusterrole|clusterrolebinding ...   # (use --dry-run=client -o yaml to scaffold)

# Generate YAML scaffolds
kubectl create deployment api --image=IMG --replicas=3 --dry-run=client -o yaml
kubectl create configmap NAME --from-file=app.yaml --dry-run=client -o yaml
kubectl expose deploy/api --port=80 --target-port=8080 --dry-run=client -o yaml
```

### 19.2 Workload spec template (production baseline)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels: { app.kubernetes.io/name: api }
spec:
  replicas: 3
  revisionHistoryLimit: 5
  progressDeadlineSeconds: 600
  minReadySeconds: 10
  selector: { matchLabels: { app.kubernetes.io/name: api } }
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 }
  template:
    metadata:
      labels: { app.kubernetes.io/name: api }
    spec:
      serviceAccountName: api
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 45
      priorityClassName: business-critical
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector: { matchLabels: { app.kubernetes.io/name: api } }
      containers:
        - name: api
          image: registry.example.com/team/api@sha256:<digest>
          ports: [{ name: http, containerPort: 8080 }]
          envFrom: [{ configMapRef: { name: api-config } }]
          resources:
            requests: { cpu: 250m, memory: 384Mi }
            limits:   { memory: 384Mi }
          startupProbe:   { httpGet: { path: /startupz, port: http }, periodSeconds: 5, failureThreshold: 30 }
          readinessProbe: { httpGet: { path: /readyz,   port: http }, periodSeconds: 5 }
          livenessProbe:  { httpGet: { path: /livez,    port: http }, periodSeconds: 10, failureThreshold: 3 }
          lifecycle:
            preStop: { sleep: { seconds: 10 } }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: [ALL] }
          volumeMounts: [{ name: tmp, mountPath: /tmp }]
      volumes:
        - { name: tmp, emptyDir: { sizeLimit: 64Mi } }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: api }
spec:
  maxUnavailable: 1
  selector: { matchLabels: { app.kubernetes.io/name: api } }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: api }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 65 } }
```

### 19.3 Quick diagnostics decision tree

- Pod `Pending` -> `describe pod` -> `FailedScheduling`? Fix resources/taints/affinity/PVC. `ContainerCreating`? Check image pull, mounts, CNI.
- Pod `CrashLoopBackOff` -> `logs --previous` + exit code -> app error, OOM (137), bad command (126/127), or liveness kill.
- Pod Running, not Ready -> readiness probe path/port, app startup, dependency.
- Service unreachable -> endpoints empty? (selector/readiness) -> port mapping -> app bound to 0.0.0.0? -> NetworkPolicy -> DNS.
- Rollout stuck -> new ReplicaSet events (quota, PSA, admission), new pod state, PDB/capacity.
- Node `NotReady` -> `describe node`, kubelet logs, disk/memory pressure, CNI, cloud instance health.
- Everything slow -> API server latency/APF, etcd fsync, CoreDNS, node saturation, CPU throttling.

### 19.4 Ten rules to remember

1. Kubernetes is a set of reconciliation loops over declared state. When something is stuck, find which controller has not acted, and read its events.
2. Requests drive scheduling, limits drive enforcement. Set memory requests = limits; treat CPU limits as a latency trade-off.
3. Readiness gates traffic and rollouts, liveness restarts. Never make liveness depend on dependencies.
4. Graceful shutdown (SIGTERM handling, `preStop` delay, adequate grace period) is what makes rolling updates zero-downtime.
5. Spread replicas across zones (topology spread), protect them with PDBs, and keep capacity for surge and zone loss.
6. Services load-balance connections, not requests. Long-lived HTTP/2 and gRPC need extra care.
7. Default network is open. Add default-deny NetworkPolicy (with a CNI that enforces it), and plan CIDRs up front.
8. Least privilege everywhere: RBAC, ServiceAccounts, Pod Security `restricted`, workload identity instead of static secrets.
9. Git is the source of truth. Use GitOps, build once, promote digests, and keep CI free of cluster credentials.
10. Upgrade often, back up etcd and data (and rehearse restores), and be able to rebuild the cluster from code.

### 19.5 Further reading

- Kubernetes documentation: kubernetes.io/docs (concepts, tasks, reference, and the API deprecation guide).
- Kubernetes Enhancement Proposals (KEPs): github.com/kubernetes/enhancements, the authoritative source for feature status and rationale.
- "Kubernetes in Action" (Marko Lukša), "Programming Kubernetes" (Hausenblas and Schimanski), "Production Kubernetes" (Rosso et al.), "Kubernetes Patterns" (Ibryam and Huß).
- Gateway API: gateway-api.sigs.k8s.io; Cilium, Calico, and Istio documentation for networking and mesh.
- Security: CIS Kubernetes Benchmark, NSA/CISA Kubernetes Hardening Guide, OWASP Kubernetes Top Ten, the Pod Security Standards.
- Operations: the SIG-Scalability and SIG-Node documentation, the etcd operations guide, and the Karpenter and Cluster Autoscaler docs.
