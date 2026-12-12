## 13 — Continuous Integration and automatic deployment with GitHub Actions

### Goal

Automate the manual flow of guides `03` and `04` so that **every merge into the `develop` branch** validates the code, builds the image of each changed microservice, publishes it to **Artifact Registry** and deploys it to the **GKE** development cluster, with no manual commands and no static GCP keys stored in GitHub.

### Scope (important)

- **Documentation only**: this guide describes what to configure in GCP and GitHub, and the content of the workflow files.
- It **does not add** the workflow files to the repo. The two files (`.github/workflows/ci.yml` and `.github/workflows/cd-develop.yml`) are listed as **instructions** in sections 6 and 7, for you to create outside this work.
- It assumes you have completed guides `02`, `03` and `04`: the Artifact Registry repository exists (with immutable tags, guide 03 §4.5) and the three `Deployment`s are **already deployed once** in the cluster. The pipeline only **updates** the image of existing `Deployment`s; it does not create them.
- It covers the **development** environment (`develop` branch). Releases to production (`main` branch + git tags) remain the manual flow of guide 03 §4.6; section 12 explains how to automate them later.

### Visual summary

```mermaid
flowchart LR
    DEV["👩‍💻 Developer<br/>feature/* branch"]
    PR["Pull Request<br/>→ develop"]
    CI["CI workflow<br/>./gradlew check"]
    MERGE["Merge into develop<br/>(push event)"]
    CD["CD workflow<br/>detect changed services"]
    AR[("Artifact Registry<br/>service:VERSION.SHA")]
    GKE["GKE (dev)<br/>kubectl set image"]

    DEV --> PR --> CI
    CI -- "✅ required check" --> MERGE
    CI -- "❌ blocks the merge" --> DEV
    MERGE --> CD --> AR --> GKE
```

---

## What is Continuous Integration?

**Continuous Integration (CI)** is the practice of integrating every developer's changes into a shared branch **frequently** (several times a day or week), with each integration verified **automatically** by a build and the test suite. Instead of merging large branches at the end of a sprint and discovering conflicts and broken tests late, each small change is checked as soon as it is proposed.

In practice, CI means that a server (here, **GitHub Actions**) runs, on every Pull Request, the same command a developer would run locally — in this repo, `./gradlew check` (compilation, unit tests, Checkstyle and Spotless) — and reports the result on the PR. If it fails, the PR cannot be merged.

CI is usually followed by two related practices, often grouped under the acronym **CI/CD**:

| Practice | What it automates | In this guide |
|---|---|---|
| **Continuous Integration** | Build + tests on every change proposed to a shared branch | `ci.yml` workflow on every PR to `develop`/`main` |
| **Continuous Delivery** | Producing a deployable artifact (image) for every integrated change, ready to release with one click | Image published to Artifact Registry on every merge into `develop` |
| **Continuous Deployment** | Deploying that artifact automatically, with no human intervention | `kubectl set image` on the dev cluster on every merge into `develop` |

This guide implements all three for the **development** environment. For production, the usual (and recommended) choice is to stop at *continuous delivery*: the image is ready, but the deployment requires an explicit decision (a release tag or a manual approval).

### Key concepts in GitHub Actions

- **Workflow**: a YAML file in `.github/workflows/` that defines *when* (events) and *what* (jobs) runs.
- **Event / trigger**: what starts a workflow, e.g. `pull_request` (a PR is opened or updated) or `push` (commits land on a branch — a merge is a push to the target branch).
- **Job**: a set of steps that runs on a **runner** (a fresh virtual machine provided by GitHub, `ubuntu-latest`). Jobs run in parallel unless one declares `needs:` on another.
- **Step**: a shell command (`run:`) or a reusable **action** (`uses:`), e.g. `actions/checkout`.
- **Matrix**: runs the same job once per value of a list — used here to build/deploy each changed microservice in parallel.
- **Environment**: a named target (`development`) with its own protection rules (allowed branches, optional reviewers) and variables.
- **OIDC token**: a short-lived identity token GitHub issues to each workflow run; GCP accepts it through **Workload Identity Federation**, so no service-account JSON key is ever stored in GitHub.

---

## Objective of CI in this project

1. **Never break `develop`**: no code reaches the shared branch without compiling, passing the tests and respecting the style rules (`config/checkstyle`, Spotless).
2. **Fast feedback**: the developer sees on the PR, within minutes, whether the change is valid.
3. **Always-deployable development environment**: the dev cluster always runs the latest code from `develop`, so the team (and the Postman collection) can test integrated changes without anyone running `docker build`/`kubectl` by hand.
4. **Traceability**: every image running in the cluster carries the tag `VERSION.SHA` (guide 03 §4.4), so `kubectl get deployment` tells you exactly which commit is running.
5. **Security**: GitHub authenticates to GCP with short-lived credentials (Workload Identity Federation), restricted to this repository and the `develop` branch, with a service account that has only the minimum permissions.
6. **Independence between services**: only the microservices whose code changed are rebuilt and redeployed, respecting the per-service versioning of guide 03 §4.2.

---

## 0) Variables and naming convention

Recommendation:

- Branches: `main` (releases), `develop` (integration / dev environment), `feature/*` (work in progress)
- Deployer service account: `github-deployer`
- Workload Identity pool / provider: `github-pool` / `github-provider`
- GitHub environment: `development`

