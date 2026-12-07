# docker_app

A documentation repository of three long-form engineering guides for senior software engineers (Docker, Kubernetes, minikube) plus a companion file of 300 small Kubernetes examples. There is no application code, build, or test suite. The content is Markdown.

## Guides

- [`DOCKER_GUIDE.md`](DOCKER_GUIDE.md): about 15.6k words, roughly 2 hours of reading.
  - Container internals (namespaces, cgroups, OCI, containerd/runc), images and layers, Dockerfile and BuildKit, networking, storage, Compose.
  - Security, resource limits, logging and debugging, registries and supply chain, CI/CD.
  - Language recipes, a production checklist, pitfalls, and a cheat sheet.
- [`KUBERNETES_GUIDE.md`](KUBERNETES_GUIDE.md): about 16k words, roughly 2 hours of reading.
  - Reconciliation model, cluster architecture, API and kubectl, pods and probes, workload controllers.
  - Scheduling, autoscaling, networking (Services, Gateway API, NetworkPolicy), config and secrets, storage.
  - Security (RBAC, Pod Security, admission), observability and debugging, Helm/Kustomize/GitOps, operators, cluster operations, multi-tenancy and cost.
  - A production checklist, pitfalls, and a cheat sheet.
- [`minikube.md`](minikube.md): about 13k words, roughly 2 hours of reading.
  - Architecture (drivers, kicbase/ISO, kubeadm), install on macOS/Linux/Windows, drivers and runtimes, start flags, config and profiles.
  - Addons, getting images into the cluster, networking (`service`, `tunnel`, ingress), mounts, multi-node.
  - Corporate proxies and custom CAs, dev workflows (Skaffold, Tilt), CI, tuning, upgrades, troubleshooting, comparison with kind/k3d, and a cheat sheet.
- [`KUBERNETES_EXAMPLES.md`](KUBERNETES_EXAMPLES.md): 300 numbered, small hands-on Kubernetes examples (about 15.7k words including snippets), grouped into 15 categories from kubectl basics to RBAC, Helm, and CRDs. Each has a goal, a snippet, and one thing to observe.

## Suggested reading order

1. Read the Docker guide sections 1–4 (container model, images, Dockerfile).
2. Read the Kubernetes guide sections 1–5 (reconciliation, architecture, pods, controllers).
3. Read the rest of each guide by topic, using the table of contents at the top of each file.
4. Read `minikube.md` when you want a local cluster to practice on. It links back to the Kubernetes guide for concepts.
5. Work through `KUBERNETES_EXAMPLES.md` on a throwaway cluster alongside the Kubernetes guide.
6. Use section 19 (cheat sheet) of each guide as a quick reference.

## Conventions

- Examples target Docker Engine 24+ with Compose v2, Kubernetes 1.30+, and a recent minikube (flags and driver status are unverified; check `minikube start --help`).
- Image tags, registries, hostnames, and secrets in examples are placeholders. Pin versions you have vetted, and never commit real credentials.
- Examples have not been executed in a live environment. Version-specific details (feature gates, release status, project maintenance status) can go stale, so check them against current upstream documentation before relying on them.

## Contributing

- Keep each guide's table of contents in sync with its `##` headings.
- Use bullet lists instead of Markdown tables, and keep code fences balanced.
- Pin image tags in examples, run containers as non-root, and use placeholder secrets.
- Verify any command or manifest you add before documenting it.
