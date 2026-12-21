# Continuous integration and the release

The three workflows, what each job runs, how a release is cut and published, and Renovate. Every
check is entered through a Make target ([build-test-lint.md](build-test-lint.md)), so a local run
and a CI run are the same invocation. Read against the tree on 2026-10-05.

**Every job runs on `runs-on: self-hosted`**, in all three workflows. This repository is public,
so a fork pull request executes fork-authored code on that infrastructure. Repository secrets are
*not* passed to a fork run — GitHub provides only a read-only `GITHUB_TOKEN` — so the exposure is
code execution on the runner, not disclosure of `DOCKERHUB_PAT` or `APP_PRIVATE_KEY`. It is gated
outside the repository, under Settings > Actions > General, and there is deliberately no fork
guard in any workflow ([ADR 0005](../adr/0005-fork-pull-requests-execute-on-the-self-hosted-runners.md);
the comment above `on:` in [`release.yml`](../../.github/workflows/release.yml) says the same).
The self-hosted runner image ships no `make`, so every job that enters the Makefile first runs
`sudo apt-get install -y build-essential`. It ships no `libatomic1` either, which the Node.js 26
binary links against: `setup-node` with `lts/*` fails with exit code 127 without it, so both jobs
that set up Node.js install `libatomic1` first. Observed from 2026-11-02, when `lts/*` first
resolved to 26.13.0, on every pull request until the install was added; reproduced on
`ghcr.io/actions/actions-runner:latest` (Ubuntu 24.04.5), where `node --version` fails with
`libatomic.so.1: cannot open shared object file` and passes once `libatomic1` is installed.

## Test and Release

[`.github/workflows/release.yml`](../../.github/workflows/release.yml), on every pull request to
`main`, every push to `main`, and `workflow_dispatch`. Concurrency-grouped per workflow and ref with
`cancel-in-progress: true`; top-level `permissions: contents: read`, raised only in the two jobs
that need more. `env`: `GO_VERSION` (the Go version, [ADR 0003](../adr/0003-the-go-version-is-one-fact-in-four-files.md)), `KUBERNETES_VERSION: '1.33.4'`.