Define variables (in addition to those in `env-vars.sh`):

```bash
export PROJECT_ID="hogwarts-dev-123"
export REGION="us-central1"
export AR_REPO="hogwarts-docker"
export CLUSTER_NAME="hogwarts-cluster-gke"

export PROJECT_NUMBER="$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')"
export GITHUB_REPO="your-github-user/hogwarts-backend"   # owner/repository, exactly as in the GitHub URL

export CI_SA_NAME="github-deployer"
export CI_SA="$CI_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"
export WIF_POOL="github-pool"
export WIF_PROVIDER="github-provider"
```

---

## 1) Branching model

The automation relies on a simple branching model:

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "base"
    branch feature/new-endpoint
    checkout feature/new-endpoint
    commit id: "work"
    commit id: "tests"
    checkout develop
    merge feature/new-endpoint id: "PR merged → deploy to dev"
    checkout main
    merge develop id: "release" tag: "wizard-service/v1.4.0"
```

| Branch | Who writes to it | What happens automatically |
|---|---|---|
| `feature/*` | Each developer | Nothing (optionally, CI on push) |
| `develop` | **Only via an approved PR** | CI on the PR; on merge → build + publish + deploy to the **dev** cluster |
| `main` | Only via PR from `develop` | CI on the PR; release remains manual (guide 03 §4.6) |

Create the `develop` branch if it does not exist yet:

```bash
git checkout main
git pull
git checkout -b develop
git push -u origin develop
```

Optional but recommended: in GitHub → **Settings → General → Default branch**, set `develop` as the default branch, so new PRs target it by default.

---

## 2) GCP: enable the APIs for Workload Identity Federation

Workload Identity Federation uses the Security Token Service (STS) and the IAM Credentials API to exchange GitHub's OIDC token for a short-lived GCP token:

```bash
gcloud services enable \
  iam.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com \
  --project="$PROJECT_ID"
```

---

## 3) GCP: create the deployer service account

This is the identity the workflow **impersonates**. It is different from `hogwarts-gke-sa` (guide 02 §5.1), which is the identity of the **Pods**: the pipeline must not have access to secrets or the database, and the Pods must not be able to deploy.

```bash
gcloud iam service-accounts create "$CI_SA_NAME" \
  --display-name="GitHub Actions deployer (develop)" \
  --project="$PROJECT_ID"
```

Grant the minimum roles:

```bash
# Publish images ONLY to the hogwarts-docker repository
gcloud artifacts repositories add-iam-policy-binding "$AR_REPO" \
  --location="$REGION" \
  --member="serviceAccount:$CI_SA" \
  --role="roles/artifactregistry.writer"

# Get cluster credentials and update Deployments (no permission to create/delete clusters)
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$CI_SA" \
  --role="roles/container.developer"
```

| Role | Scope | Why |
|---|---|---|
| `roles/artifactregistry.writer` | Repository `hogwarts-docker` | Push images (and check whether a tag already exists) |
| `roles/container.developer` | Project | `get-credentials` and `kubectl set image` / `rollout` on the cluster's workloads |

Do **not** create a JSON key for this service account (`gcloud iam service-accounts keys create`). The whole point of section 4 is to avoid long-lived keys.

---

## 4) GCP: configure Workload Identity Federation for GitHub

### 4.1 Create the identity pool

A pool groups external identities (here, GitHub workflow runs) that GCP will trust:

```bash
gcloud iam workload-identity-pools create "$WIF_POOL" \
  --project="$PROJECT_ID" \
  --location="global" \
  --display-name="GitHub Actions"
```

### 4.2 Create the OIDC provider, restricted to this repo and to `develop`

The `--attribute-condition` is the most important security control: GCP rejects any token that does not come from **this repository** and from the **`develop` branch**. Without it, any GitHub repository could try to authenticate against the pool.

```bash
gcloud iam workload-identity-pools providers create-oidc "$WIF_PROVIDER" \
  --project="$PROJECT_ID" \
  --location="global" \
  --workload-identity-pool="$WIF_POOL" \
  --display-name="GitHub OIDC" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.ref=assertion.ref" \
  --attribute-condition="assertion.repository == '$GITHUB_REPO' && assertion.ref == 'refs/heads/develop'"
```

### 4.3 Allow the repository to impersonate the deployer service account

```bash
gcloud iam service-accounts add-iam-policy-binding "$CI_SA" \
  --project="$PROJECT_ID" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/$WIF_POOL/attribute.repository/$GITHUB_REPO"
```

### 4.4 Get the provider's full name

GitHub needs this value (section 5.1):

```bash
gcloud iam workload-identity-pools providers describe "$WIF_PROVIDER" \
  --project="$PROJECT_ID" \
  --location="global" \
  --workload-identity-pool="$WIF_POOL" \
  --format='value(name)'
```

It returns something like `projects/123456789012/locations/global/workloadIdentityPools/github-pool/providers/github-provider`.

---

## 5) GitHub: repository configuration

### 5.1 Repository variables

GitHub → **Settings → Secrets and variables → Actions → Variables** tab → *New repository variable*. None of these values is secret (there are no keys or passwords), so they go as **variables**, not secrets:

| Variable | Example value |
|---|---|
| `GCP_PROJECT_ID` | `hogwarts-dev-123` |
| `GCP_REGION` | `us-central1` |
| `GCP_AR_REPO` | `hogwarts-docker` |
| `GKE_CLUSTER` | `hogwarts-cluster-gke` |
| `WIF_PROVIDER` | Output of section 4.4 |
| `WIF_SERVICE_ACCOUNT` | `github-deployer@hogwarts-dev-123.iam.gserviceaccount.com` |

If you later add a `staging`/`production` environment with its own project, define these same variables at the **environment** level (section 5.2) instead of the repository level; environment values override repository values.

### 5.2 `development` environment

GitHub → **Settings → Environments → New environment** → name `development`:

- **Deployment branches and tags** → *Selected branches and tags* → add `develop`. Only workflows running on `develop` can use this environment.
- **Required reviewers** (optional): leave it empty for continuous deployment to dev. For a production environment, add reviewers so each deployment needs an approval.

The environment also gives you, in the repo's main page → *Deployments*, the history of what was deployed and when.

### 5.3 Protect the `develop` branch

GitHub → **Settings → Rules → Rulesets → New branch ruleset** (or *Settings → Branches → Add rule* on older UIs):

- **Target branches**: `develop` (repeat for `main`).
- **Restrict deletions** and **Block force pushes**: enabled.
- **Require a pull request before merging**: enabled, with at least 1 approval.
- **Require status checks to pass**: add the check **`Build and test`** (the name of the job in section 6; it shows up in the list after the workflow has run at least once).
- **Require branches to be up to date before merging**: recommended, so the CI result corresponds to the code that will actually be in `develop`.

With these rules, the only way to get code into `develop` is a PR with green CI: therefore, "merge into `develop`" ≡ "`push` event on `develop`" ≡ "automatic deployment".

---

## 6) CI workflow: validate every Pull Request

Create the file `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [develop, main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true          # a new push to the PR cancels the previous run

jobs:
  build:
    name: Build and test
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle (with cache)
        uses: gradle/actions/setup-gradle@v4

      - name: Compile, test, Checkstyle and Spotless
        run: ./gradlew check --no-daemon

      - name: Upload test and coverage reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: reports
          path: |
            **/build/reports/tests/
            **/build/reports/jacoco/
          retention-days: 7
