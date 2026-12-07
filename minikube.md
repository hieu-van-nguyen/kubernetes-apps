# Minikube Deep-Dive for Senior Engineers

Estimated reading time: ~2 hours. Audience: engineers who already know Kubernetes concepts (see `KUBERNETES_GUIDE.md`) and want to run, tune, debug, and automate local clusters with minikube.

## Table of Contents

1. [What Minikube Is and Is Not](#1-what-minikube-is-and-is-not)
2. [Architecture Internals](#2-architecture-internals)
3. [Installation](#3-installation)
4. [Drivers and Container Runtimes](#4-drivers-and-container-runtimes)
5. [Starting a Cluster: Flags, Config, and Profiles](#5-starting-a-cluster-flags-config-and-profiles)
6. [Core Commands](#6-core-commands)
7. [Addons](#7-addons)
8. [Getting Images Into the Cluster](#8-getting-images-into-the-cluster)
9. [Networking and Reaching Services](#9-networking-and-reaching-services)
10. [Storage and Mounts](#10-storage-and-mounts)
11. [Multi-Node Clusters](#11-multi-node-clusters)
12. [Corporate Networks: Proxies, Custom CAs, Registries](#12-corporate-networks-proxies-custom-cas-registries)
13. [Development Workflows](#13-development-workflows)
14. [Using Minikube in CI and Testing](#14-using-minikube-in-ci-and-testing)
15. [Resource Tuning and Performance](#15-resource-tuning-and-performance)
16. [Upgrades, Versions, and Lifecycle](#16-upgrades-versions-and-lifecycle)
17. [Troubleshooting](#17-troubleshooting)
18. [Minikube vs kind, k3d, Docker Desktop, and Others](#18-minikube-vs-kind-k3d-docker-desktop-and-others)
19. [Cheat Sheet](#19-cheat-sheet)

Conventions:

- This guide was written without a minikube binary available to check flags. Defaults (container runtime, CNI) vary by version, so set them explicitly and confirm with `minikube start --help`.
- Commands prefixed with `$` run in your shell. Output follows without a prefix.
- Version numbers, driver availability, and feature status below were written from memory and are **unverified**. Run `minikube version` and `minikube start --help`, and check the upstream release notes (minikube.sigs.k8s.io) before relying on a specific flag or driver.
- Image names, hostnames, and credentials are placeholders (`registry.example.com`, `example.com`).
- Kubernetes concepts (Pods, Services, probes, RBAC) are not re-taught here. See `KUBERNETES_GUIDE.md`.

---

## 1. What Minikube Is and Is Not

### 1.1 Purpose

Minikube creates a **local Kubernetes cluster** on a developer machine. It is a Kubernetes SIG project (SIG Cluster Lifecycle) whose goal is to be the most faithful and portable way to run a real, conformant cluster locally, on macOS, Linux, and Windows.

It gives you:

- A real control plane built with **kubeadm**, not a simulator. The API server, etcd, scheduler, controller manager, kubelet, and CoreDNS are the upstream components.
- A choice of **isolation backends** (called drivers): a VM (hypervisor), a container (Docker/Podman), or bare metal (the `none` driver on Linux).
- A choice of **container runtime** inside the cluster: containerd, CRI-O, or Docker via cri-dockerd. The default depends on driver and minikube version (verify with `kubectl get nodes -o wide`, CONTAINER-RUNTIME column).
- One command to select a **Kubernetes version**, so you can reproduce an older production version or test an upgrade.
- **Addons** (ingress, metrics-server, registry, dashboard, and more) toggled with one command.
- **Profiles**: several independent clusters side by side.
- Helpers for the inner dev loop: loading images, tunnels to reach LoadBalancer Services, host directory mounts, and `minikube kubectl`.

### 1.2 What it is not

- **Not production.** Single control plane by default, no high availability, local storage, and a throwaway lifecycle.
- **Not a performance benchmark environment.** Results depend on the VM or container layer, host CPU, and shared resources.
- **Not a faithful model of your cloud.** There is no cloud load balancer, cloud IAM, cloud CSI driver, or cloud CNI. Anything that depends on those needs emulation or a real cluster.
- **Not the lightest option.** kind and k3d start faster and use less memory for many CI-style use cases (Section 18).
- **Not a Docker replacement.** It uses a container runtime inside its own node. Images on your host Docker daemon are not visible to the cluster unless you load or build them into it (Section 8).

### 1.3 When minikube is the right tool

- You want a realistic cluster with a **specific Kubernetes version** and standard kubeadm layout.
- You need **VM-level isolation** (for example to test kernel modules, host networking behavior, or CNI plugins that need a real node OS).
- You need **addons** and a consistent experience across macOS, Linux, and Windows for a mixed team.
- You want **multiple profiles** (for example `dev`, `upgrade-test`, `cni-test`).
- You are teaching or learning Kubernetes and want something forgiving that can be deleted and recreated in minutes.

### 1.4 Terminology used throughout

- **Node**: the minikube machine (VM or container) that runs Kubernetes. For a single-node cluster, one machine runs both control plane and workloads.
- **Driver**: how the node machine is created (docker, podman, qemu, vfkit, virtualbox, kvm2, hyperv, vmware, none, ssh).
- **Profile**: a named cluster (default name `minikube`), with its own node(s), config, and kubeconfig context.
- **Container runtime**: the CRI implementation inside the node (containerd, CRI-O, Docker).
- **Addon**: a bundled optional component with manifests that minikube applies for you.
- **Machine store**: the local directory where minikube keeps profiles, caches, and certificates (default `~/.minikube`, override with `MINIKUBE_HOME`).

---

## 2. Architecture Internals

### 2.1 Layers

```text
Your host (macOS / Linux / Windows)
  |
  |  minikube CLI  --- reads/writes --->  ~/.minikube/  (profiles, certs, cache, machines)
  |                --- updates      --->  ~/.kube/config (context named after the profile)
  |
  +-- Driver layer: creates the "node machine"
        - VM drivers:        hypervisor boots a VM from the minikube ISO (Buildroot-based)
        - Container drivers: docker/podman run a "kicbase" container (systemd inside)
        - none:              uses the host directly (Linux only; no isolation)
        |
        +-- Node OS: runs systemd, container runtime, kubelet
              |
              +-- kubeadm-provisioned control plane (static pods):
                    kube-apiserver, etcd, kube-scheduler, kube-controller-manager
              +-- kube-proxy, CoreDNS, storage-provisioner, CNI
              +-- your workloads
```

### 2.2 VM drivers vs container drivers

- **VM drivers** boot the **minikube ISO**: a small Linux image (built with Buildroot) containing systemd, a container runtime, and the tools kubeadm needs. The VM has its own kernel. Isolation is strong. Cost: slower start, higher RAM overhead, and hypervisor setup differences by OS.
- **Container drivers** (docker, podman) run a special image called **kicbase** ("Kubernetes in Container base"). It is a full-ish Ubuntu-based image with systemd as PID 1, a container runtime, and kubeadm prerequisites. The container is started privileged, so the "node" shares the host kernel (on Linux) or the Docker Desktop VM's kernel (on macOS and Windows). Cost: weaker isolation, but fast start and easy resource sharing.

Implications you will meet:

- With a container driver on macOS or Windows, there are **two** layers of virtualization: your container engine's Linux VM, then the kicbase container. Port forwarding and file mounts cross both.
- On Linux with the docker driver, the node is just a container on your host. You can `docker ps` and see it, and `docker exec -it minikube bash` to enter it (minikube's own `minikube ssh` does the same thing with the right user).
- With a VM driver, `minikube ip` returns the VM's address on a host-only or NAT-bridged virtual network, reachable directly from the host. With the docker driver on macOS/Windows, the node IP is **not** routable from the host (Section 9).

### 2.3 What `minikube start` does

Roughly, in order:

1. Parse flags, config (`~/.minikube/config/config.json`), and environment variables (`MINIKUBE_*`).
2. Pick a driver (explicit `--driver`, or autodetect the best available).
3. Run **preflight checks** ("guest checks", "host checks"): driver installed, virtualization enabled, enough CPU and memory, disk space, port conflicts, known-bad configurations.
4. Download and cache needed artifacts: the minikube ISO or kicbase image, the Kubernetes binaries or a **preload tarball** (an archive of pre-pulled control plane images for the chosen version and runtime), and `kubectl` if requested.
5. Create the node machine via the driver.
6. Provision the OS: certificates, container runtime config, Docker/containerd daemon options, kubelet systemd unit.
7. Run **`kubeadm init`** (or `kubeadm join` for extra nodes) with a generated config.
8. Install the CNI, apply default addons (`storage-provisioner`, `default-storageclass`), and wait for components to become healthy.
9. Write or update the kubeconfig entry and set the current context.

If something fails, `minikube logs` collects logs from the node (kubelet, container runtime, kubeadm, and system components). Section 17 covers triage.

### 2.4 Where things live

- `~/.minikube/profiles/<name>/config.json`: the profile's config, including driver, memory, CPUs, Kubernetes version, runtime, and node list.
- `~/.minikube/machines/<name>/`: VM disk images, SSH keys, and driver state.
- `~/.minikube/cache/`: downloaded ISOs, kicbase images, binaries, preload tarballs, and cached images.
- `~/.minikube/certs/`: custom CA certificates you place here are injected into the node (Section 12).
- `~/.minikube/files/`: any files placed here are copied into the node at the same path on start (a simple file-sync hook).
- `~/.minikube/addons/`: custom addon manifests.
- `~/.kube/config`: updated with a cluster, user, and context named after the profile.

Everything is under `MINIKUBE_HOME` if set. `minikube delete --purge` removes all profiles and the machine store (destructive).

### 2.5 Components inside the node

- **kubelet** is a systemd service. Control plane components are **static pods** from `/etc/kubernetes/manifests`.
- **etcd** data lives on the node's disk (inside the VM disk or the kicbase container's volume).
- **CoreDNS**, **kube-proxy**, and the storage provisioner run as normal pods in `kube-system`.
- **CNI**: auto-selected based on the node count and runtime. The default depends on driver, runtime, and node count (commonly bridge for a simple single node, and a cross-node CNI such as kindnet for multi-node or some container-driver setups; unverified). Check `kubectl get pods -n kube-system`. You can choose Calico, Cilium, Flannel, or bridge with `--cni`.
- **Container runtime**: the default varies by driver and minikube version (it has been Docker via cri-dockerd, and newer versions may default to containerd, at least for some drivers; unverified). Select explicitly with `--container-runtime` rather than relying on the default.

---

## 3. Installation

### 3.1 Prerequisites

- **CPU/RAM/disk**: at least 2 CPUs, 2 GB RAM free for minikube, and about 20 GB free disk are the documented minimums. Realistic development with ingress, metrics-server, and a few services wants 4 CPUs and 6-8 GB.
- **Virtualization or a container engine**: one driver from Section 4.
- **Internet access** for the first start (ISO or kicbase, Kubernetes artifacts, images), unless you pre-cache (Section 14.5).
- **kubectl**: optional, because `minikube kubectl -- ...` runs a version-matched kubectl. Install your own for convenience.

### 3.2 macOS

Check your CPU architecture first. It determines the binary and the available drivers:

```bash
$ uname -m
arm64    # Apple Silicon
x86_64   # Intel
```

Homebrew (simplest):

```bash
$ brew install minikube
$ minikube version
```

Direct binary install (Apple Silicon shown; use `minikube-darwin-amd64` on Intel):

```bash
$ curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-darwin-arm64
$ sudo install minikube-darwin-arm64 /usr/local/bin/minikube
```

Verify checksums from the release page for anything you install by direct download, particularly on managed corporate machines.

Pick a driver on macOS (Section 4 has detail):

- **docker** (Docker Desktop, Colima, Rancher Desktop, OrbStack): easiest, works on both architectures. Recommended default.
- **podman**: works if you run a Podman machine. Historically less polished than docker.
- **vfkit** / **qemu** / **hyperkit**: VM options. Availability varies by architecture and minikube version (hyperkit is Intel-only and was deprecated; check the current docs).
- **virtualbox**: Intel Macs; Apple Silicon support has been limited. Check current status.

### 3.3 Linux

Binary install (x86-64):

```bash
$ curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
$ sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

For ARM64 use `minikube-linux-arm64`. Packages are also published for Debian (`.deb`) and Fedora/RHEL (`.rpm`), and some distributions package minikube themselves (versions may lag, so check `minikube version`).

Driver prerequisites on Linux:

- **docker**: install Docker Engine, and add your user to the `docker` group (this is root-equivalent, see `DOCKER_GUIDE.md` section 2.4). Log out and back in.
- **kvm2**: install `qemu-kvm`, `libvirt`, and the `docker-machine-driver-kvm2`; add your user to the `libvirt` group. Check `egrep -c '(vmx|svm)' /proc/cpuinfo` is nonzero and `/dev/kvm` exists.
- **podman**: rootless Podman is supported with the containerd runtime and cgroup v2 delegation; needs extra setup (see Section 4.5).
- **none**: runs Kubernetes directly on the host. Needs root, a container runtime, and `conntrack`, `crictl`, and CNI plugins installed. It **modifies your host** and is intended only for disposable CI machines.

### 3.4 Windows

```powershell
winget install Kubernetes.minikube
# or
choco install minikube
minikube version
```

Drivers on Windows: **docker** (Docker Desktop with the WSL 2 backend), **hyperv** (needs Hyper-V enabled, and an elevated PowerShell for first run), **virtualbox**, **vmware**. Hyper-V and VirtualBox conflict on some Windows versions unless Windows Hypervisor Platform support is configured. WSL 2 users often run the Linux binary inside WSL with the docker driver.

### 3.5 Companion tools

- **kubectl**: `brew install kubectl`, or use `minikube kubectl -- get pods -A`. A shell alias is handy: `alias kubectl="minikube kubectl --"` (this tracks the cluster's Kubernetes version, avoiding version skew beyond one minor).
- **Shell completion**: `source <(minikube completion zsh)` (also `bash`, `fish`, `powershell`).
- **k9s**, **Lens**, **Headlamp**: UIs that read your kubeconfig and work with minikube contexts.
- **Helm**, **Skaffold**, **Tilt**, **Telepresence**: install separately.

### 3.6 Verify the install

```bash
$ minikube version
$ minikube start --driver=docker       # asks you to run it; it creates a node
$ kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.xx.x
$ minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

### 3.7 Uninstall and cleanup

```bash
$ minikube delete --all                # delete every profile
$ minikube delete --all --purge        # also delete ~/.minikube (caches and config)
$ brew uninstall minikube              # or remove the binary you installed
$ kubectl config get-contexts          # stale contexts are removed by delete, but verify
```

---

## 4. Drivers and Container Runtimes

### 4.1 Choosing a driver

Decision guide:

- **macOS or Windows, you already use Docker Desktop (or an equivalent)**: use `docker`. Fastest to a working cluster.
- **Linux workstation**: `docker` is the easiest. `kvm2` gives VM isolation and a directly routable node IP. Rootless `podman` fits no-root requirements.
- **Need a real kernel per node** (kernel modules, sysctls, CNI/eBPF testing): a VM driver (`kvm2`, `qemu`, `vfkit`, `hyperv`, `virtualbox`).
- **Disposable CI VM**: `none` (or `docker`).
- **Existing remote machine**: the `ssh` driver provisions minikube on a remote host you can SSH into (a niche option; check its current status).

List what minikube detects on your machine and why a choice is unavailable:

```bash
$ minikube config defaults driver       # list supported drivers
$ minikube start --alsologtostderr -v=3 # verbose output shows driver selection and why others were rejected
```

Set a persistent default:

```bash
$ minikube config set driver docker
$ minikube config view
```

### 4.2 Docker driver in detail

- Uses the `kicbase` image. The node is a privileged container named after the profile.
- **Pros**: fast start (tens of seconds after the first run), low overhead, works anywhere Docker runs, easy to share host resources.
- **Cons**: weaker isolation; the node is not reachable by IP from the host on macOS/Windows, so you use `minikube service`, `minikube tunnel`, or `kubectl port-forward` (Section 9); resource limits come from the container engine's VM on macOS/Windows.
- **Resource limits**: on Docker Desktop, minikube's `--cpus` and `--memory` cannot exceed the Docker VM's allocation. Raise Docker Desktop's resources first, or start fails with a memory error.
- **Storage**: the node's data lives in a Docker volume named after the profile. Deleting the profile deletes it.
- On Linux you can inspect the node: `docker ps --filter name=minikube`, `docker exec -it minikube journalctl -u kubelet`.

### 4.3 VM drivers in detail

- **kvm2 (Linux)**: libvirt/KVM. Near-native speed. Node IP is on a libvirt network and reachable from the host. Requires libvirt setup and group membership.
- **qemu (all OSes)**: portable, and a common choice when other hypervisors are unavailable. On macOS, networking modes matter (user-mode networking is simplest; `socket_vmnet` provides a routable network and needs a privileged helper). Check the current docs for the recommended mode.
- **vfkit (macOS)**: uses Apple's Virtualization.framework. Appears in newer minikube versions as an option for Apple Silicon and Intel. Verify status for your version.
- **hyperkit (macOS Intel)**: older hypervisor driver; deprecated. Prefer another driver on new setups.
- **hyperv (Windows)**: needs Hyper-V and an elevated shell. Creating an external virtual switch may be required for certain networking.
- **virtualbox**: cross-platform in principle. Conflicts with other hypervisors on some systems. Check Apple Silicon support before choosing it.
- **vmware**: VMware Fusion/Workstation, requiring a separate driver binary.

VM drivers use the **minikube ISO**, downloaded on first start and cached. Disk size is set with `--disk-size` (default about 20 GB).

### 4.4 The none driver (Linux only)

- Runs the Kubernetes components **on your host**, with no isolation, as root.
- Requires: root, a container runtime on the host, `conntrack`, `crictl`, CNI plugins, and `cri-dockerd` if you use Docker.
- Leaves traces on the host (systemd units, `/etc/kubernetes`, iptables rules, `/var/lib/kubelet`). `minikube delete` cleans most of it.
- Use it in throwaway CI VMs where nested virtualization or nested containers are unavailable. Never on a workstation you care about.

### 4.5 Podman driver

- Docker-compatible workflow without a root daemon. On Linux it supports rootless mode, with constraints: needs the `containerd` or `cri-o` runtime, cgroup v2 with systemd delegation, and some kernel settings for unprivileged operation.
- On macOS/Windows, it uses a Podman machine VM.
- Feature parity with the docker driver lags in some areas (for example some networking features and addons). Treat it as less battle-tested and check the documentation for current limitations.

### 4.6 Container runtimes inside the node

```bash
$ minikube start --container-runtime=containerd    # check the default for your version
$ minikube start --container-runtime=docker        # via cri-dockerd
$ minikube start --container-runtime=cri-o
```

- **containerd**: what most managed Kubernetes services use, so the best choice for production parity. It may or may not be minikube's default on your version, so set it explicitly.
- **docker**: needed if you want `minikube docker-env` to talk to the *node's* Docker daemon so `docker build` puts images straight into the cluster (Section 8.3). Kubernetes talks to Docker through the `cri-dockerd` shim.
- **cri-o**: useful if production runs OpenShift or CRI-O and you want to match.

Check what a running cluster uses: `kubectl get nodes -o wide` (CONTAINER-RUNTIME column) or `minikube profile list`.

Which runtime you pick changes which image-loading commands behave best (Section 8) and where image storage lives inside the node.

### 4.7 Driver and runtime compatibility notes

- `docker-env` (pointing your host's Docker CLI at the node) works only when the node runs Docker (`--container-runtime=docker`). With containerd, it does not apply, and `minikube image build` or `image load` is the alternative. Newer versions offer a `podman-env` equivalent for the CRI-O runtime.
- Changing driver or runtime on an **existing** profile is not supported in place. Delete and recreate the profile (`minikube delete -p NAME`).
- Preload tarballs exist per runtime and Kubernetes version. If a preload is not available for your combination, start is slower since images are pulled one by one.

---

## 5. Starting a Cluster: Flags, Config, and Profiles

### 5.1 The common `start` flags

```bash
$ minikube start \
    --profile=dev \
    --driver=docker \
    --kubernetes-version=v1.30.0 \
    --container-runtime=containerd \
    --cpus=4 --memory=6g --disk-size=40g \
    --nodes=1 \
    --cni=bridge \
    --addons=metrics-server,ingress \
    --extra-config=kubelet.max-pods=200
```

Key flags (confirm exact names with `minikube start --help`):

- `-p, --profile`: cluster name (default `minikube`).
- `--driver` / `--vm-driver`: backend (Section 4).
- `--kubernetes-version`: `vX.Y.Z`, `stable`, `latest`. Pin explicitly for reproducibility.
- `--container-runtime`: `containerd`, `docker`, `cri-o`.
- `--cpus`, `--memory` (in MB or with units like `6g`), `--disk-size`. Use `max` for cpus or memory where supported to take all that is available (use with care).
- `--nodes`: total node count (Section 11).
- `--cni`: `auto`, `bridge`, `calico`, `cilium`, `flannel`, `kindnet`, or a path to a manifest.
- `--addons`: comma-separated addons to enable at start.
- `--extra-config=component.key=value`: pass flags through to `kubelet`, `apiserver`, `controller-manager`, `scheduler`, `etcd`, or `kubeadm`.
- `--feature-gates`: Kubernetes feature gates (for example `--feature-gates=SidecarContainers=true` on versions where it applies).
- `--apiserver-ips`, `--apiserver-names`: extra SANs for the API server certificate (needed when accessing via a different hostname).
- `--listen-address`: bind forwarded ports to a non-loopback address (docker/podman drivers).
- `--ports`: publish extra host ports from the node container (docker/podman).
- `--static-ip`: fixed node IP for docker driver (useful for reproducible networking).
- `--mount` and `--mount-string`: mount a host directory at start (Section 10.2).
- `--docker-env`, `--docker-opt`: environment and options for the Docker daemon in the node (proxies, registry mirrors, insecure registries).
- `--insecure-registry`: allow HTTP or self-signed registries (Section 12.3).
- `--registry-mirror`: configure a pull-through mirror.
- `--image-mirror-country`, `--image-repository`: use a regional mirror for Kubernetes images.
- `--embed-certs`: embed certificates in kubeconfig instead of file paths (useful when sharing kubeconfig).
- `--wait=all|apiserver|system_pods|default_sa|...`: which components to wait for before returning (use `--wait=all` in CI, or `--wait=false` to skip).
- `--wait-timeout=6m`: how long to wait.
- `--delete-on-failure`: delete the cluster if start fails (handy in CI).
- `--force`: bypass some safety checks (for example running as root with docker). Understand the warning before using it.
- `--dry-run`: validate and print what would happen without creating anything.
- `-v=<n>`, `--alsologtostderr`: log verbosity for debugging.

### 5.2 Persistent configuration

Defaults can be stored so you do not repeat flags:

```bash
$ minikube config set driver docker
$ minikube config set cpus 4
$ minikube config set memory 6144
$ minikube config set kubernetes-version v1.30.0
$ minikube config set container-runtime containerd
$ minikube config view
- cpus: 4
- driver: docker
...
$ minikube config unset memory
```

This writes `~/.minikube/config/config.json`. **Profile-specific settings win** over global config, and explicit flags win over both. Be aware of one subtlety: some settings (CPUs, memory, driver) are applied only when the node is **created**. Changing them on an existing profile requires delete and recreate, or a warning is shown and the old value persists.

Environment variables mirror flags: `MINIKUBE_HOME`, `MINIKUBE_DRIVER`-style variables (the `MINIKUBE_` prefix with the flag name in upper case), `CHANGE_MINIKUBE_NONE_USER`, and the standard `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`. Prefer explicit flags or checked-in scripts to hidden environment state when sharing instructions with a team.

### 5.3 Profiles

A profile is an isolated cluster with its own node(s), config, and kubeconfig context.

```bash
$ minikube start -p dev  --kubernetes-version=v1.30.0
$ minikube start -p old  --kubernetes-version=v1.28.0 --cpus=2 --memory=3g
$ minikube profile list
(columns: Profile, VM Driver, Runtime, IP, Port, Version, Status, Nodes)
$ minikube profile dev               # set the active profile for subsequent commands
$ minikube status -p old
$ kubectl config use-context old     # context is named after the profile
$ minikube stop -p old
$ minikube delete -p old
```

Use profiles for: version-skew testing, upgrade rehearsals, CNI experiments, isolating projects, and parallel CI jobs (one profile per job).

Resources add up: each running profile reserves its own CPU and memory. Stop profiles you are not using.

### 5.4 Choosing the Kubernetes version

```bash
$ minikube config defaults kubernetes-version    # list versions this release knows about (verify this subcommand on your version)
$ minikube start --kubernetes-version=v1.29.5
```

Notes:

- Each minikube release supports a **range** of Kubernetes versions (usually the latest several minors plus a few older ones). Very old or very new versions can fail with an explicit message.
- To mirror production, match the **minor** version and, ideally, the patch.
- Downgrading a profile's Kubernetes version is **not supported**. Create a new profile for older versions.
- Upgrading in place (re-running `start` with a newer `--kubernetes-version`) is supported, with the usual Kubernetes caveats about skipping minors. See Section 16.

### 5.5 `kubeadm`-level customization

`--extra-config` takes `<component>.<flag>=<value>`:

```bash
$ minikube start \
    --extra-config=apiserver.service-node-port-range=1-65535 \
    --extra-config=kubelet.eviction-hard="memory.available<200Mi" \
    --extra-config=controller-manager.node-cidr-mask-size=26 \
    --extra-config=scheduler.v=4
```

Useful cases: widen NodePort range, enable API server audit logging or feature flags, tune kubelet eviction thresholds and `maxPods`, increase log verbosity for a control plane component, and set `apiserver.authorization-mode`.

Changes apply when the cluster is created (or restarted, for components that minikube re-renders). If a change does not take effect, delete and recreate the profile.

### 5.6 Starting, stopping, pausing

```bash
$ minikube stop            # stop the node, keep all state; fast to resume
$ minikube start           # resume the existing profile (flags that need re-creation are ignored with a warning)
$ minikube pause           # freeze Kubernetes containers (cgroup freezer), saving CPU without stopping the node
$ minikube unpause
$ minikube delete          # remove the profile and its node
```

`stop` then `start` preserves cluster state (etcd, PVs, images). `delete` is a full reset. Use `pause` when you want to free CPU for a while but keep the cluster instantly available.

---

## 6. Core Commands

### 6.1 Lifecycle

```bash
$ minikube start [flags]       # create or resume a cluster
$ minikube stop                # stop node(s), keep state
$ minikube pause / unpause     # freeze/unfreeze Kubernetes containers
$ minikube delete [-p NAME]    # delete a profile
$ minikube delete --all [--purge]
$ minikube status [-p NAME] [-o json]
$ minikube profile list [-o json]
$ minikube update-check        # is a newer minikube available?
$ minikube version [--short]
```

`minikube status` exit codes are scriptable: non-zero if components are stopped or unhealthy, so you can gate scripts on it (`minikube status >/dev/null || minikube start`).

### 6.2 Access and inspection

```bash
$ minikube ssh                           # shell in the node (use -n NODE for multi-node)
$ minikube ssh -- sudo crictl ps         # run one command in the node
$ minikube ip                            # node IP (routable only with VM drivers or Linux docker)
$ minikube logs                          # logs from node components
$ minikube logs --problems               # only lines minikube thinks indicate problems
$ minikube logs -f                       # follow
$ minikube kubectl -- get pods -A        # version-matched kubectl
$ minikube dashboard                     # opens the Kubernetes Dashboard (enables it on demand)
$ minikube dashboard --url               # print the URL instead of opening a browser
$ minikube update-context                # fix kubeconfig if the node IP changed
$ minikube cp ./local.txt minikube:/tmp/local.txt   # copy files host -> node (and back)
```

`minikube ssh` is the right way into the node for diagnosing kubelet or runtime issues. Inside, you have `crictl`, `journalctl`, `systemctl`, and standard tools:

```bash
$ minikube ssh
docker@minikube:~$ sudo crictl images
docker@minikube:~$ sudo journalctl -u kubelet --no-pager | tail -50
docker@minikube:~$ sudo systemctl status containerd
docker@minikube:~$ ls /etc/kubernetes/manifests    # static pod manifests
```

### 6.3 Service and networking helpers

```bash
$ minikube service list
$ minikube service api -n shop                # open a NodePort service in a browser (or tunnel it)
$ minikube service api -n shop --url          # print URL(s) only
$ minikube tunnel                             # give LoadBalancer services an external IP (needs root/sudo)
$ minikube tunnel -c                          # clean up stale tunnel routes
```

Detail in Section 9.

### 6.4 Images

```bash
$ minikube image ls [--format table|json]
$ minikube image load myapp:dev               # host Docker/Podman image -> cluster
$ minikube image load ./myapp.tar             # from a tar archive
$ minikube image build -t myapp:dev .         # build inside the cluster runtime
$ minikube image rm myapp:dev
$ minikube image pull busybox:1.36
$ minikube image tag SRC DST                  # (newer versions)
$ minikube cache add busybox:1.36             # older cache mechanism; still supported
```

Detail in Section 8.

### 6.5 Addons

```bash
$ minikube addons list
$ minikube addons enable ingress
$ minikube addons disable ingress
$ minikube addons enable metrics-server
$ minikube addons configure registry-creds    # interactive credential setup (placeholders only in docs)
$ minikube addons open dashboard              # open an addon's UI
```

Detail in Section 7.

### 6.6 Configuration and housekeeping

```bash
$ minikube config set|get|unset|view KEY [VALUE]
$ minikube config defaults KEY
$ minikube completion zsh
$ minikube mount ~/src:/mnt/src               # 9p/FUSE host mount (keep process running)
$ minikube node add|delete|list|start|stop    # multi-node management
$ minikube profile PROFILE
$ minikube license                            # open-source license information
$ minikube options                            # global flags
```

### 6.7 Global flags worth knowing

- `-p, --profile`: pick the profile for any command.
- `-o, --output`: `text` or `json` on commands like `status`, `profile list`, `addons list`.
- `--alsologtostderr`, `-v=N`: debug logging (try `-v=7` for driver details).
- `--rootless`: attempt a rootless setup (docker/podman drivers; limited support).
- `--interactive=false`: disable prompts (for scripts and CI).
- `--user`: record who ran the command in the audit log (minikube keeps an audit log of commands; see `minikube logs --audit`).

### 6.8 A typical day

```bash
$ minikube start -p dev                       # morning: resume (seconds if already created)
$ eval "$(minikube -p dev docker-env)"        # only with --container-runtime=docker
$ docker build -t myapp:dev .
$ kubectl apply -k deploy/overlays/dev
$ minikube service myapp --url
...
$ minikube stop -p dev                        # evening: stop and free RAM
```

---

## 7. Addons

### 7.1 What addons are

Addons are manifests (and sometimes images) that minikube embeds and applies to the cluster when enabled. They save you from hunting for the right YAML for common dev dependencies. They are **not** production-grade installs: versions are pinned by the minikube release and may lag upstream.

```bash
$ minikube addons list
```

Output lists each addon, the profile it applies to, and enabled/disabled status. Addon availability changes between minikube versions. Treat the list below as typical, not exhaustive.

### 7.2 Frequently used addons

- **ingress**: ingress-nginx controller. Lets you test `Ingress` resources locally. Verify the addon's maintenance status against the ingress-nginx project's status (see `KUBERNETES_GUIDE.md` section 8.4), and note that other ingress or Gateway controllers can be installed manually with Helm.
- **ingress-dns**: resolves `*.test`-style hostnames to the minikube IP via a local DNS configuration.
- **metrics-server**: powers `kubectl top` and HPA with resource metrics.
- **dashboard**: Kubernetes Dashboard web UI.
- **registry**: in-cluster Docker registry (Section 8.5). `registry-creds` injects pull secrets for private registries (ECR, GCR, Docker Hub, ACR).
- **storage-provisioner** and **default-storageclass**: on by default. Provide the `standard` StorageClass with hostPath-style dynamic PVs.
- **volumesnapshots** and **csi-hostpath-driver**: CSI-based storage with snapshot support, handy for testing snapshot/restore logic.
- **metallb**: bare-metal LoadBalancer implementation (alternative to `minikube tunnel`; needs an address range configured via `minikube addons configure metallb`).
- **istio-provisioner**, **istio**: Istio installation helpers (heavier; need more CPU and memory).
- **olm**: Operator Lifecycle Manager.
- **nvidia-device-plugin**, **nvidia-driver-installer**, **amd-gpu-device-plugin**: GPU access in supported setups (typically only with the kvm2 or docker drivers and appropriate host drivers).
- **gcp-auth**: injects Google Cloud credentials into pods (credentials-handling; use with caution and only on trusted dev machines).
- **headlamp**, **kong**, **cloud-spanner**, **pod-security-policy**-style legacy entries: availability varies by version.

### 7.3 Enabling and configuring

```bash
$ minikube addons enable metrics-server
$ minikube addons enable ingress
$ kubectl get pods -n ingress-nginx
$ kubectl top nodes
```

Enable at creation: `minikube start --addons=ingress,metrics-server`. Addon images are pulled the first time, so enabling several can slow the first start and the next ones too if images were not pre-cached.

Some addons need `configure`:

```bash
$ minikube addons configure metallb      # prompts for start and end IP of the pool
$ minikube addons configure registry-creds
```

Use only placeholder or short-lived credentials in anything shared. Credentials entered here are stored in the cluster, readable by anyone with access to that dev cluster.

### 7.4 Ingress example

```bash
$ minikube addons enable ingress
$ kubectl wait --namespace ingress-nginx \
    --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=120s
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  namespace: shop
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: api, port: { number: 80 } }
```

Reaching it depends on the driver:

- **VM drivers and Linux docker driver**: the node IP is routable. Add `<minikube ip> api.example.com` to `/etc/hosts`, then `curl http://api.example.com/`.
- **docker driver on macOS/Windows**: the node IP is not reachable. Run `minikube tunnel` in a separate terminal (it exposes the ingress controller on `127.0.0.1`, may prompt for sudo to bind ports 80/443), then map `api.example.com` to `127.0.0.1` in `/etc/hosts`.
- Without editing hosts: `curl -H 'Host: api.example.com' http://$(minikube ip)/` (VM or Linux docker).

### 7.5 Custom and local addons

You can place YAML in `~/.minikube/addons/` to have minikube copy it into the node's addon directory and apply it, but for anything beyond a quick experiment it is clearer to keep manifests in your repository and apply them with `kubectl apply -k` or a GitOps tool, the same way you would in other environments. That keeps the local setup consistent with the real deployment path.

### 7.6 Addon caveats

- Addon versions are tied to the minikube release. Upgrading minikube may change addon versions when you re-enable.
- `minikube addons disable X` removes the addon's resources. CRDs and namespaces created by some addons may linger.
- Some addons assume certain drivers or runtimes (for example GPU addons) and silently do nothing otherwise. Check pod status after enabling.

---

## 8. Getting Images Into the Cluster

This is the most common point of friction. The node has **its own image store**. An image that exists in your host's Docker is **not** automatically available to pods. If a pod shows `ErrImagePull` or `ImagePullBackOff` for a locally built image, this is the reason.

### 8.1 The four approaches

1. **`minikube image load`**: copy an already-built host image into the node.
2. **`minikube image build`**: build directly in the node's runtime.
3. **`minikube docker-env`** (Docker runtime only): point your host Docker CLI at the node's daemon.
4. **A registry**: push to a registry the node can pull from (the `registry` addon, or a real registry).

Choose by workflow (Section 8.6).

### 8.2 `image load` and `image build`

```bash
$ docker build -t myapp:dev .
$ minikube image load myapp:dev
$ minikube image ls | grep myapp
docker.io/library/myapp:dev
```

Notes:

- The loaded image is named as you tagged it, with `docker.io/library/` normalized in listings.
- Use `imagePullPolicy: IfNotPresent` (or `Never`) in the pod spec for locally loaded images. With the **`latest` tag** (or no tag), Kubernetes defaults to `Always`, which tries the registry and fails. Use an explicit non-`latest` tag.
- `load` copies the full image each time. For large images it is slow. Reloading a **changed image with the same tag** works with `--overwrite` on versions that support it (otherwise `image rm` first, then load). Confirm with `minikube image load --help`.
- Loading from a tar: `docker save myapp:dev -o myapp.tar && minikube image load myapp.tar`.

Build inside the cluster (no host Docker needed):

```bash
$ minikube image build -t myapp:dev .
$ minikube image build -t myapp:dev -f Dockerfile.dev --build-opt=build-arg=FOO=bar .
```

This uses BuildKit inside the node (via the runtime's builder), so the image lands directly in the right store. It does not consult your host Docker's layer cache. Cache behaviour differs from `docker build` locally.

### 8.3 `docker-env` (Docker runtime)

```bash
$ minikube start --container-runtime=docker
$ eval "$(minikube docker-env)"           # sets DOCKER_HOST, DOCKER_TLS_VERIFY, DOCKER_CERT_PATH, MINIKUBE_ACTIVE_DOCKERD
$ docker build -t myapp:dev .              # built inside the node; pods can use it immediately
$ docker images | head
$ eval "$(minikube docker-env -u)"         # unset: point back at host Docker
```

Caveats:

- The `eval` affects the **current shell only**. New terminals revert to host Docker unless you add it to your profile (not recommended, because it confuses unrelated Docker work).
- Works only if the node runs Docker. With containerd it will fail or do nothing useful.
- Build context is sent to the node's daemon, so large contexts are slow over the tunnel. `.dockerignore` matters (see `DOCKER_GUIDE.md` section 4.2).
- `minikube delete` destroys these images. Treat them as ephemeral.

### 8.4 Pulling from a private registry

Standard Kubernetes mechanics apply (see `KUBERNETES_GUIDE.md` section 9.5): create an `imagePullSecret`, reference it from the pod or ServiceAccount.

```bash
$ kubectl create secret docker-registry regcred \
    --docker-server=registry.example.com \
    --docker-username=dev --docker-password='<token>' -n shop
```

The `registry-creds` addon automates this for specific cloud registries, but it stores credentials in the cluster. Prefer short-lived tokens.

For nodes to *reach* the registry, corporate DNS, proxies, and CAs matter (Section 12).

### 8.5 The registry addon

```bash
$ minikube addons enable registry
$ kubectl -n kube-system get svc registry
```

The registry listens inside the cluster on port 80 (service) and on `<node-ip>:5000`. To push from the host:

- **Linux or VM driver**: `docker tag myapp:dev $(minikube ip):5000/myapp:dev && docker push $(minikube ip):5000/myapp:dev`. Your host Docker must trust an insecure registry at that address (`insecure-registries` in `daemon.json`) or push will fail on TLS.
- **docker driver on macOS/Windows**: the node IP is not reachable. Forward a port and push to localhost:

```bash
$ kubectl port-forward --namespace kube-system service/registry 5000:80 &
$ docker tag myapp:dev localhost:5000/myapp:dev
$ docker push localhost:5000/myapp:dev
```

Pods reference the image as `localhost:5000/myapp:dev`. This works because kubelet's container runtime on the node reaches the in-node registry address. For some runtimes you must start minikube with `--insecure-registry="10.0.0.0/24"` so the node trusts the in-cluster registry's HTTP endpoint.

### 8.6 Which approach to use

- **Quick iteration, Docker runtime**: `docker-env`. Fastest loop: build, deploy, no copy step.
- **Containerd and simple setups**: `minikube image build`, or `docker build` + `minikube image load`. Slightly slower for large images.
- **Matching real deployment flow** (pull from registry): the registry addon, or an actual registry with proper credentials.
- **Tilt or Skaffold**: both detect minikube and use the right loading strategy automatically (`skaffold` can use `minikube docker-env` or image load; Tilt has a minikube-specific fast path). Prefer them for hot reload loops (Section 13).
- **CI**: build once, `minikube image load`, or build with BuildKit and push to a CI-local registry.

### 8.7 Image troubleshooting

- `ErrImagePull`/`ImagePullBackOff` on a local image: not loaded into the node, or the tag is `latest` with the default `Always` policy. Check `minikube image ls`, set `imagePullPolicy: IfNotPresent`, and use a specific tag.
- Image present in `minikube image ls` but pod still pulls: image name mismatch (`docker.io/library/` prefix, registry hostname, or tag). Compare exact names.
- `exec format error` on start: the image was built for another architecture (arm64 host with an amd64 image or the reverse). Build for the node's platform: `docker build --platform linux/arm64 ...` on Apple Silicon.
- Stale image after rebuild: Kubernetes keeps the old image if the tag is unchanged and policy is `IfNotPresent`. Use a unique tag per build (commit SHA).
- Disk full in the node: `minikube ssh -- df -h`, then `minikube image rm` unused images or recreate with a larger `--disk-size`.

---

## 9. Networking and Reaching Services

### 9.1 What is reachable from where

Three network views:

1. **Inside the cluster**: Pod IPs, Service ClusterIPs, and DNS (`svc.cluster.local`). Standard Kubernetes behaviour (see `KUBERNETES_GUIDE.md` section 8).
2. **The node's network**: the VM or container where Kubernetes runs. NodePorts open here.
3. **Your host**: where you run `curl`, a browser, and your IDE.

The crux: **can your host route to the node's IP?**

- **VM drivers** (kvm2, hyperv, vfkit/qemu with a routable network): generally yes. `minikube ip` works, and NodePorts are directly reachable.
- **docker driver on Linux**: yes. The node is a container on the host's Docker bridge, which the host can route to.
- **docker driver on macOS and Windows**: **no**. The node lives inside a VM. Use `minikube service`, `minikube tunnel`, or `kubectl port-forward`.
- **QEMU with user-mode networking** (macOS): not directly routable. Use a socket_vmnet network or the same helpers as above.

### 9.2 Accessing a NodePort or ClusterIP service

```bash
$ kubectl expose deploy/api --type=NodePort --port=80 --target-port=8080
$ minikube service api --url
http://192.168.49.2:30123          # directly reachable (VM or Linux docker)
http://127.0.0.1:52341             # macOS docker driver: minikube opens a local tunnel (keep the terminal open)
```

On the docker driver for macOS/Windows, `minikube service` starts a local process forwarding a random localhost port. It must stay running, and the port changes each time.

`kubectl port-forward` is often simpler and works everywhere:

```bash
$ kubectl port-forward svc/api 8080:80 -n shop
$ curl localhost:8080
```

Port-forward is a debugging tool (single connection to one pod, drops on pod restart). It is perfect for dev, not a load or resilience test.

### 9.3 LoadBalancer services and `minikube tunnel`

Real clouds assign an external IP to `type: LoadBalancer`. On minikube it stays `<pending>` forever unless you run:

```bash
$ minikube tunnel
Status:
  machine: minikube
  pid: 12345
  route: 10.96.0.0/12 -> 192.168.49.2
  minikube: Running
  services: [api]
  errors: ...
```

`tunnel` creates a network route from your host to the Service CIDR (and for the docker driver on macOS, an SSH-based forward), then assigns external IPs. Facts:

- It needs elevated privileges to create routes or bind low ports, so it may prompt for `sudo`.
- It runs in the **foreground**. Leave a terminal open (or run it in the background and manage the process). Closing it removes the routes.
- External IPs are typically `127.0.0.1` (docker driver on macOS/Windows) or an address in the service CIDR (VM drivers).
- Multiple services can share the tunnel. Conflicts happen if two tunnels (profiles) try to claim the same routes. Use `minikube tunnel -c` to clean up stale routes.
- **MetalLB** is an alternative that assigns addresses from a pool you configure, closer to a bare-metal production setup, but it requires a routable node network.

### 9.4 DNS and hostnames

- In-cluster DNS is CoreDNS. Name resolution for `*.svc.cluster.local` works as usual.
- **From the host to cluster hostnames**: not automatic. Options: `/etc/hosts` entries, the `ingress-dns` addon (configures a local resolver for a TLD, with OS-specific resolver setup), or `dnsmasq` rules pointing a domain at `minikube ip` (or `127.0.0.1` with the tunnel).
- **From the node to the outside**: uses the host's DNS via the driver. Corporate DNS and VPNs can break this (Section 12 and 17).
- **Reaching a service on your host from pods**: `host.minikube.internal` resolves to the host from inside the node (minikube injects this entry). Use it to talk to a database or API running on your laptop. For kvm2 the address is the libvirt gateway. Check with `minikube ssh -- grep host.minikube.internal /etc/hosts`.

### 9.5 Exposing on the LAN and fixed ports

- `--listen-address=0.0.0.0` (docker/podman drivers) binds the forwarded API server and published ports to all interfaces. This exposes the dev cluster to your network. Do that only on trusted networks, with awareness that the cluster uses a dev-only admin credential.
- `--ports=8080:80` publishes additional ports on the node container (docker/podman drivers).
- `--apiserver-ips=<your LAN IP>` plus `--apiserver-names=<name>` adds SANs so remote `kubectl` against that address passes TLS verification.
- `--static-ip=192.168.200.200` (docker driver) fixes the node IP, which helps with hosts-file entries and firewall rules.

### 9.6 CNI choices

```bash
$ minikube start --cni=calico            # enables NetworkPolicy enforcement
$ minikube start --cni=cilium
$ minikube start --cni=flannel
$ minikube start --cni=bridge
```

- NetworkPolicy objects are only enforced if the CNI supports them (see `KUBERNETES_GUIDE.md` section 8.5). If you need to test policies locally, start with `--cni=calico` or `--cni=cilium`.
- Cilium may need more memory, and kernel features (eBPF) that depend on the node OS. VM drivers with the minikube ISO or a recent kernel are more predictable than a container driver on older Docker Desktop VMs.
- Switching CNI requires delete and recreate.

### 9.7 Overlapping subnets and VPNs

Minikube's networks (the docker network `minikube`, typically `192.168.49.0/24`, and the Service CIDR `10.96.0.0/12`) can overlap with VPN or corporate ranges. Symptoms: node unreachable, services time out only when on VPN, or traffic to some corporate hosts disappears. Fixes:

- Choose a different docker network subnet: `--subnet=192.168.100.0/24` (docker/podman drivers).
- Change the Service CIDR: `--service-cluster-ip-range=10.200.0.0/16` (must be set when creating the cluster).
- Use a different driver, or disconnect the VPN's split-tunnel conflicts.
- Plan these as in `KUBERNETES_GUIDE.md` section 8.1 (CIDR planning).

---

## 10. Storage and Mounts

### 10.1 Default dynamic storage

Minikube ships a `storage-provisioner` addon (enabled by default) and a default StorageClass named `standard`.

```bash
$ kubectl get storageclass
NAME                 PROVISIONER                RECLAIMPOLICY   VOLUMEBINDINGMODE
standard (default)   k8s.io/minikube-hostpath   Delete          Immediate
```

How it works:

- A PVC with no `storageClassName` uses `standard`. The provisioner creates a `hostPath` PV under `/tmp/hostpath-provisioner/<namespace>/<pvc>` **inside the node**.
- Data lives on the node's disk. It survives `minikube stop` and `start`, and is lost on `minikube delete`.
- `ReadWriteOnce` only in practice. There is no real attach/detach, so multi-node behaviour differs from cloud block storage: a PV tied to one node's path is not available on another node.
- `volumeBindingMode: Immediate` and no topology: you will not see zone-related scheduling problems locally that you would see in cloud clusters (see `KUBERNETES_GUIDE.md` section 10.3). If you rely on `WaitForFirstConsumer` behaviour, test it elsewhere.
- Many stateful Helm charts work, but performance and fsync behaviour are not representative of production storage.

Check inside the node:

```bash
$ minikube ssh -- ls -la /tmp/hostpath-provisioner/default/
$ minikube ssh -- df -h /
```

### 10.2 Mounting host directories

Two mechanisms:

**1. `minikube mount` (dynamic).** Starts a process that serves a host directory to the node over 9p (VM drivers) or similar:

```bash
$ minikube mount ~/src/myapp:/mnt/myapp
Mounting host path /Users/me/src/myapp into VM as /mnt/myapp ...
Successfully mounted ... (leave this process running)
```

Then reference `/mnt/myapp` as a `hostPath` volume in pods:

```yaml
volumes:
  - name: src
    hostPath: { path: /mnt/myapp, type: Directory }
```

Characteristics:

- The `minikube mount` process must **keep running**. If it exits, the mount disappears and pods may see stale handles.
- Options: `--uid`, `--gid`, `--mode`, `--9p-version`, `--msize`. Permission mismatches are the usual problem.
- 9p performance is poor for many small files (for example `node_modules`). Keep dependency directories in the image or a volume.
- File-watching (inotify) events do not reliably propagate through 9p, which breaks some hot-reload tools. Use polling modes or a sync tool.

**2. `--mount` at start (docker driver and others).**

```bash
$ minikube start --driver=docker --mount --mount-string="$HOME/src/myapp:/mnt/myapp"
```

With the docker driver, the mount is a bind mount into the kicbase container. It is simpler and faster than 9p but is also subject to the Docker Desktop VM's file sharing performance on macOS/Windows.

**3. Auto-mounted home or sync directories.** Some VM drivers auto-share your home directory (macOS/hyperkit historically), while other drivers do not. Do not rely on this. Check `minikube ssh -- ls /Users` or the driver documentation.

**4. `~/.minikube/files/`.** Files placed here are copied into the node at the corresponding path on `start`. For example `~/.minikube/files/etc/ssl/certs/corp-ca.pem` ends up at `/etc/ssl/certs/corp-ca.pem` in the node. Useful for configs and CAs, but copied only at start.

### 10.3 `minikube cp`

```bash
$ minikube cp ./config.yaml minikube:/tmp/config.yaml       # host -> node
$ minikube cp minikube:/var/log/syslog ./syslog.txt         # node -> host
$ minikube cp ./f.txt minikube-m02:/tmp/f.txt               # specific node in multi-node
```

Good for one-off transfers. Not a sync solution.

### 10.4 CSI hostpath driver and snapshots

To test snapshot and restore workflows locally:

```bash
$ minikube addons enable volumesnapshots
$ minikube addons enable csi-hostpath-driver
$ minikube addons disable storage-provisioner
$ minikube addons disable default-storageclass
$ kubectl patch storageclass csi-hostpath-sc -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

Then create `VolumeSnapshot` objects as in `KUBERNETES_GUIDE.md` section 10.4. This validates your manifests and controller logic, not the performance or consistency of your real CSI driver.

### 10.5 Persistence across lifecycle operations

- `minikube stop` / `start`: data and images persist.
- `minikube pause` / `unpause`: everything persists, containers frozen.
- Changing flags that need re-creation, or `minikube delete`: all node-local state is lost, including PVs, images, etcd data, and addon state.
- To keep something across recreation, store it on the host (a bind mount) or export it (`kubectl get -o yaml`, Velero, database dumps).

---

## 11. Multi-Node Clusters

### 11.1 Creating them

```bash
$ minikube start --nodes=3 -p multi --driver=docker --cni=calico
$ kubectl get nodes
NAME        STATUS   ROLES           AGE   VERSION
multi       Ready    control-plane   2m    v1.xx.x
multi-m02   Ready    <none>          90s   v1.xx.x
multi-m03   Ready    <none>          60s   v1.xx.x
$ minikube node list -p multi
```

The first node is the control plane. Additional nodes are workers named `-m02`, `-m03`, and so on. Each is its own VM or container, so memory and CPU requirements multiply. Three nodes with 2 CPUs and 2 GB each need 6 CPUs and 6 GB.

Add or remove later:

```bash
$ minikube node add -p multi                  # add a worker
$ minikube node add --control-plane -p multi  # experimental HA control plane (verify support for your version)
$ minikube node delete multi-m03 -p multi
$ minikube node stop multi-m02 -p multi
$ minikube node start multi-m02 -p multi
```

### 11.2 What multi-node is good for

- Testing **scheduling behaviour**: topology spread, pod anti-affinity, taints and tolerations, node affinity.
- Testing **drains and PDBs**: `kubectl drain multi-m02 --ignore-daemonsets` and observing rescheduling.
- Testing **DaemonSets** and per-node behaviour.
- Testing **rolling updates** across nodes, and connectivity across nodes via the CNI.
- Rehearsing **node failure**: `minikube node stop multi-m02`.

Zone-related testing: label nodes manually to emulate zones:

```bash
$ kubectl label node multi     topology.kubernetes.io/zone=zone-a --overwrite
$ kubectl label node multi-m02 topology.kubernetes.io/zone=zone-b --overwrite
$ kubectl label node multi-m03 topology.kubernetes.io/zone=zone-c --overwrite
```

This lets you validate `topologySpreadConstraints` logic from `KUBERNETES_GUIDE.md` section 6.2. Remember that storage and cloud behaviour are still not zonal.

### 11.3 Multi-node caveats

- **Storage**: the default hostPath provisioner is node-local, so a stateful pod rescheduled to another node sees an empty directory (or fails on a path mismatch). Newer versions improve this with a multi-node-aware setup, but treat persistence as node-bound unless you use a proper CSI setup.
- **CNI**: single-node bridge networking does not span nodes. Minikube picks a cross-node CNI automatically for multi-node, but check with `kubectl get pods -n kube-system`.
- **Ingress and addons**: some addons run on a single node and, for the docker driver on macOS, tunnels typically attach to the primary node's published ports.
- **Resource pressure**: it is easy to over-subscribe the laptop. Watch Docker Desktop's allocation and use `docker stats`.
- **`minikube image load`** loads to **all** nodes. Large images multiply the cost.
- **Control plane HA** is limited. Do not treat it as a model of production HA.
- **kind** is generally leaner for large multi-node test topologies (Section 18).

---

## 12. Corporate Networks: Proxies, Custom CAs, Registries

Corporate environments are the top source of "minikube does not work" reports. The failure modes are consistent, so work through them systematically.

### 12.1 Where network access is needed

1. **Host-side downloads** (the minikube CLI): the ISO or kicbase image, Kubernetes binaries, preload tarballs, and addon manifests.
2. **Node-side downloads**: the container runtime inside the node pulls control plane images (registry.k8s.io) and addon images, and workload images.
3. **Pod-side traffic**: your applications calling external services.
4. **Host-to-node and host-to-service** traffic (the earlier networking section).

Each can be blocked by a proxy, firewall, TLS inspection, or DNS policy independently.

### 12.2 HTTP(S) proxy configuration

Set proxy variables **in the shell that runs `minikube start`** so both the CLI and the node pick them up:

```bash
$ export HTTP_PROXY=http://proxy.example.com:3128
$ export HTTPS_PROXY=http://proxy.example.com:3128
$ export NO_PROXY=localhost,127.0.0.1,10.96.0.0/12,192.168.49.0/24,192.168.59.0/24,192.168.39.0/24,.svc,.cluster.local
$ minikube start
```

Rules that bite:

- **`NO_PROXY` must include the minikube node IP and the service CIDR.** If it does not, `kubectl` and cluster-internal traffic will be sent to the proxy and fail with timeouts or `Bad Gateway`. Minikube warns about this at start and suggests the addition (typically the node IP range for your driver, such as `192.168.49.0/24` for docker, `192.168.39.0/24` for kvm2, `192.168.59.0/24` for VirtualBox). Check your actual `minikube ip`.
- Include `.svc` and `.cluster.local` so in-cluster service names bypass the proxy. CIDR support in `NO_PROXY` varies by tool. Some programs accept only hostnames and IPs. Prefer explicit IPs where CIDR is not honored.
- Set both upper-case and lower-case variants if your tools disagree (`http_proxy`, `https_proxy`, `no_proxy`).
- Minikube copies the proxy variables into the node's container runtime configuration, so image pulls use the proxy. If you change the proxy later, delete and recreate (or reconfigure the runtime inside the node).
- Pods do **not** automatically inherit proxy variables. If your applications need the proxy, set them in the pod spec or via a mutating policy. Remember `NO_PROXY` there too.

Docker-driver-specific flags give finer control:

```bash
$ minikube start --docker-env HTTP_PROXY=$HTTP_PROXY --docker-env HTTPS_PROXY=$HTTPS_PROXY --docker-env NO_PROXY=$NO_PROXY
```

### 12.3 TLS inspection and custom CA certificates

Proxies that terminate TLS re-sign traffic with a corporate CA. Symptoms: `x509: certificate signed by unknown authority` while pulling images, downloading the ISO, or in applications.

Install the CA in the node so the container runtime and system tools trust it:

```bash
$ mkdir -p ~/.minikube/certs
$ cp corp-root-ca.pem ~/.minikube/certs/corp-root-ca.pem     # PEM; .pem or .crt
$ minikube delete && minikube start                           # certs in ~/.minikube/certs are installed at creation
```

Alternatives:

- `~/.minikube/files/etc/ssl/certs/corp-root-ca.pem` is copied to the node at start (and you may need to run `update-ca-certificates` inside the node).
- For the host CLI itself (download steps), the OS trust store needs the CA, which on managed machines is normally already installed.
- For application pods, you still need to add the CA in their images or via a mounted ConfigMap and the app's trust configuration.

Only install CAs your security team has approved. Do not disable TLS verification globally to get around errors (for example with `--insecure-skip-tls-verify` style options on downloads or runtime settings); fix the trust chain.

### 12.4 Registry mirrors and insecure registries

```bash
$ minikube start \
    --registry-mirror=https://mirror.example.com \
    --insecure-registry="registry.internal.example.com:5000" \
    --image-repository=registry.example.com/k8s    # pull Kubernetes control plane images from an internal mirror
```

- `--registry-mirror`: pull-through cache for Docker Hub style pulls.
- `--insecure-registry`: allow HTTP or self-signed TLS for a registry (CIDRs allowed). Use only for dev registries on trusted networks.
- `--image-repository`: where to pull `registry.k8s.io` images from. Needed in air-gapped or restricted setups, together with an internal mirror that has the images. Checks like `kubeadm config images list` tell you which images are needed.

### 12.5 DNS problems on corporate networks and VPNs

- Node-side DNS uses the host's resolvers (through the driver). If your corporate DNS is only reachable over VPN, or uses split DNS (internal-only zones), the node may not resolve internal hostnames or may fail to resolve anything when the VPN toggles.
- Test from the node: `minikube ssh -- nslookup registry.example.com` (or `getent hosts`). Test from a pod: `kubectl run -it --rm dns --image=busybox:1.36 --restart=Never -- nslookup registry.example.com`.
- CoreDNS forwards to the node's resolver. To force specific upstream servers, edit the `coredns` ConfigMap's `forward` plugin, or set pod `dnsConfig`.
- Restarting minikube after joining or leaving a VPN often fixes stale resolver state.
- See `KUBERNETES_GUIDE.md` section 8.3 for the `ndots` and DNS caveats that make slow DNS look like a network outage.

### 12.6 A checklist for "it will not start behind the proxy"

1. `NO_PROXY` includes the node IP, service CIDR, `localhost`, `127.0.0.1`, `.svc`, and `.cluster.local`.
2. The proxy allows `registry.k8s.io`, `storage.googleapis.com` (binaries, ISO, and preloads), `github.com` (releases), and your driver's download sources.
3. TLS inspection CA is installed in `~/.minikube/certs` before the first start.
4. Docker Desktop (if used) has the same proxy settings configured in its own preferences.
5. Run with `minikube start --alsologtostderr -v=7` and read the first failing network call.
6. `minikube logs --problems` and `minikube ssh -- sudo crictl pull registry.k8s.io/pause:3.9` (confirm the image tag against your version) to test pulls from inside the node.

---

## 13. Development Workflows

### 13.1 A baseline manifest workflow

```bash
$ minikube start -p dev --kubernetes-version=v1.30.0 --cpus=4 --memory=6g
$ kubectl create namespace shop
$ kubectl apply -k deploy/overlays/dev
$ kubectl -n shop rollout status deploy/api
$ minikube -p dev service api -n shop --url
```

Keep manifests and Kustomize overlays in the repository so that the same files used locally are used elsewhere (see `KUBERNETES_GUIDE.md` section 13). Use a local overlay that swaps in `imagePullPolicy: IfNotPresent`, smaller resource requests, one replica, and local hostnames.

### 13.2 Skaffold

Skaffold builds, loads, and deploys on each change, and understands minikube.

```yaml
# skaffold.yaml
apiVersion: skaffold/v4beta11
kind: Config
build:
  artifacts:
    - image: registry.example.com/team/api
      docker: { dockerfile: Dockerfile }
  local:
    push: false           # skaffold detects minikube and loads images instead of pushing
manifests:
  kustomize:
    paths: [deploy/overlays/dev]
deploy:
  kubectl: {}
portForward:
  - resourceType: service
    resourceName: api
    port: 80
    localPort: 8080
```

```bash
$ skaffold dev            # watch, rebuild, redeploy, stream logs, port-forward
$ skaffold run            # one-shot deploy
$ skaffold delete
```

Skaffold picks the minikube context and, for the Docker runtime, can build against the node's daemon; otherwise it loads images. Verify the schema version against your installed Skaffold (`skaffold version`).

### 13.3 Tilt

```python
# Tiltfile
allow_k8s_contexts('dev')           # safety: only apply to this context
docker_build('registry.example.com/team/api', '.',
    live_update=[
        sync('./src', '/app/src'),
        run('npm install', trigger=['package.json']),
    ])
k8s_yaml(kustomize('deploy/overlays/dev'))
k8s_resource('api', port_forwards='8080:8080')
```

```bash
$ tilt up
```

Tilt's `live_update` syncs changed files into running containers without a full rebuild, which is the fastest loop for interpreted languages. `allow_k8s_contexts` prevents accidentally applying to a real cluster if your context changes.

### 13.4 Telepresence and remote debugging

- **Telepresence** (or similar) intercepts traffic for one service and routes it to a process on your laptop, which lets you debug one service locally while the rest runs in minikube.
- **Remote debugging**: expose the debug port and use port-forward: `kubectl port-forward pod/api-xyz 5005:5005` (JVM `-agentlib:jdwp`), `9229` for Node `--inspect`, `5678` for debugpy. Never ship debug ports in production images.
- Use `kubectl debug` ephemeral containers for pods without tools (see `KUBERNETES_GUIDE.md` section 4.6).

### 13.5 Helm on minikube

```bash
$ helm repo add example https://charts.example.com        # placeholder repo; use the real chart repository you have vetted
$ helm upgrade --install db example/postgresql -n shop --create-namespace --version 1.2.3 \
    --set auth.postgresPassword=change-me \
    --set primary.resources.requests.memory=256Mi
```

Use placeholder passwords in committed values. Lower resource requests for local runs, and pin chart versions with `--version`. Check that default PVCs use `standard` and that charts which assume cloud features (LoadBalancer, zonal storage, cloud IAM) have local equivalents in their values.

### 13.6 Local DNS for nicer URLs

- `ingress-dns` addon plus a local resolver pointing `*.test` (or another TLD) at the node IP.
- Or `/etc/hosts`: `127.0.0.1 api.example.com` when using `minikube tunnel` on the docker driver, or `$(minikube ip) api.example.com` where the node is routable.
- Use `example.com`-style names in committed docs, and keep real hostnames out of shared manifests.

### 13.7 Local TLS

cert-manager works on minikube with a self-signed `ClusterIssuer`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: selfsigned }
spec:
  selfSigned: {}
```

Install cert-manager with Helm (pin the version), then annotate Ingresses with `cert-manager.io/cluster-issuer: selfsigned`. Browsers will warn, so trust the generated CA locally if needed, or use `mkcert` to create a locally trusted CA and import it as a `kubernetes.io/tls` Secret.

### 13.8 Observability locally

```bash
$ minikube addons enable metrics-server
$ helm upgrade --install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace \
    --set prometheus.prometheusSpec.resources.requests.memory=400Mi
```

kube-prometheus-stack is heavy for a laptop (several GB of RAM). Prefer a smaller setup: metrics-server, `kubectl top`, plus Prometheus without Grafana/Alertmanager if resources are tight.

---

## 14. Using Minikube in CI and Testing

### 14.1 When to use minikube in CI

- Integration tests that need a **real API server, scheduler, and CNI** (operators, controllers, Helm charts, admission webhooks, NetworkPolicy).
- Validating manifests with `kubectl apply --dry-run=server` and live rollouts.
- Rehearsing upgrades across Kubernetes versions with one profile per version.

Alternatives often fit CI better. kind starts faster and is lighter for pure-container CI (Section 18). Choose minikube when you need its drivers, addons, specific version selection, or parity with developer machines.

### 14.2 GitHub Actions example

```yaml
name: k8s-integration
on: [pull_request]

jobs:
  test:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - name: Start minikube
        uses: medyagh/setup-minikube@latest     # pin to a release tag or commit SHA in real pipelines
        with:
          driver: docker
          kubernetes-version: v1.30.0
          cpus: 2
          memory: 4096m
          addons: ingress,metrics-server
          wait: all

      - name: Build and load image
        run: |
          docker build -t registry.example.com/team/api:ci .
          minikube image load registry.example.com/team/api:ci

      - name: Deploy and test
        run: |
          kubectl apply -k deploy/overlays/ci
          kubectl -n shop rollout status deploy/api --timeout=180s
          ./scripts/smoke-test.sh "$(minikube service api -n shop --url)"

      - name: Collect diagnostics on failure
        if: failure()
        run: |
          kubectl get pods -A -o wide
          kubectl get events -A --sort-by=.lastTimestamp | tail -80
          minikube logs --file=minikube.log
      - uses: actions/upload-artifact@v4
        if: failure()
        with: { name: minikube-logs, path: minikube.log }
```

Pin third-party actions to a commit SHA in sensitive pipelines. Hosted runners are small (about 2-4 vCPUs). Keep clusters at one node, and keep addon sets minimal.

### 14.3 Plain script version (any CI)

```bash
#!/usr/bin/env bash
set -euo pipefail

PROFILE="ci-${CI_JOB_ID:-local}"
trap 'minikube logs -p "$PROFILE" --file=minikube-"$PROFILE".log || true; minikube delete -p "$PROFILE" || true' EXIT

minikube start -p "$PROFILE" \
  --driver=docker --kubernetes-version=v1.30.0 \
  --cpus=2 --memory=4g \
  --wait=all --delete-on-failure --interactive=false

minikube -p "$PROFILE" image load registry.example.com/team/api:ci
kubectl --context "$PROFILE" apply -k deploy/overlays/ci
kubectl --context "$PROFILE" -n shop rollout status deploy/api --timeout=180s
./scripts/smoke-test.sh
```

Points: unique profile per job avoids collisions on shared runners; the `trap` guarantees log capture and cleanup; `--delete-on-failure` prevents leaking half-created clusters; explicit `--context` avoids acting on the wrong cluster.

### 14.4 Testing patterns

- **Operator/controller tests**: install CRDs, deploy the operator, create CRs, assert on status conditions with `kubectl wait --for=condition=Ready`.
- **Helm chart tests**: `helm install --wait --atomic` plus `helm test`. Use `chart-testing` (`ct install`) for matrices of values files.
- **Policy/admission tests**: apply constraint templates or Kyverno policies, attempt violating objects, and assert rejection.
- **Upgrade tests**: start profile A with version N, deploy, then re-run `minikube start --kubernetes-version=N+1` and verify workloads (Section 16).
- **Chaos-lite**: `minikube node stop` (multi-node), `kubectl delete pod`, and `kubectl drain` to validate resilience settings like PDBs and anti-affinity.
- **Testcontainers** can also spin up K3s-based clusters in tests when you want per-test isolation in code instead of a shared minikube.

Use `kubectl wait` instead of `sleep`:

```bash
$ kubectl wait --for=condition=Available deploy/api -n shop --timeout=120s
$ kubectl wait --for=condition=Ready pod -l app.kubernetes.io/name=api -n shop --timeout=120s
$ kubectl wait --for=delete pod/old -n shop --timeout=60s
```

### 14.5 Offline use and pre-caching

To start without internet (air-gapped lab, flaky network, faster CI):

```bash
# 1. On a connected machine: start once so artifacts are cached, then export
$ minikube start --driver=docker --kubernetes-version=v1.30.0
$ minikube image ls --format=table                   # note what the node holds
$ ls ~/.minikube/cache

# 2. Prefetch only (no cluster) if supported by your version
$ minikube start --download-only --kubernetes-version=v1.30.0 --driver=docker

# 3. Copy ~/.minikube/cache and any application images to the offline host
$ docker save -o app-images.tar registry.example.com/team/api:1.4.2 postgres:16.4-alpine

# 4. On the offline host
$ docker load -i app-images.tar
$ minikube start --driver=docker --kubernetes-version=v1.30.0 --cache-images=true
$ minikube image load registry.example.com/team/api:1.4.2
```

Caveats: minikube checks for updates and may warn when offline (harmless). The kicbase image must be present in the local Docker store for the docker driver. Addon images must also be preloaded. Test your offline procedure end-to-end on a machine with networking disabled, because missing images surface only at runtime.

### 14.6 Cleaning up and avoiding runner exhaustion

- Always `minikube delete` in CI cleanup. Unremoved profiles leak containers and volumes.
- On shared self-hosted runners, `docker system prune` cautiously and per-job network/profile names prevent cross-job interference.
- Cache `~/.minikube/cache` between CI runs to avoid repeated downloads (cache key includes the Kubernetes version and minikube version).

---

## 15. Resource Tuning and Performance

### 15.1 Sizing

Practical starting points for a laptop (adjust to the workload):

- **Minimal** (a few pods, learning): 2 CPUs, 2-3 GB.
- **Typical microservice dev** (ingress, metrics-server, 5-10 small services, one database): 4 CPUs, 6-8 GB.
- **Heavy** (service mesh, observability stack, operators): 6+ CPUs, 12+ GB, and likely a better fit for a shared dev cluster.

```bash
$ minikube start --cpus=4 --memory=8g --disk-size=50g
```

With the docker driver on macOS and Windows, the **container engine's VM** is the real limit. Increase Docker Desktop's CPU/memory first. If minikube requests more than the VM has, you get an explicit error or silent over-commit followed by OOM kills in the node.

### 15.2 Reducing footprint

- Disable unused addons: `minikube addons list`, then `disable`.
- Use a single node. Multi-node multiplies base overhead (kubelet, runtime, CNI, kube-proxy per node).
- Keep replicas at 1 in local overlays. Lower requests so more fits.
- Prefer lightweight tooling: metrics-server over a full monitoring stack.
- Stop or pause when idle: `minikube pause` frees CPU quickly. `minikube stop` frees memory.
- Prune images in the node: `minikube ssh -- sudo crictl rmi --prune`.
- Delete unused profiles: `minikube profile list`, `minikube delete -p unused`.

### 15.3 Start-up speed

- **Preload tarballs** make first start much faster than pulling each control plane image. They are used automatically when available for your Kubernetes version and runtime. Using `--container-runtime=docker` or an uncommon version may fall back to slow pulls.
- Reuse profiles: `stop`/`start` takes seconds to tens of seconds, while `delete`/`start` can take minutes.
- Keep the kicbase and ISO cached (do not `--purge` casually).
- `--wait=apiserver,system_pods` (or `--wait=false`) trims the wait if you do not need every component ready.
- Pre-pull application images with `minikube image load` or a local registry mirror to avoid repeated pulls over the network.

### 15.4 I/O and CPU performance

- **Mounted host directories** are slow, especially 9p. Avoid putting build outputs or `node_modules` on them.
- **Docker Desktop file sharing** (virtiofs, gRPC-FUSE) dominates the docker driver's performance on macOS/Windows.
- **Emulation**: an amd64 image on an arm64 node runs under emulation and can be several times slower. Build native images for the node architecture.
- **Nested virtualization** (VM driver inside a cloud VM) may be slow or unsupported. Prefer the docker driver on cloud CI.
- **CPU limits** on pods plus a CPU-limited node make throttling visible. For local work, drop CPU limits in the dev overlay (see `KUBERNETES_GUIDE.md` section 4.7 for why limits cause latency).
- Disk: SSD matters. etcd inside a slow or heavily shared disk produces slow `kubectl` and flakey leader behaviour.

### 15.5 Disk usage

```bash
$ minikube ssh -- df -h /
$ minikube ssh -- sudo crictl images | head
$ docker system df                      # docker driver: host-side view
$ du -sh ~/.minikube/*                  # caches and machine store
```

Reclaim: remove unused images in the node, delete old profiles, prune `~/.minikube/cache` (older versions of ISOs and binaries accumulate with each minikube upgrade), and prune the Docker volumes and images of deleted profiles if left over.

---

## 16. Upgrades, Versions, and Lifecycle

### 16.1 Three things that version independently

1. **The minikube binary**: upgrade with your package manager (`brew upgrade minikube`) or by replacing the binary.
2. **The Kubernetes version** of each cluster: set per profile.
3. **Addons and node images** (ISO or kicbase): tied to the minikube release.

Upgrading the binary does **not** automatically upgrade existing clusters. A new minikube may warn that the profile was created by an older version, and some operations may require recreation.

### 16.2 Upgrading a cluster's Kubernetes version in place

```bash
$ minikube stop -p dev
$ minikube start -p dev --kubernetes-version=v1.31.0     # one minor at a time
$ kubectl version
$ kubectl get nodes
```

Guidelines:

- Move **one minor version at a time** (same rule as real clusters).
- Re-run your smoke tests, and check for removed APIs (see `KUBERNETES_GUIDE.md` section 3.1 and 15.1) before upgrading.
- If an in-place upgrade misbehaves, delete and recreate. The cluster is disposable.
- Downgrading is not supported. Create a new profile with the older version.

Rehearse real upgrades by running two profiles: one at the old version with your stack deployed, then upgrade it in place while watching workloads, versus a fresh cluster at the new version to compare behaviour.

### 16.3 When to recreate instead

Recreate (delete and start) when you change: driver, container runtime, CNI, node count semantics, Service/Pod CIDR, kubeadm-level settings, memory/CPU/disk allocation, or after a failed upgrade. It is often faster than debugging a half-migrated profile.

### 16.4 Keeping the machine store healthy

- Occasionally `minikube delete --all --purge` and start fresh if odd, unexplained failures persist after a minikube upgrade (stale caches and mismatched ISO or kicbase versions are common causes).
- If `minikube start` complains about a driver version (kvm2 driver binary out of date), upgrade the driver together with minikube.
- Corporate laptops that auto-update Docker Desktop may change the Docker VM and break a running node. Restart the profile or recreate.

### 16.5 Compatibility with kubectl

kubectl supports one minor of skew in either direction. If your global kubectl is much older or newer than the cluster, use `minikube kubectl --` (version-matched), which downloads the right client on demand, or alias it.

---

## 17. Troubleshooting

### 17.1 Start with the right diagnostics

```bash
$ minikube status
$ minikube logs --problems          # minikube's heuristic summary
$ minikube logs --file=logs.txt     # full log bundle (attach to bug reports; review for secrets first)
$ minikube start --alsologtostderr -v=7 2>&1 | tee start.log
$ minikube ssh -- sudo journalctl -u kubelet --no-pager | tail -100
$ minikube ssh -- sudo crictl ps -a
$ kubectl get pods -A
$ kubectl get events -A --sort-by=.lastTimestamp | tail -50
$ docker ps -a --filter name=minikube        # docker driver
$ docker logs minikube | tail -50            # docker driver: node container logs
```

Minikube's error messages usually include a suggested fix and a reason code such as `GUEST_PROVISION`, `DRV_NOT_HEALTHY`, `PR_DOCKER_...`, `K8S_...`. Search the reason code in the docs and issue tracker.

### 17.2 Start-up failures

**Exiting due to DRV_NOT_DETECTED / DRV_NOT_HEALTHY.** The driver is missing or not working. Docker Desktop not running, daemon not reachable (`docker info`), your user not in the `docker` group, virtualization disabled in BIOS, hypervisor conflict. Fix the driver first, then retry.

**Not enough memory/CPUs (`RSRC_INSUFFICIENT_*`, `MK_USAGE`).** Requested more than available (or more than Docker Desktop's VM). Increase the engine's allocation or lower `--memory`/`--cpus`. Memory below the minimum (about 1800 MB) is rejected unless forced.

**Stuck at "Preparing Kubernetes" / `K8S_APISERVER_TIMEOUT`.** Typical causes: image pulls blocked (proxy or DNS), not enough resources, nested virtualization, a previous leftover state, or a clock/time sync issue in the node. Check `minikube logs`, `crictl ps -a`, and kubelet logs. Retry after `minikube delete`.

**`Unable to pull images` / `ImagePullBackOff` for `registry.k8s.io/...`.** Network or proxy. See Section 12. Use `--image-repository` for a mirror.

**`Failed to start host: ... connection refused`/`ssh` timeouts (VM drivers).** Virtual network issues, firewall, VPN, or a hypervisor-level failure. Try a different driver or recreate. On macOS with qemu/socket_vmnet, confirm the helper service is running.

**Port conflicts (`PR_..._PORT_IN_USE`).** Something already uses 8443, 2376, or SSH ports mapped by the docker driver. Stop the other process, or run `minikube delete` to clear a stale node container that still holds the ports.

**Stale kubeconfig (`Unable to connect to the server`).** The node IP changed after restart, or the context points at a deleted profile. Run `minikube update-context`, and check `kubectl config get-contexts`.

**`minikube start` hangs with TLS or x509 errors.** TLS-inspecting proxy CA not trusted (Section 12.3), or clock skew after laptop sleep (restart the Docker VM, or `minikube ssh -- sudo date -s ...` as a last resort; recreating is cleaner).

**Docker driver on Linux with `rootless` Docker.** Needs specific settings (cgroup v2, delegation, containerd runtime) and may not support every feature. Check the documentation for rootless Docker and the `--rootless` flag.

**Running as root with the docker driver.** Minikube refuses unless `--force`. Prefer a normal user. If you must (CI), understand `--force` and apply it deliberately.

### 17.3 Runtime problems

**Pods `Pending` with `Insufficient cpu/memory`.** The node is small. Check `kubectl describe node minikube` for allocatable versus requested, lower requests, or recreate with more resources.

**Pods `ImagePullBackOff` on local images.** Image not in the node, or tag is `latest`. See Section 8.7.

**Service unreachable from host.** Wrong access method for your driver and OS (Section 9.1). Use `minikube service --url`, `tunnel`, or `port-forward`. Verify endpoints exist: `kubectl get endpointslices`.

**`LoadBalancer` external IP stays `<pending>`.** `minikube tunnel` not running (or lacks privileges), or MetalLB not configured. Run `minikube tunnel` and keep it open.

**Ingress returns 404 or connection refused.** Controller not ready (`kubectl get pods -n ingress-nginx`), wrong `ingressClassName`, host header mismatch, or tunnel not up for the docker driver on macOS/Windows.

**DNS failures in pods.** CoreDNS pods not ready, `ndots` amplification, corporate DNS, or VPN state. Check `kubectl -n kube-system logs deploy/coredns`, test with `nslookup` in a debug pod, restart after VPN changes.

**`minikube mount` files not updating or permission denied.** The mount process died, 9p limitations, or UID/GID mismatch. Restart the mount, set `--uid/--gid/--mode`, or use `--mount-string` at start or an image-based workflow.

**PVC stuck `Pending`.** Default StorageClass missing (the addon was disabled), or the CSI addon set conflicts with the default. `kubectl get sc`, and re-enable `storage-provisioner` and `default-storageclass`.

**Cluster becomes slow or erratic.** Resource pressure (host swapping, Docker VM at capacity), slow disk for etcd, too many addons, or CPU throttling. Check `docker stats` and `kubectl top nodes`, and stop unused profiles.

**Clock drift after sleep (time-skewed certificates).** Particularly with VM drivers and Docker Desktop. Restarting the VM or `minikube stop && start` usually resyncs.

**Node disk full.** `minikube ssh -- df -h`, remove unused images, delete large emptyDir or PV data, or recreate with a bigger `--disk-size`.

### 17.4 Last-resort reset sequence

```bash
$ minikube delete -p dev                      # one profile
$ minikube delete --all --purge               # everything (removes ~/.minikube; destructive)
$ docker ps -a --filter name=minikube         # docker driver: make sure no leftover containers remain
$ docker volume ls --filter name=minikube
$ docker network ls --filter name=minikube
$ minikube start -p dev --driver=docker ...   # then recreate
```

Remove leftover Docker resources manually (`docker rm -f`, `docker volume rm`, `docker network rm`) only for items clearly belonging to the deleted profile.

### 17.5 Filing a useful bug report

Include: `minikube version`, host OS and architecture, driver and its version, the exact `minikube start` command, `minikube logs --file=logs.txt` output (review for secrets and internal hostnames), and `docker info` or hypervisor details. Search existing issues on the upstream repository first, because most start-up failures have known workarounds.

---

## 18. Minikube vs kind, k3d, Docker Desktop, and Others

### 18.1 Comparison by purpose

- **minikube**
  - Strengths: broadest driver choice (VM or container), addons, profiles, specific Kubernetes versions, cross-platform consistency, built-in image and tunnel helpers.
  - Weaknesses: heavier and slower to start than kind/k3d; the macOS/Windows docker-driver networking indirection; fewer large-topology features.
  - Best for: individual developers, workshops, version-specific testing, VM-isolated nodes.
- **kind** (Kubernetes IN Docker)
  - Strengths: each node is a Docker container, fast, great multi-node and HA control plane topologies, popular in CI and for testing Kubernetes itself, simple config files.
  - Weaknesses: requires Docker (or Podman), no VM option, `LoadBalancer` needs MetalLB or a helper such as cloud-provider-kind, fewer addons built-in.
  - Best for: CI, operator and controller testing, multi-node topology tests.
- **k3d / k3s**
  - Strengths: k3s is a lightweight, single-binary distribution (low memory, fast), k3d runs it in Docker; includes a built-in load balancer and Traefik by default.
  - Weaknesses: k3s differs from upstream kubeadm in defaults (SQLite or embedded etcd, bundled components, trimmed legacy and alpha features), which can hide or introduce differences from your production distribution.
  - Best for: resource-constrained machines, edge-like setups, quick throwaway clusters.
- **Docker Desktop Kubernetes**
  - Strengths: one-click, no extra tool, integrated with Docker Desktop images (no load step).
  - Weaknesses: limited configuration, single node (kubeadm-based, with a multi-node mode in some versions), tied to Desktop's version and licensing.
  - Best for: quick personal experiments if you already use Docker Desktop.
- **Rancher Desktop**, **Colima** (with its Kubernetes option), **OrbStack** (Kubernetes support): desktop-oriented stacks that bundle a VM, runtime, and a local cluster (k3s commonly). Convenient on macOS, less configurable than minikube for driver and version testing.
- **MicroK8s**, **Kind-in-VM**, **Vagrant + kubeadm**: for Linux-native or bare-metal-like setups.
- **Remote or shared dev clusters** (namespaces on a cloud cluster, vcluster, DevSpace, Telepresence): better when workloads need cloud services, big resources, or many dependencies, at the cost of cost control and isolation.

### 18.2 How to choose

- Need many nodes and fast startup in CI: **kind**.
- Need a VM-isolated node, specific hypervisor behavior, or addons with one switch: **minikube**.
- Very small machine or edge-like testing: **k3d/k3s**.
- You only need "some cluster" for quick experiments and already run Docker Desktop: its built-in Kubernetes.
- Team standardization: pick **one** local tool, document the exact versions, and script its setup (a `make dev-cluster` target) so everyone gets the same result.

### 18.3 Fidelity reminders

None of these reproduce your cloud: load balancers, IAM, CSI performance and zonal behavior, network policies on cloud CNIs, node autoscaling, and real failure domains all differ. Use local clusters for **functional** testing and fast iteration, and a staging cluster that matches production for performance, scaling, and failure testing. See `KUBERNETES_GUIDE.md` section 17 for what a production-ready workload looks like.

---

## 19. Cheat Sheet

### 19.1 Everyday commands

```bash
# Install / verify
brew install minikube                    # macOS (Linux/Windows: see Section 3)
minikube version
minikube config set driver docker

# Lifecycle
minikube start -p dev --kubernetes-version=v1.30.0 --cpus=4 --memory=6g
minikube status -p dev
minikube stop -p dev        minikube pause -p dev     minikube unpause -p dev
minikube delete -p dev      minikube delete --all [--purge]
minikube profile list

# Access
minikube ssh -p dev
minikube kubectl -p dev -- get pods -A
minikube dashboard --url
minikube logs --problems    minikube logs --file=logs.txt

# Services / networking
minikube service NAME -n NS --url
minikube tunnel             # LoadBalancer IPs (keep running)
kubectl port-forward svc/NAME 8080:80 -n NS
minikube ip

# Images
minikube image load IMG:TAG
minikube image build -t IMG:TAG .
minikube image ls
eval "$(minikube docker-env)"       # Docker runtime only; undo with: eval "$(minikube docker-env -u)"

# Addons
minikube addons list
minikube addons enable ingress|metrics-server|registry|dashboard
minikube addons disable NAME

# Multi-node
minikube start --nodes=3 -p multi
minikube node add|delete|list|stop|start -p multi

# Files
minikube mount HOST:NODE
minikube cp SRC minikube:DEST
```

### 19.2 Start flags quick reference

- Cluster shape: `--profile`, `--nodes`, `--kubernetes-version`, `--container-runtime`, `--cni`
- Resources: `--cpus`, `--memory`, `--disk-size`
- Driver and network: `--driver`, `--subnet`, `--static-ip`, `--listen-address`, `--ports`, `--service-cluster-ip-range`, `--apiserver-ips`, `--apiserver-names`
- Registries and proxy: `--registry-mirror`, `--insecure-registry`, `--image-repository`, `--docker-env`, `--docker-opt`
- Behaviour: `--addons`, `--extra-config`, `--feature-gates`, `--wait`, `--wait-timeout`, `--delete-on-failure`, `--interactive=false`, `--dry-run`, `--force`
- Debug: `--alsologtostderr`, `-v=7`

### 19.3 Reaching a service: which method

- Linux + docker driver, or any VM driver with a routable IP: `minikube ip` + NodePort, or `minikube service --url`.
- macOS/Windows + docker driver: `minikube service --url` (keep terminal open), `minikube tunnel` for LoadBalancer/ingress, or `kubectl port-forward`.
- Need real `LoadBalancer` semantics: `minikube tunnel` or MetalLB (routable network).
- From a pod to your host: `host.minikube.internal`.

### 19.4 Getting images in: which method

- Docker runtime and tight loop: `eval "$(minikube docker-env)"` then `docker build`.
- Containerd runtime: `minikube image build`, or `docker build` then `minikube image load`.
- Registry parity: `registry` addon (port-forward on macOS/Windows) or a real registry with an `imagePullSecret`.
- Always use a specific tag (not `latest`) and `imagePullPolicy: IfNotPresent` for local images.

### 19.5 Ten rules to remember

1. Minikube creates a real kubeadm cluster inside a **node machine** (VM or container) created by a **driver**. Know which driver you are on, because it determines networking and file access.
2. On macOS/Windows with the docker driver, the node IP is **not reachable**. Use `service`, `tunnel`, or `port-forward`.
3. The node has its **own image store**. Load, build in, or push to it. Local images need a non-`latest` tag and `IfNotPresent`.
4. Use **profiles** for separate clusters (versions, CNIs, projects), and delete the ones you do not use.
5. Pin `--kubernetes-version` to match production, and upgrade one minor at a time. Downgrade means a new profile.
6. Behind a proxy, `NO_PROXY` must contain the node IP and service CIDR, and a TLS-inspection CA belongs in `~/.minikube/certs` before the first start.
7. Size resources deliberately (and raise Docker Desktop's limits first). Disable unneeded addons.
8. `stop`/`start` keeps state, `delete` wipes everything. Anything valuable lives in Git or on the host.
9. For CI, use a unique profile per job, `--wait=all`, `--delete-on-failure`, log capture in a `trap`, and always delete.
10. Local clusters validate function, not production behavior. Test performance, scaling, and failure modes on a staging cluster.

### 19.6 Further reading

- Minikube documentation: minikube.sigs.k8s.io/docs (handbook, drivers, tutorials, FAQ). Check it first for current driver status and flags.
- Minikube source and issues: github.com/kubernetes/minikube.
- kubeadm and Kubernetes docs: kubernetes.io/docs, for what runs inside the node.
- In this repository: `KUBERNETES_GUIDE.md` for Kubernetes concepts and `DOCKER_GUIDE.md` for container and image fundamentals.
- Comparable tools: kind (kind.sigs.k8s.io), k3d (k3d.io), Skaffold (skaffold.dev), Tilt (tilt.dev).