| Job (status context) | Runs | Notes |
|---|---|---|
| `e2e-tests` (E2E Tests (single-node), E2E Tests (multi-node)) | `make test-e2e` on a Kind cluster per leg | [The E2E jobs](#the-e2e-jobs). 60-minute timeout. Logs in to Docker Hub. |
| `e2e-gate` (E2E Tests) | `[ "${result}" = "success" ]` over `needs.e2e-tests.result` | `if: always()`, so a failed or cancelled matrix fails the stable status context instead of skipping it. |
| `linter` (Code Linting) | `make lint` | |
| `gosec` (GoSec Security Scan) | `make gosec` | 15-minute job timeout, 10-minute step timeout. |
| `malware-scan` (Malware Scan (Source Code)) | ClamAV over the tree, `.git`, `node_modules` and `vendor` excluded | Fails unless the report says `Infected files: 0`; uploads the report for 30 days. |
| `unit-tests` (Unit Tests) | `make test-unit-coverage` | Uploads `coverage/unit.out` for 7 days. |
| `mosquitto-image-tools` (Mosquitto Image Tools) | `make test-image-tools` | Logs in to Docker Hub first, because it pulls the pinned broker image on every run and anonymous pulls are rate-limited. 15-minute timeout. |
| `govulncheck` (Vulnerability Check) | `make vuln` | |
| `cyclomatic-complexity` (Cyclomatic Complexity) | `make cyclo` | Then a summary step that runs `gocyclo -top 20 .` from `PATH` — not `bin/gocyclo`, not `make cyclo-report` — under `\|\| true`. Whether the runner has a `gocyclo` on `PATH` is not visible from the tree; if not, that section of the summary is empty and nothing fails. |
| `generated-manifests` (Generated Manifests Up To Date) | `make generate-all`, a dirty-tree check, then `make verify-rbac-parity` | Installs Helm `v4.3.0`. The dirty check fails on `git diff` or on any untracked file. |
| `integration-tests` (Integration Tests (envtest)) | `make test-integration-coverage` | Uploads `coverage/integration.out` for 7 days. |
| `coverage-report` (Combined Coverage Report) | `needs: [unit-tests, integration-tests]`, runs when at least one succeeded | Merges the profiles, writes the job summary and a sticky PR comment (per-package table, difference to the badge on `main`); on a push to `main` writes the badge and uploads it as the `coverage-badge` artefact ([build-test-lint.md](build-test-lint.md#coverage)). `pull-requests: write`. |
| `container-malware-scan` (Container Malware Scan) | `needs: [malware-scan]` | Builds the image with `persist-credentials: false` on the checkout, pulls `aquasec/trivy:latest` and prints its digest, **logs out of Docker Hub**, saves the image to a tarball under `$RUNNER_TEMP/trivy-scan`, then runs Trivy twice with `docker run` on that tarball — table at `CRITICAL,HIGH` with `--ignore-unfixed` and `--exit-code 1`, then SARIF over every severity. [Trivy runs unpinned](#trivy-runs-unpinned). |
| `release-tooling` (Release Tooling) | `make verify-ci-references`, `npm ci --ignore-scripts`, `npm audit signatures`, `node hack/verify-release-tooling.mjs` | Calls the node script directly rather than `make test-release-tooling`: the Makefile target runs `npm ci --no-audit --no-fund`, the job runs `--ignore-scripts` and checks registry signatures. |
| `semantic-release` (Semantic Release) | only on a push to `main`; `needs:` the thirteen jobs above except `e2e-gate` — `e2e-tests` itself | [The release](#the-release). `permissions: contents: read` only. |

<details>
<summary>The checks that exist, by entry point</summary>

| Check | Entry point | Job |
|---|---|---|
| Lint (`go vet`, `gofmt -l`, golangci-lint with gofmt/goimports) | `make lint` | `linter` |
| gosec | `make gosec` | `gosec` |
| govulncheck | `make vuln` | `govulncheck` |
| gocyclo over threshold 15 | `make cyclo` | `cyclomatic-complexity` |
| Generated artefacts committed | `make generate-all` + dirty-tree check | `generated-manifests`; repeated in `build.yml` before the chart is packaged |
| RBAC parity of both install paths | `make verify-rbac-parity` | last step of `generated-manifests` |
| Renovate customManagers still match | `make verify-ci-references` | first step of `release-tooling` |
| Release notes still render | `node hack/verify-release-tooling.mjs` | `release-tooling` |
| Unit and integration coverage, badge, PR comment | `make test-unit-coverage`, `make test-integration-coverage` | `unit-tests`, `integration-tests`, `coverage-report` |
| The pinned image contains what this repository executes | `make test-image-tools` | `mosquitto-image-tools` |
| ClamAV source scan, Trivy container scan | in-workflow | `malware-scan`, `container-malware-scan` |
| E2E, two legs | `make test-e2e` | `e2e-tests` → `e2e-gate`, below |

</details>

### What reaches `main`

`main` carries one repository ruleset, a setting outside the tree — `gh api
repos/guided-traffic/mosquitto-operator/rulesets` shows it
([ADR 0015](../adr/0015-a-renovate-pull-request-merges-when-its-checks-pass-and-one-left-behind-is-rebuilt.md)).
Its one rule requires twelve status contexts, each bound to the GitHub Actions app, and is not
strict, so a pull request that is behind `main` still merges:

| Required | Not required, and why |
|---|---|
| `Code Linting`, `GoSec Security Scan`, `Malware Scan (Source Code)`, `Unit Tests`, `Integration Tests (envtest)`, `Mosquitto Image Tools`, `Vulnerability Check`, `Cyclomatic Complexity`, `Generated Manifests Up To Date`, `Release Tooling` — no `needs:` | `E2E Tests (single-node)`, `E2E Tests (multi-node)` — the gate carries them under a stable name ([ADR 0004](../adr/0004-two-e2e-legs-and-no-version-matrix.md) D7) |
| `Container Malware Scan` — needs `Malware Scan (Source Code)`, which is required | `Combined Coverage Report` — a report, not a check |
| `E2E Tests` — the gate, `if: always()` | `Semantic Release` — runs on no pull request |

**A skipped required check does not block a merge.** A job with `needs:` is only safe to require
when every job it needs is required too, or it reports *skipped* — and passes — whenever what it
needs failed. The only bypass is the app `guided-traffic-automation`, because `semantic-release`
pushes its release commit straight to `main`; nobody else, admins included, pushes past the
checks. A renamed or removed required job leaves a context nothing reports, and every pull request
waits on it until the ruleset is edited; a new job is not required until it is added
([adding-things.md](adding-things.md#a-ci-job)). A change under `.github/workflows/` merges only
with a token that has the `workflow` scope, which the web interface has and a plain `gh` login
may not.

### The E2E jobs

The `e2e-tests` matrix and the `e2e-gate` job open the `jobs:` block. They were commented out from
2026-09-01 until 2026-10-05 — a multi-node leg had died inside `sudo apt-get install
build-essential` when its ephemeral runner pod lost its network — and were restored, with
`e2e-tests` back in `semantic-release`'s `needs:`, when both legs had passed on a local Kind
cluster ([ADR 0004](../adr/0004-two-e2e-legs-and-no-version-matrix.md) `Status` names the runs).
`E2E Tests`, the gate, is the context `main` requires; neither leg is
([What reaches `main`](#what-reaches-main)).

What the job does — read it before changing it, because each step exists for a mechanic of
Docker-in-Docker runners:

- a matrix of the two legs ([testing.md](testing.md#the-two-legs)), `fail-fast: false`, 60-minute
  timeout, distinct cluster names per leg;
- kernel modules and sysctls for kube-proxy's iptables mode, and a Kind config with
  `kubeProxyMode: iptables` and the `native` containerd snapshotter;
- a node-count check that fails when the cluster came up with fewer nodes than the leg asked for;
- per-node inotify limits, because since Linux 5.13 they are user-namespace-aware and host settings
  are not inherited;
- a resilient DaemonSet wait that collects logs and deletes crash-looping kube-proxy or kindnet
  pods, and an in-cluster connectivity probe that restarts kube-proxy when the ClusterIP DNAT rules
  have not landed yet;
- `make docker-build IMG=mosquitto-operator:test` imported into every node with `ctr`, and the
  pinned broker image preloaded the same way — its tag read out of `test/testimages/images.go`
  with `sed`, never written out again, because a lagging second copy would preload an image the
  suite no longer provisions;
- cert-manager `v1.17.2` and the issuer chain, with a retry loop that fails explicitly when the
  ClusterIssuer cannot be created;
- `helm install` with `test/e2e/helm-values.yaml`, `make test-e2e` tee'd to
  `tmp/e2e-<topology>.log`, and on the filtered leg the grep for
  `--- PASS: TestE2E_AntiAffinity_HardSpreadsAcrossNodes`;
- on failure, operator logs (2000 lines), node conditions, and per `e2e-*` namespace the pods, the
  events and both current and previous container logs; the cluster is deleted `if: always()`.

`e2e-gate`, named `E2E Tests`, carries the stable status context: a matrix leg reports as
`E2E Tests (<topology>)`, renamed whenever a leg is, so a required check never points at a leg
([ADR 0004](../adr/0004-two-e2e-legs-and-no-version-matrix.md)).

### Trivy runs unpinned

`container-malware-scan` runs Trivy from `aquasec/trivy:latest` with `docker run`, not through
`aquasecurity/trivy-action`, by the owner's decision of 2026-11-09
([ADR 0005](../adr/0005-fork-pull-requests-execute-on-the-self-hosted-runners.md) D9). Every run
scans with the newest Trivy release; no file in the tree names a version and Renovate has nothing
to move. The cost and what contains it are
[H-22](../security/ci-and-supply-chain.md#h-22). What that means for a contributor:

- **The job can turn red with no change in the tree.** A new Trivy release can find something the
  last one did not, or drop a flag: `--vuln-type`, which the action passed, is gone in `0.76.2`,
  and the step passes `--pkg-types os,library` instead. A red scan on a pull request that touched
  nothing near the image is read in the job log first; the step before the scan prints the digest
  of the image it ran.
- **The image is scanned as a tarball.** `docker save` writes it to `$RUNNER_TEMP/trivy-scan`, the
  only directory mounted into the Trivy container, which gets no Docker socket and runs as the
  runner's uid. The vulnerability database is downloaded into `cache/` there on every run and
  shared by the two scans; the action's `actions/cache` step is gone with the action.
- **The scanners match what the action ran.** On 2026-11-09, against the operator image built
  locally (`arm64`), Trivy `0.70.0` scanning the image by name through the Docker daemon — what
  the action did — and `0.76.2` scanning the tarball reported the same three targets
  (`debian 12.15`, `app/exporter`, `app/manager`), four OS findings without a fix, no secret and
  no misconfiguration, and both logged `Detected config files num=0`.
- **The gate failed on purpose** on the same day: the step's exact command against a tarball of
  `alpine:3.12.0` exited `1` with `Total: 36 (HIGH: 32, CRITICAL: 4)`, and against the operator
  image with `0`.

The bind mount of a directory under `$RUNNER_TEMP` reaches the Docker daemon of the self-hosted
runners: the first CI run (run `42587489503`, pull request #93) scanned `/scan/image.tar`
(`debian 12.15`, `app/exporter`, `app/manager`), printed the digest
`sha256:8f6bb947dbc528902e11f2f5be52f7b519f6a39d5d148f41166f2040499768fb` (`0.76.2`) and uploaded
the SARIF report. Were the path ever invisible to the daemon, the scan would fail on the missing
tarball, not pass silently.

## The release

`semantic-release` runs on a push to `main`, after the thirteen jobs it names succeeded. Its job
token holds `contents: read` and nothing else: every write goes through the app token. Its first step
mints a GitHub App installation token (`actions/create-github-app-token`, from `APP_CLIENT_ID` and
`APP_PRIVATE_KEY`, scoped to this repository with `contents: write`, valid one hour, revoked when
the job ends). Not `GITHUB_TOKEN`, because a release that token creates does not trigger
`build.yml`. The checkout uses `persist-credentials: false`; the coverage badge artefact is
downloaded into `.github/badges/` (the committed file stays when it is missing); `libatomic1` is
installed before `setup-node` (above); `npm ci
--ignore-scripts`, so no lifecycle script runs on the runner, and `npm audit signatures`; then
`npx semantic-release` with the token as `GITHUB_TOKEN` — the only step whose environment holds
it.

[`.releaserc.json`](../../.releaserc.json): branch `main`; `@semantic-release/commit-analyzer`
with the `conventionalcommits` preset; `@semantic-release/release-notes-generator` loading
[`hack/changelog-config.mjs`](../../hack/changelog-config.mjs), which hands
[`.github/release-template.hbs`](../../.github/release-template.hbs) to the preset as the footer
of its notes, its `{{version}}` filled in; `@semantic-release/github`
with success and fail comments and released labels off; `@semantic-release/git` committing
`.github/badges/coverage.json` as `chore(release): <version> [skip ci]` with the notes in the body.
The version follows the Conventional Commits since the last tag — a `!` or a `BREAKING CHANGE:`
footer is a major ([conventions.md](conventions.md)).

`package.json` pins `semantic-release`, `@semantic-release/git`, `@semantic-release/github` and
the `conventionalcommits` preset, never the commit analyzer, the notes generator or
`conventional-changelog-writer`: semantic-release loads its plugins from the project root, so a
root pin shadows the versions it brings. It brings a notes generator with writer 9, the writer the
`conventionalcommits` 10 preset renders through; a root pin of generator 14 loads writer 8, and `release-tooling` fails on it ([ADR 0010](../adr/0010-a-check-is-not-a-check-until-it-has-failed-on-purpose.md)
amendment of 2026-12-07). `npm ls conventional-changelog-writer --all` shows one version.

The release-notes template states that a release is cut only after "unit, integration and E2E
tests" went green; with `e2e-tests` in `needs:`, that is what the workflow enforces.

## Release Docker & Helm

[`.github/workflows/build.yml`](../../.github/workflows/build.yml), on `release: published`.
Serialised by a workflow-wide concurrency group with `cancel-in-progress: false`, because two runs
would both rebase the same `gh-pages` `index.yaml`. `env`: `GO_VERSION`.

The file sets `permissions: contents: read` at the top; each job widens it in its own block.

1. **`build` (Build Docker Image)** — `contents: write` only. Checkout with
   `persist-credentials: false` (the `Containerfile` does `COPY . .`, and
   [`.dockerignore`](../../.dockerignore) excludes `.git/` as the second half). QEMU, buildx
   (`moby/buildkit` pinned by tag and moved by a Renovate customManager), Docker Hub login; `docker/metadata-action` tags `{{version}}`,
   `{{major}}.{{minor}}`, `{{major}}` and the commit sha — its `latest` entry is gated on
   `github.ref == refs/heads/main`, which a `release` run never matches, so this workflow does not
   move `latest`. Builds and pushes `guidedtraffic/mosquitto-operator` for `linux/amd64` only (arm64
   is commented out), with `provenance: true` and `sbom: true` and the build args `BUILD_NUMBER`
   (the tag without `v`), `GIT_COMMIT`, `BUILD_TIME`; the GitHub Actions build cache stays off. Then
   `docker logout`, an SPDX SBOM uploaded to the release by two commit-pinned actions, and a Docker
   Scout CVE scan that takes the credential as its own input.
2. **`release-helm-gh` (Release Helm Chart to GitHub Pages)** — `needs: build`, `contents: write`.
   Helm `v4.3.0`; `make generate-all` and the same dirty-tree check as `generated-manifests`, so a
   released chart cannot carry a stale CRD; the release version stamped into `version` and
   `appVersion` of `Chart.yaml` and `image.tag` of `values.yaml` (in the job's checkout, never
   committed to `main`); `helm package`; the index merged with the existing `index.yaml` on
   `gh-pages`; committed and pushed — deliberately **not** forced, so a non-fast-forward rejection
   (somebody published in between) fails the job instead of overwriting their entry; the `.tgz`
   and `index.yaml` attached to the release.

Releases `v0.1.0` to `v0.1.8` were cut between 2026-09-01 and 2026-10-02, and this workflow built
and published each of them successfully (its run list on GitHub, checked on 2026-10-05). The chart
in `main` still carries `0.1.0`, because the version is stamped into the job's checkout only.

## Renovate

[`.github/workflows/renovate.yml`](../../.github/workflows/renovate.yml) runs self-hosted Renovate
daily at 02:00 Europe/Berlin — the `timezone` key is what makes that true; without it GitHub reads
cron as UTC — and on `workflow_dispatch` with a log-level input. **Not on push to `main`**: with
`prConcurrentLimit: 0` and `prHourlyLimit: 0` one run opens every update at once, each queueing a
full Test and Release on the shared runners; the workflow comment records fourteen such pull
requests on 2026-09-01. It authenticates with its own GitHub App installation token, minted in the
first step with every permission of the app, scoped to this repository, valid one hour and revoked
when the job ends.

[`renovate.json`](../../renovate.json), in short:

- **Automerge is the default** (`"automerge": true` at the top, `platformAutomerge`, squash), for
  every manager and every update type, majors included
  ([ADR 0015](../adr/0015-a-renovate-pull-request-merges-when-its-checks-pass-and-one-left-behind-is-rebuilt.md)
  D6). GitHub merges the pull request the moment the checks `main` requires have passed ([What
  reaches `main`](#what-reaches-main)), not in a Renovate run. A major carries the label
  `major-update`. The one exception is a minor of the broker image, below.
- **What a green pull request does not prove:** no check runs `build.yml`, `renovate.yml` or the
  `semantic-release` job. An update of an action used only there, or of `@semantic-release/git` and
  `@semantic-release/github`, is first exercised on `main`; when a release or the nightly Renovate
  run turns red, the last merged update of those is the first thing to look at.
- **Lock files are written with npm 11** (`constraints.npm: "^11"`), the npm that Node 26 ships and
  the release jobs run. Without it Renovate installs the newest npm; npm 12's default
  `allow-remote=none` refuses the registry tarball of any package that declares
  `bundleDependencies` under `--package-lock-only` (npm/cli#9800), and `semantic-release` 26 brings
  `npm` 12 itself, which does. The semantic-release 26 pull request kept the old
  `package-lock.json` for that reason (`EALLOWREMOTE`), and `npm ci` refused it. Seen again with
  npm 12.2.3 on 2026-12-21. Renovate does not move the constraint (disabled for `npm` of the
  `renovate-config` manager): no check covers it, so that pull request was green and wrong. Move it
  by hand when the Node LTS ships another npm major.
- **`npmInstallTwice`**: npm 11 can leave a package out of the lock file in one pass. The update
  to `semantic-release` 26.0.3 lost `@semantic-release/commit-analyzer` that way, and `npm ci`
  refused the lock file; a second pass completes it.
- **`rebaseWhen: "auto"`**: an automerge branch that fell behind `main` is rebuilt in the next
  run — by then it is red or pending, since a green one has merged; a branch that waits for a
  human, or that a human pushed to, is rebuilt only when it conflicts. A red `main` fixed during
  the day therefore does not leave the open pull requests red behind it
  ([ADR 0015](../adr/0015-a-renovate-pull-request-merges-when-its-checks-pass-and-one-left-behind-is-rebuilt.md)).
- **Majors of *indirect* Go modules are disabled outright**: a module-path bump cannot apply
  without a direct importer, and `go mod tidy` would keep resetting it.
- **An untagged indirect Go module never moves on its own** (`digest` updates of `indirect`
  disabled): its pseudo-version is pinned by the direct dependency that needs it. Moving
  `k8s.io/kube-openapi` past the commit `k8s.io/apimachinery` asked for left the Kubernetes group
  PR uncompilable on 2026-10-10.
- **One manager per line.** The `dockerfile` manager is disabled for `golang`, whose
  `Containerfile` line the Go version customManager owns
  ([ADR 0003](../adr/0003-the-go-version-is-one-fact-in-four-files.md) D8).
- **Groups:** `Go version` (the `golang-version` datasource and `golang.org/x/*`, so the four Go
  version sites move in one PR — [ADR 0003](../adr/0003-the-go-version-is-one-fact-in-four-files.md)),
  and `Kubernetes Go modules` (`k8s.io/*`, `sigs.k8s.io/*`).
- **`eclipse-mosquitto` stays below 3** (`allowedVersions: "<3"`), and its **minor updates wait for
  a human** (label `broker-image`): the operator ships the pin as the default broker of every
  `Mosquitto` ([ADR 0007](../adr/0007-one-broker-image-pin-and-why-not-the-openssl-tag.md) D4).
- **Commit types:** `fix` for minor, patch, digest and pin updates, `chore` for every GitHub
  Actions update, so each lands in the right release-notes section.
- **Eight customManagers:** the Makefile tool pins (the whole value after `?=`, so a pseudo-version
  pin such as `GOSEC_VERSION` is read whole), the Go version in `Containerfile`, in `go.mod`,
  in `GO_VERSION` of every workflow (which also selects `renovate.yml`, a tolerated zero) and in
  the release-template badge (`loose` versioning, because the badge carries `major.minor`), the
  broker image in `test/testimages/images.go` and `internal/builder/statefulset.go`, the
  BuildKit image of `build.yml`, and the `controller-gen.kubebuilder.io/version` annotation of the
  generated CRDs, under the Makefile pin's depName so a controller-gen bump moves the pin and the
  stamp in one branch and `generated-manifests` stays green when nothing else in the output moved.
- **Third-party actions are pinned to a commit** with the version as a comment; Renovate's
  github-actions manager moves both, and digest updates automerge like minor ones. A customManager whose
  regex matches nothing fails silently in Renovate; `make verify-ci-references` is what catches it.