```

Notes:

- `./gradlew check` is the same command used locally and in the release flow (guide 03 §4.6). In this repo it runs `test` (+ JaCoCo report), Checkstyle and `spotlessCheck` for the three modules.
- The workflow requests **no GCP permissions** (`permissions: contents: read`): PRs, including those from forks, never get cloud credentials.
- If a PR fails because of formatting, the developer fixes it locally with `./gradlew spotlessApply`.

### 6.1 Step-by-step explanation

**Workflow-level settings** (they apply before any step runs):

| Setting | What it does |
|---|---|
| `on: pull_request: branches: [develop, main]` | Runs the workflow whenever a PR **targeting** `develop` or `main` is opened, updated with new commits or reopened. The code that is tested is the PR merged virtually with the target branch (`refs/pull/<n>/merge`), so the result reflects what `develop` would look like after the merge. |
| `on: workflow_dispatch` | Adds a **Run workflow** button in the Actions tab to launch it manually on any branch (useful to check a `feature/*` branch without opening a PR). |
| `permissions: contents: read` | The `GITHUB_TOKEN` of the run can only read the repo: it cannot push, comment or create releases, and it cannot request an OIDC token, so it has **no path to GCP**. |
| `concurrency: group: ci-${{ github.ref }}` + `cancel-in-progress: true` | There is at most one CI run per PR. If you push again while CI is still running, the old run is cancelled and only the latest commit is validated, saving runner minutes. |

**Job `build` (`name: Build and test`)**: runs on a fresh `ubuntu-latest` virtual machine and is aborted if it takes more than 20 minutes (`timeout-minutes`), so a hung test never blocks the PR forever. Its `name` is the status check you mark as required in section 5.3.

| # | Step | What it does |
|---|---|---|
| 1 | **Checkout** (`actions/checkout@v4`) | Clones the repository into the runner's workspace at the commit being validated. By default it fetches only that commit (`fetch-depth: 1`), which is enough for a build. Without this step the runner is empty. |
| 2 | **Set up Java 17** (`actions/setup-java@v4`) | Downloads and installs the **Eclipse Temurin** JDK 17 (the same version the project targets), adds it to `PATH` and sets `JAVA_HOME`, so Gradle compiles with exactly the same JDK as developers and the Docker images. |
| 3 | **Set up Gradle (with cache)** (`gradle/actions/setup-gradle@v4`) | Prepares the Gradle Wrapper (`./gradlew`) and enables a cache of `~/.gradle` (downloaded dependencies, wrapper distribution, build cache) stored in GitHub. The first run downloads everything; later runs restore it in seconds. It also validates the wrapper JAR checksum and adds a build summary to the run page. |
| 4 | **Compile, test, Checkstyle and Spotless** (`./gradlew check --no-daemon`) | The core of CI. For the three modules it runs `compileJava`, `test` (JUnit, followed by the JaCoCo report), `checkstyleMain`/`checkstyleTest` (rules in `config/checkstyle`) and `spotlessCheck` (formatting). If any of them fails, the command exits with a non-zero code, the step and the job fail and the check turns red, blocking the merge. `--no-daemon` avoids starting a background Gradle daemon, which is useless on a runner that is discarded at the end. |
| 5 | **Upload test and coverage reports** (`actions/upload-artifact@v4`) | Packages the HTML reports from `build/reports/tests/` (test results) and `build/reports/jacoco/` (coverage) of every module into an artifact named `reports`, downloadable from the run page for 7 days (`retention-days`). `if: always()` makes it run **even if step 4 failed**, which is precisely when you need the reports to see which test broke. |

---

## 7) CD workflow: deploy automatically on merge into `develop`

Create the file `.github/workflows/cd-develop.yml`:

```yaml
name: CD develop

on:
  push:
    branches: [develop]
  workflow_dispatch:                 # manual re-run from the Actions tab

permissions:
  contents: read
  id-token: write                    # required to obtain the OIDC token (Workload Identity Federation)

concurrency:
  group: cd-develop
  cancel-in-progress: false          # never cancel a deployment halfway through

env:
  PROJECT_ID: ${{ vars.GCP_PROJECT_ID }}
  REGION: ${{ vars.GCP_REGION }}
  AR_REPO: ${{ vars.GCP_AR_REPO }}
  CLUSTER_NAME: ${{ vars.GKE_CLUSTER }}

jobs:
  # 1) Re-validate the code that is now in develop
  test:
    name: Build and test
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew check --no-daemon

  # 2) Decide which microservices changed
  changes:
    name: Detect changed services
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.filter.outputs.changes }}
    steps:
      - uses: actions/checkout@v4
      - id: filter
        uses: dorny/paths-filter@v3
        with:
          # Root files are shared by all modules (multi-project build):
          # a change there rebuilds the three services.
          filters: |
            wizard-service:
              - 'wizard-service/**'
              - 'build.gradle'
              - 'settings.gradle'
              - 'gradle/**'
              - 'config/**'
            inventory-service:
              - 'inventory-service/**'
              - 'build.gradle'
              - 'settings.gradle'
              - 'gradle/**'
              - 'config/**'
            duel-service:
              - 'duel-service/**'
              - 'build.gradle'
              - 'settings.gradle'
              - 'gradle/**'
              - 'config/**'

  # 3) Build, publish and deploy each changed service (in parallel)
  deploy:
    name: Deploy ${{ matrix.service }}
    needs: [test, changes]
    if: needs.changes.outputs.services != '[]'
    runs-on: ubuntu-latest
    timeout-minutes: 25
    environment: development
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.changes.outputs.services) }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Compute image and tag
        id: meta
        run: |
          VERSION=$(grep '^version=' "${{ matrix.service }}/gradle.properties" | cut -d= -f2)
          SHORT_SHA="${GITHUB_SHA::7}"
          IMAGE="$REGION-docker.pkg.dev/$PROJECT_ID/$AR_REPO/${{ matrix.service }}"
          TAG="$VERSION.$SHORT_SHA"
          if [[ "$VERSION" != *-SNAPSHOT ]]; then
            echo "::warning::${{ matrix.service }} is on $VERSION (not a SNAPSHOT) in develop; check the release flow (guide 03 §4.6)"
          fi
          echo "image=$IMAGE" >> "$GITHUB_OUTPUT"
          echo "tag=$TAG"     >> "$GITHUB_OUTPUT"
          echo "ref=$IMAGE:$TAG" >> "$GITHUB_OUTPUT"

      - name: Authenticate to Google Cloud (Workload Identity Federation)
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: ${{ vars.WIF_SERVICE_ACCOUNT }}

      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v2

      - name: Configure Docker for Artifact Registry
        run: gcloud auth configure-docker "$REGION-docker.pkg.dev" --quiet

      - name: Check whether the tag already exists
        id: exists
        run: |
          if gcloud artifacts docker images describe "${{ steps.meta.outputs.ref }}" >/dev/null 2>&1; then
            echo "found=true" >> "$GITHUB_OUTPUT"
            echo "Image ${{ steps.meta.outputs.ref }} already exists (immutable tags): skipping the build"
          else
            echo "found=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Set up Docker Buildx
        if: steps.exists.outputs.found == 'false'
        uses: docker/setup-buildx-action@v3

      - name: Build and push image
        if: steps.exists.outputs.found == 'false'
        uses: docker/build-push-action@v6
        with:
          context: .                                   # repo root (multi-project build)
          file: ${{ matrix.service }}/Dockerfile
          platforms: linux/amd64
          push: true
          tags: ${{ steps.meta.outputs.ref }}
          cache-from: type=gha,scope=${{ matrix.service }}
          cache-to: type=gha,mode=max,scope=${{ matrix.service }}

      - name: Get GKE credentials
        uses: google-github-actions/get-gke-credentials@v2
        with:
          cluster_name: ${{ env.CLUSTER_NAME }}
          location: ${{ env.REGION }}

      - name: Deploy (rolling update)
        run: |
          SVC="${{ matrix.service }}"
          kubectl set image "deployment/$SVC" "$SVC=${{ steps.meta.outputs.ref }}"
          kubectl annotate "deployment/$SVC" \
            kubernetes.io/change-cause="CD develop: $GITHUB_SHA (run $GITHUB_RUN_ID)" --overwrite
          if ! kubectl rollout status "deployment/$SVC" --timeout=5m; then
            echo "::error::Rollout of $SVC failed; rolling back to the previous revision"
            kubectl rollout undo "deployment/$SVC"
            exit 1
          fi

      - name: Deployment summary
        if: always()
        run: |
          {
            echo "### ${{ matrix.service }}"
            echo "- Image: \`${{ steps.meta.outputs.ref }}\`"
            echo "- Commit: \`$GITHUB_SHA\`"
            echo "- Running now: \`$(kubectl get deployment ${{ matrix.service }} -o jsonpath='{.spec.template.spec.containers[0].image}' 2>/dev/null || echo 'n/a')\`"
          } >> "$GITHUB_STEP_SUMMARY"
```

### 7.1 What each part does

| Part | Purpose |
|---|---|
| `on: push: branches: [develop]` | A merged PR is a push to `develop`: that is the trigger. Direct pushes are blocked by the ruleset (section 5.3) |
| `permissions: id-token: write` | Lets the job request the OIDC token that `google-github-actions/auth` exchanges for GCP credentials |
| `concurrency: cd-develop` | Two consecutive merges are deployed **one after another**, never at the same time, and never cancelled halfway |
| Job `test` | Re-runs `./gradlew check` on the merged result (the PR was green, but the merge may combine it with other changes) |
| Job `changes` | `dorny/paths-filter` returns the list of changed services, e.g. `["wizard-service"]`; changes to root build files return all three |
| `matrix.service` | One `deploy` job per changed service, in parallel; `fail-fast: false` keeps one failure from cancelling the others |
| Tag `VERSION.SHA` | The development tag of guide 03 §4.4 (e.g. `wizard-service:1.5.0-SNAPSHOT.a1b2c3d`) |
| "Check whether the tag already exists" | With immutable tags, re-running the workflow for the same commit would fail on push; this step reuses the existing image |
| `platforms: linux/amd64` | GitHub runners are already amd64; it is set explicitly so the image matches the GKE nodes (guide 03 §3-bis.5) |
| `cache-from/to: type=gha` | Reuses Docker layers (Gradle dependencies) between runs: the build goes from minutes to seconds when only code changes |
| `kubectl set image` + `rollout status` | Same as guide 04 §9; if the new Pods do not become *ready* within 5 min, it rolls back automatically |
| `change-cause` annotation | `kubectl rollout history deployment/<svc>` shows which commit/run produced each revision |

### 7.2 Step-by-step explanation of each job

**Workflow-level settings:**

| Setting | What it does |
|---|---|
| `on: push: branches: [develop]` | Runs on every push to `develop`. Since the ruleset (section 5.3) only allows changes through PRs, in practice this means "on every merged PR". |
| `on: workflow_dispatch` | Allows launching it manually from the Actions tab (see the caveat in section 14.7). |
| `permissions: contents: read`, `id-token: write` | Read-only access to the repo, plus permission to request the **OIDC token** that GCP will exchange for credentials. Without `id-token: write`, authentication (step 3 of `deploy`) fails. |
| `concurrency: group: cd-develop` + `cancel-in-progress: false` | A single global queue: if two PRs are merged one right after the other, the second run **waits** for the first to finish. It is never cancelled, because killing a run in the middle of `kubectl set image` would leave the cluster in an intermediate state. |
| `env:` | Copies the repository variables (section 5.1) into environment variables (`PROJECT_ID`, `REGION`, `AR_REPO`, `CLUSTER_NAME`) available to every step of every job, so the shell scripts use them like in the manual guides. |

The three jobs form this graph: `test` and `changes` run **in parallel**; `deploy` waits for both (`needs: [test, changes]`).

```mermaid
flowchart LR
    T["test<br/>./gradlew check"] --> D["deploy (matrix)<br/>one job per changed service"]
    C["changes<br/>paths-filter"] --> D
```

#### Job `test` (`Build and test`)

Same steps as the CI workflow (section 6.1), without uploading reports:

| # | Step | What it does |
|---|---|---|
| 1 | `actions/checkout@v4` | Clones `develop` at the merge commit (`GITHUB_SHA`). |
| 2 | `actions/setup-java@v4` | Installs Temurin JDK 17. |
| 3 | `gradle/actions/setup-gradle@v4` | Prepares Gradle and restores the dependency cache. |
| 4 | `./gradlew check --no-daemon` | Re-runs compilation, tests, Checkstyle and Spotless on the **result of the merge**. The PR was green, but if another PR was merged in between, the combination may not compile or pass the tests. If this job fails, `deploy` does not run and nothing reaches the cluster. |

#### Job `changes` (`Detect changed services`)

| # | Step | What it does |
|---|---|---|
| 1 | `actions/checkout@v4` | Clones the repo so the filter can inspect it. |
| 2 | `dorny/paths-filter@v3` (`id: filter`) | Compares the files changed by the push (the `before` commit vs. the new one) against the patterns of each filter. A service "changed" if any file under its folder changed, **or** any shared root file (`build.gradle`, `settings.gradle`, `gradle/**`, `config/**`), since those affect the build of all three modules. Its output `changes` is a JSON list with the names of the matching filters, e.g. `["wizard-service"]`, or `[]` if only docs changed. |

The job exposes that list as `outputs.services`, which the `deploy` job reads through `needs.changes.outputs.services`.

#### Job `deploy` (`Deploy <service>`)

Job-level settings:

- `needs: [test, changes]`: it starts only when both have finished successfully.
- `if: needs.changes.outputs.services != '[]'`: if no service changed, the job is **skipped** (it does not fail).
- `environment: development`: the job runs under the GitHub environment of section 5.2 (only allowed from `develop`, and recorded in the *Deployments* history).
- `strategy.matrix.service: ${{ fromJSON(...) }}`: converts the JSON list into a matrix, creating **one copy of the job per service**, running in parallel; inside each copy `${{ matrix.service }}` is the service name (`wizard-service`, …). `fail-fast: false` prevents a failure in one service from cancelling the deployment of the others.

| # | Step | What it does |
|---|---|---|
| 1 | **Checkout** | Clones the repo: the build needs the sources, and the next step reads `gradle.properties`. |
| 2 | **Compute image and tag** (`id: meta`) | Shell script that builds the image name and its tag. It reads `version=` from `<service>/gradle.properties` (e.g. `1.5.0-SNAPSHOT`), takes the first 7 characters of the commit (`${GITHUB_SHA::7}`), and composes the image `REGION-docker.pkg.dev/PROJECT_ID/AR_REPO/<service>` and the tag `VERSION.SHORT_SHA` (guide 03 §4.4). If the version is not a `-SNAPSHOT`, it emits a **warning** annotation (visible on the run page) because a release version in `develop` suggests the release flow was not followed. It writes `image`, `tag` and `ref` (`image:tag`) to `$GITHUB_OUTPUT`, so later steps can use them as `steps.meta.outputs.*`. |
| 3 | **Authenticate to Google Cloud** (`google-github-actions/auth@v2`) | Requests the OIDC token from GitHub (thanks to `id-token: write`), sends it to GCP's Security Token Service through the `WIF_PROVIDER`, and impersonates the `github-deployer` service account (`WIF_SERVICE_ACCOUNT`). GCP checks the attribute condition (repo + `refs/heads/develop`, section 4.2) and returns credentials valid for about one hour. They are written to a temporary file and exported as `GOOGLE_APPLICATION_CREDENTIALS`, so `gcloud`, Docker and `kubectl` use them automatically. No key is stored anywhere. |
| 4 | **Set up gcloud** (`google-github-actions/setup-gcloud@v2`) | Installs/configures the `gcloud` CLI on the runner and activates the credentials obtained in the previous step. |
| 5 | **Configure Docker for Artifact Registry** | `gcloud auth configure-docker REGION-docker.pkg.dev` registers `gcloud` as Docker's credential helper for that host, so `docker push` to Artifact Registry authenticates as `github-deployer`. `--quiet` skips the interactive confirmation. |
| 6 | **Check whether the tag already exists** (`id: exists`) | Runs `gcloud artifacts docker images describe <image:tag>`. If it succeeds, the image for this commit was already published (e.g. a re-run of the workflow), so it writes `found=true`; otherwise `found=false`. Since the repository has **immutable tags**, pushing the same tag again would fail; this step turns that case into "reuse the existing image". |
| 7 | **Set up Docker Buildx** (`docker/setup-buildx-action@v3`) | Only if `found == 'false'`. Creates a BuildKit builder, required for the `type=gha` cache and for `platforms`. |
| 8 | **Build and push image** (`docker/build-push-action@v6`) | Only if `found == 'false'`. Builds the image with the module's `Dockerfile` (`file: <service>/Dockerfile`) using the **repo root** as context (`context: .`), because the Gradle multi-project build needs the root `settings.gradle`, `build.gradle` and `gradle/`. Builds for `linux/amd64` (the architecture of the GKE nodes), pushes it to Artifact Registry with the tag `ref` (`push: true`), and reads/writes the layer cache in the GitHub Actions cache, separated per service (`scope`) so the three services do not overwrite each other's cache. `mode=max` also caches intermediate stages (e.g. the Gradle dependency download). |
| 9 | **Get GKE credentials** (`google-github-actions/get-gke-credentials@v2`) | Equivalent to `gcloud container clusters get-credentials`: generates a `kubeconfig` for the cluster `CLUSTER_NAME` in `REGION`, authenticated as `github-deployer`, so the following `kubectl` commands talk to the dev cluster. |
| 10 | **Deploy (rolling update)** | `kubectl set image deployment/<svc> <svc>=<image:tag>` changes the image of the container named like the service, which triggers a **rolling update** (new Pods are created and old ones removed gradually, with no downtime). `kubectl annotate ... change-cause` records the commit and run ID in the new revision, visible in `kubectl rollout history`. `kubectl rollout status --timeout=5m` waits until every new Pod is *ready*; if that does not happen within 5 minutes, it prints an **error** annotation, runs `kubectl rollout undo` to return to the previous revision, and exits with `exit 1`, so the job is marked as failed. |
| 11 | **Deployment summary** | `if: always()`: runs even if a previous step failed. It appends Markdown to `$GITHUB_STEP_SUMMARY`, which GitHub renders on the run page: the service, the image that was intended to be deployed, the commit, and the image **actually running** in the cluster (read with `kubectl get deployment -o jsonpath`). After a failed rollout and its rollback, comparing "Image" with "Running now" shows immediately that the new version did not go live. |

### 7.3 Why the `Dockerfile` and not buildpacks here

Guide 03 recommends buildpacks (`gcloud builds submit --pack`) for manual builds because it requires nothing on your machine. On a GitHub runner, Docker is already installed, the build runs natively on `linux/amd64`, and the GitHub Actions cache can be reused; the module `Dockerfile`s (guide 03 §3-bis) are the simpler option. The `Dockerfile` skips the tests (`-x test ...`) because they have already run in the `test` job.

If you prefer buildpacks, replace the *Set up Docker Buildx* and *Build and push image* steps with:

```yaml
      - name: Build and push image (Cloud Build + buildpacks)
        if: steps.exists.outputs.found == 'false'
        working-directory: ${{ matrix.service }}
        run: gcloud builds submit --pack image="${{ steps.meta.outputs.ref }}"
```

In that case the deployer service account also needs `roles/cloudbuild.builds.editor` and `roles/serviceusage.serviceUsageConsumer` on the project.

---

## 8) Detailed diagram: what happens on a merge

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant GH as GitHub (repo)
    participant CI as GitHub Actions<br/>ci.yml
    participant CD as GitHub Actions<br/>cd-develop.yml
    participant STS as GCP Workload<br/>Identity Federation
    participant AR as Artifact Registry
    participant K8s as GKE (dev)

    Dev->>GH: git push feature/new-endpoint
    Dev->>GH: Open PR → develop
    GH->>CI: pull_request event
    CI->>CI: ./gradlew check (tests, Checkstyle, Spotless)
    CI-->>GH: Check "Build and test" ✅
    Dev->>GH: Approve + merge PR
    GH->>CD: push event on develop
    CD->>CD: Job test: ./gradlew check
    CD->>CD: Job changes: ["wizard-service"]
    CD->>STS: GitHub OIDC token (repo + refs/heads/develop)
    STS-->>CD: Short-lived token as github-deployer
    CD->>AR: Does wizard-service:VERSION.SHA exist?
    AR-->>CD: No
    CD->>AR: docker buildx build + push
    CD->>K8s: get-gke-credentials
    CD->>K8s: kubectl set image deployment/wizard-service
    K8s->>AR: Nodes pull the new image
    K8s-->>CD: rollout status: successfully rolled out
    CD-->>GH: Deployment "development" ✅ + summary
```

Reading the diagram:

- Steps 1–5 are **continuous integration**: no cloud access, only build and tests.
- Steps 6–9 start on the merge. Step 9 decides **what** to deploy: if the PR only touched `duel-service/`, only `duel-service` is rebuilt.
- Steps 10–11 are the **keyless authentication**: GCP validates that the token comes from your repository and from `develop` (condition of section 4.2) before issuing a token valid for one hour.
- Steps 12–17 are exactly the manual commands of guides 03 (§4.7, development build) and 04 (§9), now run by the pipeline.

---

## 9) Step-by-step implementation (summary)

| # | Action | Where | Section |
|---|---|---|---|
| 1 | Create the `develop` branch (and optionally make it the default) | Git / GitHub | 1 |
| 2 | Enable `iamcredentials` and `sts` APIs | GCP | 2 |
| 3 | Create `github-deployer` SA with `artifactregistry.writer` + `container.developer` | GCP IAM | 3 |
| 4 | Create pool + OIDC provider restricted to the repo and `develop` | GCP IAM | 4.1–4.2 |
| 5 | Allow the repo to impersonate the SA (`workloadIdentityUser`) | GCP IAM | 4.3 |
| 6 | Create the repository variables (`GCP_*`, `GKE_CLUSTER`, `WIF_*`) | GitHub Settings | 5.1 |
| 7 | Create the `development` environment limited to `develop` | GitHub Settings | 5.2 |
| 8 | Add `.github/workflows/ci.yml` and open a PR to run it once | Repo | 6 |
| 9 | Protect `develop` and `main`, requiring the `Build and test` check | GitHub Settings | 5.3 |
| 10 | Add `.github/workflows/cd-develop.yml` (through a PR to `develop`) | Repo | 7 |
| 11 | Merge a test PR and verify the deployment | GitHub + `kubectl` | 10 |

Order matters: the status check can only be marked as *required* (step 9) after `ci.yml` has run at least once (step 8).

---

## 10) Verify that it works

1. Create a small change in a single service (e.g. a log message in `wizard-service`), open a PR to `develop` and check that the **CI / Build and test** check appears and passes.
2. Merge the PR. In the **Actions** tab, open the **CD develop** run: there should be one `Deploy wizard-service` job (and no job for the other services).
3. Confirm from your terminal which image is running:

   ```bash
   kubectl get deployment wizard-service \
     -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
   ```

   It should end in `:<VERSION>.<first 7 chars of the merge commit SHA>`.

4. Check the revision history:

   ```bash
   kubectl rollout history deployment/wizard-service
   ```

5. Check the published tags:

   ```bash
   gcloud artifacts docker tags list "$WIZARD_IMAGE"
   ```

6. Run the smoke tests of guide 04 §4.5 (or the Postman collection) against `$WIZARD_URL`.

---

## 11) Rollback

Every deployed image keeps its tag in Artifact Registry, so going back is the same as in guide 03 §4.8:

- **Immediate (cluster only)**:

  ```bash
  kubectl rollout undo deployment/wizard-service
  ```

  Note that the next merge into `develop` that touches `wizard-service` will deploy again whatever is in `develop`.

- **Definitive (recommended)**: `git revert` the faulty commit in a PR to `develop`. When merged, the pipeline deploys the corrected state, and the cluster and the branch stay consistent.

- **Re-deploy a specific commit**: GitHub → Actions → *CD develop* → open the run of that commit → **Re-run all jobs**. Since the image already exists, the build is skipped and only `kubectl set image` runs.

---

## 12) Next steps: automating production releases

The same building blocks extend to production (a separate project, as recommended in guide 02 §6):

- A third workflow `release.yml` triggered by **git tags** following the pattern of guide 03 §4.6:

  ```yaml
  on:
    push:
      tags: ['*-service/v*']        # e.g. wizard-service/v1.4.0
  ```

  The service and version are extracted from `github.ref_name`; the workflow must check that the version in the tag matches the one in `gradle.properties` and publish the `VERSION` and `SHA` tags (guide 03 §4.7, release).

- A `production` environment with **required reviewers**, so that each deployment waits for a manual approval (continuous *delivery*, not *deployment*).
- A separate pool/provider (or attribute condition) for the production project that only accepts `refs/tags/*` tokens, and a deployer service account in that project.

---

## 13) Best practices and security

- [ ] **No JSON keys** in GitHub: authentication only via Workload Identity Federation.
- [ ] **Attribute condition** on the provider restricting `repository` and `ref` (section 4.2).
- [ ] Deployer SA separate from the Pods' SA, with only `artifactregistry.writer` (on the repository) and `container.developer`.
- [ ] `permissions:` declared explicitly in every workflow; `id-token: write` only in the CD workflow.
- [ ] `develop` and `main` protected: PR + required check + no force push.
- [ ] Third-party actions pinned to a major version (`@v4`) as a minimum; for maximum supply-chain safety, pin to the full commit SHA (`uses: dorny/paths-filter@<sha> # v3`) and let Dependabot update them.
- [ ] Do not print secrets or tokens in logs (see guide 11 §1); application secrets stay in Secret Manager (guide 05), never in the workflows.
- [ ] Keep the pipeline fast (< 10 min): Gradle cache (`setup-gradle`) and Docker cache (`type=gha`).
- [ ] Clean up old development images with an Artifact Registry **cleanup policy** (e.g. delete tags containing `-SNAPSHOT.` older than 30 days), so storage costs do not grow with every merge.

Optional: enable Dependabot for the actions themselves by creating `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

---

## 14) Common troubleshooting

### 14.1 `google-github-actions/auth` fails with "unable to generate ... permission denied" or "unauthorized_client"

- `permissions: id-token: write` is missing in the workflow.
- The workflow is not running on `develop`: the condition of section 4.2 rejects any other ref (that is intended).
- `GITHUB_REPO` in the condition and in the `principalSet` does not match `owner/repository` exactly (case-sensitive).
- The `roles/iam.workloadIdentityUser` binding (section 4.3) is missing, or used the project ID instead of the **project number**.

### 14.2 `denied: Permission "artifactregistry.repositories.uploadArtifacts" denied`

The deployer SA does not have `roles/artifactregistry.writer` on the repository, or `gcloud auth configure-docker` was run for a different region than the repository's.

### 14.3 Push fails with "tag already exists"

Immutable tags (guide 03 §4.5) are working as expected. The "Check whether the tag already exists" step should prevent it; if it appears, check that the deployer SA can read the repository (`writer` includes read).

### 14.4 `Error from server (NotFound): deployments.apps "wizard-service" not found`

The pipeline only updates existing `Deployment`s. Deploy each service once manually following guide 04 (sections 4–6), and make sure the container name in the manifest equals the service name (`kubectl set image` uses `<container>=<image>`).

### 14.5 `rollout status` times out

The new Pods do not become *ready*: check `kubectl describe pod` and `kubectl logs` (guide 04 §8). Typical causes: `ImagePullBackOff` (permissions between GKE and Artifact Registry, guide 04 §3), the application fails at startup (missing secret or DB, guides 05–06), or the `readinessProbe` points to an endpoint that does not exist. The workflow has already run `rollout undo`, so the previous version keeps serving traffic.

### 14.6 The `Build and test` check does not appear in the ruleset

It only appears after `ci.yml` has run at least once on a PR (section 9, step 8). Also make sure the job name in the YAML (`name: Build and test`) matches what you search for.

### 14.7 No service is deployed after a merge

`dorny/paths-filter` found no changes in the service folders (e.g. the PR only changed documentation). This is expected: the `deploy` job is skipped. To force the deployment of a commit that did change a service, use **Re-run all jobs** on that commit's run (section 11). A manual **Run workflow** (`workflow_dispatch`) compares against the default branch, so if `develop` is the default it may detect no changes at all.
