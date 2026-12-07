# AGENTS.md

## Project Overview
- `docker_app` is a documentation-only repository. It holds three long-form Markdown guides for senior software engineers, plus one file of small Kubernetes examples.
- No application code, Dockerfile, manifests, package manager, build, or tests exist. Do not assume a language or framework.
- Not a git repo. Run `git init` only if the user asks. Never commit without permission.

## Structure
- `README.md`: project overview, reading order, conventions.
- `DOCKER_GUIDE.md`: Docker deep-dive, 19 sections, about 15.6k words (about 2 hours).
- `KUBERNETES_GUIDE.md`: Kubernetes deep-dive, 19 sections, about 16k words (about 2 hours).
- `minikube.md`: minikube deep-dive, 19 sections, about 13k words (about 2 hours). Lowercase name was requested by the user; it does not follow the `*_GUIDE.md` pattern.
- `KUBERNETES_EXAMPLES.md`: 300 numbered small Kubernetes examples in 15 categories, with a generated table of contents. Added at the user's request.
- `.vscode/settings.json`: editor settings only. `.wibey/`: tool directory, currently empty.

## Commands
- No build, run, or test commands. Validate edits with these checks (replace the filename as needed):
  - Word count: `wc -w DOCKER_GUIDE.md KUBERNETES_GUIDE.md minikube.md`
  - Example count and numbering (must print 300): `grep -c '^### [0-9]*\. ' KUBERNETES_EXAMPLES.md`
  - Balanced code fences (count must be even): `grep -c '^```' DOCKER_GUIDE.md`
  - No Markdown tables (count must be 0): `grep -c '^|' DOCKER_GUIDE.md`
  - List section headings: `grep -n '^## ' KUBERNETES_GUIDE.md`

## Editing Conventions
- Each guide has a numbered table of contents at the top with anchor links. When you add, rename, or renumber a `##` section, update the table of contents and any cross-references like "Section 8.4".
- Preserve the target reading length (about 2 hours each, roughly 13-16k words). Do not pad. Add depth only where it changes how an engineer would act.
- No Markdown tables. Use bullet lists.
- Examples target Docker Engine 24+ with Compose v2 (no `version:` key), and Kubernetes 1.30+. `minikube.md` targets a recent minikube; its flags, driver status, and versions are unverified.
- In examples: pin image tags, run as non-root, drop capabilities, use placeholder secrets only, and use `registry.example.com` / `example.com` hostnames.
- `KUBERNETES_EXAMPLES.md` examples are numbered `### N. Title` with no gaps, and its table of contents lists category ranges. Inserting or removing an example means renumbering and updating the ranges and any "example N" references. These examples are intentionally minimal and use runnable public images (`busybox:1.36`, `nginxinc/nginx-unprivileged:1.27-alpine`), so they omit requests, probes, and `securityContext` unless that is the point of the example; the file's intro says so.
- Docker examples use exec-form `CMD`/`ENTRYPOINT`, `.dockerignore`, and multi-stage builds. Kubernetes examples in the guides set resource requests, probes, and `securityContext`.
- Content is written from knowledge, not executed. State version-specific or time-sensitive claims (feature maturity, project retirement) cautiously, and tell the user when a claim is unverified.
- Append large content in chunks with `cat >> file <<'__DOC_END__'` (quoted, unique delimiter, since Dockerfile examples use `RUN <<EOF`). Re-run the checks above afterwards.

## Guidelines for AI Assistants
- Ask the user before adding a new guide or changing scope. Keep the root minimal, and list any new file in `README.md` and in Structure above.
- Never hardcode secrets or credentials, even in examples.
- Do not start long-running processes (for example `docker compose up`, `kind create cluster`, `minikube start`). Ask the user to run and test.
- Keep this file and `README.md` accurate. If the repo gains code or tooling, replace the sections above with verified facts.
