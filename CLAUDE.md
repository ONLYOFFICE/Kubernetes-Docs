## Project Overview

Kubernetes-Docs — Helm chart (`docs`) deploying ONLYOFFICE Docs (Document Server) to Kubernetes or OpenShift. Runs docservice, converter, proxy, adminpanel and example as separate deployments; container images come from the sibling `Docker-Docs` repo (onlyoffice/docs-docservice-de, docs-converter-de, docs-proxy-de, docs-adminpanel-de, docs-example, docs-utils).

## Tech Stack

Helm 3, Kubernetes (>=1.19), OpenShift, Go templates, GitHub Actions, external PostgreSQL (CloudNativePG) + RabbitMQ (RabbitMQ Cluster Operator) + Valkey (Valkey Operator), see `docs/DEPENDENCIES.md`, NFS/RWX storage

## Project Structure

```
Chart.yaml          — chart metadata (name: docs; appVersion = Docs release)
values.yaml         — all chart parameters (large, ~2.5k lines; single source of defaults)
templates/          — manifests: configmaps/, deployments/, jobs/, ingresses/, gateway/, hpa/, pvc/, RBAC/, _helpers.tpl, NOTES.txt
sources/            — auxiliary manifests: extraScrapeConfigs.yaml, custom-resources examples, scc/ (OpenShift), scripts/, metrics/, litmus/
docs/               — CUSTOM_RESOURCES.md, DEPENDENCIES.md, HPA_CUSTOM_METRICS.md, INGRESS.md, OPENSHIFT.md, SESSION_PERSISTENCE.md
.github/workflows/  — lint.yaml (shared ONLYOFFICE/ga-common helm-lint + deprecated-resources), helm-test.yaml (minikube + chart-testing), 4testing_repo.yaml / stable_repo.yaml (chart publishing), chart-e2e.yaml (e2e on kind and MicroShift, manual trigger)
.github/ci/         — chart-e2e scripts and manifests: scripts/, deps/ (dependency CRs), smoke/, chaos/, values-ci.yaml; details in .github/ci/README.md
.gitea/             — starts chart-e2e on the GitHub mirror for release/v* and hotfix/v* PRs into master and reports the result
CHANGELOG.md
```

## Build & Run

```bash
# Lint / render locally
helm lint .
helm template documentserver .

# Install from the published repo
helm repo add onlyoffice https://download.onlyoffice.com/charts/stable
helm install documentserver onlyoffice/docs

# Upgrade (skip hooks when only changing parameters, not the version)
helm upgrade documentserver -f ./values.yaml onlyoffice/docs --no-hooks

# Uninstall (delete hooks stop the server and clean PVC/DB; allow time)
helm delete documentserver --timeout 25m
```

## Key Patterns

- All state is external: PostgreSQL (CloudNativePG), RabbitMQ (RabbitMQ Cluster Operator), Valkey (Valkey Operator) installed separately, see `docs/DEPENDENCIES.md`; shared RWX PVC for cache/files
- `values.yaml` top-level blocks per component: `docservice`, `converter`, `proxy`, `adminpanel`, `example`, plus `connections`, `persistence`, `jwt`, `license`, `ingress`, `gateway`, `openshift`
- Helm hooks drive lifecycle: `install`/`upgrade`/`delete` jobs run `onlyoffice/docs-utils` (DB init, shutdown, cleanup) — `--no-hooks` skips them
- JWT enabled by default (`jwt.*`); license via `license.existingSecret`
- Exposure options: ingress, LoadBalancer service, or Gateway API (`gateway.enabled`)
- OpenShift support via SCC manifests in `sources/scc/` and `openshift.*` values
- Comment lines above each key in `values.yaml` are the parameter docs — keep README table and values comments in sync

## E2E Tests

- `Chart e2e` jobs: k8s `install` / `upgrade` / `chaos` on kind; OpenShift on MicroShift under `docs-components` / `anyuid` / `nonroot-v2` SCC. Each runs `helm test` and `smoke/smoke.py`
- CI does not build images: `scripts/resolve-images.sh` picks existing Docker Hub builds of `appVersion` from `Chart.yaml`
- Dependency versions in `scripts/install-deps.sh` and CRs in `deps/*.yaml` are manual copies from `docs/DEPENDENCIES.md` and README — update them together
- `openshift.io/required-scc` works only on pods: set it via `*.podAnnotations` (`tests.annotations` for the test pod), not `commonAnnotations`

## Review Focus

**Templates**: helper usage in `_helpers.tpl`, label/selector consistency, hook annotations and weights
**Values**: every new key documented in README parameter table; defaults safe; no precise image tags hardcoded in templates
**Hooks**: job idempotency, `--no-hooks` upgrade path still works, timeouts
**Security**: JWT defaults, secrets via existingSecret patterns, pod/container securityContext toggles
**Compatibility**: Kubernetes >=1.19 and OpenShift (SCC, restricted SCC-compatible defaults)

## Git Workflow

- **Main branch**: `master`
- **Integration branch**: `develop`
- **Branch naming**: `feature/*`, `release/v*` (e.g. `release/v6.2.0`)
- Update `CHANGELOG.md` and bump `version` in `Chart.yaml` for release changes
