# Docker Deep-Dive for Senior Engineers

Estimated reading time: ~2 hours. Audience: engineers who already ship software and want a precise mental model of Docker, not a "hello world".

## Table of Contents

1. [Mental Model: What a Container Really Is](#1-mental-model-what-a-container-really-is)
2. [Architecture and the Runtime Stack](#2-architecture-and-the-runtime-stack)
3. [Images, Layers, and the Union Filesystem](#3-images-layers-and-the-union-filesystem)
4. [Dockerfile Reference and Best Practices](#4-dockerfile-reference-and-best-practices)
5. [BuildKit and Advanced Builds](#5-buildkit-and-advanced-builds)
6. [Running Containers: CLI in Depth](#6-running-containers-cli-in-depth)
7. [Networking](#7-networking)
8. [Storage: Volumes, Bind Mounts, tmpfs](#8-storage-volumes-bind-mounts-tmpfs)
9. [Docker Compose](#9-docker-compose)
10. [Security](#10-security)
11. [Resource Management and Performance](#11-resource-management-and-performance)
12. [Logging, Monitoring, and Debugging](#12-logging-monitoring-and-debugging)
13. [Registries, Tagging, and Supply Chain](#13-registries-tagging-and-supply-chain)
14. [CI/CD Patterns](#14-cicd-patterns)
15. [Language-Specific Recipes](#15-language-specific-recipes)
16. [Production Readiness Checklist](#16-production-readiness-checklist)
17. [Common Pitfalls and Troubleshooting](#17-common-pitfalls-and-troubleshooting)
18. [Docker vs Kubernetes and the Wider Ecosystem](#18-docker-vs-kubernetes-and-the-wider-ecosystem)
19. [Cheat Sheet](#19-cheat-sheet)

Conventions used in this document:

- Commands prefixed with `$` are run on the host shell. Output follows without a prefix.
- Image tags are pinned in examples. Replace them with the current patch release you have vetted.
- Secrets in examples are placeholders. Never commit real credentials.
- Examples target Docker Engine 24+ with BuildKit as the default builder and Compose v2 (`docker compose`, not `docker-compose`).

---

## 1. Mental Model: What a Container Really Is

### 1.1 A container is a process, not a VM

A container is an ordinary Linux process (or process tree) started with a restricted view of the system. There is no guest kernel. Every container on a host shares the host kernel. This single fact explains most of Docker's performance characteristics, security trade-offs, and portability limits.

- Start-up time: milliseconds to a second, because you are `fork/exec`-ing a process, not booting an OS.
- Density: hundreds of containers per host are normal.
- Isolation: weaker than a VM, because a kernel vulnerability is shared by all containers.
- Portability: the image carries user-space dependencies, but the kernel ABI must match. A Linux image does not run natively on macOS or Windows; Docker Desktop runs a Linux VM underneath.

You can prove it:

```bash
$ docker run -d --name sleeper alpine:3.20 sleep 3600
$ docker top sleeper            # PID as seen from the host
UID   PID    PPID   C  STIME  TTY  TIME      CMD
root  41233  41210  0  10:02  ?    00:00:00  sleep 3600
$ ps -o pid,ppid,cmd -p 41233   # on a Linux host: it's a normal process
```

Inside the container the same process is PID 1:

```bash
$ docker exec sleeper ps
PID   USER     TIME  COMMAND
    1 root      0:00 sleep 3600
```

Same process, two PIDs, depending on which PID namespace you look from.

### 1.2 The three kernel primitives

Docker is mostly a user-friendly orchestration of three kernel features.

**Namespaces: what a process can see.**

- `pid`: separate process ID tree. The container's first process is PID 1.
- `net`: own network interfaces, routing table, iptables/nftables rules, and ports.
- `mnt`: own mount table, so a different root filesystem.
- `uts`: own hostname and domain name.
- `ipc`: own System V IPC and POSIX message queues.
- `user`: maps UIDs/GIDs inside to different UIDs/GIDs outside (opt-in; basis of rootless mode and `userns-remap`).
- `cgroup`: own view of the cgroup hierarchy.
- `time` (newer kernels): own clock offsets.

Inspect namespaces of a process:

```bash
$ ls -l /proc/41233/ns
lrwxrwxrwx 1 root root 0 ... cgroup -> 'cgroup:[4026532600]'
lrwxrwxrwx 1 root root 0 ... ipc    -> 'ipc:[4026532598]'
lrwxrwxrwx 1 root root 0 ... mnt    -> 'mnt:[4026532596]'
lrwxrwxrwx 1 root root 0 ... net    -> 'net:[4026532601]'
lrwxrwxrwx 1 root root 0 ... pid    -> 'pid:[4026532599]'
lrwxrwxrwx 1 root root 0 ... user   -> 'user:[4026531837]'
lrwxrwxrwx 1 root root 0 ... uts    -> 'uts:[4026532597]'
```

Note `user` shares the host's namespace ID by default. That is why root in a default container is root on the host (with reduced capabilities). Section 10 returns to this.

You can create namespaces without Docker, which demystifies the whole thing:

```bash
$ sudo unshare --pid --fork --mount-proc --uts --net --ipc bash
# hostname demo        # affects only this namespace
# ps aux               # only shows processes in this PID namespace
# ip link              # only loopback, and it is down
```

**cgroups: what a process can use.**

Control groups meter and limit CPU, memory, I/O, PIDs, and (with some controllers) huge pages and devices.

- cgroup v1: one hierarchy per controller. Legacy.
- cgroup v2: a single unified hierarchy. Default on modern distributions (Ubuntu 22.04+, Fedora, Debian 11+, RHEL 9).

Check which you have:

```bash
$ stat -fc %T /sys/fs/cgroup
cgroup2fs     # v2
tmpfs         # v1
```

Limits from `docker run` map directly to cgroup files:

```bash
$ docker run -d --name limited --memory=256m --cpus=0.5 --pids-limit=100 alpine:3.20 sleep 3600
$ cat /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' limited).scope/memory.max
268435456
$ cat /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' limited).scope/cpu.max
50000 100000
```

`cpu.max` of `50000 100000` means 50 ms of CPU per 100 ms period, i.e. half a core.

**Union/overlay filesystems: how the root filesystem is assembled.**

Image layers are stacked read-only, and a thin writable layer is placed on top for each container. The default driver is `overlay2`. Section 3 covers this in depth.

### 1.3 Capabilities, seccomp, and LSMs: what a process may do

Namespaces and cgroups limit visibility and consumption. Three more mechanisms limit privilege:

- **Linux capabilities**: root's powers split into ~40 discrete capabilities (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, `CAP_CHOWN`, ...). Docker drops most by default.
- **seccomp**: a syscall filter. Docker's default profile blocks around 40-50 of 300+ syscalls (for example `kexec_load`, `mount` without capability, `reboot`).
- **AppArmor / SELinux**: mandatory access control profiles (`docker-default` on AppArmor systems).

### 1.4 What Docker adds on top

If the kernel already does the work, what does Docker contribute?

- A standard **image format** (now OCI) that bundles filesystem content plus metadata.
- A **build system** (Dockerfile, BuildKit) that produces reproducible, layered, cacheable images.
- A **distribution protocol** (registries) for sharing images by name, tag, and digest.
- A **runtime API and CLI** that wire together namespaces, cgroups, networking, and storage with sane defaults.
- **Developer ergonomics**: Compose, Desktop, `docker scout`, contexts, and so on.

### 1.5 Containers are meant to be ephemeral

Treat container instances as disposable:

- The writable layer is destroyed with the container (`docker rm`).
- State belongs in volumes, databases, or object stores.
- Configuration comes from environment variables, mounted files, or secret stores, never baked in.
- One main process per container is the strong convention, because the container lifecycle equals PID 1's lifecycle. When PID 1 exits, the container stops.

"One process per container" does not mean literally one process. It means one *concern*. An nginx master with workers is fine. nginx, cron, sshd, and an app in one container is not.

---

## 2. Architecture and the Runtime Stack

### 2.1 Components

A `docker run` crosses several layers:

```
docker CLI  --(REST over unix socket)-->  dockerd (Docker Engine)
                                              |
                                          containerd   (image mgmt, snapshots, container lifecycle)
                                              |
                                      containerd-shim-runc-v2  (one per container; keeps it alive if containerd restarts)
                                              |
                                            runc   (creates namespaces/cgroups, execs the process; then exits)
                                              |
                                        your process (PID 1 in the container)
```

- **docker CLI**: a thin client. Talks to `/var/run/docker.sock` by default. `DOCKER_HOST` or `docker context` redirect it to remote daemons (including `ssh://user@host`).
- **dockerd**: the daemon. Implements the Docker API, networking (libnetwork), volumes, build orchestration (BuildKit), Swarm, and plugin handling.
- **containerd**: a CNCF graduated project. Manages image pull/push, snapshots (layer storage), and container lifecycle. Kubernetes can use containerd directly without dockerd.
- **runc**: the reference OCI runtime. Implements the OCI runtime spec: given a bundle (a `config.json` plus a root filesystem), it sets up namespaces, cgroups, mounts, capabilities, and seccomp, then `exec`s the process.
- **shim**: stays resident as the parent of the container process, holds stdio, and reports exit status. This is why you can restart dockerd or containerd (with live-restore) without killing containers.

### 2.2 OCI standards

The Open Container Initiative defines three specs. Knowing them helps you read tooling documentation and migrate between tools.

- **Image spec**: manifest, config, and layer tarballs (content-addressed by SHA-256).
- **Runtime spec**: how a runtime consumes a filesystem bundle and `config.json`.
- **Distribution spec**: the registry HTTP API (`/v2/<name>/manifests/<ref>`, `/v2/<name>/blobs/<digest>`).

Because of these standards, an image built with Docker runs under Podman, containerd, CRI-O, and Kubernetes, and alternative runtimes (gVisor `runsc`, Kata Containers, Firecracker-based runtimes) are drop-in at the runtime layer.

### 2.3 The Docker daemon configuration

Daemon settings live in `/etc/docker/daemon.json` (Linux) or the Docker Desktop settings UI. Example with commonly useful options:

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "5" },
  "storage-driver": "overlay2",
  "live-restore": true,
  "default-ulimits": { "nofile": { "Name": "nofile", "Hard": 65536, "Soft": 65536 } },
  "default-address-pools": [
    { "base": "10.200.0.0/16", "size": 24 }
  ],
  "features": { "containerd-snapshotter": true },
  "no-new-privileges": true
}
```

Notes:

- `log-opts` with rotation matters. The default `json-file` driver has **no size limit**, and a chatty container can fill the disk. This is one of the most common production incidents.
- `live-restore` keeps containers running while the daemon restarts or upgrades.
- `default-address-pools` avoids collisions between Docker's default `172.17.0.0/16`-`172.31.0.0/16` bridge ranges and your corporate VPN or on-prem networks.
- Reload without restart where supported: `sudo systemctl reload docker` (a SIGHUP applies a subset of settings).

### 2.4 The Docker socket is root

`/var/run/docker.sock` is the daemon's API endpoint. Anyone who can write to it can start a privileged container that mounts `/` and gets root on the host:

```bash
$ docker run --rm -it -v /:/host alpine:3.20 chroot /host sh   # host root shell
```

Consequences:

- Membership in the `docker` group is equivalent to passwordless root.
- Never mount the socket into a container unless you accept that the container is effectively root on the host. Common offenders: CI runners, Portainer, Traefik's Docker provider, "docker-in-docker via socket" setups.
- Mitigations: rootless Docker, a socket proxy that whitelists API calls (for example Tecnativa's docker-socket-proxy), read-only mounts (which only restrict file ops on the socket file, not API calls, so they are *not* a real mitigation), or use Kubernetes/BuildKit daemons instead.

### 2.5 Contexts and remote engines

```bash
$ docker context create prod --docker "host=ssh://deploy@prod-1.example.com"
$ docker context ls
$ docker --context prod ps
$ docker context use prod
```

SSH-based contexts are a simple, auditable way to manage a small number of hosts without exposing the TCP API. Never expose `tcp://0.0.0.0:2375` (unencrypted, unauthenticated). If you need TCP, use TLS with client certificates on 2376.

### 2.6 Storage drivers

- `overlay2`: the default and recommended driver on modern kernels with ext4 or xfs (xfs requires `ftype=1`).
- `btrfs`, `zfs`: use only if the host filesystem is already that.
- `devicemapper`: deprecated and removed.
- The **containerd image store** (`containerd-snapshotter`): newer option that stores images in containerd, enables multi-platform images in the local store, and is becoming the default on newer Docker versions.

Check:

```bash
$ docker info --format '{{.Driver}} {{.DriverStatus}}'
overlay2 [[Backing Filesystem extfs] [Supports d_type true] [Using metacopy false] [Native Overlay Diff true] [userxattr false]]
```

`Supports d_type true` is required for overlay2. Without it, you get strange failures.

---

## 3. Images, Layers, and the Union Filesystem

### 3.1 Anatomy of an image

An image is:

1. A **manifest** (JSON) listing a config blob and an ordered list of layer blobs, each identified by digest.
2. A **config** (JSON) with environment, entrypoint, cmd, exposed ports, user, labels, working directory, and the `history` and `rootfs.diff_ids` arrays.
3. **Layers**: compressed tar archives (gzip or zstd) of filesystem changes.

Explore one without a running container:

```bash
$ docker pull alpine:3.20
$ docker save alpine:3.20 -o alpine.tar
$ mkdir alpine-extracted && tar -xf alpine.tar -C alpine-extracted
$ ls alpine-extracted
blobs  index.json  manifest.json  oci-layout
$ cat alpine-extracted/manifest.json | python3 -m json.tool
```

Or use `docker inspect` and `docker history`:

```bash
$ docker inspect alpine:3.20 --format '{{json .RootFS.Layers}}'
$ docker history alpine:3.20
IMAGE          CREATED       CREATED BY                                      SIZE
a606584aa9aa   2 weeks ago   CMD ["/bin/sh"]                                 0B
<missing>      2 weeks ago   ADD alpine-minirootfs-3.20.x-x86_64.tar.gz /    7.8MB
```

`<missing>` does not mean broken. It means the intermediate layer was not built locally (it was pulled).

### 3.2 Content addressing

Every blob is addressed by `sha256:<hex>` of its bytes. Consequences:

- **Immutability**: an image referenced by digest (`alpine@sha256:...`) is exactly the same bytes forever. A **tag** (`alpine:3.20`) is a mutable pointer; the publisher can re-point it.
- **Deduplication**: identical layers are stored and transferred once, across images.
- **Integrity**: the daemon verifies digests on pull.

Two digests exist for each layer: the **compressed** digest (used in manifests and on the wire) and the **diff ID** (digest of the uncompressed tar, used in the config). Do not be surprised when they differ.

### 3.3 Multi-platform images (manifest lists / image indexes)

A tag like `python:3.12-slim` usually points to an **index** containing one manifest per platform (`linux/amd64`, `linux/arm64`, ...). The client picks the matching one.

```bash
$ docker buildx imagetools inspect python:3.12-slim
Name:      docker.io/library/python:3.12-slim
MediaType: application/vnd.oci.image.index.v1+json
Manifests:
  Name:      docker.io/library/python:3.12-slim@sha256:aaaa...
  Platform:  linux/amd64
  Name:      docker.io/library/python:3.12-slim@sha256:bbbb...
  Platform:  linux/arm64/v8
  ...
```

This matters on Apple Silicon: pulling an `amd64`-only image runs under QEMU/Rosetta emulation (slow, occasionally buggy). Force a platform explicitly when needed: `docker run --platform linux/amd64 ...`.

### 3.4 Copy-on-write at runtime

When a container starts, overlay2 mounts:

- **lowerdir**: the read-only image layers (stacked).
- **upperdir**: the container's writable layer.
- **merged**: the unified view the process sees.

Behavior:

- **Read**: served from the topmost layer containing the file.
- **Write to an existing file**: the entire file is first copied up to the upper layer (**copy-up**), then modified. For large files (databases, logs) this is slow on the first write.
- **Delete**: a **whiteout** file is created in the upper layer to mask the lower file. The data still exists in the lower layer. This is why deleting a file in a later `RUN` does **not** shrink the image.

Demonstrate the whiteout trap:

```dockerfile
# BAD: image still contains the 500 MB file in layer 2
FROM alpine:3.20
RUN wget -O /big.bin https://example.com/big.bin
RUN rm /big.bin
```

```dockerfile
# GOOD: download and delete in the same layer
FROM alpine:3.20
RUN wget -O /big.bin https://example.com/big.bin \
 && do-something-with /big.bin \
 && rm /big.bin
```

Better still: a multi-stage build (Section 4.6) so the file never enters the final image.

The writable layer is for ephemeral scratch only. High-I/O workloads (databases, queues) must use volumes, which bypass the union filesystem entirely.

### 3.5 Layer ordering and cache

Each Dockerfile instruction that changes the filesystem creates a layer. The build cache key for a layer is derived from the parent layer plus the instruction (and, for `COPY`/`ADD`, the checksums of the copied files). **If any layer's cache is invalidated, all subsequent layers rebuild.**

Therefore: order instructions from least to most frequently changing.

```dockerfile
# Cache-friendly Node.js example
FROM node:20.17-bookworm-slim
WORKDIR /app
COPY package.json package-lock.json ./   # changes rarely
RUN npm ci                               # re-runs only when the manifests change
COPY . .                                 # changes on every commit
RUN npm run build
```

If you wrote `COPY . .` first, every source edit would trigger a full `npm ci`.

### 3.6 Image size and what causes it

Typical sizes for "hello world" style bases:

- `scratch`: 0 B (an empty image; you supply a static binary).
- `alpine`: ~8 MB (musl libc, BusyBox).
- `debian:bookworm-slim`: ~75 MB.
- `ubuntu`: ~80 MB.
- `gcr.io/distroless/static`: ~2 MB; `distroless/base`, `distroless/cc`, `distroless/java`, `distroless/nodejs` add runtimes without a shell or package manager.
- Chainguard / Wolfi images: minimal glibc-based images with frequent CVE-fix rebuilds.

Choosing a base:

- **Alpine** is small but uses musl libc. Subtle differences cause issues: DNS resolution behaviour (historically with `search` domains and TCP fallback), slower performance for some workloads, Python wheels often unavailable for musl (forcing source builds), and glibc-only binaries failing with confusing "not found" errors.
- **Debian/Ubuntu slim** is the pragmatic default for most services: glibc, wide compatibility, moderate size.
- **Distroless** gives a minimal attack surface, with no shell for attackers or for you (use ephemeral debug containers, Section 12.4).
- **scratch** suits statically linked Go/Rust binaries.

### 3.7 Inspecting and analyzing images

```bash
$ docker image ls --digests
$ docker image inspect myapp:1.0 --format '{{.Config.User}} {{.Config.Entrypoint}} {{.Config.Cmd}}'
$ docker history --no-trunc --format '{{.Size}}\t{{.CreatedBy}}' myapp:1.0
```

Third-party tools:

- **dive**: interactive layer-by-layer explorer, shows wasted space.
- **docker scout**, **trivy**, **grype**: vulnerability scanning and SBOM generation (Section 13).
- **syft**: SBOM generator.

### 3.8 Image cleanup

```bash
$ docker system df                 # show disk usage by images/containers/volumes/build cache
$ docker image prune               # remove dangling (untagged) images
$ docker image prune -a --filter "until=168h"   # remove all unused images older than a week
$ docker container prune
$ docker volume prune              # DANGEROUS: removes unused volumes (data loss)
$ docker builder prune --keep-storage 10GB
$ docker system prune -a --volumes # nuclear option; never on a host with stateful containers stopped for maintenance
```

A "dangling" image is untagged (`<none>:<none>`), typically a previous build of a re-tagged name. "Unused" means not referenced by any container (including stopped ones).

---

## 4. Dockerfile Reference and Best Practices

### 4.1 Instruction reference

- `FROM <image>[:tag|@digest] [AS name]`: start a build stage. `FROM scratch` starts empty. Can use build args declared before the first `FROM`.
- `RUN <cmd>`: execute a command in a new layer. Shell form (`RUN apt-get update`) uses `/bin/sh -c`. Exec form (`RUN ["apt-get", "update"]`) does not invoke a shell.
- `COPY [--chown=u:g] [--chmod=mode] [--from=stage] <src>... <dest>`: copy files from the build context (or another stage) into the image.
- `ADD`: like `COPY` plus URL fetching and automatic tar extraction. Prefer `COPY`. Use `ADD` only for local tar auto-extraction or `ADD --checksum=sha256:... <url>`.
- `WORKDIR <path>`: set the working directory, creating it if needed. Use instead of `RUN cd`.
- `ENV KEY=value`: environment variable persisted in the image and visible at runtime and in later build steps.
- `ARG NAME[=default]`: build-time variable. Not persisted in the runtime environment, but visible in `docker history` and image metadata. **Never pass secrets via ARG.**
- `EXPOSE <port>[/proto]`: documentation only. It does not publish ports.
- `USER <name|uid>[:<group|gid>]`: switch user for subsequent instructions and runtime.
- `ENTRYPOINT` / `CMD`: what runs at start (Section 4.3).
- `HEALTHCHECK`: define a liveness probe (Section 4.5).
- `VOLUME <path>`: declare a mount point that gets an anonymous volume if none is supplied. Usually an anti-pattern in application images (hides data, creates orphaned volumes, and changes made to the path after the instruction are discarded).
- `LABEL key=value`: metadata. Use OCI keys such as `org.opencontainers.image.source`.
- `STOPSIGNAL <signal>`: signal sent on `docker stop` (default `SIGTERM`).
- `SHELL ["/bin/bash", "-o", "pipefail", "-c"]`: change the default shell for shell-form instructions.
- `ONBUILD`: trigger instruction to run in downstream builds. Rarely a good idea.

### 4.2 Build context and `.dockerignore`

`docker build .` sends the **context** (the directory `.`) to the builder. A big context slows every build and risks leaking secrets into images via `COPY . .`.

Always maintain `.dockerignore`:

```gitignore
# VCS and editor
.git
.gitignore
.vscode
.idea

# Dependencies and build outputs (rebuilt inside the image)
node_modules
dist
build
target
__pycache__
*.pyc
.venv

# Secrets and local config
.env
.env.*
*.pem
*.key
secrets/

# Docker files themselves (avoid cache busting when only they change)
Dockerfile*
docker-compose*.yml
.dockerignore

# Misc
*.log
coverage
tmp
```

Allow-list approach (stricter, recommended for sensitive repositories):

```gitignore
*
!package.json
!package-lock.json
!src/
!tsconfig.json
```

Notes:

- With BuildKit, only the files actually referenced by `COPY`/`ADD` are transferred incrementally, but ignoring unneeded files still avoids cache invalidation and accidental inclusion.
- Excluding `Dockerfile` in `.dockerignore` still works; the daemon reads the Dockerfile separately.
- Per-Dockerfile ignore files: `Dockerfile.prod.dockerignore` next to `Dockerfile.prod`.

### 4.3 ENTRYPOINT vs CMD, shell vs exec form

- `ENTRYPOINT` defines the executable. `CMD` provides default arguments (or the default command if no ENTRYPOINT).
- The final command is `ENTRYPOINT + CMD`. Arguments to `docker run IMAGE args...` replace `CMD`. `--entrypoint` replaces `ENTRYPOINT`.

Common combinations:

- No ENTRYPOINT, `CMD ["nginx", "-g", "daemon off;"]`: runs that command; `docker run img sh` replaces it with `sh`.
- `ENTRYPOINT ["python", "app.py"]`, no CMD: runs `python app.py`; `docker run img --port 9000` runs `python app.py --port 9000`.
- `ENTRYPOINT ["python", "app.py"]`, `CMD ["--port", "8000"]`: runs `python app.py --port 8000` by default; overriding args replaces only the `--port 8000` part.

**Exec form vs shell form is a correctness issue, not style.**

```dockerfile
CMD ["node", "server.js"]      # exec form: node is PID 1, receives SIGTERM directly
CMD node server.js             # shell form: /bin/sh -c "node server.js"; sh is PID 1
```

With shell form, `sh` is PID 1 and (depending on the shell) may not forward signals. `docker stop` sends SIGTERM, nothing happens, the daemon waits 10 s, then sends SIGKILL. Result: slow deploys, dropped in-flight requests, no graceful shutdown hooks.

Also, shell form allows variable expansion (`CMD echo $HOME`), while exec form does not. If you need expansion, either use a wrapper script with `exec`, or:

```dockerfile
CMD ["sh", "-c", "exec node server.js --port ${PORT:-8080}"]
```

The `exec` replaces the shell with node, making node PID 1.

### 4.4 PID 1 responsibilities

PID 1 in a Linux namespace is special:

1. **Signal handling**: the kernel does not apply default signal actions to PID 1. If PID 1 does not install a handler for SIGTERM, SIGTERM is ignored. Many programs (Node, Python scripts, shell scripts) do not install handlers, so you must add them or use an init.
2. **Zombie reaping**: orphaned child processes are reparented to PID 1. If PID 1 never calls `wait()`, zombies accumulate (PID exhaustion over time).

Solutions:

- `docker run --init` (injects `tini`), or in Compose `init: true`.
- Bake `tini` or `dumb-init` into the image: `ENTRYPOINT ["/usr/bin/tini", "--", "app"]`.
- Ensure the app handles SIGTERM itself (Node: `process.on('SIGTERM', ...)`; Python: `signal.signal`; Go: `signal.NotifyContext`; Java: JVM handles SIGTERM via shutdown hooks).

Entrypoint script pattern that preserves signals:

```bash
#!/bin/sh
set -eu

# Do one-time setup: render config, wait for dependencies, run migrations, etc.
envsubst < /etc/app/config.tmpl > /etc/app/config.yaml

# Replace the shell with the app so it becomes PID 1 and gets signals.
exec "$@"
```

```dockerfile
COPY --chmod=0755 docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["app", "--config", "/etc/app/config.yaml"]
```

### 4.5 HEALTHCHECK

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD ["wget", "-qO-", "http://127.0.0.1:8080/healthz"]
```

- States: `starting` -> `healthy` / `unhealthy`.
- `--start-period`: failures during this window do not count toward retries.
- Plain `docker run` does **not** restart unhealthy containers. Docker only records the state. Swarm and some orchestrators act on it; Kubernetes ignores Dockerfile HEALTHCHECK and uses its own probes.
- Compose `depends_on: condition: service_healthy` uses it to gate start order.
- The check binary must exist in the image. Distroless images have no `curl` or `wget`; build a tiny healthcheck mode into your binary (`app healthcheck`) instead.

Query:

```bash
$ docker inspect --format '{{json .State.Health}}' web | python3 -m json.tool
```

### 4.6 Multi-stage builds

Separate build-time tooling from the runtime image. Compilers, dev dependencies, and test frameworks never ship.

**Go (static binary into distroless):**

```dockerfile
# syntax=docker/dockerfile:1.7
FROM golang:1.23-bookworm AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/server /server
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/server"]
```

Result: a ~10-20 MB image with no shell, no package manager, and a non-root user.

**Node.js (prune dev dependencies):**

```dockerfile
# syntax=docker/dockerfile:1.7
FROM node:20.17-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

FROM deps AS build
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

FROM deps AS prod-deps
RUN npm prune --omit=dev

FROM node:20.17-bookworm-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=prod-deps --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

**Python (wheels in builder, venv copied to runtime):**

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim-bookworm AS build
ENV PIP_NO_CACHE_DIR=1 PIP_DISABLE_PIP_VERSION_CHECK=1
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
WORKDIR /src
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

FROM python:3.12-slim-bookworm AS runtime
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 PATH="/opt/venv/bin:$PATH"
RUN useradd --system --uid 10001 --create-home app
COPY --from=build /opt/venv /opt/venv
WORKDIR /app
COPY --chown=app:app . .
USER app
EXPOSE 8000
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app.wsgi:application"]
```

**Java (JRE-only runtime, layered jar):**

```dockerfile
# syntax=docker/dockerfile:1.7
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN --mount=type=cache,target=/root/.gradle ./gradlew --no-daemon dependencies
COPY src ./src
RUN --mount=type=cache,target=/root/.gradle ./gradlew --no-daemon bootJar \
 && java -Djarmode=layertools -jar build/libs/*.jar extract --destination /layers

FROM eclipse-temurin:21-jre AS runtime
RUN useradd --system --uid 10001 app
WORKDIR /app
COPY --from=build /layers/dependencies/ ./
COPY --from=build /layers/spring-boot-loader/ ./
COPY --from=build /layers/snapshot-dependencies/ ./
COPY --from=build /layers/application/ ./
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "org.springframework.boot.loader.launch.JarLauncher"]
```

Layered jars put rarely changing dependency layers first, so a code change only invalidates the small `application` layer.

Useful multi-stage features:

- Build a specific stage: `docker build --target build -t myapp:build .` (for example, a `test` stage run in CI).
- Stages build in parallel under BuildKit when they do not depend on each other. Unused stages are skipped entirely.
- Copy from external images: `COPY --from=busybox:1.36 /bin/busybox /bin/`.

Pattern: a `test` stage.

```dockerfile
FROM build AS test
RUN npm test

FROM runtime AS final
```

Build with `--target test` in CI to run tests, and the default target to produce the final image. Because `final` does not depend on `test`, BuildKit skips tests unless you target them. If you want the tests to gate the image, make `final` depend on them (for example `COPY --from=test /app/.tested /tmp/.tested`).

### 4.7 Dockerfile best practices summary

- Pin base images: use a version tag, ideally plus a digest (`FROM python:3.12.5-slim-bookworm@sha256:...`). `latest` is non-reproducible.
- Combine related `RUN` commands and clean up in the same layer; with BuildKit cache mounts you often do not need to clean caches at all.
- For apt:

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*
```

`update` and `install` must be in the same `RUN`. Separate layers cache a stale package index and later installs fail with 404s.

- Use `set -o pipefail` for piped commands, otherwise failures in earlier pipe stages are masked:

```dockerfile
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN curl -fsSL https://example.com/install.sh | bash
```

- Create and use a non-root user. Use numeric UIDs (`USER 10001`) so Kubernetes `runAsNonRoot` can verify them.
- `COPY --chown` and `--chmod` avoid a separate `chown -R` layer, which duplicates all file data.
- Prefer `COPY` over `ADD`. Never `curl | sh` unverified in production builds; verify checksums.
- Keep images single-purpose; keep layers small and deterministic (pin package versions where feasible, use lockfiles: `npm ci`, `pip install --require-hashes`, `go mod download`, `cargo --locked`).
- Set `LABEL org.opencontainers.image.*` for traceability (`source`, `revision`, `created`, `version`).
- Do not store secrets anywhere in the image, including intermediate layers (Section 5.3).
- Lint with **hadolint** in CI.

---

## 5. BuildKit and Advanced Builds

### 5.1 What BuildKit gives you

BuildKit is the modern builder (default since Docker 23). Compared to the legacy builder it offers:

- A DAG-based solver: parallelizes independent stages and skips unreachable ones.
- Better cache: content-based, exportable/importable (registry, local, GitHub Actions cache).
- Mount types for `RUN`: cache, secret, ssh, bind, tmpfs.
- Frontends: the Dockerfile syntax is versioned via the `# syntax=` directive, so new features arrive without upgrading the daemon.
- Multi-platform builds, SBOM and provenance attestations, and heredocs.

Always put this first line in Dockerfiles that use advanced features:

```dockerfile
# syntax=docker/dockerfile:1.7
```

### 5.2 Cache mounts

`RUN --mount=type=cache` gives a persistent directory shared between builds, excluded from image layers. Ideal for package-manager caches.

```dockerfile
# apt: disable the docker-clean hook so cached .debs survive
RUN rm -f /etc/apt/apt.conf.d/docker-clean
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends build-essential

# pip
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

# npm / yarn / pnpm
RUN --mount=type=cache,target=/root/.npm npm ci
RUN --mount=type=cache,target=/usr/local/share/.cache/yarn yarn install --frozen-lockfile

# Maven / Gradle
RUN --mount=type=cache,target=/root/.m2 mvn -q -DskipTests package
RUN --mount=type=cache,target=/root/.gradle ./gradlew --no-daemon build

# Go
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build go build ./...

# Cargo
RUN --mount=type=cache,target=/usr/local/cargo/registry --mount=type=cache,target=/app/target cargo build --release
```

`sharing=locked` serializes concurrent builds that use the same cache; `shared` (default) allows concurrency; `private` gives each build its own copy. Cache mounts live on the builder, not in CI runners that start clean, unless you persist them (for example with `buildkit-cache-dance` in GitHub Actions, or a long-lived builder).

### 5.3 Secret mounts

Anti-patterns that leak secrets permanently:

```dockerfile
# LEAKS: ARG values appear in `docker history` and image metadata
ARG NPM_TOKEN
RUN echo "//registry.npmjs.org/:_authToken=${NPM_TOKEN}" > .npmrc && npm ci && rm .npmrc

# LEAKS: layer 1 contains the file even if layer 2 deletes it
COPY .npmrc .
RUN npm ci
RUN rm .npmrc
```

Correct approach: a secret mount. It is tmpfs-backed, available only during that `RUN`, and never stored in any layer or cache.

```dockerfile
# syntax=docker/dockerfile:1.7
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
$ docker build --secret id=npmrc,src=$HOME/.npmrc -t myapp .
# or from an env var:
$ NPM_TOKEN=placeholder docker build --secret id=npm_token,env=NPM_TOKEN -t myapp .
```

Inside the `RUN`, the secret appears at `/run/secrets/<id>` by default (or at `target`).

### 5.4 SSH mounts

Clone private Git repositories without copying keys into the image:

```dockerfile
# syntax=docker/dockerfile:1.7
FROM alpine:3.20
RUN apk add --no-cache git openssh-client \
 && mkdir -p -m 0700 ~/.ssh \
 && ssh-keyscan github.com >> ~/.ssh/known_hosts
RUN --mount=type=ssh git clone git@github.com:example/private-repo.git /src
```

```bash
$ eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519
$ docker build --ssh default -t myapp .
```

The agent socket is forwarded only during the `RUN`.

### 5.5 Bind mounts and heredocs

Bind mount the context (or another stage) read-only during a `RUN` without producing a layer for it:

```dockerfile
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install -r /tmp/requirements.txt
```

Heredocs allow multi-line scripts and files without backslash noise:

```dockerfile
# syntax=docker/dockerfile:1.7
FROM debian:bookworm-slim
RUN <<EOF
set -eux
apt-get update
apt-get install -y --no-install-recommends curl ca-certificates
rm -rf /var/lib/apt/lists/*
EOF

COPY <<'EOF' /etc/app/config.yaml
log_level: info
listen: 0.0.0.0:8080
EOF
```

### 5.6 Build arguments and target platforms

```dockerfile
ARG GO_VERSION=1.23
FROM --platform=$BUILDPLATFORM golang:${GO_VERSION}-bookworm AS build
ARG TARGETOS TARGETARCH
WORKDIR /src
COPY . .
RUN GOOS=$TARGETOS GOARCH=$TARGETARCH CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
ENTRYPOINT ["/app"]
```

Automatic platform args: `BUILDPLATFORM`, `BUILDOS`, `BUILDARCH`, `TARGETPLATFORM`, `TARGETOS`, `TARGETARCH`, `TARGETVARIANT`. Cross-compiling on the build host (`--platform=$BUILDPLATFORM`) is dramatically faster than building under QEMU emulation.

### 5.7 buildx, builders, and multi-arch

```bash
$ docker buildx create --name multi --driver docker-container --use
$ docker buildx inspect --bootstrap
$ docker buildx build \
    --platform linux/amd64,linux/arm64 \
    -t registry.example.com/team/app:1.4.2 \
    --push .
```

- The default `docker` driver cannot do multi-platform output to the local image store (unless the containerd image store is enabled). Use the `docker-container` driver, and push to a registry or export with `--output`.
- For arm64 images from amd64 CI machines, either cross-compile (preferred), use QEMU via `docker run --privileged --rm tonistiigi/binfmt --install all` (slow), or add native arm64 builder nodes with `docker buildx create --append`.
- Output types: `--load` (into the local daemon, single-platform), `--push`, `--output type=local,dest=./out` (extract filesystem), `--output type=oci,dest=image.tar`.

### 5.8 Build cache backends

```bash
# Registry cache (works across CI runners)
$ docker buildx build \
    --cache-from type=registry,ref=registry.example.com/team/app:buildcache \
    --cache-to   type=registry,ref=registry.example.com/team/app:buildcache,mode=max \
    -t registry.example.com/team/app:1.4.2 --push .

# GitHub Actions cache
$ docker buildx build --cache-from type=gha --cache-to type=gha,mode=max ...

# Local directory
$ docker buildx build --cache-to type=local,dest=/tmp/bk-cache,mode=max --cache-from type=local,src=/tmp/bk-cache .
```

`mode=max` exports cache for all intermediate stages (larger, but multi-stage builds benefit hugely). `mode=min` exports only the final image's layers.

### 5.9 Build targets with `docker buildx bake`

`docker-bake.hcl` describes multiple images, platforms, and settings declaratively:

```hcl
variable "TAG" { default = "dev" }
variable "REGISTRY" { default = "registry.example.com/team" }

group "default" { targets = ["api", "worker"] }

target "_common" {
  dockerfile = "Dockerfile"
  platforms  = ["linux/amd64", "linux/arm64"]
  args       = { GO_VERSION = "1.23" }
  cache-from = ["type=registry,ref=${REGISTRY}/cache:main"]
  cache-to   = ["type=registry,ref=${REGISTRY}/cache:main,mode=max"]
}

target "api" {
  inherits = ["_common"]
  context  = "./services/api"
  tags     = ["${REGISTRY}/api:${TAG}"]
}

target "worker" {
  inherits = ["_common"]
  context  = "./services/worker"
  tags     = ["${REGISTRY}/worker:${TAG}"]
}
```

```bash
$ TAG=1.4.2 docker buildx bake --push
```

Bake also reads Compose files (`docker buildx bake -f docker-compose.yml`), which keeps local and CI builds consistent.

### 5.10 Reproducible and verifiable builds

- Pin base image digests; pin OS packages if exact reproducibility is required (or use snapshot.debian.org-style mirrors).
- `SOURCE_DATE_EPOCH` makes layer timestamps deterministic: `--build-arg SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)` plus `--output type=image,rewrite-timestamp=true`.
- Attestations: `--sbom=true --provenance=mode=max` attach an SBOM and SLSA provenance to the pushed image index.
- Sign images with **cosign** (Section 13.4).

---

## 6. Running Containers: CLI in Depth

### 6.1 Lifecycle and states

States: `created` -> `running` -> (`paused`) -> `exited` -> `removed`; plus `restarting` and `dead`.

```bash
$ docker create --name web -p 8080:80 nginx:1.27-alpine   # created, not started
$ docker start web
$ docker pause web && docker unpause web                  # freezes processes via cgroup freezer
$ docker stop -t 30 web      # SIGTERM, wait 30s, then SIGKILL
$ docker kill -s HUP web     # send an arbitrary signal
$ docker restart web
$ docker rm -f web           # kill and remove
$ docker run --rm ...        # auto-remove on exit (use for one-offs; avoid in production services you need to debug post-mortem)
```

Exit codes worth recognizing:

- `0`: clean exit.
- `1`: generic application error.
- `125`: the `docker run` command itself failed (bad flag, daemon error).
- `126`: command found but not executable (permissions, wrong architecture).
- `127`: command not found.
- `137`: 128 + 9, SIGKILL. Usually the OOM killer or `docker kill`/stop timeout. Check `docker inspect -f '{{.State.OOMKilled}}'`.
- `139`: 128 + 11, SIGSEGV.
- `143`: 128 + 15, SIGTERM (normal for apps that do not translate the signal into exit 0).

### 6.2 Important `docker run` flags

Identity and process:

- `--name`, `--hostname`, `--user 10001:10001`, `--workdir /app`.
- `--entrypoint ""` clears the image's entrypoint (useful for ad-hoc shells: `docker run --rm -it --entrypoint sh image`).
- `--init`: add tini as PID 1.
- `-it`: interactive plus TTY. Use `-i` only for piping stdin; `-t` only when a human is attached.
- `-d`: detached. `--rm`: remove on exit.

Environment and files:

- `-e KEY=value`, `-e KEY` (inherit from the host environment), `--env-file ./app.env`.
- `-v`, `--mount`, `--tmpfs` (Section 8).

Networking:

- `-p [hostip:]hostport:containerport[/proto]`, `-P` (publish all EXPOSEd ports to random host ports).
- `--network`, `--network-alias`, `--add-host name:ip`, `--dns`.

Restart policy:

- `--restart no` (default), `on-failure[:max]`, `always`, `unless-stopped`.
- `always` restarts even after a manual stop once the daemon restarts; `unless-stopped` does not. For services, `unless-stopped` is typically what you want.

Resources and security (details in Sections 10 and 11):

- `--memory`, `--memory-swap`, `--cpus`, `--cpu-shares`, `--pids-limit`, `--ulimit`.
- `--read-only`, `--cap-drop ALL --cap-add NET_BIND_SERVICE`, `--security-opt no-new-privileges`, `--privileged` (avoid).

Example of a hardened one-liner:

```bash
$ docker run -d --name api \
    --restart unless-stopped \
    --init \
    --user 10001:10001 \
    --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
    --cap-drop ALL --security-opt no-new-privileges \
    --memory 512m --memory-swap 512m --cpus 1 --pids-limit 200 \
    -p 127.0.0.1:8080:8080 \
    --env-file ./api.env \
    --health-cmd 'wget -qO- http://127.0.0.1:8080/healthz || exit 1' \
    --health-interval 30s \
    registry.example.com/team/api:1.4.2
```

### 6.3 `exec`, `attach`, `cp`, `logs`

```bash
$ docker exec -it api sh                  # new process in the container's namespaces
$ docker exec -u 0 api id                 # run as root even if USER is non-root
$ docker exec -e DEBUG=1 -w /app api ls
$ docker attach api                       # attach to PID 1's stdio; Ctrl-C may stop the container (use --sig-proxy=false or detach keys Ctrl-p Ctrl-q)
$ docker cp api:/app/config.yaml ./       # works on stopped containers too
$ docker logs -f --since 10m --tail 200 api
$ docker diff api                         # files added/changed/deleted in the writable layer
```

`docker diff` is excellent for discovering where an app writes, which is exactly what you need to know before applying `--read-only`.

### 6.4 Inspect with Go templates

```bash
$ docker inspect api --format '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}'
$ docker inspect api --format '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}'
$ docker inspect api --format '{{json .Config.Env}}' | jq
$ docker inspect api --format '{{json .HostConfig.Resources}}' | jq
$ docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
$ docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.PIDs}}'
```

### 6.5 Restart behaviour and backoff

With a restart policy, Docker applies an exponential backoff starting at 100 ms and doubling up to 1 minute, resetting after the container has run for 10 s. A crash-looping container therefore is not a CPU storm, but it is still noisy. Always alert on restart counts: `docker inspect -f '{{.RestartCount}}' name`.

### 6.6 Environment variable pitfalls

- Environment variables are visible via `docker inspect`, `/proc/<pid>/environ`, crash dumps, and child processes. Not ideal for high-value secrets; prefer mounted secret files (Compose secrets, Swarm secrets, Kubernetes secrets, or a Vault agent).
- `--env-file` format: `KEY=value` per line, no quoting, no `export`, comments with `#`. Values keep literal quotes (a common surprise: `KEY="abc"` yields the value `"abc"` including quotes with `docker run --env-file`, though Compose handles quotes differently).
- Build-time `ENV` is overridden by runtime `-e`.

---

## 7. Networking

### 7.1 Network drivers

- **bridge** (default): a Linux bridge (`docker0` for the default network, `br-<id>` for user-defined). Containers get a veth pair plugged into the bridge, private IPs, and NAT to the outside.
- **host**: the container shares the host's network namespace. No NAT, no port mapping, best performance, no isolation. Linux only (on Docker Desktop it is supported in recent versions but behaves differently).
- **none**: only loopback.
- **overlay**: multi-host networking (VXLAN) for Swarm.
- **macvlan / ipvlan**: containers get their own MAC/IP on the physical network, appearing as real hosts.
- **container:<name>**: join another container's network namespace (this is how sidecars and Kubernetes pods work).

### 7.2 Default bridge vs user-defined bridge

The **default** `bridge` network has limitations: no automatic DNS-based service discovery between containers (only legacy `--link`), all containers can talk to each other, and settings are shared.

**User-defined bridge networks** provide:

- Automatic DNS: containers resolve each other by container name and network alias via Docker's embedded DNS server at `127.0.0.11`.
- Better isolation: only containers on the same network can talk.
- Live connect/disconnect: `docker network connect/disconnect`.

Always create a user-defined network for multi-container apps (Compose does this for you).

```bash
$ docker network create --driver bridge --subnet 10.50.0.0/24 appnet
$ docker run -d --name db --network appnet -e POSTGRES_PASSWORD=placeholder postgres:16-alpine
$ docker run --rm --network appnet alpine:3.20 sh -c 'apk add -q bind-tools && dig +short db'
10.50.0.2
```

### 7.3 Port publishing and NAT

`-p 8080:80` creates iptables (or nftables) DNAT rules in the `DOCKER` chain, and a userland `docker-proxy` handles some cases (hairpin/localhost). Key behaviours:

- `-p 8080:80` binds to `0.0.0.0` (all interfaces). **That exposes the port to your LAN or the internet.**
- **Docker's iptables rules bypass `ufw` and `firewalld` rules** for published ports, because Docker inserts rules into the `nat` and `DOCKER` chains before `ufw`'s `INPUT` chain applies. A "denied" port in ufw can still be reachable. Fixes: bind to loopback (`-p 127.0.0.1:8080:80`), put restrictions in the `DOCKER-USER` chain, or use `"iptables": false` in daemon.json and manage rules yourself (advanced).
- Publishing is unnecessary for container-to-container traffic on the same network. Use the container name and the container port.
- `EXPOSE` does not publish. It is metadata that `-P` and tooling use.

Example `DOCKER-USER` rule allowing only a trusted subnet to reach published ports on `eth0`:

```bash
$ sudo iptables -I DOCKER-USER -i eth0 ! -s 203.0.113.0/24 -j DROP
```

### 7.4 DNS inside containers

- On user-defined networks: `/etc/resolv.conf` points to `127.0.0.11`, Docker's embedded resolver, which answers container names and forwards everything else to the host's resolvers.
- On the default bridge: copies of the host's `resolv.conf` (with loopback resolvers like `127.0.0.53` replaced by public DNS, a classic surprise on systemd-resolved hosts that breaks internal corporate names).
- Fixes: `--dns 10.0.0.2`, `--dns-search corp.example.com`, or daemon-level `"dns": [...]` in `daemon.json`.
- Multiple containers sharing an alias (`--network-alias api`) are returned round-robin: crude DNS load balancing.
- Caveat: resolvers cache. Applications that resolve once at start (many JVMs, some HTTP clients) will keep stale IPs after a container is recreated. Tune the JVM `networkaddress.cache.ttl`, or use proper client-side re-resolution.

### 7.5 Connectivity debugging recipe

```bash
$ docker network inspect appnet               # who is attached, subnets, gateway
$ docker exec api getent hosts db             # name resolution using the container's libc
$ docker exec api sh -c 'nc -zv db 5432'      # TCP reachability
$ docker run --rm -it --network container:api nicolaka/netshoot   # share api's netns with a toolbox image
  # inside: ss -tlnp, tcpdump -ni eth0 port 5432, dig, curl, mtr, iperf3
$ sudo nsenter -t $(docker inspect -f '{{.State.Pid}}' api) -n ss -tlnp   # host-side, using host tools in the container's netns
```

The `--network container:<name>` trick is the single most useful network debugging technique with minimal or distroless images.

### 7.6 Common networking gotchas

- **Listening on `127.0.0.1` inside the container**: published ports will not work, because traffic arrives on the container's `eth0` address. Bind to `0.0.0.0`.
- **Using `localhost` to reach another container**: `localhost` is the container itself. Use the service name.
- **Reaching the host from a container**: `host.docker.internal` works on Docker Desktop. On Linux add `--add-host=host.docker.internal:host-gateway` (or Compose `extra_hosts: ["host.docker.internal:host-gateway"]`).
- **Subnet collisions** with VPNs: if Docker's `172.x` range overlaps your corporate network, traffic to some internal hosts silently goes to a bridge. Set `default-address-pools`.
- **MTU mismatches** (VPNs, overlays, cloud tunnels): large packets hang while small ones work (TLS handshakes stall). Set `--opt com.docker.network.driver.mtu=1400` on the network.
- **IPv6** is off by default for user-defined networks. Enable with `--ipv6` plus a subnet, or in daemon config.
- **Conntrack limits** on busy hosts: `nf_conntrack: table full, dropping packet` in `dmesg`. Raise `net.netfilter.nf_conntrack_max`.

### 7.7 Network segmentation example

```yaml
# compose.yaml
services:
  proxy:
    image: nginx:1.27-alpine
    ports: ["443:443"]
    networks: [frontend]
  api:
    image: registry.example.com/team/api:1.4.2
    networks: [frontend, backend]
  db:
    image: postgres:16-alpine
    networks: [backend]

networks:
  frontend:
  backend:
    internal: true   # no route to the outside world
```

`proxy` cannot reach `db`; `db` cannot reach the internet. `internal: true` removes the NAT gateway for that network.

---

## 8. Storage: Volumes, Bind Mounts, tmpfs

### 8.1 Three mount types

- **Named volume**: managed by Docker under `/var/lib/docker/volumes/<name>/_data`. Portable across hosts via drivers, safe from host path assumptions, and pre-populated from image content on first mount (if the volume is empty).
- **Bind mount**: maps a specific host path into the container. Exact control, host-dependent, with permission and path-existence caveats.
- **tmpfs**: in-memory, never written to disk, lost on stop. Good for secrets, scratch space, and sockets.

```bash
# Named volume
$ docker volume create pgdata
$ docker run -d --name db -v pgdata:/var/lib/postgresql/data postgres:16-alpine

# Bind mount (explicit syntax recommended)
$ docker run --rm --mount type=bind,source="$(pwd)/conf",target=/etc/app,readonly alpine:3.20 ls /etc/app

# tmpfs
$ docker run --rm --tmpfs /run/secrets:rw,noexec,nosuid,size=1m alpine:3.20 df /run/secrets
```

### 8.2 `-v` vs `--mount`

- `-v host:container:opts` is terse. If the host path does not exist, Docker **silently creates it as a root-owned directory**, a classic source of confusion.
- `--mount type=...,source=...,target=...` is explicit and **errors** if a bind source does not exist. Prefer it in scripts and docs.

### 8.3 Volume initialization semantics

When you mount an *empty named volume* over a directory that has content in the image, Docker copies the image's content into the volume first. When you mount a *bind mount*, or a non-empty volume, the existing content in the image at that path is hidden (not copied). People get surprised both ways.

### 8.4 Permissions and UIDs

Linux enforces numeric UIDs/GIDs, and names are irrelevant across the boundary. If the container runs as UID 10001 and the host directory is owned by UID 1000, writes fail with `Permission denied`.

Fixes:

- Match IDs: `docker run --user "$(id -u):$(id -g)" ...` for dev bind mounts.
- Pre-chown the volume in an init step or an init container: `docker run --rm -v data:/data alpine:3.20 chown -R 10001:10001 /data`.
- Set `COPY --chown`, and create directories with the right owner in the image so empty named volumes inherit that ownership on first mount.
- Rootless Docker and `userns-remap` shift IDs: container root (0) maps to an unprivileged host UID, so bind mounts may show up as owned by `nobody`.
- SELinux hosts (RHEL/Fedora): add `:z` (shared) or `:Z` (private) to relabel: `-v ./data:/data:Z`.
- Docker Desktop on macOS/Windows: bind mounts cross a VM boundary via virtiofs/gRPC-FUSE. File ownership is mapped for you, but I/O is notably slower, especially for `node_modules`. Keep dependency directories in a named volume while bind-mounting source.

### 8.5 Performance considerations

- Volumes and bind mounts bypass overlayfs, giving near-native I/O on Linux.
- On Docker Desktop, bind mounts are significantly slower than volumes. Use `:cached`-style options (largely obsolete with virtiofs), a volume for hot paths, or Docker Compose `develop.watch` (Section 9.6) to sync files.
- Databases on overlayfs (the writable layer) suffer from copy-up costs and fsync behaviour. Always use a volume.
- Avoid network filesystems (NFS, SMB) for databases. Locking and fsync semantics bite.

### 8.6 Volume drivers, backup, and restore

```bash
# Backup a named volume to a tarball using a throwaway container
$ docker run --rm -v pgdata:/data:ro -v "$(pwd)":/backup alpine:3.20 \
    tar czf /backup/pgdata-$(date +%F).tgz -C /data .

# Restore
$ docker volume create pgdata-restore
$ docker run --rm -v pgdata-restore:/data -v "$(pwd)":/backup alpine:3.20 \
    tar xzf /backup/pgdata-2026-12-06.tgz -C /data
```

Filesystem-level tarballs of a running database may be inconsistent. For databases, use logical backups (`pg_dump`, `mysqldump`) or consistent snapshots. Volume drivers (local NFS options, cloud block storage plugins like REX-Ray successors, CSI in Kubernetes) provide remote and replicated storage:

```bash
$ docker volume create --driver local \
    --opt type=nfs --opt o=addr=10.0.0.5,rw,nfsvers=4 --opt device=:/exports/data nfsdata
```

### 8.7 Read-only root filesystem

```bash
$ docker run --read-only --tmpfs /tmp --tmpfs /var/run -v logs:/var/log/app api:1.4.2
```

Benefits: blocks malware persistence and accidental writes, and makes behaviour deterministic. Procedure: run the app, `docker diff` to find written paths, then give exactly those paths a tmpfs or volume.

### 8.8 Sockets and device files

- Unix sockets can be shared via bind mount (for example, a shared `/run/app/app.sock` between nginx and an app server in two containers using one named volume).
- Devices: `--device /dev/ttyUSB0`, `--gpus all` (NVIDIA Container Toolkit), `--device-cgroup-rule`.
- `/dev/shm` defaults to 64 MB, which is too small for Chrome/Chromium, PostgreSQL parallel queries, and some ML workloads: `--shm-size=1g`.

---

## 9. Docker Compose

### 9.1 What Compose is for

Compose describes a multi-container application declaratively in `compose.yaml` (preferred name; `docker-compose.yml` still works). It is excellent for local development, integration tests in CI, and small single-host deployments. It is not a cluster scheduler: no multi-host placement, no automatic rescheduling on host failure.

Compose v2 is a Docker CLI plugin (`docker compose`). The top-level `version:` key is obsolete and ignored; omit it. The file format is defined by the Compose Specification.

### 9.2 A realistic file

```yaml
name: shop

services:
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
      target: runtime
      args:
        GO_VERSION: "1.23"
      cache_from:
        - type=registry,ref=registry.example.com/team/api:buildcache
    image: registry.example.com/team/api:${API_TAG:-dev}
    init: true
    restart: unless-stopped
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:size=64m,noexec,nosuid
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    environment:
      DATABASE_URL: postgres://app@db:5432/app?sslmode=disable
      LOG_LEVEL: ${LOG_LEVEL:-info}
    env_file:
      - path: ./api/.env
        required: false
    secrets:
      - db_password
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      db:
        condition: service_healthy
        restart: true
      migrate:
        condition: service_completed_successfully
    healthcheck:
      test: ["CMD", "/server", "healthcheck"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 20s
    deploy:
      resources:
        limits: { cpus: "1.0", memory: 512M }
        reservations: { memory: 256M }
    networks: [backend, frontend]
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "5" }

  migrate:
    image: registry.example.com/team/api:${API_TAG:-dev}
    command: ["/server", "migrate", "up"]
    depends_on:
      db: { condition: service_healthy }
    networks: [backend]
    restart: "no"

  db:
    image: postgres:16.4-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_DB: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
    networks: [backend]

  proxy:
    image: nginx:1.27-alpine
    ports: ["8443:443"]
    volumes:
      - ./proxy/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on: [api]
    networks: [frontend]

volumes:
  pgdata:

networks:
  frontend:
  backend:
    internal: true

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### 9.3 Key concepts

**Startup ordering.** `depends_on` with the short form only orders *container start*, not *readiness*. Use `condition: service_healthy` (requires a healthcheck) or `service_completed_successfully` (one-shot jobs like migrations). Applications should also retry connections on their own, since a dependency can restart at any time.

**Variable interpolation.** `${VAR}`, `${VAR:-default}` (default if unset or empty), `${VAR-default}` (default if unset), `${VAR:?error message}` (fail if unset or empty). Values come from the shell environment and the `.env` file next to the Compose file. **Precedence for a container's environment** (highest to lowest): `docker compose run -e`, `environment:` in the file, `env_file:` entries, image `ENV`. Separately, `${VAR}` interpolation inside the Compose file itself resolves from the shell environment first, then `--env-file`/`.env`. Mixing these two systems up is a classic debugging time sink. Verify with `docker compose config`, which renders the fully resolved model.

**Profiles.** Group optional services:

```yaml
services:
  api: { image: api:dev }
  debug-tools:
    image: nicolaka/netshoot
    profiles: ["debug"]
    network_mode: "service:api"
    command: sleep infinity
```

```bash
$ docker compose up -d                       # api only
$ docker compose --profile debug up -d       # includes debug-tools
```

**Extending and overriding.** Compose automatically merges `compose.yaml` with `compose.override.yaml`. Use additional files for environments:

```bash
$ docker compose -f compose.yaml -f compose.prod.yaml up -d
```

Merge rules: scalars are replaced, mappings merged, and lists generally appended (use `!reset` and `!override` YAML tags to control this). `include:` pulls in other Compose files as sub-applications; `extends:` reuses a service definition; YAML anchors (`x-common: &common`) deduplicate within a file:

```yaml
x-service-defaults: &defaults
  restart: unless-stopped
  logging:
    driver: json-file
    options: { max-size: "10m", max-file: "3" }

services:
  worker-a:
    <<: *defaults
    image: worker:1.0
  worker-b:
    <<: *defaults
    image: worker:1.0
    command: ["--queue", "b"]
```

**Scaling.** `docker compose up -d --scale worker=4` works for stateless services with no fixed host-port mapping and no `container_name`. Compose DNS round-robins the service name across replicas.

**Secrets and configs.** In plain Compose (non-Swarm), `secrets:` with `file:` bind-mounts the file read-only at `/run/secrets/<name>`. Many images honour `*_FILE` variables (`POSTGRES_PASSWORD_FILE`, `MYSQL_ROOT_PASSWORD_FILE`). `configs:` works similarly for non-secret configuration.

### 9.4 Daily commands

```bash
$ docker compose up -d --build            # build if needed, start detached
$ docker compose up -d --wait             # block until services are healthy (great for CI)
$ docker compose ps -a
$ docker compose logs -f --tail 100 api
$ docker compose exec api sh
$ docker compose run --rm api /server migrate up   # one-off container with service config, new container each time
$ docker compose build --no-cache api
$ docker compose pull
$ docker compose restart api
$ docker compose stop && docker compose start
$ docker compose down                      # remove containers and networks
$ docker compose down -v --remove-orphans  # also named volumes (DATA LOSS) and containers not in the file
$ docker compose config                    # print resolved config; use in CI to validate
$ docker compose top
$ docker compose events
```

`docker compose up` recreates only services whose configuration or image changed. `--force-recreate` forces it; `--no-deps` avoids touching dependencies.

### 9.5 Project naming and isolation

Compose prefixes resources with the project name (`name:` key, `-p` flag, `COMPOSE_PROJECT_NAME`, or the directory name): containers `shop-api-1`, network `shop_default`, volume `shop_pgdata`. Running the same file under two project names gives two isolated copies, which is handy for parallel integration test runs in CI:

```bash
$ docker compose -p test-$CI_JOB_ID up -d --wait
$ docker compose -p test-$CI_JOB_ID down -v
```

Avoid `container_name:` because it breaks scaling and parallel projects.

### 9.6 Development workflow: watch mode

```yaml
services:
  web:
    build: .
    ports: ["3000:3000"]
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: package.json
        - action: sync+restart
          path: ./config
          target: /app/config
```

```bash
$ docker compose watch      # or: docker compose up --watch
```

- `sync`: copy changed files into the container (for hot-reload servers).
- `rebuild`: rebuild the image and recreate the container.
- `sync+restart`: sync, then restart the container.

This avoids slow bind mounts on Docker Desktop while keeping a tight feedback loop.

### 9.7 Compose in production

Reasonable for a single host with modest requirements when you:

- Pin image tags or digests (never rely on `build:` on the production host).
- Use `restart: unless-stopped`, healthchecks, resource limits, and log rotation.
- Deploy with `docker compose pull && docker compose up -d --remove-orphans` from CI over an SSH context.
- Keep secrets out of the repository (SOPS, Vault, cloud secret managers feeding files).

When you need multi-host scheduling, rolling updates with automatic rollback, autoscaling, or service meshes, move to Kubernetes, Nomad, or a managed container service (ECS, Cloud Run, Azure Container Apps). Compose files can be converted with tools like Kompose, but the result usually needs hand-tuning.

---

## 10. Security

### 10.1 Threat model in one paragraph

Containers are a process-isolation boundary, not a hard security boundary on par with a VM. Defence in depth is the answer: reduce what's inside (minimal images), reduce privileges (non-root, dropped capabilities, seccomp, read-only FS), reduce exposure (network segmentation, no socket mounts), monitor (runtime detection), and keep software patched (kernel included, since it is shared).

### 10.2 Run as non-root

Root in a default container is UID 0 on the host with a reduced capability set (`CHOWN`, `DAC_OVERRIDE`, `FSETID`, `FOWNER`, `MKNOD`, `NET_RAW`, `SETGID`, `SETUID`, `SETFCAP`, `SETPCAP`, `NET_BIND_SERVICE`, `SYS_CHROOT`, `KILL`, `AUDIT_WRITE`). A container escape from a root process lands you as host root; from UID 10001 you land unprivileged.

```dockerfile
# Debian/Ubuntu
RUN groupadd --system --gid 10001 app && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app
USER 10001:10001

# Alpine
RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
USER 10001:10001
```

Gotchas:

- Binding ports below 1024 as non-root: either listen on a high port (preferred, and publish `80:8080`), or add `--cap-add NET_BIND_SERVICE`, or set `net.ipv4.ip_unprivileged_port_start=0` through `--sysctl`.
- Files must be readable by the user: `COPY --chown=10001:10001`.
- Many official images already ship non-root variants (`nginxinc/nginx-unprivileged`, `*-nonroot` distroless tags, `USER postgres` through entrypoint gosu).

### 10.3 Capabilities

```bash
$ docker run --rm --cap-drop ALL --cap-add NET_BIND_SERVICE nginx:1.27-alpine
$ docker run --rm alpine:3.20 sh -c 'apk add -q libcap && capsh --print'   # inspect default set
```

Start from `--cap-drop ALL` and add only what the app needs. Never grant `SYS_ADMIN` (nearly equal to root; enables many escapes), `SYS_PTRACE` (except for debugging), `NET_ADMIN` (unless it is a networking tool), or `--privileged` (all capabilities, all devices, no seccomp or AppArmor confinement).

### 10.4 `no-new-privileges`, seccomp, AppArmor, SELinux

- `--security-opt no-new-privileges`: sets the kernel `no_new_privs` flag so setuid binaries (`sudo`, `su`, `ping` with file caps) cannot gain privileges. Safe for nearly every app.
- **seccomp**: the default profile is a decent baseline. Tighten with a custom JSON allow-list generated from tracing (tools: `strace`, OCI seccomp generators, Inspektor Gadget `advise seccomp-profile`). `--security-opt seccomp=unconfined` disables it (avoid).
- **AppArmor** (Debian/Ubuntu): `docker-default` is applied automatically. Custom: `--security-opt apparmor=my-profile`.
- **SELinux** (RHEL/Fedora/CentOS): enable `"selinux-enabled": true` in daemon.json. Containers run as `container_t`; use `:z`/`:Z` on bind mounts.

### 10.5 Rootless mode and user namespaces

- **Rootless Docker**: the daemon *and* containers run as an unprivileged user, using user namespaces plus slirp4netns/pasta for networking. Even a full container escape yields only that user's privileges. Install with `dockerd-rootless-setuptool.sh install`. Limitations: no ports below 1024 by default (set a sysctl), some storage drivers, slower networking, no `--privileged`-style host access, and cgroup v2 with systemd delegation is needed for resource limits.
- **`userns-remap`** (daemon option): the daemon runs as root, but container UIDs map into a subordinate range, so container root is an unprivileged UID on the host. Affects volume ownership and disables some features (for example `--net=host` with userns-remap is restricted).
- **Podman** is rootless-first and daemonless, with a largely CLI-compatible interface; it is a legitimate alternative where the daemon's root privilege is a concern.

### 10.5.1 Sandboxed runtimes

For untrusted workloads (multi-tenant, running user-submitted code), a shared kernel is not enough:

- **gVisor (`runsc`)**: a user-space kernel that intercepts syscalls. Strong isolation, performance cost on syscall-heavy workloads.
- **Kata Containers**: each container (or pod) in a lightweight VM. Near-VM isolation with container ergonomics.
- **Firecracker** microVMs (AWS Lambda/Fargate lineage).

```bash
$ docker run --runtime=runsc --rm alpine:3.20 uname -a
```

### 10.6 Secrets management

Where secrets must **not** live: Dockerfile `ENV`/`ARG`, committed `.env` files, image layers, command-line arguments (visible in `ps` and shell history), logs.

Better options, from simplest to most robust:

1. BuildKit `--mount=type=secret` for build-time secrets (Section 5.3).
2. Runtime secret files: Compose `secrets:` (file mount at `/run/secrets/...`), Swarm secrets (encrypted in the Raft log, delivered over TLS to tmpfs), Kubernetes Secrets (base64 only; enable encryption at rest and use CSI drivers or External Secrets).
3. A secrets manager (Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault) with short-lived credentials fetched at startup via workload identity, with no static credentials on disk at all.
4. Avoid environment variables for high-value secrets when you can: they leak into `docker inspect`, crash reporters, and child processes.

If a secret has ever been committed or baked into an image, treat it as compromised and rotate it. Deleting a layer or force-pushing does not undo exposure, because registries and caches retain blobs.

### 10.7 Image and supply chain security

- **Minimize**: smaller image, fewer CVEs. Distroless or Chainguard-style bases; remove build tools via multi-stage.
- **Scan** in CI and continuously in the registry: `trivy image`, `grype`, `docker scout cves`, Snyk. Fail the pipeline on fixable HIGH/CRITICAL findings, and track exceptions explicitly with expiry dates.
- **Rebuild regularly** to pick up base-image patches, since an image that was clean at build time accumulates CVEs as new ones are disclosed.
- **Pin and verify**: digests in `FROM`, checksums on downloaded artifacts.
- **Sign and verify**: Cosign/Sigstore, Notary v2; enforce at admission (Kubernetes Kyverno / Gatekeeper / Connaisseur policies; Docker Content Trust is legacy-ish).
- **SBOM and provenance**: generate with BuildKit attestations or syft; store alongside the image.
- **Trusted sources**: prefer Docker Official Images, Verified Publishers, or images you build. Treat random Docker Hub images as untrusted code running with your privileges.
- **Private mirrors/proxies** (Artifactory, Harbor, ECR pull-through cache) protect against registry outages, Docker Hub pull rate limits (check current limits for anonymous and authenticated accounts), and upstream tampering/removal.

```bash
$ trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 registry.example.com/team/api:1.4.2
$ syft registry.example.com/team/api:1.4.2 -o spdx-json > sbom.spdx.json
$ cosign sign --key cosign.key registry.example.com/team/api@sha256:<digest>
$ cosign verify --key cosign.pub registry.example.com/team/api@sha256:<digest>
```

### 10.8 Host and daemon hardening

- Keep the kernel and `runc`/`containerd` patched. Runtime escapes (for example CVE-2019-5736 `runc` overwrite, CVE-2024-21626 "Leaky Vessels") are fixed at the host level, not in your image.
- Never expose the daemon over unauthenticated TCP.
- Restrict `docker` group membership. Treat it as root.
- Do not mount `/var/run/docker.sock`, `/proc`, `/sys`, `/`, or `/etc` into application containers.
- Use `--pids-limit`, memory limits, and `ulimit`s to contain fork bombs and memory hogs.
- Enable audit logging (`auditd` rules on `/var/lib/docker`, `/etc/docker`, the socket).
- Use CIS Docker Benchmark checks: `docker-bench-security`.
- Separate trust zones onto separate hosts rather than relying on container isolation alone.

### 10.9 Runtime detection

Falco, Tetragon, Sysdig, or Aqua observe syscalls with eBPF and alert on suspicious behaviour: shells spawned in containers, writes to `/etc`, unexpected outbound connections, reads of credentials files.

### 10.10 Hardened baseline (copy-paste)

```yaml
services:
  app:
    image: registry.example.com/team/app@sha256:<digest>
    user: "10001:10001"
    read_only: true
    tmpfs: ["/tmp:size=64m,noexec,nosuid,nodev"]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    pids_limit: 200
    mem_limit: 512m
    ports: ["127.0.0.1:8080:8080"]
    networks: [internal]
networks:
  internal: { internal: true }
```

---

## 11. Resource Management and Performance

### 11.1 Memory

```bash
$ docker run --memory 512m --memory-swap 512m --memory-reservation 256m app
```

- `--memory` (hard limit): exceeding it triggers the kernel OOM killer *inside the cgroup*, killing the process with exit 137 and `OOMKilled=true`.
- `--memory-swap`: total memory plus swap. Setting it equal to `--memory` disables swap for the container. If unset, the default allows swap equal to the memory limit (when the host has swap).
- `--memory-reservation`: soft limit used under host memory pressure.
- `--oom-kill-disable`: dangerous without a memory limit, since it can hang the host.

Runtime awareness is critical. Runtimes that read host memory instead of the cgroup limit will over-allocate:

- **JVM**: modern JVMs (10+, 8u191+) are container-aware. Use `-XX:MaxRAMPercentage=75` rather than a fixed `-Xmx`, leaving room for metaspace, thread stacks, direct buffers, and the OS.
- **Node.js**: set `--max-old-space-size` to roughly 75% of the limit (newer versions partially respect cgroup limits).
- **Go**: set `GOMEMLIMIT` to about 90% of the limit, and consider `automaxprocs` for GOMAXPROCS.
- **Python**: no heap cap; watch worker counts (gunicorn `--workers`) times per-worker memory.
- **.NET**: honors container limits by default, using 75% of the limit.

### 11.2 CPU

- `--cpus 1.5`: hard cap via CFS quota (150 ms per 100 ms period).
- `--cpu-shares 512`: relative weight (default 1024), only matters under contention.
- `--cpuset-cpus 0,1`: pin to specific cores (NUMA/latency-sensitive workloads).

**CFS throttling** is a frequent hidden latency source. A multi-threaded app with `--cpus 1` can burn its 100 ms quota in 25 ms on 4 threads, then be frozen for 75 ms. Symptoms: p99 latency spikes with low average CPU. Check `cpu.stat`:

```bash
$ cat /sys/fs/cgroup/cpu.stat    # inside the container (cgroup v2)
nr_periods 12000
nr_throttled 3400
throttled_usec 91000000
```

A high `nr_throttled / nr_periods` ratio means the limit is too tight. Options: raise the limit, drop the limit but keep a request/share (Kubernetes folks often remove CPU limits for latency-sensitive services), or reduce thread counts and match runtime parallelism (`GOMAXPROCS`, JVM `-XX:ActiveProcessorCount`) to the quota.

### 11.3 Other limits

- `--pids-limit 200`: bounds process/thread count (fork bomb protection; set higher for thread-heavy JVMs).
- `--ulimit nofile=65536:65536`: file descriptors. High-connection servers often need this. `--ulimit memlock=-1` for some databases and ML.
- `--device-read-bps /dev/sda:50mb`, `--blkio-weight`: block I/O throttling (cgroup v2 `io.max`).
- `--sysctl net.core.somaxconn=4096`: namespaced sysctls only.
- `--shm-size`: `/dev/shm` capacity.

### 11.4 Observing usage

```bash
$ docker stats
$ docker stats --no-stream --format '{{.Name}} cpu={{.CPUPerc}} mem={{.MemUsage}} pids={{.PIDs}}'
$ cat /sys/fs/cgroup/memory.current /sys/fs/cgroup/memory.max /sys/fs/cgroup/memory.events   # inside
```

`memory.events` shows `oom_kill` counts. For fleet monitoring, use cAdvisor or node-level exporters (Prometheus `container_*` metrics), and alert on OOM kills, throttling ratio, restart counts, and filesystem usage.

Note that `docker stats` memory includes page cache in some versions. Compare working set (`memory.current - inactive_file`) rather than raw usage when judging risk.

### 11.5 Startup and image-pull performance

- Smaller images pull faster. Layer reuse means pulls only fetch changed layers.
- Order layers so frequently changing content is last; use layered jars/frameworks.
- zstd-compressed layers (`--output type=image,compression=zstd`) decompress faster than gzip.
- Lazy-pulling snapshotters (eStargz, SOCI, Nydus) start containers before the full image is downloaded. Useful for big images in Kubernetes/Fargate.
- Parallel pulls: `max-concurrent-downloads` in daemon.json.
- Pre-pull images on nodes in autoscaling groups (baked AMIs, image caching daemons) to reduce scale-out latency.

### 11.6 Disk usage control

- Rotate logs (Section 12.1).
- Prune build cache on CI and dev machines on a schedule.
- Beware of writable-layer growth: `docker ps -s` shows per-container writable size.
- Overlay2 inode exhaustion can happen with millions of small files; monitor `df -i` on `/var/lib/docker`.
- Place `/var/lib/docker` on its own filesystem so a runaway image or log cannot take down the root filesystem.

---

## 12. Logging, Monitoring, and Debugging

### 12.1 Logging model

Docker captures the container's **stdout and stderr** and hands them to a logging driver. The twelve-factor rule applies: write logs to stdout/stderr as an event stream, and let the platform route them. Do not write log files inside the container (they fill the writable layer and need rotation).

Drivers:

- `json-file` (default): local JSON files in `/var/lib/docker/containers/<id>/<id>-json.log`. Supports `docker logs`. **Unbounded by default.**
- `local`: a more efficient, size-limited-by-default format (recommended over `json-file` for new setups).
- `journald`, `syslog`, `gelf`, `fluentd`, `awslogs`, `gcplogs`, `splunk`, `logentries`: forward to external systems.
- `none`: discard.

Limitations to know:

- With non-local drivers (e.g. `fluentd`), older Docker versions disabled `docker logs`; newer versions use dual logging so reading still works.
- Remote drivers that block can stall the application's stdout writes when the sink is down. Prefer `mode=non-blocking` with a buffer (`max-buffer-size`) if losing some logs is better than hanging the app.
- Multi-line logs (stack traces) are split into separate entries by default. Emit structured JSON logs (one line per event) and parse at the collector.
- Logs vanish with the container under `--rm` unless forwarded elsewhere.

Rotation configuration (per container or in daemon.json):

```bash
$ docker run -d --log-driver local --log-opt max-size=10m --log-opt max-file=5 api:1.4.2
```

Application logging checklist:

- JSON lines, with timestamp (UTC, RFC 3339), level, message, trace/request ID, and service name.
- Flush or unbuffer output (`PYTHONUNBUFFERED=1`, `fflush`, Node's default is fine; Java loggers to console appenders).
- Never log secrets or full request bodies with personal data.

### 12.2 Metrics and events

- `docker stats` for ad hoc, cAdvisor plus Prometheus plus Grafana for fleets, the Docker daemon metrics endpoint (`"metrics-addr": "127.0.0.1:9323"`) for engine-level metrics.
- `docker events --filter type=container --filter event=die` streams lifecycle events. Useful for alerting on unexpected `die` plus `oom` events.

```bash
$ docker events --since 1h --filter event=oom --format '{{.Time}} {{.Actor.Attributes.name}} OOM'
```

- Expose application metrics (Prometheus `/metrics`, OpenTelemetry) and propagate trace context. Containers are cattle, so identity must come from labels (service name, version, git SHA) rather than hostnames.

### 12.3 Debugging playbook: container won't start or keeps dying

Work through in this order:

1. `docker ps -a` : state and exit code. 
2. `docker logs --tail 200 <c>` : the app's last words.
3. `docker inspect <c> --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}'`.
4. Exit 126/127: wrong entrypoint, missing binary, Windows line endings in a script (`^M` makes `#!/bin/sh^M` fail with "no such file or directory"), a script without the executable bit, or an architecture mismatch (`exec format error`).
5. Exit 137: OOM or killed after stop timeout. Compare memory limits, check `dmesg | grep -i oom`.
6. Immediate exit with code 0: the main process daemonized or finished (for example `nginx` without `daemon off;`, or a shell with no TTY).
7. Override the entrypoint to explore: `docker run --rm -it --entrypoint sh image`, then run the real command by hand.
8. Check `docker events` and the daemon log (`journalctl -u docker -n 200` on systemd hosts).
9. Reproduce the environment: `docker inspect` gives the env, mounts, user, and network; recreate with the same flags.

"Exec format error" almost always means an architecture mismatch (arm64 image on amd64 host or vice versa) or a script without a shebang.

"standard_init_linux.go: exec user process caused: no such file or directory" typically means a missing dynamic loader (glibc binary on Alpine/musl or `scratch`) or CRLF in the shebang line.

### 12.4 Debugging minimal/distroless containers

No shell, no `curl`? Options:

- **Ephemeral debug container sharing namespaces** (works with plain Docker, too):

```bash
$ docker run --rm -it \
    --pid container:api --network container:api \
    --cap-add SYS_PTRACE \
    nicolaka/netshoot
# inside you can see the app's processes (ps), sockets (ss), and its root fs via /proc/1/root
$ ls /proc/1/root/app
```

- `docker debug <container>` (Docker Desktop / Docker subscription feature) provides a toolbox shell attached to any container.
- `kubectl debug -it pod/api --image=busybox --target=api` is the Kubernetes equivalent.
- `docker cp` files out and inspect them locally.
- `docker export <c> | tar -tv | less` to browse the filesystem of a stopped container.
- Use `nsenter` from the host: `sudo nsenter -t <pid> -m -u -i -n -p -- /bin/sh` (needs the host to have a shell binary; `-m` mount namespace will use the container's FS, so a shell may be missing there; omit `-m` to keep host binaries).
- For distroless, use the `:debug` image variants (include BusyBox) during troubleshooting only.

### 12.5 Debugging builds

```bash
$ docker build --progress=plain --no-cache .     # full output of every step
$ docker buildx build --target build -t dbg .    # stop at a stage
$ docker run --rm -it dbg sh                     # inspect the stage's filesystem
$ BUILDKIT_PROGRESS=plain docker build .
$ docker buildx build --check .                  # Dockerfile linting built into BuildKit
$ docker buildx debug build .                    # interactive debugging (experimental)
```

Typical build failures:

- **Cache surprises**: a layer was reused although inputs changed. Common with `RUN apt-get update` cached for months, or `RUN git clone` and `RUN curl` (command text unchanged, remote content changed). Fix with `--no-cache` or cache-bust args, and pin versions.
- **Context too big**: "Sending build context to Docker daemon 2.3GB". Improve `.dockerignore`.
- **`COPY failed: file not found`**: path is relative to the context root, not the Dockerfile; the file may be excluded by `.dockerignore`; the `..` parent path is not allowed.
- **Network access in builds**: build containers use the default bridge. Corporate proxies need `--build-arg HTTP_PROXY=...` (these predefined args do not persist in the final image's environment but appear in history, so use no credentials in URLs).
- **Flaky package mirrors**: add retries, pin mirrors, and use cache mounts or an internal proxy.

### 12.6 Performance profiling in containers

- `docker stats` for a coarse view, `top`/`htop` via `docker exec` or a debug sidecar.
- `perf`, `strace`, and `bpftrace` run from the host against container PIDs. The container PID is visible as a normal PID on the host.
- Language profilers: `py-spy dump --pid`, `async-profiler` for JVM, `pprof` for Go. Most need `SYS_PTRACE` or an appropriate `ptrace_scope` sysctl.
- Core dumps: set `ulimit -c` and a host-level `core_pattern`, since the pattern is host-global rather than per container.

---

## 13. Registries, Tagging, and Supply Chain

### 13.1 Image naming

`[registry-host[:port]/][namespace/]repository[:tag][@sha256:digest]`

- `nginx` expands to `docker.io/library/nginx:latest`.
- `myorg/app:1.2` is `docker.io/myorg/app:1.2`.
- `ghcr.io/org/app:1.2`, `123456789012.dkr.ecr.us-east-1.amazonaws.com/app:1.2`, `us-docker.pkg.dev/proj/repo/app:1.2`, `myregistry.azurecr.io/app:1.2`.
- If both tag and digest are given, **the tag is ignored** and the digest is used.

### 13.2 Tagging strategy

Tags are mutable pointers; choose deliberately:

- **Immutable per-build tags** for deployment: the git SHA (`app:3f9c2ab`) or SemVer plus build metadata (`app:1.4.2`). Deploy by digest for strict reproducibility (`app@sha256:...`), which is what Kubernetes controllers and GitOps tools like to pin.
- **Moving tags** for convenience: `1`, `1.4`, `latest`, `main`, `stable`. Never deploy production from `latest`; it is a convention only, not a guarantee of "newest", and rollbacks become ambiguous.
- Promote by **retagging the same digest** across environments (dev, staging, prod) rather than rebuilding. What you tested is exactly what you ship.
- Enable **tag immutability** in the registry (ECR, Artifactory, Harbor support it) to stop silent overwrites.
- Record provenance with OCI labels:

```dockerfile
ARG GIT_SHA
ARG BUILD_DATE
LABEL org.opencontainers.image.source="https://github.com/example/app" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.version="1.4.2" \
      org.opencontainers.image.licenses="Apache-2.0"
```

Promotion without rebuild:

```bash
$ docker buildx imagetools create \
    --tag registry.example.com/team/app:prod \
    registry.example.com/team/app:3f9c2ab        # preserves the multi-arch index and digest
$ crane tag registry.example.com/team/app:3f9c2ab prod   # alternative with crane
```

### 13.3 Authentication and credentials

```bash
$ docker login registry.example.com             # prompts; stores in ~/.docker/config.json
$ echo "$REGISTRY_TOKEN" | docker login registry.example.com -u ci-bot --password-stdin
```

- Never pass passwords via `-p` (visible in process lists and shell history). Use `--password-stdin`.
- `~/.docker/config.json` stores base64 credentials unless a **credential helper** (`osxkeychain`, `pass`, `ecr-login`, `gcloud`, `acr-env`) is configured: `{"credsStore": "osxkeychain"}`.
- Prefer short-lived credentials via CI OIDC federation (GitHub Actions to AWS/GCP/Azure) over long-lived static tokens.
- Docker Hub enforces pull rate limits and offers access tokens with scopes. Mirror frequently used bases into your own registry.

### 13.4 Signing, SBOMs, and provenance

**Cosign (Sigstore)** keyless signing in CI:

```bash
$ cosign sign --yes registry.example.com/team/app@sha256:<digest>      # OIDC identity of the CI job
$ cosign verify registry.example.com/team/app@sha256:<digest> \
    --certificate-identity-regexp 'https://github.com/example/.*' \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
$ cosign attest --predicate sbom.spdx.json --type spdxjson registry.example.com/team/app@sha256:<digest>
```

Always sign the **digest**, not the tag. Enforce verification at deploy time with an admission controller (Kyverno, Sigstore policy-controller, Ratify) so unsigned images are rejected.

**SLSA provenance**: BuildKit with `--provenance=mode=max` records how the image was built (builder, source repo, commit, build args). Combined with signing, it supports claims about build integrity (SLSA levels).

### 13.5 Registry operations

- **Self-hosted**: the `registry:2` image (CNCF Distribution) is fine for labs; production prefers Harbor (scanning, replication, RBAC, retention), Artifactory, Nexus, or cloud registries.
- **Garbage collection**: deleting tags does not free blobs until GC runs. Configure retention policies (keep last N tags, delete untagged after X days) to control storage cost.
- **Pull-through cache** (`proxy.remoteurl` in registry config, ECR pull-through, Harbor proxy projects): reduces Docker Hub dependence.
- **Replication**: geo-replicate for latency and DR.
- **Inspect without pulling**:

```bash
$ docker buildx imagetools inspect registry.example.com/team/app:1.4.2
$ crane manifest registry.example.com/team/app:1.4.2 | jq
$ crane ls registry.example.com/team/app
$ skopeo inspect docker://registry.example.com/team/app:1.4.2
$ skopeo copy --all docker://src/app:1.4.2 docker://dst/app:1.4.2     # mirror including all platforms
```

### 13.6 Offline and air-gapped transfer

```bash
$ docker save -o app.tar registry.example.com/team/app:1.4.2
$ docker load -i app.tar
$ docker export <container> | gzip > rootfs.tgz    # flat filesystem only; loses image metadata
$ docker import rootfs.tgz imported:1.0
```

`save`/`load` preserve layers, tags, and metadata; `export`/`import` flatten one container's filesystem (no history, no ENV/ENTRYPOINT). Use `save`/`load` unless you intentionally want to flatten.

---

## 14. CI/CD Patterns

### 14.1 Principles

1. **Build once, promote the artifact.** The digest that passed tests is the digest that deploys.
2. **Make builds hermetic and cached.** Registry or GHA cache with `mode=max`, pinned bases, lockfiles.
3. **Shift security left.** Lint (hadolint), scan (Trivy/Grype), generate SBOM, sign.
4. **Run tests in containers that match production**, using Compose for dependencies, with `up --wait`.
5. **Tag deterministically** (git SHA), and add human-friendly moving tags only on release.
6. **Least privilege for CI**: no `--privileged` unless unavoidable; prefer rootless BuildKit, Kaniko, or remote builders over mounting the host Docker socket.

### 14.2 Docker-in-Docker, socket mounting, and alternatives

How CI jobs build images inside containers:

- **Socket mount** (`-v /var/run/docker.sock:/var/run/docker.sock`): fast, uses the host's cache, but the job has root-equivalent control over the host and can see or kill sibling containers. Acceptable only on ephemeral, single-tenant runners.
- **Docker-in-Docker (dind)**: a nested daemon in a privileged container. Isolated daemon state, but needs `--privileged`, has slower storage (overlay on overlay issues) and no shared cache across jobs.
- **Rootless dind / Sysbox runtime**: improves isolation of nested Docker.
- **Daemonless builders**: Kaniko (no longer actively maintained by Google; check current status), BuildKit rootless (`buildkitd` + `buildctl`), Buildah, ko (Go), Jib (Java), and Cloud Native Buildpacks (`pack build`). They build OCI images without a Docker daemon.
- **Remote builders**: `docker buildx create --driver remote tcp://buildkit.internal:1234` or Docker Build Cloud. Offloads CPU and keeps a warm cache.

### 14.3 GitHub Actions example

```yaml
name: build
on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

permissions:
  contents: read
  packages: write
  id-token: write        # for keyless cosign

jobs:
  image:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3

      - uses: docker/login-action@v3
        if: github.event_name != 'pull_request'
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=sha,format=long
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=ref,event=branch

      - uses: hadolint/hadolint-action@v3.1.0
        with: { dockerfile: Dockerfile }

      - id: build
        uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          sbom: true
          provenance: mode=max

      - uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ghcr.io/${{ github.repository }}@${{ steps.build.outputs.digest }}
          severity: HIGH,CRITICAL
          ignore-unfixed: true
          exit-code: "1"

      - uses: sigstore/cosign-installer@v3
        if: github.event_name != 'pull_request'
      - if: github.event_name != 'pull_request'
        run: cosign sign --yes ghcr.io/${{ github.repository }}@${{ steps.build.outputs.digest }}
```

Pin third-party actions to commit SHAs in sensitive pipelines. Tags can be moved by the action's maintainers.

### 14.4 Integration tests with Compose

```bash
#!/usr/bin/env bash
set -euo pipefail
project="it-${GITHUB_RUN_ID:-local}"
cleanup() { docker compose -p "$project" logs --no-color > compose.log || true; docker compose -p "$project" down -v --remove-orphans; }
trap cleanup EXIT

docker compose -p "$project" -f compose.yaml -f compose.test.yaml up -d --build --wait
docker compose -p "$project" run --rm tests
```

Capturing logs in the `trap` is worth the effort: when a test fails in CI you cannot attach to the dead environment.

### 14.5 Deployment strategies with plain Docker

For a single host: `docker compose pull && docker compose up -d` recreates changed containers (brief downtime). For minimal-downtime:

- Run a reverse proxy (Traefik, nginx, Caddy) with Docker label-based routing, start the new version alongside the old one, health-check, then stop the old one (blue/green or rolling by hand).
- Tools: `docker-rollout` plugin (scales to 2, waits for health, removes the old container), Kamal (container deploys over SSH with a proxy), Swarm rolling updates (`docker service update --update-parallelism 1 --update-delay 10s --update-failure-action rollback`).
- Always have a rollback: keep the previous digest handy (`docker inspect --format '{{.Image}}'` or your deployment manifest history).

Graceful shutdown during deploys is mandatory: the app must handle SIGTERM, stop accepting new connections, finish in-flight requests, and exit before `stop_grace_period` (Compose) or `docker stop -t`.

```yaml
services:
  api:
    stop_signal: SIGTERM
    stop_grace_period: 45s
```

---

## 15. Language-Specific Recipes

Each recipe covers the runtime-specific traps that bite in containers.

### 15.1 Node.js

- Run `node` directly (`CMD ["node", "server.js"]`), not `npm start`. npm is a wrapper that does not forward SIGTERM reliably, adds a process layer, and slows startup.
- `NODE_ENV=production` before `npm ci --omit=dev` so devDependencies are skipped.
- Handle shutdown:

```js
const server = app.listen(process.env.PORT || 3000);
const shutdown = (signal) => {
  console.log(JSON.stringify({ level: "info", msg: "shutting down", signal }));
  server.close(() => process.exit(0));
  setTimeout(() => process.exit(1), 25_000).unref();   // hard stop before SIGKILL
};
process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

- Set `--max-old-space-size` below the container memory limit: `CMD ["node", "--max-old-space-size=384", "server.js"]` for a 512 MB limit.
- Native modules (bcrypt, sharp, node-gyp) need build tools in the build stage, and the same libc in the runtime stage. Do not build on Debian and run on Alpine.
- Dev-mode bind mounts with `node_modules`: use an anonymous or named volume for `/app/node_modules` so the host's (possibly macOS) modules do not shadow the Linux ones.

### 15.2 Python

- Env: `PYTHONUNBUFFERED=1` (logs appear immediately), `PYTHONDONTWRITEBYTECODE=1` (no `.pyc` clutter), `PIP_NO_CACHE_DIR=1`.
- Prefer `python:3.x-slim` over Alpine: musl lacks many prebuilt manylinux wheels, causing slow source builds (numpy, pandas, cryptography, grpcio).
- Use a venv or `pip install --prefix=/install` in the builder, then copy to the runtime stage. Modern alternative: `uv` for fast resolution (`COPY --from=ghcr.io/astral-sh/uv:0.4 /uv /bin/uv`, then `uv sync --frozen --no-dev`).
- Servers: gunicorn/uvicorn with workers sized to CPU quota; `--timeout`, `--graceful-timeout`; `--worker-tmp-dir /dev/shm` avoids heartbeat stalls on slow overlay filesystems.
- Python as PID 1 ignores SIGTERM by default unless a handler is set; gunicorn/uvicorn handle it, but a bare `python script.py` does not. Use `--init` or handle signals.

```dockerfile
FROM python:3.12-slim-bookworm
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
COPY --from=ghcr.io/astral-sh/uv:0.4 /uv /usr/local/bin/uv
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv uv sync --frozen --no-dev --no-install-project
COPY . .
RUN --mount=type=cache,target=/root/.cache/uv uv sync --frozen --no-dev
ENV PATH="/app/.venv/bin:$PATH"
USER 10001
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 15.3 Go

- Static binaries (`CGO_ENABLED=0`) run on `scratch` or `distroless/static`. If you use cgo or need DNS via glibc, use `distroless/base` or `debian-slim`.
- Copy CA certificates and timezone data into `scratch` images: `COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/` (distroless already includes them).
- Set `GOMEMLIMIT` (about 90% of the limit) and match `GOMAXPROCS` to the CPU quota (`go.uber.org/automaxprocs`; Go 1.25+ is container-aware).
- Use `-trimpath -ldflags="-s -w"` for smaller, reproducible binaries; embed version info with `-X main.version=$GIT_SHA`.
- Graceful shutdown with `http.Server.Shutdown(ctx)` on `signal.NotifyContext`.

### 15.4 Java / JVM

- Use a JRE (or `jlink`-trimmed custom runtime) in the final stage, not a full JDK.
- JVM flags: `-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -XX:+UseG1GC` (or `UseSerialGC` for small containers, `UseZGC` for big heaps). `ExitOnOutOfMemoryError` makes the container restart cleanly rather than limp.
- CPU quota < 2 cores makes the JVM pick the serial collector and shrink thread pools. Check `-XX:ActiveProcessorCount` if needed.
- Startup time hurts autoscaling: consider Class Data Sharing (AppCDS), CRaC, Spring AOT, or GraalVM native images (distroless-friendly, but long builds and reflection configs).
- Spring Boot offers `bootBuildImage` (Buildpacks) as a Dockerfile-free path with sensible defaults.
- Use `exec` form with `java` as PID 1 (the JVM handles SIGTERM and runs shutdown hooks).

### 15.5 .NET

- Multi-stage with `mcr.microsoft.com/dotnet/sdk` for build/publish and `mcr.microsoft.com/dotnet/aspnet` (or `runtime-deps` for self-contained) for runtime; `-chiseled` Ubuntu images are tiny, non-root, and shell-less.
- Containers listen on port 8080 by default since .NET 8 (non-root friendly). Override with `ASPNETCORE_HTTP_PORTS`.
- `DOTNET_gcServer`, `DOTNET_GCHeapHardLimitPercent` can tune memory.

### 15.6 Rust

- Cache dependencies: `cargo chef` (plan/cook pattern) or cache mounts on `~/.cargo/registry` and `target`.
- musl targets (`x86_64-unknown-linux-musl`) give static binaries for `scratch`; beware allocator performance on musl (consider `mimalloc`/`jemalloc`).

### 15.7 PHP, Ruby, others

- PHP: `php-fpm` plus nginx in separate containers sharing a socket volume, or a single FrankenPHP/Apache image. OPcache settings matter more than anything else for performance.
- Ruby: set `BUNDLE_DEPLOYMENT=1`, `BUNDLE_WITHOUT=development:test`; precompile assets in the build stage; use jemalloc (`LD_PRELOAD`) to tame memory growth.
- Static front ends: build in a Node stage and serve with `nginx:alpine` or `caddy`; copy only `dist/`.

```dockerfile
FROM node:20.17-bookworm-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```

### 15.8 Databases and stateful services in containers

Docker is fine for local dev and CI databases. For production, ask whether a managed service is better. If you do run them in containers:

- Always a named volume (or dedicated disk); never the writable layer.
- Give a generous `stop_grace_period` so the database can flush and checkpoint on SIGTERM (Postgres "fast shutdown" on SIGINT, smart on SIGTERM).
- Set `--shm-size` for PostgreSQL parallel queries, `ulimit nofile`, and tune the host (THP, swappiness) rather than the container.
- Initialization scripts in `/docker-entrypoint-initdb.d/` only run when the data directory is **empty** (first start). Changing them later does nothing, a common confusion.
- Do not use `latest`. Major-version upgrades need explicit data migration (`pg_upgrade`, dump/restore); the container will refuse to start on mismatched data directories.
- Test your restore process. A backup you have never restored is a hope, not a backup.

---

## 16. Production Readiness Checklist

### Image

- Base image pinned (tag plus digest) and from a trusted source; rebuilt regularly.
- Multi-stage build; no compilers, package managers, or dev dependencies in the final image (unless needed).
- Runs as a non-root numeric user; files owned appropriately.
- `.dockerignore` present; no secrets or `.git` in the image (verify with `dive` or `docker run --rm img ls -la /app`).
- No secrets in `ENV`, `ARG`, or layers.
- Labels: source, revision, version, created.
- Vulnerability scan and SBOM in CI; image signed; provenance attached.
- Image size reasonable and justified.

### Runtime

- Exec-form `ENTRYPOINT`/`CMD`; PID 1 handles SIGTERM, or `--init`/tini is used; zombie reaping covered.
- Graceful shutdown tested, with `stop_grace_period` exceeding the app's drain time.
- Healthcheck (or orchestrator probes) with sensible start period; separate liveness and readiness semantics in Kubernetes.
- Memory and CPU limits (or deliberate decision not to set CPU limits); runtime tuned to those limits (JVM/Go/Node).
- `--pids-limit`, `ulimit nofile` appropriate.
- Read-only root FS with explicit writable tmpfs/volumes; capabilities dropped; `no-new-privileges`.
- Restart policy configured; crash loops alerted.
- Config via environment or mounted files; secrets via a secret mechanism; same image across all environments.

### Platform

- Log rotation (or a remote log driver with non-blocking mode); logs structured JSON on stdout.
- Metrics, tracing, and alerting for OOM kills, restarts, CPU throttling, disk usage, and image-pull failures.
- Daemon: `live-restore`, `default-address-pools`, log defaults, no unauthenticated TCP API, patched kernel/runtime.
- `/var/lib/docker` on a dedicated volume with monitoring (bytes and inodes); scheduled prune of build cache and unused images.
- Backups for volumes with tested restores.
- Registry: immutable tags, retention policy, pull-through cache, access control, replication as needed.
- Deployment: rollback path documented and tested; rollout strategy with health gating.

---

## 17. Common Pitfalls and Troubleshooting

A dense list of problems seen repeatedly, with causes and fixes.

**"It works on my machine" (arm64 vs amd64).** Images built on Apple Silicon default to `linux/arm64` and fail on amd64 servers with `exec format error`. Fix: `docker buildx build --platform linux/amd64,linux/arm64`, or at least `--platform linux/amd64` for deployments.

**Disk full from logs.** `json-file` without rotation. Fix: set `max-size`/`max-file` globally; for an emergency, truncate: `truncate -s 0 $(docker inspect --format='{{.LogPath}}' <c>)` (as root).

**Disk full from build cache or images.** `docker system df -v`, `docker builder prune`, `docker image prune -a`. Schedule a cron job; move `data-root` to a larger disk.

**Container exits immediately.** The main process finished or daemonized. Run in the foreground (`nginx -g 'daemon off;'`), and avoid `tail -f /dev/null` hacks in production images.

**Port is published but not reachable.** App binds to `127.0.0.1` inside the container. Bind to `0.0.0.0`. Or the host firewall, security group, or ufw/DOCKER chain behaviour. Or a port collision (`bind: address already in use`).

**Port exposed to the internet unintentionally.** `-p 5432:5432` on a public host. Bind to loopback or a private interface (`-p 127.0.0.1:5432:5432`), and remember ufw does not protect Docker-published ports.

**Containers cannot reach each other by name.** They are on the default bridge (no DNS), on different user-defined networks, or the target is not on the same network. Create a user-defined network and attach both.

**DNS flakiness in Alpine or after VPN connect.** Different resolver behaviour, `search` domains and `ndots`, VPN-overwritten host DNS. Specify `--dns`, verify with `getent hosts`, and test with the same libc as the app.

**Slow builds.** Cache invalidated early (`COPY . .` before dependency install), huge context, no BuildKit cache mounts, or QEMU-emulated cross-builds. Reorder layers, add `.dockerignore`, use cache mounts and `--platform=$BUILDPLATFORM`.

**Image is huge.** Dev tooling in the final stage, apt lists not removed, `chown -R` duplicating layers, build artifacts copied by `COPY . .`. Use multi-stage, `--no-install-recommends`, `--chown` on `COPY`, and inspect with `dive`.

**Permission denied on mounted volumes.** UID mismatch, SELinux labels, or `userns-remap`/rootless mapping. See Section 8.4.

**Data disappeared.** `docker compose down -v`, `docker volume prune`, `--rm` with data in the writable layer, or anonymous volumes orphaned after recreating the container. Name your volumes and back them up.

**Changes in code not reflected.** Stale image (forgot `--build`), cached layer, a bind mount hiding image contents, or the container wasn't recreated. `docker compose up -d --build --force-recreate`.

**Environment variable changes not applied.** `.env` is read at `docker compose up` time. A running container retains its old env until recreated; `docker compose restart` does not re-read it, but `up -d` after config changes does.

**`docker stop` takes 10 seconds.** The app ignores SIGTERM (PID 1 problem or shell-form CMD). Fix signal handling.

**Zombie processes accumulate.** PID 1 does not reap. Use `--init`.

**Time and timezone.** Containers use the host's clock but UTC time zone by default. Set `TZ` and install `tzdata` if needed, but prefer UTC in logs. A drifting clock in Docker Desktop VMs after sleep can break TLS and token validation (restart Docker Desktop).

**Cannot pull images: rate limit or auth errors.** Docker Hub `toomanyrequests`. Authenticate, use a mirror, or cache base images internally. 

**`no space left on device` with free disk.** Inode exhaustion, or an overlay2 problem with `/var/lib/docker` on a small partition, or a volume quota. Check `df -h` and `df -i`.

**Zombie networks and address pool exhaustion.** `all predefined address pools have been fully subnetted`: too many networks (CI leaving projects behind). Clean with `docker network prune`, enlarge pools, and always `down` in CI.

**Healthcheck passes but app is broken (or the reverse).** The healthcheck exercises the wrong thing (a static endpoint with no dependency check) or is too aggressive (restarts on slow startups). Separate liveness (process is alive) from readiness (can serve) and avoid cascading failures from deep dependency checks in liveness.

**OOM kills with seemingly free host memory.** Container cgroup limit reached. Heap plus off-heap plus page cache from file writes can count toward the limit; raise the limit or tune the runtime.

**Containers behave differently in Kubernetes than Docker.** Kubernetes ignores `HEALTHCHECK`, uses `command`/`args` to override `ENTRYPOINT`/`CMD` (names are swapped relative to Docker intuition), applies `securityContext` separately, and enforces memory/CPU through requests and limits.

**`docker build` hangs at "load metadata".** Registry unreachable, proxy not configured, or DNS problems for the BuildKit container. Set proxy build args and daemon proxy config, check `docker buildx inspect`.

---

## 18. Docker vs Kubernetes and the Wider Ecosystem

### 18.1 Where Docker stops and orchestrators begin

Docker Engine (with Compose) manages containers on **one host**. Orchestrators manage **fleets**:

- Scheduling across nodes with resource awareness
- Self-healing: rescheduling on node failure, restarts on failing probes
- Service discovery and load balancing at cluster scale
- Rolling updates, canaries, rollbacks
- Autoscaling (horizontal and vertical)
- Secrets/config distribution, RBAC, network policies
- Storage orchestration (CSI)

Choose by need:

- **Compose on one VM**: small apps, internal tools, dev/test, edge boxes.
- **Docker Swarm**: simple multi-host clustering with Compose-like files; maintenance mode in practice. Fine for small installations, but the ecosystem has moved on.
- **Kubernetes**: the standard when you need ecosystem breadth (operators, ingress, service meshes, GitOps), at significant operational complexity. Prefer a managed offering (EKS, GKE, AKS).
- **Nomad**: simpler scheduler that also runs non-container workloads.
- **Managed container platforms** (AWS ECS/Fargate, Google Cloud Run, Azure Container Apps, Fly.io, Render): you supply an image, they handle the cluster. Often the best trade-off for typical web services.

### 18.2 Mapping Docker concepts to Kubernetes

- `docker run` ↔ a Pod containing one or more containers sharing a network namespace (like `--network container:`).
- `ENTRYPOINT` ↔ `command`; `CMD` ↔ `args`.
- `-e` / `--env-file` ↔ `env` / `envFrom` (ConfigMap, Secret).
- `-v` named volume ↔ PersistentVolumeClaim; bind mount ↔ `hostPath` (avoid) or ConfigMap/Secret volumes.
- `-p` ↔ Service (ClusterIP/NodePort/LoadBalancer) plus Ingress/Gateway.
- `--restart` ↔ Pod `restartPolicy` plus controller semantics (Deployment, StatefulSet, Job).
- `--memory`/`--cpus` ↔ `resources.limits`/`requests`.
- `HEALTHCHECK` ↔ liveness, readiness, and startup probes (three distinct purposes).
- `--user`, `--cap-drop`, `--read-only` ↔ `securityContext` (`runAsUser`, `capabilities.drop`, `readOnlyRootFilesystem`), plus Pod Security Standards.
- Compose `depends_on` ↔ no equivalent: use init containers, readiness probes, and retry logic.

Kubernetes removed the Docker-specific shim (dockershim) in v1.24; clusters use containerd or CRI-O directly. Images built by Docker still run unchanged, since they follow the OCI standard.

### 18.3 Tooling landscape

- **Podman / Buildah / Skopeo**: daemonless, rootless-first alternatives from the Red Hat ecosystem. `alias docker=podman` works for most commands. Podman supports pods and generates Kubernetes YAML.
- **nerdctl** (containerd CLI), **crictl** (CRI debugging on Kubernetes nodes).
- **Colima, Rancher Desktop, OrbStack, Podman Desktop**: alternatives to Docker Desktop on macOS/Windows (licensing: Docker Desktop requires a paid subscription for larger companies).
- **Dev Containers** (`devcontainer.json`): reproducible dev environments using containers in VS Code/Codespaces.
- **Testcontainers**: spin up real dependencies (databases, brokers) for tests from within JUnit, pytest, Go tests, and so on. Excellent alternative to Compose for integration tests, since lifecycle is managed in test code.
- **Image analysis**: dive, Trivy, Grype, Docker Scout, Syft.
- **Linting**: hadolint, `docker buildx build --check`, Dockle (CIS checks), Conftest/OPA for policy.
- **Cloud Native Buildpacks** (`pack`): build OCI images from source without a Dockerfile, with standardized, patchable base layers and rebase capability.
- **Ko, Jib, Bazel rules_oci**: language-specific, reproducible image builders without Docker daemons.

---

## 19. Cheat Sheet

### 19.1 Everyday commands

```bash
# Images
docker pull IMG[:tag]                  docker images / docker image ls
docker build -t NAME:TAG .             docker buildx build --platform linux/amd64,linux/arm64 --push -t NAME:TAG .
docker tag SRC DST                     docker push NAME:TAG
docker rmi IMG                         docker image prune -a
docker history IMG                     docker inspect IMG
docker save -o f.tar IMG               docker load -i f.tar

# Containers
docker run -d --name N -p 127.0.0.1:H:C -e K=V -v vol:/path IMG
docker ps [-a]                         docker logs -f --tail 100 N
docker exec -it N sh                   docker stop N / docker kill N
docker rm [-f] N                       docker cp N:/p ./ 
docker stats [--no-stream]             docker top N
docker inspect N --format '{{...}}'    docker diff N

# Networks and volumes
docker network create/ls/inspect/rm    docker network connect NET N
docker volume create/ls/inspect/rm     docker volume prune
docker system df                       docker system prune [-a] [--volumes]

# Compose
docker compose up -d --build --wait    docker compose down [-v]
docker compose ps / logs -f / exec / run --rm
docker compose config                  docker compose watch
```

### 19.2 Flag quick reference for `docker run`

- Run mode: `-d`, `-it`, `--rm`, `--init`, `--name`
- User/process: `--user`, `--workdir`, `--entrypoint`, `-e`, `--env-file`
- Filesystem: `-v`, `--mount`, `--tmpfs`, `--read-only`, `--shm-size`
- Network: `-p`, `--network`, `--network-alias`, `--dns`, `--add-host`, `--hostname`
- Limits: `--memory`, `--memory-swap`, `--cpus`, `--pids-limit`, `--ulimit`
- Security: `--cap-drop`, `--cap-add`, `--security-opt`, `--privileged` (avoid), `--runtime`
- Lifecycle: `--restart`, `--stop-signal`, `--stop-timeout`, `--health-*`
- Logging: `--log-driver`, `--log-opt`

### 19.3 Dockerfile skeleton to start from

```dockerfile
# syntax=docker/dockerfile:1.7
ARG NODE=node:20.17-bookworm-slim

FROM ${NODE} AS build
WORKDIR /src
# 1) dependency manifests first (cache-friendly)
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
# 2) then source
COPY . .
RUN npm run build

FROM ${NODE} AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /src/dist ./dist
USER node
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s \
  CMD ["node", "-e", "fetch('http://127.0.0.1:8080/healthz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
CMD ["node", "dist/server.js"]
```

### 19.4 Ten rules to remember

1. A container is a process with namespaces, cgroups, and a layered filesystem, sharing the host kernel.
2. Images are immutable and content-addressed; tags are mutable. Deploy by digest or immutable tag.
3. Order Dockerfile layers by change frequency; use multi-stage builds and BuildKit cache mounts.
4. Deleting files in a later layer does not shrink the image. Never put secrets in any layer.
5. Use exec form so your app is PID 1 and gets SIGTERM; add `--init` if it cannot reap or handle signals.
6. State lives in volumes, config in env/files, logs on stdout. Containers are disposable.
7. Run as non-root, drop capabilities, read-only filesystem, `no-new-privileges`; never mount the Docker socket casually.
8. Publish ports deliberately (bind to loopback); remember Docker bypasses host firewalls like ufw.
9. Set memory limits and make the runtime aware of them; watch for OOM kills (137) and CPU throttling.
10. Build once, scan, sign, and promote the same digest through environments; always have a rollback.

### 19.5 Further reading

- Docker documentation: docs.docker.com (Dockerfile reference, Compose specification, BuildKit).
- OCI specifications: github.com/opencontainers (image-spec, runtime-spec, distribution-spec).
- Linux man pages: `namespaces(7)`, `cgroups(7)`, `capabilities(7)`, `seccomp(2)`, `overlayfs` kernel docs.
- CIS Docker Benchmark and NIST SP 800-190 (Application Container Security Guide).
- "Docker Deep Dive" by Nigel Poulton, "Container Security" by Liz Rice.
- Tooling docs: BuildKit, containerd, Trivy, Cosign/Sigstore, Podman.
