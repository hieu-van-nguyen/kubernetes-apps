# 300 Small Kubernetes Examples

A hands-on companion to `KUBERNETES_GUIDE.md`. Each example has a goal, a minimal snippet, and one thing to observe. Do them in order the first time, then use the table of contents as a lookup.

## Table of Contents

- [Cluster and kubectl basics](#cluster-and-kubectl-basics): examples 1-25
- [Pods](#pods): examples 26-56
- [Probes, lifecycle, and init containers](#probes-lifecycle-and-init-containers): examples 57-76
- [Deployments and rollouts](#deployments-and-rollouts): examples 77-101
- [ConfigMaps and Secrets](#configmaps-and-secrets): examples 102-127
- [Services and DNS](#services-and-dns): examples 128-150
- [Ingress, Gateway API, and NetworkPolicy](#ingress-gateway-api-and-networkpolicy): examples 151-170
- [Storage](#storage): examples 171-189
- [Scheduling](#scheduling): examples 190-214
- [Resources, quotas, autoscaling, and disruption](#resources-quotas-autoscaling-and-disruption): examples 215-232
- [Jobs, CronJobs, DaemonSets, and StatefulSets](#jobs-cronjobs-daemonsets-and-statefulsets): examples 233-255
- [RBAC and security](#rbac-and-security): examples 256-273
- [Debugging and operations](#debugging-and-operations): examples 274-287
- [Kustomize and Helm](#kustomize-and-helm): examples 288-294
- [Extending the API](#extending-the-api): examples 295-300

## How to use these examples

- Create a local cluster first (kind or minikube; see `minikube.md`). Use a throwaway cluster, not a shared one.
- Most examples use a namespace called `lab`. Create it in example 4 and set it as your default in example 3.
- YAML snippets are applied with `kubectl apply -f -` using a heredoc, or saved to a file of your choice. Clean up with `kubectl delete ns lab` when you finish a category.
- Images are real, public, pinned tags (`busybox:1.36`, `nginxinc/nginx-unprivileged:1.27-alpine`, `hashicorp/http-echo:1.0`, `curlimages/curl:8.8.0`, `redis:7.2-alpine`, `postgres:16.4-alpine`). Tags may change over time. Substitute a version you have vetted.
- The snippets are deliberately minimal for learning. Most omit `securityContext`, resource requests, and probes unless the example is about them. The production baseline is in `KUBERNETES_GUIDE.md` section 19.2. The security category here shows the hardening settings individually.
- Passwords in examples are placeholders (`change-me`). Never reuse them.
- Examples build on each other within a category (for instance, the `web` Deployment and Service). Where an example leaves behind something that breaks later ones, such as quotas or NetworkPolicies, it says how to clean up.
- Targets Kubernetes 1.30+. None of these examples were executed while writing; if one fails, read the error, run `kubectl explain` on the field, and check your cluster version.

## Cluster and kubectl basics

### 1. Check client and server versions
Confirm kubectl can reach the cluster and see the version skew.
```bash
kubectl version
```
Observe: client and server versions should be within one minor of each other.

### 2. List and switch contexts
See which clusters kubectl knows about.
```bash
kubectl config get-contexts
kubectl config current-context
```
Observe: the `*` marks the active context. Always check it before a destructive command.

### 3. Set a default namespace
Stop typing `-n lab` on every command.
```bash
kubectl config set-context --current --namespace=lab
kubectl config view --minify | grep namespace
```
Observe: the namespace is stored in the current context.

### 4. Create a namespace
Create the namespace used throughout this file.
```bash
kubectl create namespace lab
kubectl get namespace lab
```
Observe: status `Active`.

### 5. List nodes with details
See node IPs, OS image, kernel, and container runtime.
```bash
kubectl get nodes -o wide
```
Observe: the CONTAINER-RUNTIME column shows containerd, cri-o, or docker.

### 6. Describe a node
See capacity, allocatable resources, taints, and conditions.
```bash
kubectl describe node "$(kubectl get nodes -o name | head -1)"
```
Observe: `Allocatable` is smaller than `Capacity`, and `Conditions` includes `Ready`.

### 7. Discover resource types
List every resource the API server serves.
```bash
kubectl api-resources --namespaced=true | head -20
kubectl api-resources --namespaced=false | head -20
```
Observe: the SHORTNAMES column (`po`, `svc`, `deploy`) saves typing.

### 8. Read built-in schema docs
Ask the cluster what a field means.
```bash
kubectl explain pod.spec.containers.livenessProbe
kubectl explain deployment.spec.strategy.rollingUpdate
```
Observe: the field list matches your cluster version, not a web page.

### 9. List API versions
See which API groups and versions exist.
```bash
kubectl api-versions | sort | head -30
```
Observe: groups such as `apps/v1`, `batch/v1`, `networking.k8s.io/v1`.

### 10. Look at control plane pods
See the components that run Kubernetes itself.
```bash
kubectl get pods -n kube-system -o wide
```
Observe: CoreDNS, kube-proxy, and (on kubeadm clusters) etcd, apiserver, scheduler, controller-manager.

### 11. Show cluster endpoints
Find the API server and CoreDNS addresses.
```bash
kubectl cluster-info
```
Observe: the API server URL that kubeconfig points at.

### 12. Output as YAML
Inspect the full stored object.
```bash
kubectl get node -o yaml | head -40
```
Observe: `metadata`, `spec`, and `status` sections.

### 13. Extract a field with JSONPath
Print only the Kubernetes version of each node.
```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.nodeInfo.kubeletVersion}{"\n"}{end}'
```
Observe: one line per node.

### 14. Choose custom columns
Build your own table view.
```bash
kubectl get pods -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,NODE:.spec.nodeName
```
Observe: only the columns you named.

### 15. Sort output
Sort pods by creation time.
```bash
kubectl get pods -A --sort-by=.metadata.creationTimestamp
```
Observe: oldest first.

### 16. Filter with a field selector
Show only pods that are not running.
```bash
kubectl get pods -A --field-selector=status.phase!=Running
```
Observe: Completed or failed pods appear; an empty result is fine.

### 17. Watch changes live
Keep a live view while you act in another terminal.
```bash
kubectl get pods -n lab -w
```
Observe: each state change prints a new line. Press Ctrl-C to stop.

### 18. Generate YAML without creating anything
Use a client dry run as a YAML scaffold.
```bash
kubectl create deployment web --image=nginxinc/nginx-unprivileged:1.27-alpine --replicas=2 --dry-run=client -o yaml
```
Observe: a complete Deployment manifest is printed and nothing is created.

### 19. Validate against the live API server
Catch errors that client-side checks miss.
```bash
kubectl create deployment web --image=nginxinc/nginx-unprivileged:1.27-alpine -n lab --dry-run=server -o yaml | head -20
```
Observe: the output includes server-side defaults, and the command fails if admission or validation rejects the object.

### 20. Preview a change with diff
Compare a manifest with the live object before applying.
```bash
kubectl diff -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo
  namespace: lab
data:
  greeting: hello
EOF
```
Observe: a `+` diff because the object does not exist yet. Exit code 1 means differences were found.

### 21. Apply from stdin
Create objects from a heredoc.
```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo
  namespace: lab
data:
  greeting: hello
EOF
kubectl get cm demo -n lab
```
Observe: `configmap/demo created`; re-running says `unchanged`.

### 22. Read events
Events explain most failures.
```bash
kubectl get events -n lab --sort-by=.lastTimestamp
```
Observe: the newest events are last. Events expire after about an hour.

### 23. Check your permissions
Ask the API server whether you may do something.
```bash
kubectl auth can-i create deployments -n lab
kubectl auth can-i '*' '*'
```
Observe: `yes` or `no`. On a local cluster you are usually cluster-admin.

### 24. Delete by label
Remove several objects at once.
```bash
kubectl delete pods -n lab -l app=demo
```
Observe: only objects with `app=demo` are deleted; `No resources found` if none match.

### 25. Wait for a condition
Block a script until something is ready.
```bash
kubectl wait --for=condition=Ready pod/some-pod -n lab --timeout=60s
```
Observe: exits 0 when ready, non-zero on timeout. Use this in place of `sleep`.

## Pods

### 26. Run the simplest pod
Start one nginx pod imperatively.
```bash
kubectl run web --image=nginxinc/nginx-unprivileged:1.27-alpine -n lab
kubectl get pod web -n lab
```
Observe: `STATUS` goes `ContainerCreating` then `Running`.

### 27. Pod from YAML
The declarative equivalent of the previous example.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-yaml
  namespace: lab
  labels:
    app: web
spec:
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:1.27-alpine
      ports:
        - containerPort: 8080
```
Observe: `kubectl apply -f` creates it; the port is documentation only.

### 28. Read pod logs
See container stdout.
```bash
kubectl logs web -n lab
kubectl logs web -n lab --tail=5 --timestamps
```
Observe: nginx start-up lines.

### 29. Run a command in a pod
Open a shell inside the container.
```bash
kubectl exec -it web -n lab -- sh
```
Observe: you get a prompt inside the container's filesystem. Type `exit` to leave.

### 30. Port-forward to a pod
Reach a pod from your laptop.
```bash
kubectl port-forward pod/web 8080:8080 -n lab
curl -s localhost:8080 | head -5
```
Observe: the nginx welcome page. Run curl in a second terminal.

### 31. Two containers in one pod
Containers in a pod share a network namespace.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: two
  namespace: lab
spec:
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:1.27-alpine
    - name: client
      image: curlimages/curl:8.8.0
      command: ["sh", "-c", "sleep 3600"]
```
Observe: `kubectl exec two -c client -n lab -- curl -s localhost:8080` reaches nginx over localhost.

### 32. Share files with emptyDir
Two containers exchange files through a shared volume.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared
  namespace: lab
spec:
  volumes:
    - name: scratch
      emptyDir: {}
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c", "while true; do date > /data/now; sleep 2; done"]
      volumeMounts: [{ name: scratch, mountPath: /data }]
    - name: reader
      image: busybox:1.36
      command: ["sh", "-c", "while true; do cat /data/now; sleep 2; done"]
      volumeMounts: [{ name: scratch, mountPath: /data }]
```
Observe: `kubectl logs shared -c reader -n lab` prints timestamps written by the other container.

### 33. Set environment variables
Pass configuration with `env`.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-demo
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo $GREETING from $WHO"]
      env:
        - { name: GREETING, value: hello }
        - { name: WHO, value: kubernetes }
```
Observe: `kubectl logs env-demo -n lab` prints `hello from kubernetes`.

### 34. Override command and args
`command` replaces the image ENTRYPOINT, `args` replaces CMD.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: args-demo
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["echo"]
      args: ["one", "two", "three"]
```
Observe: the logs show `one two three`. Note the naming differs from Docker's ENTRYPOINT/CMD only in words, not meaning.

### 35. Labels and annotations
Labels select; annotations describe.
```bash
kubectl run labeled --image=busybox:1.36 -n lab --labels="app=demo,tier=test" --command -- sleep 3600
kubectl annotate pod labeled -n lab owner=team-a
kubectl get pod labeled -n lab --show-labels
```
Observe: labels are visible in the table; annotations appear in `kubectl describe`.

### 36. A pod that runs once
`restartPolicy: Never` stops Kubernetes restarting a finished container.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: once
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo done"]
```
Observe: status ends as `Completed`.

### 37. Watch a crash loop
A container that exits with an error is restarted with backoff.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo failing; exit 1"]
```
Observe: status cycles `Error` and `CrashLoopBackOff`; `kubectl logs crash -n lab --previous` shows the last run.

### 38. Trigger ImagePullBackOff
See what a wrong image name looks like.
```bash
kubectl run badimg --image=busybox:does-not-exist -n lab
kubectl describe pod badimg -n lab | tail -8
```
Observe: events say `Failed to pull image` and the status becomes `ImagePullBackOff`.

### 39. Trigger OOMKilled
Exceed a memory limit on purpose.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "head -c 200m /dev/zero | tail"]
      resources:
        limits:
          memory: 50Mi
```
Observe: `kubectl get pod oom -n lab -o jsonpath='{.status.containerStatuses[0].state.terminated.reason}'` prints `OOMKilled` (exit code 137).

### 40. Set a working directory
Control where the process starts.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: workdir
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      workingDir: /tmp
      command: ["pwd"]
```
Observe: logs print `/tmp`.

### 41. Expose pod metadata as env vars
The downward API gives a pod its own name and IP.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: whoami
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo $POD_NAME $POD_IP $NODE_NAME"]
      env:
        - name: POD_NAME
          valueFrom: { fieldRef: { fieldPath: metadata.name } }
        - name: POD_IP
          valueFrom: { fieldRef: { fieldPath: status.podIP } }
        - name: NODE_NAME
          valueFrom: { fieldRef: { fieldPath: spec.nodeName } }
```
Observe: logs print the pod name, IP, and node.

### 42. Expose labels as a file
The downward API can also mount metadata as files.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: labels-file
  namespace: lab
  labels:
    app: demo
    version: v1
spec:
  restartPolicy: Never
  volumes:
    - name: podinfo
      downwardAPI:
        items:
          - path: labels
            fieldRef: { fieldPath: metadata.labels }
  containers:
    - name: c
      image: busybox:1.36
      command: ["cat", "/etc/podinfo/labels"]
      volumeMounts: [{ name: podinfo, mountPath: /etc/podinfo }]
```
Observe: logs list `app="demo"` and `version="v1"`.

### 43. Control image pull behaviour
`IfNotPresent` reuses a cached image; `Always` re-checks the registry.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pullpolicy
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      imagePullPolicy: IfNotPresent
      command: ["sleep", "3600"]
```
Observe: events show `already present on machine` on a node that has the image. Without a tag or with `:latest`, the default becomes `Always`.

### 44. Add custom hosts entries
Inject lines into the pod's `/etc/hosts`.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostaliases
  namespace: lab
spec:
  restartPolicy: Never
  hostAliases:
    - ip: "10.1.2.3"
      hostnames: ["legacy.example.com"]
  containers:
    - name: c
      image: busybox:1.36
      command: ["cat", "/etc/hosts"]
```
Observe: the logs include `10.1.2.3 legacy.example.com`.

### 45. Share the process namespace
Let containers in a pod see each other's processes.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shareproc
  namespace: lab
spec:
  shareProcessNamespace: true
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
    - name: debug
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `kubectl exec shareproc -c debug -n lab -- ps` lists the `app` container's `sleep` process.

### 46. Tune graceful shutdown time
Give a pod a shorter or longer SIGTERM-to-SIGKILL window.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: grace
  namespace: lab
spec:
  terminationGracePeriodSeconds: 5
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "trap '' TERM; sleep 3600"]
```
Observe: `kubectl delete pod grace -n lab` takes about 5 seconds because the process ignores SIGTERM and is then killed.

### 47. Debug with an ephemeral container
Attach a toolbox container to a running pod.
```bash
kubectl debug -it web -n lab --image=busybox:1.36 --target=web
```
Observe: you get a shell with access to the target container's process namespace. The container stays in the pod until the pod is deleted.

### 48. Copy files in and out
Move a file between laptop and pod.
```bash
echo hello > /tmp/hello.txt
kubectl cp /tmp/hello.txt lab/web:/tmp/hello.txt
kubectl exec web -n lab -- cat /tmp/hello.txt
```
Observe: the file contents. `kubectl cp` needs `tar` inside the container.

### 49. Run a throwaway pod
Test something from inside the cluster and clean up automatically.
```bash
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -n lab -- nslookup kubernetes.default
```
Observe: DNS resolves the API server service; the pod is deleted when the command exits.

### 50. Set resource requests and limits
The scheduler uses requests; the kubelet enforces limits.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sized
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
      resources:
        requests: { cpu: 100m, memory: 64Mi }
        limits: { memory: 128Mi }
```
Observe: `kubectl get pod sized -n lab -o jsonpath='{.status.qosClass}'` prints `Burstable`.

### 51. See that a bare pod is not replaced
Pods without a controller stay deleted.
```bash
kubectl run lonely --image=busybox:1.36 -n lab --command -- sleep 3600
kubectl delete pod lonely -n lab
kubectl get pod lonely -n lab
```
Observe: `NotFound`. A Deployment would have created a replacement.

### 52. Put a deadline on a pod
Kill a pod that runs too long.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: deadline
  namespace: lab
spec:
  activeDeadlineSeconds: 10
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: after about 10 seconds the pod becomes `Failed` with reason `DeadlineExceeded`.

### 53. Use a specific service account
Pods run as a ServiceAccount; the default is `default`.
```bash
kubectl create serviceaccount reader -n lab
kubectl run sa-demo --image=busybox:1.36 -n lab --overrides='{"spec":{"serviceAccountName":"reader"}}' --command -- sleep 3600
kubectl get pod sa-demo -n lab -o jsonpath='{.spec.serviceAccountName}'
```
Observe: prints `reader`.

### 54. Turn off the service account token
Pods that never call the API should not carry a token.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-token
  namespace: lab
spec:
  automountServiceAccountToken: false
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `kubectl exec no-token -n lab -- ls /var/run/secrets/kubernetes.io` fails because the directory is absent.

### 55. Print a pod's final status
Read why and how a container ended.
```bash
kubectl get pod once -n lab -o jsonpath='{.status.containerStatuses[0].state}'
```
Observe: a `terminated` block with `exitCode`, `reason`, and timestamps.

### 56. Override DNS settings
Change the resolver search behaviour for one pod.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-conf
  namespace: lab
spec:
  restartPolicy: Never
  dnsConfig:
    options:
      - { name: ndots, value: "1" }
  containers:
    - name: c
      image: busybox:1.36
      command: ["cat", "/etc/resolv.conf"]
```
Observe: logs show `options ndots:1` instead of the default 5.

## Probes, lifecycle, and init containers

### 57. Add a readiness probe
A pod receives Service traffic only after it is Ready.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ready-demo
  namespace: lab
spec:
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:1.27-alpine
      readinessProbe:
        httpGet: { path: /, port: 8080 }
        periodSeconds: 5
```
Observe: `READY` shows `0/1` briefly, then `1/1`.

### 58. Make a readiness probe fail
Watch a pod stay NotReady without restarting.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: never-ready
  namespace: lab
spec:
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:1.27-alpine
      readinessProbe:
        httpGet: { path: /missing, port: 8080 }
        periodSeconds: 3
```
Observe: `0/1` forever with `0` restarts; `describe` shows `Readiness probe failed: HTTP probe failed with statuscode: 404`.

### 59. Add a liveness probe that kills the container
A failing liveness probe makes the kubelet restart the container.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: live-demo
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "touch /tmp/ok; sleep 20; rm /tmp/ok; sleep 3600"]
      livenessProbe:
        exec: { command: ["cat", "/tmp/ok"] }
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 2
```
Observe: after about 30 seconds the `RESTARTS` column increments.

### 60. Use a startup probe for slow starters
Give a slow application time before liveness begins.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-demo
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "sleep 15; touch /tmp/started; sleep 3600"]
      startupProbe:
        exec: { command: ["cat", "/tmp/started"] }
        periodSeconds: 3
        failureThreshold: 20
      livenessProbe:
        exec: { command: ["cat", "/tmp/started"] }
        periodSeconds: 5
```
Observe: no restarts, even though the file appears only after 15 seconds.

### 61. TCP probe
Check that a port accepts connections.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tcp-probe
  namespace: lab
spec:
  containers:
    - name: redis
      image: redis:7.2-alpine
      readinessProbe:
        tcpSocket: { port: 6379 }
        periodSeconds: 5
```
Observe: the pod becomes Ready once Redis listens.

### 62. Exec probe
Run a command inside the container as the check.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: exec-probe
  namespace: lab
spec:
  containers:
    - name: redis
      image: redis:7.2-alpine
      readinessProbe:
        exec: { command: ["redis-cli", "ping"] }
        periodSeconds: 5
```
Observe: Ready only when `redis-cli ping` returns `PONG` and exit code 0.

### 63. gRPC probe
Probe a gRPC health endpoint natively.
```yaml
# Fragment of a container spec for a service implementing grpc.health.v1
readinessProbe:
  grpc:
    port: 9000
  periodSeconds: 10
```
Observe: no `grpc_health_probe` binary is needed in the image. This is a fragment, not a runnable pod.

### 64. Run an init container
Init containers run to completion before the app starts.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
  namespace: lab
spec:
  initContainers:
    - name: prepare
      image: busybox:1.36
      command: ["sh", "-c", "echo ready > /work/status; sleep 5"]
      volumeMounts: [{ name: work, mountPath: /work }]
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "cat /work/status; sleep 3600"]
      volumeMounts: [{ name: work, mountPath: /work }]
  volumes:
    - name: work
      emptyDir: {}
```
Observe: status passes through `Init:0/1`, then `Running`; app logs print `ready`.

### 65. Wait for a dependency with an init container
Hold the pod until a Service resolves.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wait-dns
  namespace: lab
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ["sh", "-c", "until nslookup db.lab.svc.cluster.local; do echo waiting; sleep 2; done"]
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: the pod stays in `Init:0/1` until a Service named `db` exists in `lab`. Create a Service named `db` in `lab` (see the Services section) to release it.

### 66. Fail an init container
A failing init container blocks the app and is retried.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-fail
  namespace: lab
spec:
  initContainers:
    - name: bad
      image: busybox:1.36
      command: ["sh", "-c", "exit 1"]
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: status `Init:CrashLoopBackOff`; the app container never starts.

### 67. Run a native sidecar
An init container with `restartPolicy: Always` keeps running beside the app (1.29+ beta, enabled by default; GA in later versions).
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-demo
  namespace: lab
spec:
  initContainers:
    - name: log-tail
      image: busybox:1.36
      restartPolicy: Always
      command: ["sh", "-c", "while true; do echo sidecar alive; sleep 5; done"]
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `kubectl get pod sidecar-demo -n lab` shows `2/2` ready; the sidecar starts before the app.

### 68. Run a postStart hook
Execute a command right after the container starts.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: poststart
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
      lifecycle:
        postStart:
          exec: { command: ["sh", "-c", "echo started > /tmp/hook"] }
```
Observe: `kubectl exec poststart -n lab -- cat /tmp/hook` prints `started`.

### 69. Run a preStop hook
Delay shutdown so Service endpoint removal can propagate.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: prestop
  namespace: lab
spec:
  terminationGracePeriodSeconds: 20
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
      lifecycle:
        preStop:
          exec: { command: ["sleep", "5"] }
```
Observe: `kubectl delete pod prestop -n lab` takes at least 5 seconds.

### 70. Handle SIGTERM in a shell script
A well-behaved container exits cleanly on SIGTERM.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sigterm
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "trap 'echo got SIGTERM; exit 0' TERM; while true; do sleep 1; done"]
```
Observe: `time kubectl delete pod sigterm -n lab` returns in about a second instead of 30, because the process exits on SIGTERM.

### 71. Observe exit codes
Different exits map to different statuses.
```bash
kubectl run exit42 --image=busybox:1.36 -n lab --restart=Never --command -- sh -c "exit 42"
kubectl get pod exit42 -n lab -o jsonpath='{.status.containerStatuses[0].state.terminated.exitCode}'
```
Observe: prints `42`; the pod phase is `Failed`.

### 72. Restart on failure only
`OnFailure` restarts a failing container but not a successful one.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: onfailure
  namespace: lab
spec:
  restartPolicy: OnFailure
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo try; exit 1"]
```
Observe: restarts accumulate with exponential backoff.

### 73. Show probe settings of a running pod
Verify what the cluster actually stored.
```bash
kubectl get pod live-demo -n lab -o jsonpath='{.spec.containers[0].livenessProbe}'
```
Observe: JSON with defaults such as `timeoutSeconds: 1` filled in.

### 74. Block until a pod is Ready in a script
Combine apply and wait.
```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: waiter
  namespace: lab
spec:
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:1.27-alpine
      readinessProbe:
        httpGet: { path: /, port: 8080 }
EOF
kubectl wait --for=condition=Ready pod/waiter -n lab --timeout=60s
```
Observe: the second command returns only when the readiness probe passes.

### 75. Read pod conditions
See the stages a pod went through.
```bash
kubectl get pod waiter -n lab -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
```
Observe: `PodScheduled`, `Initialized`, `ContainersReady`, `Ready` (and `PodReadyToStartContainers` on newer versions).

### 76. Compare QoS classes
Requests and limits decide eviction order.
```bash
kubectl run besteffort --image=busybox:1.36 -n lab --command -- sleep 3600
kubectl get pod besteffort -n lab -o jsonpath='{.status.qosClass}'
```
Observe: `BestEffort`. Compare with `Burstable` (requests and limits set differently) and `Guaranteed` (requests equal limits) in the resource examples.

## Deployments and rollouts

### 77. Create a Deployment
Manage replicated, self-healing pods.
```bash
kubectl create deployment web --image=nginxinc/nginx-unprivileged:1.27-alpine --replicas=3 -n lab
kubectl get deploy,rs,pods -n lab
```
Observe: one Deployment, one ReplicaSet, three pods with generated names.

### 78. Deployment from YAML
The declarative form with labels and a selector.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: lab
spec:
  replicas: 3
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.27-alpine
          ports: [{ containerPort: 8080 }]
```
Observe: `spec.selector` must match the template labels, otherwise the API rejects it.

### 79. Scale a Deployment
Change the replica count.
```bash
kubectl scale deployment web --replicas=5 -n lab
kubectl get pods -n lab -l app=web
```
Observe: two new pods appear within seconds.

### 80. Self-healing
Delete a pod and watch the ReplicaSet replace it.
```bash
kubectl delete "$(kubectl get pod -n lab -l app=web -o name | head -1)" -n lab
kubectl get pods -n lab -l app=web -w
```
Observe: a replacement pod is created immediately to restore the desired count.

### 81. Update an image
Trigger a rolling update.
```bash
kubectl set image deployment/web web=nginxinc/nginx-unprivileged:1.27.1-alpine -n lab
kubectl rollout status deployment/web -n lab
```
Observe: new pods start while old ones terminate gradually.

### 82. View rollout history
List revisions kept for rollback.
```bash
kubectl rollout history deployment/web -n lab
kubectl rollout history deployment/web -n lab --revision=2
```
Observe: each pod-template change is a revision.

### 83. Roll back
Return to the previous revision.
```bash
kubectl rollout undo deployment/web -n lab
kubectl rollout status deployment/web -n lab
```
Observe: the older image returns; the revision number moves forward.

### 84. Pause and resume a rollout
Batch several changes into one rollout.
```bash
kubectl rollout pause deployment/web -n lab
kubectl set image deployment/web web=nginxinc/nginx-unprivileged:1.27-alpine -n lab
kubectl set env deployment/web -n lab APP_MODE=test
kubectl rollout resume deployment/web -n lab
```
Observe: nothing rolls out while paused, then a single rollout starts on resume.

### 85. Rolling restart
Recreate all pods without changing the image.
```bash
kubectl rollout restart deployment/web -n lab
```
Observe: new ReplicaSet appears; the template annotation `kubectl.kubernetes.io/restartedAt` changes.

### 86. Tune surge and unavailability
Control how fast a rollout goes.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-tuned
  namespace: lab
spec:
  replicas: 4
  selector:
    matchLabels: { app: web-tuned }
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels: { app: web-tuned }
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.27-alpine
```
Observe: during an update there are never fewer than 4 ready pods and at most 5 in total.

### 87. Use the Recreate strategy
Stop all old pods before starting new ones.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-recreate
  namespace: lab
spec:
  replicas: 2
  strategy:
    type: Recreate
  selector:
    matchLabels: { app: web-recreate }
  template:
    metadata:
      labels: { app: web-recreate }
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.27-alpine
```
Observe: a change causes brief downtime; use it only when two versions cannot coexist.

### 88. Slow rollout with minReadySeconds
Require each new pod to stay Ready before counting it available.
```bash
kubectl patch deployment web -n lab -p '{"spec":{"minReadySeconds":15}}'
kubectl set env deployment/web -n lab TRIGGER=1
kubectl rollout status deployment/web -n lab
```
Observe: the rollout takes noticeably longer, giving a chance to catch early crashes.

### 89. Detect a stuck rollout
A broken image stalls instead of taking everything down.
```bash
kubectl set image deployment/web web=nginxinc/nginx-unprivileged:no-such-tag -n lab
kubectl rollout status deployment/web -n lab --timeout=45s
kubectl get pods -n lab -l app=web
```
Observe: one new pod in `ImagePullBackOff` while old pods keep serving. Roll back with `kubectl rollout undo`.

### 90. Set a progress deadline
Mark a rollout failed after a time limit.
```bash
kubectl patch deployment web -n lab -p '{"spec":{"progressDeadlineSeconds":60}}'
kubectl get deployment web -n lab -o jsonpath='{.status.conditions[?(@.type=="Progressing")].reason}'
```
Observe: reason `ProgressDeadlineExceeded` appears if a rollout makes no progress for 60 seconds.

### 91. Limit stored revisions
Keep fewer old ReplicaSets.
```bash
kubectl patch deployment web -n lab -p '{"spec":{"revisionHistoryLimit":3}}'
kubectl get rs -n lab
```
Observe: older ReplicaSets beyond the limit are garbage collected.

### 92. Record a change cause
Make rollout history readable.
```bash
kubectl annotate deployment web -n lab kubernetes.io/change-cause="bump nginx to 1.27"
kubectl rollout history deployment/web -n lab
```
Observe: the CHANGE-CAUSE column shows your text for the current revision.

### 93. Inspect the ReplicaSet behind a Deployment
See ownership and the pod-template hash.
```bash
kubectl get rs -n lab -l app=web -o wide
kubectl get rs -n lab -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}'
```
Observe: owner kind `Deployment`; the RS name ends in the `pod-template-hash`.

### 94. Orphan pods when deleting
Delete a Deployment but keep its pods.
```bash
kubectl delete deployment web-recreate -n lab --cascade=orphan
kubectl get pods -n lab -l app=web-recreate
```
Observe: the pods remain, now owned by an orphaned ReplicaSet. Clean up with `kubectl delete rs,pod -n lab -l app=web-recreate`.

### 95. Edit a Deployment live
Open the live object in your editor.
```bash
kubectl edit deployment web -n lab
```
Observe: saving triggers a rollout. Prefer applying from files in real environments, because edits are not tracked in Git.

### 96. Patch with a JSON patch
Change a single field precisely.
```bash
kubectl patch deployment web -n lab --type=json -p '[{"op":"replace","path":"/spec/replicas","value":2}]'
```
Observe: replicas becomes 2. JSON patch works on array indexes where merge patches cannot.

### 97. Set env on a Deployment
Add an environment variable to the template.
```bash
kubectl set env deployment/web -n lab LOG_LEVEL=debug
kubectl get deployment web -n lab -o jsonpath='{.spec.template.spec.containers[0].env}'
```
Observe: a new revision is rolled out.

### 98. Set resources on a Deployment
Apply requests and limits imperatively.
```bash
kubectl set resources deployment/web -n lab --requests=cpu=50m,memory=32Mi --limits=memory=64Mi
```
Observe: pods are replaced with the new resource settings.

### 99. Expose a Deployment as a Service
Create a Service from a Deployment's labels.
```bash
kubectl expose deployment web -n lab --port=80 --target-port=8080
kubectl get svc web -n lab
```
Observe: a ClusterIP Service whose selector is `app=web`.

### 100. Compare desired and available replicas
Read rollout state from status.
```bash
kubectl get deployment web -n lab -o jsonpath='{.spec.replicas} desired, {.status.availableReplicas} available{"\n"}'
```
Observe: the two numbers match when the rollout is complete.

### 101. Delete everything with a label
Clean up all objects for an app in a namespace.
```bash
kubectl delete deployment,svc,pod -n lab -l app=web
```
Observe: Deployment, Service, and pods with that label are removed together.

## ConfigMaps and Secrets

### 102. Create a ConfigMap from literals
Store non-sensitive settings.
```bash
kubectl create configmap app-config -n lab --from-literal=LOG_LEVEL=info --from-literal=MODE=demo
kubectl get configmap app-config -n lab -o yaml
```
Observe: the values appear under `data`.

### 103. Create a ConfigMap from a file
Load a whole config file.
```bash
printf 'server.port=8080\ncache.ttl=60\n' > /tmp/app.properties
kubectl create configmap app-file -n lab --from-file=/tmp/app.properties
kubectl describe configmap app-file -n lab
```
Observe: the key is the file name; the value is the file content.

### 104. Inject all keys as environment variables
Use `envFrom` to import a whole ConfigMap.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: envfrom
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "env | grep -E 'LOG_LEVEL|MODE'"]
      envFrom:
        - configMapRef: { name: app-config }
```
Observe: logs list `LOG_LEVEL=info` and `MODE=demo`.

### 105. Inject one key with a rename
Map a ConfigMap key to a different variable name.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: keyref
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo $APP_LEVEL"]
      env:
        - name: APP_LEVEL
          valueFrom:
            configMapKeyRef: { name: app-config, key: LOG_LEVEL }
```
Observe: logs print `info`.

### 106. Mount a ConfigMap as files
Each key becomes a file.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cm-volume
  namespace: lab
spec:
  restartPolicy: Never
  volumes:
    - name: cfg
      configMap: { name: app-config }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "ls /etc/cfg; cat /etc/cfg/MODE"]
      volumeMounts: [{ name: cfg, mountPath: /etc/cfg, readOnly: true }]
```
Observe: files `LOG_LEVEL` and `MODE` exist; `MODE` contains `demo`.

### 107. Mount a single key with items
Expose only selected keys under chosen names.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cm-items
  namespace: lab
spec:
  restartPolicy: Never
  volumes:
    - name: cfg
      configMap:
        name: app-config
        items:
          - { key: LOG_LEVEL, path: level.txt }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "ls /etc/cfg; cat /etc/cfg/level.txt"]
      volumeMounts: [{ name: cfg, mountPath: /etc/cfg }]
```
Observe: only `level.txt` is present.

### 108. See live ConfigMap updates in a mounted volume
Mounted files refresh; environment variables do not.
```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: cm-live
  namespace: lab
spec:
  volumes:
    - name: cfg
      configMap: { name: app-config }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "while true; do cat /etc/cfg/MODE; sleep 5; done"]
      volumeMounts: [{ name: cfg, mountPath: /etc/cfg }]
EOF
kubectl patch configmap app-config -n lab -p '{"data":{"MODE":"changed"}}'
kubectl logs -f cm-live -n lab
```
Observe: output flips from `demo` to `changed` within about a minute.

### 109. Mount a file with subPath
Place one file into an existing directory without hiding the directory.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cm-subpath
  namespace: lab
spec:
  restartPolicy: Never
  volumes:
    - name: cfg
      configMap: { name: app-config }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "ls /etc; cat /etc/mode.conf"]
      volumeMounts:
        - { name: cfg, mountPath: /etc/mode.conf, subPath: MODE }
```
Observe: `/etc` keeps its other files. Files mounted with `subPath` never update after the ConfigMap changes.

### 110. Make a ConfigMap immutable
Prevent accidental edits.
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: frozen
  namespace: lab
immutable: true
data:
  version: "1"
```
Observe: a later `kubectl patch` fails with `field is immutable`. Delete and recreate to change it.

### 111. Reference a missing ConfigMap
See `CreateContainerConfigError`.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: missing-cm
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
      envFrom:
        - configMapRef: { name: does-not-exist }
```
Observe: status `CreateContainerConfigError`; `describe` names the missing ConfigMap.

### 112. Make a ConfigMap reference optional
Start even if the ConfigMap is absent.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: optional-cm
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo started"]
      envFrom:
        - configMapRef: { name: does-not-exist, optional: true }
```
Observe: the pod runs to completion.

### 113. Create a generic Secret
Store a credential (placeholder value).
```bash
kubectl create secret generic db-credentials -n lab --from-literal=username=app --from-literal=password=change-me
kubectl get secret db-credentials -n lab -o yaml
```
Observe: values are base64 encoded, which is encoding and not encryption.

### 114. Decode a Secret
Read a stored value.
```bash
kubectl get secret db-credentials -n lab -o jsonpath='{.data.password}' | base64 -d; echo
```
Observe: prints `change-me`. Anyone who can `get` secrets can do this.

### 115. Write a Secret with stringData
Provide plain text and let the API base64 it.
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-key
  namespace: lab
type: Opaque
stringData:
  token: placeholder-token
```
Observe: reading it back shows the `data` field base64 encoded and no `stringData`.

### 116. Inject a Secret as an environment variable
Use `secretKeyRef` for a single key.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-env
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo user=$DB_USER"]
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef: { name: db-credentials, key: username }
```
Observe: logs print `user=app`. Avoid printing real passwords.

### 117. Mount a Secret as files
Prefer files over environment variables for sensitive data.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-vol
  namespace: lab
spec:
  restartPolicy: Never
  volumes:
    - name: creds
      secret:
        secretName: db-credentials
        defaultMode: 0400
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "ls -l /etc/creds"]
      volumeMounts: [{ name: creds, mountPath: /etc/creds, readOnly: true }]
```
Observe: files are mode `0400` and are backed by tmpfs on the node.

### 118. Create a TLS Secret
Store a certificate and key.
```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 1 -subj "/CN=demo.example.com" -keyout /tmp/tls.key -out /tmp/tls.crt
kubectl create secret tls demo-tls -n lab --cert=/tmp/tls.crt --key=/tmp/tls.key
kubectl get secret demo-tls -n lab
```
Observe: type `kubernetes.io/tls` with keys `tls.crt` and `tls.key`.

### 119. Create an image pull Secret
Authenticate to a private registry (placeholder credentials).
```bash
kubectl create secret docker-registry regcred -n lab \
  --docker-server=registry.example.com --docker-username=dev --docker-password=change-me
kubectl get secret regcred -n lab -o jsonpath='{.type}{"\n"}'
```
Observe: type `kubernetes.io/dockerconfigjson`.

### 120. Use imagePullSecrets in a pod
Reference the pull secret.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-image
  namespace: lab
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: c
      image: registry.example.com/team/app:1.0
```
Observe: the pod ends in `ErrImagePull` because this host is a placeholder, but `describe` shows the secret was used for the attempt.

### 121. Attach a pull secret to a ServiceAccount
Apply the secret to every pod that uses the account.
```bash
kubectl patch serviceaccount default -n lab -p '{"imagePullSecrets":[{"name":"regcred"}]}'
kubectl get serviceaccount default -n lab -o yaml
```
Observe: new pods in `lab` inherit `regcred` without listing it.

### 122. Use a Secret with a basic-auth type
Typed secrets validate required keys.
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: basic
  namespace: lab
type: kubernetes.io/basic-auth
stringData:
  username: admin
  password: change-me
```
Observe: omitting both `username` and `password` makes the API reject the object.

### 123. Project several sources into one directory
Combine a ConfigMap and a Secret under one mount.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: projected
  namespace: lab
spec:
  restartPolicy: Never
  volumes:
    - name: all
      projected:
        sources:
          - configMap: { name: app-config }
          - secret: { name: db-credentials }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "ls /etc/all"]
      volumeMounts: [{ name: all, mountPath: /etc/all, readOnly: true }]
```
Observe: one directory contains keys from both objects.

### 124. Roll pods when a ConfigMap changes
Env vars and rollouts need a template change to refresh.
```bash
kubectl create deployment cfg-app -n lab --image=busybox:1.36 -- sleep 3600
kubectl set env deployment/cfg-app -n lab --from=configmap/app-config
kubectl patch configmap app-config -n lab -p '{"data":{"MODE":"v2"}}'
kubectl rollout restart deployment/cfg-app -n lab
```
Observe: the existing pods keep old values until `rollout restart` creates new ones.

### 125. List which pods use a Secret
Find consumers before rotating.
```bash
kubectl get pods -n lab -o jsonpath='{range .items[?(@.spec.containers[*].env[*].valueFrom.secretKeyRef.name=="db-credentials")]}{.metadata.name}{"\n"}{end}'
```
Observe: pod names referencing the secret by environment variable. Volume references need a separate check.

### 126. Check a Secret's size limit
Secrets and ConfigMaps are capped at about 1 MiB.
```bash
head -c 2000000 /dev/zero | base64 > /tmp/big.txt
kubectl create secret generic too-big -n lab --from-file=/tmp/big.txt
```
Observe: the API rejects it with `Request entity too large` or a size error. Store large files elsewhere.

### 127. Delete all config objects in a namespace
Clean up this category.
```bash
kubectl delete configmap,secret --all -n lab
```
Observe: all ConfigMaps and Secrets are removed. The default ServiceAccount token is not a Secret in modern clusters, so it is not affected.

## Services and DNS

### 128. Create a ClusterIP Service
Give pods a stable virtual IP and DNS name.
```bash
kubectl create deployment web -n lab --image=nginxinc/nginx-unprivileged:1.27-alpine --replicas=2
kubectl expose deployment web -n lab --port=80 --target-port=8080
kubectl get svc web -n lab
```
Observe: a ClusterIP address. It is only reachable inside the cluster.

### 129. Service from YAML
The declarative form.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: lab
spec:
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 8080
```
Observe: `kubectl get endpointslices -n lab` lists the pod IPs behind it.

### 130. Name a target port
Refer to a container port by name.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-named
  namespace: lab
spec:
  selector: { app: web }
  ports:
    - port: 80
      targetPort: http
```
Observe: the pod template must define `ports: [{ name: http, containerPort: 8080 }]`, otherwise the Service has no endpoints. Add it with `kubectl patch` or in the Deployment YAML.

### 131. Call a Service by DNS
Resolve and reach a Service from another pod.
```bash
kubectl run client -n lab --rm -it --restart=Never --image=curlimages/curl:8.8.0 -- curl -s http://web.lab.svc.cluster.local
```
Observe: the nginx welcome page. The short name `web` also works from within the `lab` namespace.

### 132. Short names across namespaces
Reach a Service in another namespace.
```bash
kubectl create namespace other
kubectl run client -n other --rm -it --restart=Never --image=curlimages/curl:8.8.0 -- curl -s http://web.lab
```
Observe: `web.lab` works from `other`; plain `web` does not.

### 133. Read the DNS resolver config
See search domains used for short names.
```bash
kubectl run dnsinfo -n lab --rm -it --restart=Never --image=busybox:1.36 -- cat /etc/resolv.conf
```
Observe: `search lab.svc.cluster.local svc.cluster.local cluster.local` and `ndots:5`.

### 134. Find a Service by environment variable
Services that existed at pod start are injected as env vars.
```bash
kubectl run envsvc -n lab --rm -it --restart=Never --image=busybox:1.36 -- sh -c 'env | grep WEB_SERVICE'
```
Observe: `WEB_SERVICE_HOST` and `WEB_SERVICE_PORT`. Prefer DNS, because env vars depend on creation order.

### 135. Expose a NodePort
Open a port on every node.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
  namespace: lab
spec:
  type: NodePort
  selector: { app: web }
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```
Observe: reachable at `<node-ip>:30080`. On minikube use `minikube service web-nodeport -n lab --url`.

### 136. Request a LoadBalancer
Ask the cloud (or a local helper) for an external IP.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
  namespace: lab
spec:
  type: LoadBalancer
  selector: { app: web }
  ports:
    - port: 80
      targetPort: 8080
```
Observe: `EXTERNAL-IP` stays `<pending>` on a local cluster without `minikube tunnel` or MetalLB.

### 137. Create an ExternalName Service
Alias an external hostname inside the cluster.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-api
  namespace: lab
spec:
  type: ExternalName
  externalName: example.com
```
Observe: `nslookup external-api.lab.svc.cluster.local` returns a CNAME to `example.com`. No proxying happens.

### 138. Create a headless Service
Return pod IPs directly from DNS.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
  namespace: lab
spec:
  clusterIP: None
  selector: { app: web }
  ports:
    - port: 8080
```
Observe: `nslookup web-headless.lab.svc.cluster.local` returns one A record per ready pod.

### 139. Watch endpoints follow readiness
Unready pods are removed from the Service.
```bash
kubectl get endpointslices -n lab -l kubernetes.io/service-name=web-svc -w
```
Observe: scale the Deployment in another terminal and see addresses appear and disappear.

### 140. Service with no endpoints
A selector mismatch gives an empty Service.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: broken-selector
  namespace: lab
spec:
  selector: { app: typo }
  ports:
    - port: 80
```
Observe: `kubectl get endpointslices -n lab` shows the slice with no addresses; connections are refused.

### 141. Use session affinity
Pin a client IP to one pod.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: sticky
  namespace: lab
spec:
  selector: { app: web }
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 600
  ports:
    - port: 80
      targetPort: 8080
```
Observe: repeated requests from one pod land on the same backend for 10 minutes.

### 142. Expose multiple ports
A Service can map several ports.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-port
  namespace: lab
spec:
  selector: { app: web }
  ports:
    - { name: http, port: 80, targetPort: 8080 }
    - { name: alt, port: 8080, targetPort: 8080 }
```
Observe: when a Service has more than one port, each must have a unique `name`.

### 143. Route only to local-node pods
Keep traffic on the node that received it.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: local-only
  namespace: lab
spec:
  selector: { app: web }
  internalTrafficPolicy: Local
  ports:
    - port: 80
      targetPort: 8080
```
Observe: a client on a node with no matching pod gets no response. Use with DaemonSet-style workloads.

### 144. Create a Service without a selector
Point a Service at manual endpoints.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: legacy-db
  namespace: lab
spec:
  ports:
    - port: 5432
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: legacy-db-1
  namespace: lab
  labels:
    kubernetes.io/service-name: legacy-db
addressType: IPv4
ports:
  - port: 5432
endpoints:
  - addresses: ["10.0.0.50"]
```
Observe: connections to `legacy-db` go to `10.0.0.50:5432`, an address outside the cluster.

### 145. Test load balancing across pods
See requests spread between replicas.
```bash
kubectl create deployment hello -n lab --image=hashicorp/http-echo:1.0 --replicas=3 -- /http-echo -text=hello
kubectl expose deployment hello -n lab --port=80 --target-port=5678
kubectl run lb-test -n lab --rm -it --restart=Never --image=curlimages/curl:8.8.0 -- sh -c 'for i in 1 2 3 4 5 6; do curl -s hello; done'
```
Observe: six `hello` replies. Balancing is per connection, so identical replies prove reachability, not distribution.

### 146. Forward a local port to a Service
Reach a Service from your laptop.
```bash
kubectl port-forward svc/web 8080:80 -n lab
```
Observe: `curl localhost:8080` works. Port-forward picks one pod, so it is a debug tool, not a load balancer.

### 147. Look up a Service's cluster IP
Script against Service addresses.
```bash
kubectl get svc web -n lab -o jsonpath='{.spec.clusterIP}{"\n"}'
```
Observe: the virtual IP. Pinging it fails because ICMP is not handled, but TCP works.

### 148. Check DNS from the CoreDNS side
Verify the DNS server is healthy.
```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=10
```
Observe: CoreDNS pods are `Running` and the log shows no errors.

### 149. Resolve a pod DNS name
StatefulSet-style names need a headless Service and `subdomain`.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: named-headless
  namespace: lab
spec:
  clusterIP: None
  selector: { app: named }
  ports:
    - port: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: named-pod
  namespace: lab
  labels: { app: named }
spec:
  hostname: named-pod
  subdomain: named-headless
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `nslookup named-pod.named-headless.lab.svc.cluster.local` resolves because the pod's `subdomain` matches a headless Service whose selector matches the pod.

### 150. List all Services with selectors
Audit what each Service routes to.
```bash
kubectl get svc -n lab -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,SELECTOR:.spec.selector
```
Observe: a quick table to spot typos.

## Ingress, Gateway API, and NetworkPolicy

### 151. Check for an ingress controller
Ingress objects do nothing without a controller.
```bash
kubectl get ingressclass
kubectl get pods -A | grep -i -E 'ingress|traefik|envoy|contour'
```
Observe: an IngressClass such as `nginx` or `traefik`. On minikube, enable one with `minikube addons enable ingress`; on kind, install a controller manually.

### 152. Route a hostname to a Service
A minimal Ingress with one host and path.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: lab
spec:
  ingressClassName: nginx
  rules:
    - host: web.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: { number: 80 }
```
Observe: `curl -H 'Host: web.example.com' http://<ingress-ip>/` reaches the web pods.

### 153. Route by path
Send different paths to different Services.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: paths
  namespace: lab
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend: { service: { name: api, port: { number: 80 } } }
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```
Observe: the longest matching prefix wins, so `/api/x` goes to `api`.

### 154. Add a TLS section
Terminate HTTPS using a Secret.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-web
  namespace: lab
spec:
  ingressClassName: nginx
  tls:
    - hosts: [web.example.com]
      secretName: demo-tls
  rules:
    - host: web.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```
Observe: `curl -k --resolve web.example.com:443:<ip> https://web.example.com/` returns the page with the self-signed cert. The `demo-tls` Secret comes from the TLS Secret example; recreate it if you already ran the config cleanup.

### 155. Set a default backend
Handle requests that match no rule.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: with-default
  namespace: lab
spec:
  ingressClassName: nginx
  defaultBackend:
    service:
      name: web
      port: { number: 80 }
```
Observe: unknown hosts and paths are sent to `web` instead of a 404.

### 156. Use pathType Exact
Match only one precise path.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: exact
  namespace: lab
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /healthz
            pathType: Exact
            backend: { service: { name: web, port: { number: 80 } } }
```
Observe: `/healthz` matches but `/healthz/` and `/healthz/x` do not.

### 157. Read Ingress status
See the address assigned by the controller.
```bash
kubectl get ingress -n lab
kubectl describe ingress web -n lab
```
Observe: the ADDRESS column and backend health notes in `describe`.

### 158. Define a GatewayClass and Gateway
Gateway API separates infrastructure from routes (requires the Gateway API CRDs and an implementation).
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: lab
spec:
  gatewayClassName: example-class
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces: { from: Same }
```
Observe: `kubectl get gateway -n lab` shows `PROGRAMMED=True` once an implementation accepts the class. `example-class` is a placeholder; use `kubectl get gatewayclass`.

### 159. Attach an HTTPRoute
Route traffic from a Gateway to a Service.
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web
  namespace: lab
spec:
  parentRefs:
    - name: public
  hostnames: ["web.example.com"]
  rules:
    - matches:
        - path: { type: PathPrefix, value: / }
      backendRefs:
        - name: web
          port: 80
```
Observe: `kubectl describe httproute web -n lab` reports `Accepted` and `ResolvedRefs` conditions.

### 160. Split traffic with weights
Send 90 percent to stable and 10 percent to canary.
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: canary
  namespace: lab
spec:
  parentRefs: [{ name: public }]
  rules:
    - backendRefs:
        - { name: web-stable, port: 80, weight: 90 }
        - { name: web-canary, port: 80, weight: 10 }
```
Observe: over many requests about one in ten reaches `web-canary`.

### 161. Match on a header
Route by an HTTP header value.
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: header-route
  namespace: lab
spec:
  parentRefs: [{ name: public }]
  rules:
    - matches:
        - headers:
            - { name: x-beta, value: "true" }
      backendRefs: [{ name: web-canary, port: 80 }]
    - backendRefs: [{ name: web-stable, port: 80 }]
```
Observe: requests with `x-beta: true` reach the canary and everything else reaches stable.

### 162. Redirect HTTP to HTTPS
Use a route filter.
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: https-redirect
  namespace: lab
spec:
  parentRefs: [{ name: public, sectionName: http }]
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
```
Observe: `curl -i` returns `301` with a `Location: https://...` header.

### 163. Start with a default-deny ingress policy
Block all inbound pod traffic in a namespace (requires a CNI that enforces policies, such as Calico or Cilium).
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: lab
spec:
  podSelector: {}
  policyTypes: [Ingress]
```
Observe: a test pod can no longer reach `web`. On a CNI without enforcement, nothing changes.

### 164. Allow traffic from labeled pods
Open one path through the deny.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client
  namespace: lab
spec:
  podSelector:
    matchLabels: { app: web }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { role: client }
      ports:
        - { protocol: TCP, port: 8080 }
```
Observe: pods labeled `role=client` reach `web:8080`; others do not.

### 165. Allow from a namespace
Permit all pods from a labeled namespace.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-monitoring
  namespace: lab
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
```
Observe: only pods in the `monitoring` namespace reach pods in `lab`. Namespaces carry the `kubernetes.io/metadata.name` label automatically.

### 166. Default-deny egress with DNS allowed
Restrict outbound traffic but keep name resolution.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: egress-dns-only
  namespace: lab
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
```
Observe: names resolve but connections to anything else time out.

### 167. Allow egress to a CIDR
Permit outbound traffic to one address range.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: egress-cidr
  namespace: lab
spec:
  podSelector:
    matchLabels: { app: web }
  policyTypes: [Egress]
  egress:
    - to:
        - ipBlock:
            cidr: 203.0.113.0/24
      ports:
        - { protocol: TCP, port: 443 }
```
Observe: pods labeled `app=web` can reach only that CIDR on 443 (plus whatever other policies allow). `203.0.113.0/24` is a documentation range.

### 168. Test a policy with a client pod
Prove that a policy works instead of assuming it does.
```bash
kubectl run client -n lab --rm -it --restart=Never --labels=role=client --image=curlimages/curl:8.8.0 -- curl -s -m 3 http://web:80
kubectl run intruder -n lab --rm -it --restart=Never --image=curlimages/curl:8.8.0 -- curl -s -m 3 http://web:80
```
Observe: the first prints the page and the second times out, if the policies above are applied and enforced.

### 169. List and inspect policies
Audit what is applied.
```bash
kubectl get networkpolicy -n lab
kubectl describe networkpolicy allow-client -n lab
```
Observe: `describe` summarizes allowed sources in plain language. Remove all policies before the later examples, which need open traffic: `kubectl delete networkpolicy --all -n lab`.

### 170. Combine selectors with AND
Two selectors in one `from` entry are ANDed.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: and-selector
  namespace: lab
spec:
  podSelector:
    matchLabels: { app: web }
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { team: a }
          podSelector:
            matchLabels: { role: client }
```
Observe: only pods labeled `role=client` in namespaces labeled `team=a` are allowed. Splitting them into two list items would make them OR.

## Storage

### 171. Mount an emptyDir volume
Scratch space tied to the pod's life.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scratch
  namespace: lab
spec:
  volumes:
    - name: tmp
      emptyDir:
        sizeLimit: 64Mi
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo hi > /scratch/f; sleep 3600"]
      volumeMounts: [{ name: tmp, mountPath: /scratch }]
```
Observe: the file survives a container restart but not pod deletion.

### 172. Use a memory-backed emptyDir
Store files in RAM.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ramdisk
  namespace: lab
spec:
  volumes:
    - name: ram
      emptyDir:
        medium: Memory
        sizeLimit: 16Mi
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "df -h /ram; sleep 3600"]
      volumeMounts: [{ name: ram, mountPath: /ram }]
```
Observe: the filesystem type is `tmpfs`. Its use counts against the container's memory limit.

### 173. List storage classes
See what storage is available.
```bash
kubectl get storageclass
```
Observe: one class is marked `(default)`. Minikube uses `standard`, kind uses `standard` (rancher local-path).

### 174. Create a PersistentVolumeClaim
Request storage dynamically.
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: lab
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
```
Observe: status is `Pending` until a pod uses it when the class uses `WaitForFirstConsumer`, otherwise `Bound`.

### 175. Use a PVC in a pod
Mount the claim.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-user
  namespace: lab
spec:
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo persisted > /data/file; sleep 3600"]
      volumeMounts: [{ name: data, mountPath: /data }]
```
Observe: the PVC becomes `Bound` and a PV is created.

### 176. Prove data survives pod deletion
Recreate the pod and read the file.
```bash
kubectl delete pod pvc-user -n lab
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: pvc-user
  namespace: lab
spec:
  volumes:
    - name: data
      persistentVolumeClaim: { claimName: data }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "cat /data/file; sleep 3600"]
      volumeMounts: [{ name: data, mountPath: /data }]
EOF
kubectl logs pvc-user -n lab
```
Observe: logs print `persisted`.

### 177. Inspect the bound volume
Follow PVC to PV.
```bash
kubectl get pvc data -n lab
kubectl get pv
kubectl describe pv "$(kubectl get pvc data -n lab -o jsonpath='{.spec.volumeName}')"
```
Observe: a PV with the claim reference, reclaim policy, and node affinity or host path.

### 178. Check the reclaim policy
Learn whether data is deleted with the claim.
```bash
kubectl get pv -o custom-columns=NAME:.metadata.name,RECLAIM:.spec.persistentVolumeReclaimPolicy,CLAIM:.spec.claimRef.name
```
Observe: dynamic volumes usually show `Delete`, meaning the data is removed when the PVC is deleted.

### 179. Change a PV to Retain
Protect data from accidental deletion.
```bash
PV=$(kubectl get pvc data -n lab -o jsonpath='{.spec.volumeName}')
kubectl patch pv "$PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```
Observe: after you delete the PVC, the PV becomes `Released` and its data remains.

### 180. Create a static PersistentVolume
Define storage by hand (hostPath, for learning only).
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: manual-pv
spec:
  capacity:
    storage: 1Gi
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /tmp/manual-pv
```
Observe: status `Available`. HostPath ties data to one node and is unsafe for production.

### 181. Bind a claim to a static PV
Match by class and size.
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: manual-claim
  namespace: lab
spec:
  storageClassName: manual
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 500Mi
```
Observe: the claim binds to `manual-pv` and the PV shows `Bound`.

### 182. Expand a volume
Grow a PVC if the class allows it.
```bash
kubectl get storageclass -o custom-columns=NAME:.metadata.name,EXPAND:.allowVolumeExpansion
kubectl patch pvc data -n lab -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
```
Observe: the claim shows a `FileSystemResizePending` condition until the volume is resized. Shrinking is not supported.

### 183. Request a specific storage class
Pick a class explicitly.
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: fast-data
  namespace: lab
spec:
  storageClassName: standard
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
```
Observe: an unknown class name leaves the claim `Pending` with an event explaining why.

### 184. Use a read-only mount
Prevent a container from writing to a volume.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readonly-mount
  namespace: lab
spec:
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
        readOnly: true
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "touch /data/x || echo write blocked; sleep 3600"]
      volumeMounts: [{ name: data, mountPath: /data, readOnly: true }]
```
Observe: logs print `write blocked`.

### 185. Use a hostPath volume carefully
Mount a node directory (blocked by the restricted Pod Security Standard).
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostpath
  namespace: lab
spec:
  volumes:
    - name: host
      hostPath:
        path: /var/log
        type: Directory
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "ls /host | head; sleep 3600"]
      volumeMounts: [{ name: host, mountPath: /host, readOnly: true }]
```
Observe: it works on a default namespace but is a security risk, because it exposes the node filesystem.

### 186. Create a volume snapshot
Take a CSI snapshot (needs the snapshot CRDs and a CSI driver that supports it).
```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: data-snap
  namespace: lab
spec:
  volumeSnapshotClassName: csi-snapclass
  source:
    persistentVolumeClaimName: data
```
Observe: `kubectl get volumesnapshot -n lab` shows `READYTOUSE=true`. `csi-snapclass` is a placeholder class name.

### 187. Restore a snapshot into a new PVC
Clone data from a snapshot.
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-restored
  namespace: lab
spec:
  storageClassName: standard
  dataSource:
    name: data-snap
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
```
Observe: the new volume starts with the snapshot's content.

### 188. Find pods using a PVC
Check consumers before deleting a claim.
```bash
kubectl describe pvc data -n lab | grep -A3 'Used By'
```
Observe: the pod names that mount it. A PVC in use is protected from deletion (`kubernetes.io/pvc-protection`).

### 189. Delete a PVC and watch the PV
See the reclaim policy in action.
```bash
kubectl delete pod pvc-user -n lab
kubectl delete pvc data -n lab
kubectl get pv
```
Observe: with `Delete` the PV disappears; with `Retain` it stays as `Released`.

## Scheduling

### 190. See where pods landed
Check which node each pod runs on.
```bash
kubectl get pods -n lab -o wide
```
Observe: the NODE column. On a single-node cluster every pod lands on the same node.

### 191. Pin a pod with nodeName
Bypass the scheduler (rarely a good idea).
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pinned
  namespace: lab
spec:
  nodeName: NODE_NAME
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: replace `NODE_NAME` with a name from `kubectl get nodes`. The pod starts without scheduler events.

### 192. Label a node
Prepare for selectors and affinity.
```bash
NODE=$(kubectl get nodes -o name | head -1)
kubectl label "$NODE" disktype=ssd
kubectl get nodes --show-labels | head -3
```
Observe: the new label appears among the node labels.

### 193. Select nodes with nodeSelector
Require a node label.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ssd-only
  namespace: lab
spec:
  nodeSelector:
    disktype: ssd
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: the pod runs only on nodes labeled `disktype=ssd`; otherwise it stays `Pending`.

### 194. See a FailedScheduling message
Make a pod unschedulable on purpose.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: unschedulable
  namespace: lab
spec:
  nodeSelector:
    disktype: does-not-exist
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `describe` shows `0/N nodes are available: N node(s) didn't match Pod's node affinity/selector`.

### 195. Require node affinity
Use expressions instead of exact matches.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-required
  namespace: lab
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values: [ssd, nvme]
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: runs on nodes where `disktype` is `ssd` or `nvme`.

### 196. Prefer node affinity
A soft preference that never blocks scheduling.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-preferred
  namespace: lab
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 50
          preference:
            matchExpressions:
              - { key: disktype, operator: In, values: [ssd] }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: the pod is scheduled even if no node matches.

### 197. Spread replicas with pod anti-affinity
Keep replicas on different nodes.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread-anti
  namespace: lab
spec:
  replicas: 2
  selector:
    matchLabels: { app: spread-anti }
  template:
    metadata:
      labels: { app: spread-anti }
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                topologyKey: kubernetes.io/hostname
                labelSelector:
                  matchLabels: { app: spread-anti }
      containers:
        - name: c
          image: busybox:1.36
          command: ["sleep", "3600"]
```
Observe: on a multi-node cluster the two pods land on different nodes.

### 198. Co-locate with pod affinity
Place a pod near another pod.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: near-web
  namespace: lab
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - topologyKey: kubernetes.io/hostname
          labelSelector:
            matchLabels: { app: web }
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: the pod runs on a node that already hosts an `app=web` pod.

### 199. Spread across zones with topology spread constraints
Distribute pods evenly across a topology.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zone-spread
  namespace: lab
spec:
  replicas: 4
  selector:
    matchLabels: { app: zone-spread }
  template:
    metadata:
      labels: { app: zone-spread }
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: { app: zone-spread }
      containers:
        - name: c
          image: busybox:1.36
          command: ["sleep", "3600"]
```
Observe: pods are spread evenly across nodes. Use `topology.kubernetes.io/zone` as the key in a multi-zone cluster.

### 200. Taint a node
Repel pods that do not tolerate the taint.
```bash
NODE=$(kubectl get nodes -o name | tail -1 | cut -d/ -f2)
kubectl taint nodes "$NODE" dedicated=batch:NoSchedule
kubectl describe node "$NODE" | grep Taints
```
Observe: new pods without a matching toleration will not schedule there. On a single-node cluster this blocks new pods, so remove the taint right after (next example).

### 201. Remove a taint
Undo the previous taint.
```bash
NODE=$(kubectl get nodes -o name | tail -1 | cut -d/ -f2)
kubectl taint nodes "$NODE" dedicated=batch:NoSchedule-
```
Observe: the trailing `-` removes it.

### 202. Tolerate a taint
Allow a pod onto a tainted node.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tolerant
  namespace: lab
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: batch
      effect: NoSchedule
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: a toleration permits scheduling but does not attract the pod. Pair it with a nodeSelector to dedicate nodes.

### 203. Evict with NoExecute
Remove running pods that do not tolerate a taint.
```bash
NODE=$(kubectl get nodes -o name | tail -1 | cut -d/ -f2)
kubectl taint nodes "$NODE" maintenance=true:NoExecute
kubectl taint nodes "$NODE" maintenance=true:NoExecute-
```
Observe: between the two commands, pods without a toleration are evicted. Run only on a disposable cluster.

### 204. Tolerate NoExecute for a limited time
Give pods a grace window before eviction.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tolerate-seconds
  namespace: lab
spec:
  tolerations:
    - key: node.kubernetes.io/unreachable
      operator: Exists
      effect: NoExecute
      tolerationSeconds: 60
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: when a node becomes unreachable the pod is evicted after 60 seconds, instead of the default 300.

### 205. Cordon a node
Stop new scheduling without touching running pods.
```bash
NODE=$(kubectl get nodes -o name | tail -1 | cut -d/ -f2)
kubectl cordon "$NODE"
kubectl get nodes
```
Observe: status `Ready,SchedulingDisabled`. Reverse with `kubectl uncordon "$NODE"`.

### 206. Drain a node
Evict pods safely before maintenance.
```bash
NODE=$(kubectl get nodes -o name | tail -1 | cut -d/ -f2)
kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data
kubectl uncordon "$NODE"
```
Observe: Deployment pods are evicted and recreated elsewhere. Do not drain the only node of a single-node cluster.

### 207. Create a PriorityClass
Define importance levels.
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high
value: 100000
globalDefault: false
description: "Important workloads"
```
Observe: `kubectl get priorityclass` lists it next to `system-cluster-critical`.

### 208. Use a priority class in a pod
Opt in to higher priority.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: important
  namespace: lab
spec:
  priorityClassName: high
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `kubectl get pod important -n lab -o jsonpath='{.spec.priority}'` prints `100000`. When the cluster is full, this pod can preempt lower-priority pods.

### 209. Use a non-preempting priority class
Get queue priority without evicting others.
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-nopreempt
value: 90000
preemptionPolicy: Never
```
Observe: pods with this class are scheduled first when capacity exists, but never evict running pods.

### 210. Choose a scheduler
Name the scheduler (default is `default-scheduler`).
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-scheduler
  namespace: lab
spec:
  schedulerName: default-scheduler
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: setting a name that does not exist leaves the pod `Pending` with no scheduling events.

### 211. Read scheduling events
See which node was chosen.
```bash
kubectl get events -n lab --field-selector reason=Scheduled
```
Observe: messages like `Successfully assigned lab/web-xxx to node-name`.

### 212. Use the pause image pattern
Reserve capacity with a low-priority placeholder.
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: overprovision
value: -10
globalDefault: false
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: headroom
  namespace: lab
spec:
  replicas: 1
  selector:
    matchLabels: { app: headroom }
  template:
    metadata:
      labels: { app: headroom }
    spec:
      priorityClassName: overprovision
      containers:
        - name: pause
          image: registry.k8s.io/pause:3.9
          resources:
            requests: { cpu: 100m, memory: 64Mi }
```
Observe: real pods preempt these placeholders instantly, which is how clusters keep spare capacity ready.

### 213. Check allocatable versus requested
Understand why a pod will not fit.
```bash
kubectl describe node "$(kubectl get nodes -o name | head -1)" | sed -n '/Allocated resources/,/Events/p'
```
Observe: requests and limits as a percentage of allocatable. Scheduling uses requests, not live usage.

### 214. Request more than any node has
Reproduce `Insufficient cpu`.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: too-big
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: "1000"
```
Observe: `describe` shows `Insufficient cpu`, and the pod stays `Pending`.

## Resources, quotas, autoscaling, and disruption

### 215. Check metrics availability
Resource metrics need metrics-server.
```bash
kubectl top nodes
kubectl top pods -n lab
```
Observe: usage figures, or `Metrics API not available` if metrics-server is not installed. On minikube run `minikube addons enable metrics-server`.

### 216. Create CPU load
Generate load to see usage and throttling.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-burn
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "while true; do :; done"]
      resources:
        requests: { cpu: 100m }
        limits: { cpu: 200m }
```
Observe: `kubectl top pod cpu-burn -n lab` hovers near `200m` because the CPU limit throttles it.

### 217. Compare Guaranteed QoS
Requests equal to limits give the strongest eviction protection.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
      resources:
        requests: { cpu: 100m, memory: 64Mi }
        limits: { cpu: 100m, memory: 64Mi }
```
Observe: `qosClass` is `Guaranteed`.

### 218. Set namespace defaults with LimitRange
Give pods default requests and limits.
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: lab
spec:
  limits:
    - type: Container
      defaultRequest: { cpu: 50m, memory: 32Mi }
      default: { memory: 128Mi }
      max: { memory: 512Mi }
```
Observe: a new pod without resources gets these values injected (`kubectl get pod -o yaml`). Existing pods are unchanged.

### 219. Cap a namespace with ResourceQuota
Limit total consumption.
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute
  namespace: lab
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    pods: "20"
```
Observe: `kubectl describe quota compute -n lab` shows used versus hard values.

### 220. Exceed a quota
See creation rejected.
```bash
kubectl create deployment quota-test -n lab --image=busybox:1.36 --replicas=30 -- sleep 3600
kubectl get events -n lab --field-selector reason=FailedCreate | tail -3
```
Observe: the ReplicaSet reports `exceeded quota: compute`, and only part of the replicas are created. Clean up before continuing: `kubectl delete deployment quota-test -n lab` and `kubectl delete quota --all -n lab`, otherwise later examples hit the quota.

### 221. Quota for object counts
Limit the number of Services and PVCs.
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: objects
  namespace: lab
spec:
  hard:
    services: "10"
    services.loadbalancers: "0"
    persistentvolumeclaims: "5"
```
Observe: creating a `LoadBalancer` Service fails with a quota error.

### 222. Create an HPA from the command line
Scale on CPU utilization.
```bash
kubectl create deployment scaled -n lab --image=nginxinc/nginx-unprivileged:1.27-alpine
kubectl set resources deployment scaled -n lab --requests=cpu=50m
kubectl autoscale deployment scaled -n lab --cpu-percent=50 --min=1 --max=5
kubectl get hpa -n lab
```
Observe: TARGETS shows `<unknown>/50%` until metrics arrive, then a percentage of the CPU request.

### 223. HPA from YAML with behavior
Control how quickly it scales down.
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: scaled
  namespace: lab
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: scaled
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 50 }
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 120
```
Observe: replicas drop only after load has stayed low for 2 minutes.

### 224. Generate load for the HPA
Push CPU above the target.
```bash
kubectl expose deployment scaled -n lab --port=80 --target-port=8080
kubectl run load -n lab --rm -it --restart=Never --image=busybox:1.36 -- sh -c 'while true; do wget -q -O- http://scaled >/dev/null; done'
```
Observe: in another terminal `kubectl get hpa scaled -n lab -w` shows replicas rising. Stop the load with Ctrl-C.

### 225. Read HPA decisions
See why it scaled.
```bash
kubectl describe hpa scaled -n lab | tail -15
```
Observe: events such as `SuccessfulRescale` and conditions `AbleToScale` and `ScalingActive`.

### 226. Set a PodDisruptionBudget
Limit voluntary evictions.
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: lab
spec:
  maxUnavailable: 1
  selector:
    matchLabels: { app: web }
```
Observe: `kubectl get pdb -n lab` shows `ALLOWED DISRUPTIONS`. A drain evicts at most one `web` pod at a time.

### 227. Block a drain with a strict PDB
See why `minAvailable` equal to replicas stalls upgrades.
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: strict
  namespace: lab
spec:
  minAvailable: 100%
  selector:
    matchLabels: { app: web }
```
Observe: `ALLOWED DISRUPTIONS` is 0, so `kubectl drain` waits and logs `Cannot evict pod as it would violate the pod's disruption budget`.

### 228. Use the Eviction API
Evict a pod while honoring budgets.
```bash
POD=$(kubectl get pod -n lab -l app=web -o name | head -1 | cut -d/ -f2)
kubectl create --raw "/api/v1/namespaces/lab/pods/$POD/eviction" -f - <<EOF
{"apiVersion":"policy/v1","kind":"Eviction","metadata":{"name":"$POD","namespace":"lab"}}
EOF
```
Observe: the eviction succeeds, or is refused with `429 Too Many Requests` if a PodDisruptionBudget (such as `strict` above) forbids it. A plain `kubectl delete pod` skips budget checks entirely.

### 229. Estimate resource needs from observed usage
Compare requests with real consumption.
```bash
kubectl top pods -n lab --containers
kubectl get pods -n lab -o custom-columns=NAME:.metadata.name,CPU_REQ:.spec.containers[0].resources.requests.cpu,MEM_REQ:.spec.containers[0].resources.requests.memory
```
Observe: large gaps between request and usage are wasted capacity; usage above requests risks noisy-neighbour trouble.

### 230. Set ephemeral storage limits
Cap local disk usage.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: disk-limit
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "dd if=/dev/zero of=/tmp/big bs=1M count=200; sleep 30"]
      resources:
        limits:
          ephemeral-storage: 100Mi
```
Observe: the pod is evicted with `Pod ephemeral local storage usage exceeds the total limit`.

### 231. Create a VerticalPodAutoscaler in recommend mode
Get right-sizing advice (needs the VPA components installed).
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: web
  namespace: lab
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  updatePolicy:
    updateMode: "Off"
```
Observe: `kubectl describe vpa web -n lab` lists recommended requests without changing pods.

### 232. Scale to zero by hand
Pause a workload without deleting it.
```bash
kubectl scale deployment web -n lab --replicas=0
kubectl scale deployment web -n lab --replicas=2
```
Observe: pods terminate, then return. The Deployment and Service remain intact.

## Jobs, CronJobs, DaemonSets, and StatefulSets

### 233. Run a Job
Run a task to completion.
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello
  namespace: lab
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: c
          image: busybox:1.36
          command: ["sh", "-c", "echo hello from a job"]
```
Observe: `kubectl get job hello -n lab` shows `COMPLETIONS 1/1`; `kubectl logs job/hello -n lab` prints the message.

### 234. Retry failed Job pods
Control retries with `backoffLimit`.
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: flaky
  namespace: lab
spec:
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: c
          image: busybox:1.36
          command: ["sh", "-c", "exit 1"]
```
Observe: up to four pods are created, then the Job is marked `Failed` with reason `BackoffLimitExceeded`.

### 235. Run Job pods in parallel
Process several items at once.
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel
  namespace: lab
spec:
  completions: 6
  parallelism: 3
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: c
          image: busybox:1.36
          command: ["sh", "-c", "echo working; sleep 5"]
```
Observe: three pods run at a time until six have completed.

### 236. Use an indexed Job
Give each pod a unique index for sharding.
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: indexed
  namespace: lab
spec:
  completions: 3
  parallelism: 3
  completionMode: Indexed
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: c
          image: busybox:1.36
          command: ["sh", "-c", "echo shard $JOB_COMPLETION_INDEX"]
```
Observe: each pod prints a different shard number (0, 1, 2).

### 237. Clean up finished Jobs automatically
Avoid piles of completed pods.
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: self-cleaning
  namespace: lab
spec:
  ttlSecondsAfterFinished: 30
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: c
          image: busybox:1.36
          command: ["echo", "bye"]
```
Observe: the Job and its pods disappear about 30 seconds after finishing.

### 238. Limit Job runtime
Stop a job that runs too long.
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: bounded
  namespace: lab
spec:
  activeDeadlineSeconds: 15
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: c
          image: busybox:1.36
          command: ["sleep", "300"]
```
Observe: the Job fails with `DeadlineExceeded` and its pod is terminated.

### 239. Fail fast with a pod failure policy
Stop retrying on a non-retriable exit code.
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: failfast
  namespace: lab
spec:
  backoffLimit: 5
  podFailurePolicy:
    rules:
      - action: FailJob
        onExitCodes:
          containerName: c
          operator: In
          values: [42]
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: c
          image: busybox:1.36
          command: ["sh", "-c", "exit 42"]
```
Observe: the Job fails after the first pod instead of retrying five times.

### 240. Create a CronJob
Run a Job on a schedule.
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: every-minute
  namespace: lab
spec:
  schedule: "*/1 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: c
              image: busybox:1.36
              command: ["sh", "-c", "date; echo tick"]
```
Observe: `kubectl get jobs -n lab -w` shows a new Job each minute.

### 241. Prevent overlapping runs
Skip a run if the previous one is still active.
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: no-overlap
  namespace: lab
spec:
  schedule: "*/1 * * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 1
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: c
              image: busybox:1.36
              command: ["sleep", "90"]
```
Observe: only one Job runs at a time, and the history keeps one success and one failure.

### 242. Trigger a CronJob manually
Run the schedule's job right now.
```bash
kubectl create job manual-run -n lab --from=cronjob/every-minute
kubectl logs job/manual-run -n lab
```
Observe: a one-off Job created from the CronJob's template.

### 243. Suspend a CronJob
Pause scheduling without deleting it.
```bash
kubectl patch cronjob every-minute -n lab -p '{"spec":{"suspend":true}}'
kubectl get cronjob every-minute -n lab
```
Observe: the `SUSPEND` column shows `True` and no new Jobs appear.

### 244. Set a CronJob time zone
Schedule in a named time zone (stable since 1.27).
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
  namespace: lab
spec:
  schedule: "0 2 * * *"
  timeZone: "Europe/Berlin"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: c
              image: busybox:1.36
              command: ["echo", "report"]
```
Observe: the Job runs at 02:00 Berlin time regardless of the control plane's own time zone.

### 245. Run a DaemonSet
Run one pod on every node.
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
  namespace: lab
spec:
  selector:
    matchLabels: { app: node-agent }
  template:
    metadata:
      labels: { app: node-agent }
    spec:
      containers:
        - name: c
          image: busybox:1.36
          command: ["sh", "-c", "echo running on $NODE; sleep 3600"]
          env:
            - name: NODE
              valueFrom: { fieldRef: { fieldPath: spec.nodeName } }
```
Observe: `kubectl get ds node-agent -n lab` shows DESIRED equal to the number of schedulable nodes.

### 246. Limit a DaemonSet to labeled nodes
Run only where a label exists.
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ssd-agent
  namespace: lab
spec:
  selector:
    matchLabels: { app: ssd-agent }
  template:
    metadata:
      labels: { app: ssd-agent }
    spec:
      nodeSelector:
        disktype: ssd
      containers:
        - name: c
          image: busybox:1.36
          command: ["sleep", "3600"]
```
Observe: pods appear only on nodes labeled `disktype=ssd`; add or remove the label to see pods follow.

### 247. Update a DaemonSet gradually
Roll node by node.
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: rolling-agent
  namespace: lab
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  selector:
    matchLabels: { app: rolling-agent }
  template:
    metadata:
      labels: { app: rolling-agent }
    spec:
      containers:
        - name: c
          image: busybox:1.36
          command: ["sleep", "3600"]
```
Observe: an image change replaces pods one node at a time.

### 248. Create a headless Service for a StatefulSet
Stable DNS names need a headless Service.
```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: lab
spec:
  clusterIP: None
  selector:
    app: db
  ports:
    - name: redis
      port: 6379
```
Observe: no ClusterIP is allocated; DNS returns pod addresses.

### 249. Run a StatefulSet
Get stable names and per-pod storage.
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
  namespace: lab
spec:
  serviceName: db
  replicas: 3
  selector:
    matchLabels: { app: db }
  template:
    metadata:
      labels: { app: db }
    spec:
      containers:
        - name: redis
          image: redis:7.2-alpine
          ports: [{ containerPort: 6379, name: redis }]
          volumeMounts: [{ name: data, mountPath: /data }]
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 100Mi
```
Observe: pods `db-0`, `db-1`, `db-2` start one at a time, each with its own PVC `data-db-N`.

### 250. Resolve StatefulSet pod DNS names
Reach one specific replica.
```bash
kubectl run dnstest -n lab --rm -it --restart=Never --image=busybox:1.36 -- nslookup db-0.db.lab.svc.cluster.local
```
Observe: the IP of `db-0`. The name survives pod rescheduling even though the IP may change.

### 251. Prove StatefulSet storage identity
Delete a pod and see the same volume return.
```bash
kubectl exec db-1 -n lab -- sh -c 'echo marker > /data/marker'
kubectl delete pod db-1 -n lab
kubectl wait --for=condition=Ready pod/db-1 -n lab --timeout=90s
kubectl exec db-1 -n lab -- cat /data/marker
```
Observe: `marker` is still there because the pod re-attached `data-db-1`.

### 252. Scale a StatefulSet down
Observe ordered termination and kept volumes.
```bash
kubectl scale statefulset db -n lab --replicas=1
kubectl get pods,pvc -n lab -l app=db
```
Observe: `db-2` stops first, then `db-1`. The PVCs `data-db-1` and `data-db-2` remain by default.

### 253. Update a StatefulSet in stages
Canary one replica with `partition`.
```bash
kubectl scale statefulset db -n lab --replicas=3
kubectl patch statefulset db -n lab -p '{"spec":{"updateStrategy":{"type":"RollingUpdate","rollingUpdate":{"partition":2}}}}'
kubectl set image statefulset/db redis=redis:7.2.5-alpine -n lab
```
Observe: only `db-2` (ordinal 2 and above) is updated; lower ordinals keep the old image until you lower the partition.

### 254. Start StatefulSet pods in parallel
Skip ordered start-up for independent replicas.
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: parallel-sts
  namespace: lab
spec:
  serviceName: db
  replicas: 3
  podManagementPolicy: Parallel
  selector:
    matchLabels: { app: parallel-sts }
  template:
    metadata:
      labels: { app: parallel-sts }
    spec:
      containers:
        - name: c
          image: busybox:1.36
          command: ["sleep", "3600"]
```
Observe: all three pods start at once rather than one after another.

### 255. Delete StatefulSet but keep volumes
Check the retention behaviour.
```bash
kubectl delete statefulset db -n lab
kubectl get pvc -n lab
```
Observe: PVCs remain unless the StatefulSet sets `persistentVolumeClaimRetentionPolicy.whenDeleted: Delete`.

## RBAC and security

### 256. Create a ServiceAccount
Give a workload its own identity.
```bash
kubectl create serviceaccount app-sa -n lab
kubectl get serviceaccount app-sa -n lab
```
Observe: the account exists with no permissions beyond what every authenticated account gets.

### 257. Create a Role
Define namespaced permissions.
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: lab
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
```
Observe: a Role grants nothing until it is bound.

### 258. Bind a Role to a ServiceAccount
Attach permissions to an identity.
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-sa-pod-reader
  namespace: lab
subjects:
  - kind: ServiceAccount
    name: app-sa
    namespace: lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```
Observe: `roleRef` cannot be changed later; delete and recreate the binding to change it.

### 259. Test permissions by impersonation
Check what an identity can do.
```bash
kubectl auth can-i list pods -n lab --as=system:serviceaccount:lab:app-sa
kubectl auth can-i delete pods -n lab --as=system:serviceaccount:lab:app-sa
kubectl auth can-i list secrets -n lab --as=system:serviceaccount:lab:app-sa
```
Observe: `yes`, `no`, `no`.

### 260. List everything an identity can do
Audit a ServiceAccount.
```bash
kubectl auth can-i --list -n lab --as=system:serviceaccount:lab:app-sa
```
Observe: a table of resources and verbs, including some default discovery permissions.

### 261. Call the API from inside a pod
Use the mounted token.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-caller
  namespace: lab
spec:
  serviceAccountName: app-sa
  restartPolicy: Never
  containers:
    - name: c
      image: curlimages/curl:8.8.0
      command:
        - sh
        - -c
        - >
          curl -s --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
          -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)"
          https://kubernetes.default.svc/api/v1/namespaces/lab/pods | head -c 300
```
Observe: JSON listing pods. Change the verb to something not granted and you get `403 Forbidden`.

### 262. Create a ClusterRole and bind it in one namespace
Reuse a permission set per namespace.
```bash
kubectl create clusterrole node-viewer --verb=get,list --resource=nodes
kubectl create clusterrolebinding app-sa-nodes --clusterrole=node-viewer --serviceaccount=lab:app-sa
kubectl auth can-i list nodes --as=system:serviceaccount:lab:app-sa
```
Observe: `yes`. Nodes are cluster-scoped, so a ClusterRoleBinding is required.

### 263. Use a built-in role
Grant read-only access with the `view` ClusterRole.
```bash
kubectl create rolebinding viewer -n lab --clusterrole=view --serviceaccount=lab:app-sa
kubectl auth can-i get deployments -n lab --as=system:serviceaccount:lab:app-sa
```
Observe: `yes`. The built-in `view` role excludes Secrets.

### 264. Find who can do something
Reverse-lookup access (needs the `kubectl-who-can` plugin).
```bash
kubectl who-can delete pods -n lab
```
Observe: a list of subjects. Without the plugin, search with `kubectl get rolebinding,clusterrolebinding -A -o wide`.

### 265. Run as a non-root user
Set a numeric user and group.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nonroot
  namespace: lab
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "id; sleep 3600"]
```
Observe: `kubectl logs nonroot -n lab` prints `uid=10001 gid=10001`.

### 266. Block running as root
`runAsNonRoot` rejects images that use UID 0.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: root-blocked
  namespace: lab
spec:
  securityContext:
    runAsNonRoot: true
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `CreateContainerConfigError: container has runAsNonRoot and image will run as root`.

### 267. Use a read-only root filesystem
Stop writes outside declared volumes.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readonly-root
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "touch /x || echo read-only; touch /tmp/ok && echo tmp-ok; sleep 3600"]
      securityContext:
        readOnlyRootFilesystem: true
      volumeMounts: [{ name: tmp, mountPath: /tmp }]
  volumes:
    - name: tmp
      emptyDir: {}
```
Observe: logs show `read-only` and `tmp-ok`.

### 268. Drop all capabilities
Remove Linux privileges the app does not need.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: caps
  namespace: lab
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "grep Cap /proc/1/status; sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```
Observe: `CapEff` is all zeros.

### 269. Enable the default seccomp profile
Filter dangerous system calls.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: seccomp
  namespace: lab
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
```
Observe: `kubectl exec seccomp -n lab -- grep Seccomp /proc/1/status` shows `Seccomp: 2`.

### 270. Fix volume ownership with fsGroup
Make mounted volumes writable by a non-root group.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fsgroup
  namespace: lab
spec:
  securityContext:
    runAsUser: 10001
    fsGroup: 20000
  volumes:
    - name: data
      emptyDir: {}
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "ls -ld /data; touch /data/f && echo ok; sleep 3600"]
      volumeMounts: [{ name: data, mountPath: /data }]
```
Observe: `/data` is group `20000` and the write succeeds.

### 271. Enforce Pod Security Standards on a namespace
Reject pods that violate the restricted profile.
```bash
kubectl create namespace secure
kubectl label namespace secure pod-security.kubernetes.io/enforce=restricted
kubectl run bad -n secure --image=busybox:1.36 -- sleep 3600
```
Observe: the pod is rejected with `violates PodSecurity "restricted:latest"` and a list of missing settings.

### 272. Run a compliant pod in the restricted namespace
Satisfy every restricted requirement.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: compliant
  namespace: secure
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: c
      image: busybox:1.36
      command: ["sleep", "3600"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```
Observe: the pod is admitted and runs.

### 273. Warn instead of enforce
Roll out policy without breaking workloads.
```bash
kubectl label namespace lab pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/audit=restricted
kubectl run warn-test -n lab --image=busybox:1.36 -- sleep 3600
```
Observe: the pod is created, and kubectl prints a warning listing the violations.

## Debugging and operations

### 274. Triage a broken pod in four commands
Use the same order every time.
```bash
kubectl get pod crash -n lab -o wide
kubectl describe pod crash -n lab | tail -20
kubectl logs crash -n lab --previous
kubectl get events -n lab --sort-by=.lastTimestamp | tail
```
Observe: state, then events, then the app's last output, then the surrounding cluster events.

### 275. Read logs from many pods at once
Aggregate logs by label.
```bash
kubectl logs -n lab -l app=web --all-containers --prefix --tail=5
```
Observe: each line is prefixed with the pod and container name.

### 276. Find pods that are not Ready
Spot unhealthy pods across the cluster.
```bash
kubectl get pods -A --no-headers | awk '{split($3,a,"/"); if (a[1]!=a[2] || $4!="Running") print}'
```
Observe: pods whose ready count differs from the total or whose status is not `Running` (completed Jobs also appear).

### 277. Sort pods by restart count
Find the most unstable containers.
```bash
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' | tail -5
```
Observe: the pods with the highest restart counts appear last.

### 278. List images running in the cluster
Audit what you deploy.
```bash
kubectl get pods -A -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' | sort | uniq -c | sort -rn
```
Observe: a count per image and tag. Look for `latest` and unexpected registries.

### 279. Check API server health
Query the health endpoints.
```bash
kubectl get --raw '/readyz?verbose' | head -20
kubectl get --raw '/livez'
```
Observe: a list of checks, each `ok`. Quote the URL so your shell does not treat `?` as a glob.

### 280. Turn up kubectl logging
See the HTTP calls kubectl makes.
```bash
kubectl get pods -n lab -v=8 2>&1 | head -30
```
Observe: request URLs, headers, and response bodies. Useful for understanding API behaviour and auth failures.

### 281. Debug networking with a toolbox pod
Use a pod with network tools.
```bash
kubectl run netshoot -n lab --rm -it --restart=Never --image=nicolaka/netshoot -- bash
```
Observe: inside, try `dig web.lab.svc.cluster.local`, `curl -v http://web`, and `ss -tlnp`.

### 282. Trace a failing Service
Check each hop between client and pod.
```bash
kubectl get svc web -n lab -o jsonpath='{.spec.selector}{"\n"}'
kubectl get pods -n lab -l app=web -o wide
kubectl get endpointslices -n lab -l kubernetes.io/service-name=web
kubectl exec -n lab deploy/web -- wget -qO- http://127.0.0.1:8080 | head -3
```
Observe: selector, matching pods, endpoints, then the app answering locally. The first missing link is the bug.

### 283. Inspect a stuck rollout's ReplicaSet
Find why a new ReplicaSet cannot create pods.
```bash
kubectl get rs -n lab
kubectl describe rs -n lab -l app=web | grep -A5 -i -E 'warning|error' | head -20
```
Observe: quota, admission, or Pod Security errors appear on the ReplicaSet, not on a pod that never existed.

### 284. Find why a pod is stuck Terminating
Look for finalizers and the node.
```bash
kubectl get pod stuck -n lab -o jsonpath='{.metadata.finalizers}{"\n"}{.metadata.deletionTimestamp}{"\n"}{.spec.nodeName}{"\n"}'
```
Observe: a finalizer holding deletion, or a node that is `NotReady`. Removing finalizers or using `--force` skips cleanup, so understand the owner first.

### 285. Debug a node with a privileged shell
Inspect the node's filesystem through a debug pod.
```bash
NODE=$(kubectl get nodes -o name | head -1 | cut -d/ -f2)
kubectl debug node/"$NODE" -it --image=busybox:1.36
```
Observe: the node's root filesystem is mounted at `/host`. Delete the debug pod afterwards with `kubectl delete pod node-debugger-...`.

### 286. Watch events live
Follow cluster activity while you change something.
```bash
kubectl get events -n lab -w
```
Observe: events stream as pods are scheduled, pulled, started, and killed.

### 287. Check certificate expiry of the API server
Know when credentials expire.
```bash
kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -enddate
```
Observe: the CA's expiry date. On self-managed clusters, also track control plane certificates (`kubeadm certs check-expiration`).

## Kustomize and Helm

### 288. Build a Kustomize base
Group manifests under one `kustomization.yaml`.
```bash
mkdir -p /tmp/kz/base && cd /tmp/kz/base
cat > deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.27-alpine
EOF
cat > kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: [deployment.yaml]
EOF
kubectl kustomize .
```
Observe: the rendered Deployment. Nothing is applied.

### 289. Add an overlay that patches replicas
Change settings per environment.
```bash
mkdir -p /tmp/kz/overlays/prod && cd /tmp/kz/overlays/prod
cat > kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: lab
resources: [../../base]
replicas:
  - name: web
    count: 4
EOF
kubectl kustomize .
```
Observe: `namespace: lab` and `replicas: 4` in the output.

### 290. Change the image tag in an overlay
Override the image without editing the base.
```yaml
# /tmp/kz/overlays/prod/kustomization.yaml (add)
images:
  - name: nginxinc/nginx-unprivileged
    newTag: 1.27.1-alpine
```
Observe: `kubectl kustomize /tmp/kz/overlays/prod | grep image` shows the new tag.

### 291. Generate a ConfigMap with a hashed name
Force a rollout when config changes.
```yaml
# /tmp/kz/overlays/prod/kustomization.yaml (add)
configMapGenerator:
  - name: web-config
    literals:
      - MODE=prod
```
Observe: the ConfigMap name gets a suffix like `web-config-7b2k9t`. Changing the literal changes the name, which triggers a rollout in pods that reference it.

### 292. Render a Helm chart locally
Inspect the YAML before installing.
```bash
helm repo add example https://charts.example.com
helm template demo example/some-chart --version 1.2.3 -n lab | head -40
```
Observe: the rendered manifests. The repository and chart names are placeholders; substitute a chart you have vetted.

### 293. Install and roll back a Helm release
Use release history for rollback.
```bash
helm upgrade --install demo ./mychart -n lab --atomic --timeout 2m
helm history demo -n lab
helm rollback demo 1 -n lab
```
Observe: each upgrade adds a revision; `rollback` creates a new revision that matches revision 1. `./mychart` is a chart you create with `helm create mychart`.

### 294. Override Helm values safely
Layer values files and flags.
```bash
helm upgrade --install demo ./mychart -n lab -f values.yaml -f values-dev.yaml --set image.tag=1.0.1
helm get values demo -n lab --all
```
Observe: later `-f` files override earlier ones; `--set` overrides files.

## Extending the API

### 295. Define a CustomResourceDefinition
Add a new resource type.
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: widgets.demo.example.com
spec:
  group: demo.example.com
  scope: Namespaced
  names:
    kind: Widget
    plural: widgets
    singular: widget
    shortNames: [wg]
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [size]
              properties:
                size:
                  type: integer
                  minimum: 1
```
Observe: `kubectl api-resources | grep widgets` shows the new type.

### 296. Create a custom resource
Use the new type like any other object.
```yaml
apiVersion: demo.example.com/v1
kind: Widget
metadata:
  name: first
  namespace: lab
spec:
  size: 3
```
Observe: `kubectl get wg -n lab`. Setting `size: 0` is rejected by the schema's `minimum: 1`.

### 297. Validate with a ValidatingAdmissionPolicy
Enforce a rule with a CEL expression, without a webhook (GA in 1.30).
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: max-replicas
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: "object.spec.replicas <= 10"
      message: "replicas must be 10 or fewer"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: max-replicas
spec:
  policyName: max-replicas
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: lab
```
Observe: `kubectl scale deployment web -n lab --replicas=20` is rejected with the policy message.

### 298. Apply with server-side apply
Track field ownership by manager name.
```bash
kubectl apply --server-side --field-manager=team-a -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: shared
  namespace: lab
data:
  owner: team-a
EOF
kubectl get cm shared -n lab --show-managed-fields -o yaml | grep -A4 managedFields
```
Observe: `team-a` owns the `owner` field. Applying a different value from another manager fails with a conflict unless you pass `--force-conflicts`.

### 299. Hold deletion with a finalizer
See how finalizers block deletion until removed.
```bash
kubectl create configmap guarded -n lab --from-literal=a=b
kubectl patch configmap guarded -n lab -p '{"metadata":{"finalizers":["example.com/cleanup"]}}' --type=merge
kubectl delete configmap guarded -n lab --wait=false
kubectl get configmap guarded -n lab -o jsonpath='{.metadata.deletionTimestamp}{"\n"}'
```
Observe: the object stays with a `deletionTimestamp`. Remove the finalizer with `kubectl patch ... -p '{"metadata":{"finalizers":null}}'` to let it go.

### 300. Inspect a leader election Lease
Controllers elect leaders with Lease objects.
```bash
kubectl get lease -n kube-system
kubectl get lease kube-controller-manager -n kube-system -o jsonpath='{.spec.holderIdentity}{"\n"}'
```
Observe: the identity of the active controller manager. On managed clusters the control plane Leases may be hidden.


