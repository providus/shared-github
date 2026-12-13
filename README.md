# Build & Deploy Reusable Workflow (shared.yaml)

> [!WARNING]
> **`shared.yaml` is deprecated and will be removed in a few months.** It receives no new features; for example, unit tests (`test.yaml`) are not available through it.
> Call the workflows directly instead and chain them with `needs:`:
>
> ```yaml
> jobs:
>   test:     # optional, see Test Workflow (test.yaml)
>     uses: providus/shared-github/.github/workflows/test.yaml@<tag>
>     with: { ... }
>   build:
>     needs: test
>     uses: providus/shared-github/.github/workflows/build.yaml@<tag>
>     with: { ... }      # same build inputs as shared.yaml
>     secrets:
>       cr-pass: ${{ secrets.CR_PASS }}
>       sonar-token: ${{ secrets.SONAR_TOKEN }}
>   deploy:
>     needs: build
>     uses: providus/shared-github/.github/workflows/deploy.yaml@<tag>
>     with:
>       image-tag: ${{ needs.build.outputs.image-tag }}
>       # argocd-host, tenant, app-name, env-name ...
>     secrets:
>       argocd-token: ${{ secrets.ARGOCD_TOKEN }}
> ```

This workflow is a reusable GitHub Actions pipeline for building, scanning, and deploying containerized applications. It orchestrates the `build.yaml` and `deploy.yaml` workflows, supporting multiple languages and frameworks, including JavaScript (Node.js), PHP, .NET, Java, and Python.

## Inputs

| Name                  | Required | Default Value                                 | Description                                      |
|-----------------------|----------|-----------------------------------------------|--------------------------------------------------|
| app-name              | Yes      |                                               | Application name                                 |
| argocd-host           | Yes      |                                               | ArgoCD hostname                                  |
| argocd-version        | No       | 2.14.11                                       | ArgoCD binary version                            |
| build-args            | No       |                                               | Additional Docker build args separated by semicolon (or newline), e.g. `ARG1=value1;ARG2=value2` |
| build-context         | No       | .                                             | Build context for Docker build                   |
| cr-host               | No       | docker.io                                     | Container registry hostname                      |
| cr-login              | No       | providus                                      | Username for container registry                  |
| debug                 | No       | false                                         | Enable debug mode                                |
| dockerfile            | No       | Dockerfile                                    | Path to Dockerfile                               |
| env-name              | No       | dev                                           | Environment name                                 |
| image-name            | Yes      |                                               | Name of the image, e.g. `quay.io/providus/tenant-service` or `providus/tenant-service` |
| runner-label          | No       | ubuntu-24.04                                  | Runner label (used by both build and deploy)     |
| scan-security         | No       |                                               | Enable image/code vulnerability scanning by selecting severity levels, e.g. `HIGH,CRITICAL` or `MEDIUM,HIGH,CRITICAL` |
| sonar-host            | No       | https://sonarqube.infra.providus.rs/          | SonarQube server address                         |
| sonar-root            | No       | .                                             | Root directory for Sonar scanner (location of `sonar-project.properties`) |
| sonar-scanner-version | No       | 8.5.0.16571                                   | Sonar scanner version (generic scan only)        |
| tag-suffix            | No       | (empty)                                       | Suffix added to the image tag, e.g. `-SEED` results in: `providus/tenant-service:1.0-abc1234-SEED` |
| tenant                | Yes      |                                               | Tenant name                                      |
| test-report-path      | No       | (empty)                                       | Path to test report files; test report is published only when set, e.g. `target/surefire-reports/**/TEST-*.xml` |
| test-report-type      | No       | (empty)                                       | Type of test report files (`dorny/test-reporter` reporter), e.g. `java-junit` |

The SonarQube code scan runs when `sonar-token` is provided. All inputs are passed through to `build.yaml` / `deploy.yaml`; see those sections for details.

## Secrets

| Name         | Required | Description                |
|--------------|----------|----------------------------|
| cr-pass      | Yes      | Registry token             |
| argocd-token | Yes      | ArgoCD token               |
| sonar-token  | No       | SonarQube token            |

## Jobs

### build
- Calls `build.yaml` workflow to build and push Docker images.
- Outputs `image-tag` for use in the deploy job.

### deploy
- Depends on the `build` job completion.
- Calls `deploy.yaml` workflow to deploy the application using ArgoCD.
- Updates the image tag in ArgoCD application parameters.

## Usage

Reference this workflow in your repository:

```yaml
jobs:
  build-deploy:
    uses: shared-github/.github/workflows/shared.yaml@main
    with:
      image-name: providus/tenant-service
      argocd-host: your-argocd.example.com
      tenant: your-tenant
      app-name: your-app
      scan-security: HIGH,CRITICAL
    secrets:
      cr-pass: ${{ secrets.CR_PASS }}
      argocd-token: ${{ secrets.ARGOCD_TOKEN }}
      sonar-token: ${{ secrets.SONAR_TOKEN }}
```

# Build Workflow (`build.yaml`)

This reusable GitHub Actions workflow builds, scans, and pushes Docker images for containerized applications. Project type is detected from files in `build-context`:

| Type    | Detected via                 | Version source                    | Framework version (`FRAMEWORK_VERSION` build arg) |
|---------|------------------------------|-----------------------------------|---------------------------------------------------|
| .NET    | `*.sln` or `*.csproj`        | `.version` file                   | Highest `<TargetFramework(s)>` in `*.*proj` / `*.props` |
| Node.js | `package*.json`              | `version` in `package.json`       |                                                   |
| Java    | `pom*.xml`                   | `<version>` in `pom.xml`          | `<java.version>` property in `pom.xml`            |
| Python  | `requirements*.txt`          | `.version` file                   |                                                   |
| PHP     | `composer*.json`             | `version` in `composer.json`      |                                                   |
| Unknown | anything else (e.g. Go)      | `.version` file                   |                                                   |

The SonarQube project key is read from `projectKey` in `<sonar-root>/sonar-project.properties`, or for .NET from `sonar.projectKey` in `SonarQube.Analysis.xml`.

## Main Steps

1. **prepare**: Detects project type, version and Sonar project key; sets outputs for later jobs.
2. **scan-code**: Runs only when `sonar-token` is provided, after **build** (also when build failed), so it can use coverage from `test-target`. Restores coverage from `test-target` or from `coverage-artifact` (see `test.yaml`), sets up Java 21 and runs the SonarQube scan from `sonar-root`:
   - .NET: `dotnet-sonarscanner`
   - Java: `sonar-maven-plugin` via `mvn verify`
   - Others: `sonarqube-scan-action` using `sonar-scanner-version`

   Then fetches and prints the quality gate result and, if `test-report-path` is set, publishes the unit test report.
3. **build**: If `test-target` is set, first runs the tests in the Dockerfile (see [Tests in the Dockerfile](#tests-in-the-dockerfile-test-target)); failing tests stop the job before the image is built. Then builds the Docker image with buildx (passing `FRAMEWORK_VERSION` and any `build-args`). If `scan-security` is set, runs Trivy filesystem (vulnerabilities + secrets) and image scans at the given severities and publishes the output to the job summary. Finally pushes the image to the registry.

## Inputs

| Name                  | Required | Default Value                                 | Description                                      |
|-----------------------|----------|-----------------------------------------------|--------------------------------------------------|
| app-name              | Yes      |                                               | Application name                                 |
| build-args            | No       |                                               | Additional Docker build args separated by semicolon (or newline), e.g. `ARG1=value1;ARG2=value2` |
| build-context         | No       | .                                             | Build context for docker build                   |
| cr-host               | No       | docker.io                                     | Container registry hostname                      |
| cr-login              | No       | providus                                      | Username for container registry                  |
| debug                 | No       | false                                         | Enable debug mode                                |
| dockerfile            | No       | Dockerfile                                    | Path to Dockerfile                               |
| env-name              | No       | dev                                           | Environment name                                 |
| image-name            | Yes      |                                               | Name of the image, e.g. `quay.io/providus/tenant-service` or `providus/tenant-service` |
| runner-label          | No       | ubuntu-24.04                                  | Runner label                                     |
| scan-security         | No       |                                               | Enable image/code vulnerability scanning by selecting severity levels, e.g. `HIGH,CRITICAL` or `MEDIUM,HIGH,CRITICAL` |
| sonar-host            | No       | https://sonarqube.infra.providus.rs/          | SonarQube server address                         |
| sonar-root            | No       | .                                             | Root directory for Sonar scanner (location of `sonar-project.properties`) |
| sonar-scanner-version | No       | 8.5.0.16571                                   | Sonar scanner version (generic scan only)        |
| tag-suffix            | No       | (empty)                                       | Suffix added to the image tag, e.g. `-SEED` results in: `providus/tenant-service:1.0-abc1234-SEED` |
| test-report-path      | No       | (empty)                                       | Path to test report files; test report is published only when set, e.g. `target/surefire-reports/**/TEST-*.xml` |
| test-report-type      | No       | (empty)                                       | Type of test report files (`dorny/test-reporter` reporter), e.g. `java-junit`; for `test-report-path` and `test-target` |
| test-target           | No       | (empty)                                       | Dockerfile stage with the test results; runs the tests before the image build, see below |
| test-report-name      | No       | Test report                                   | Name of the published report (check run) for `test-target` |
| coverage-artifact     | No       | (empty)                                       | Coverage artifact to restore (to the paths the tests wrote it to) before the SonarQube scan; use `test.yaml`'s `coverage-artifact` output |

## Outputs

| Name      | Description                                |
|-----------|--------------------------------------------|
| image-tag | Built image tag (`<version>-<short sha>`, without `tag-suffix`) |

## Secrets

| Name         | Required | Description                                       |
|--------------|----------|---------------------------------------------------|
| cr-pass      | Yes      | Registry token                                    |
| sonar-token  | No       | SonarQube token; when set, the code scan is run   |

## Usage

Call this workflow from another workflow using `workflow_call` and provide the required inputs and secrets.

Example:

```yaml
jobs:
  build:
    uses: shared-github/.github/workflows/build.yaml@main
    with:
      image-name: providus/tenant-service
      app-name: tenant-service
      scan-security: HIGH,CRITICAL
      build-args: "ARG1=value1;ARG2=value2"
      test-report-path: target/surefire-reports/**/TEST-*.xml
      test-report-type: java-junit
    secrets:
      cr-pass: ${{ secrets.CR_PASS }}
      sonar-token: ${{ secrets.SONAR_TOKEN }}
```

## Tests in the Dockerfile (`test-target`)

The tests run inside the image build, in the same environment as the service, and the dependencies are installed once for both. The Dockerfile gets a `test` stage that runs the tests and a `FROM scratch` stage that holds only the results, in this layout:

| Path         | Content                                                                 |
|--------------|-------------------------------------------------------------------------|
| `/exit-code` | Exit status of the test command (required)                              |
| `/reports/`  | Test reports, published with `test-report-type` (`**/*.xml`)            |
| `/coverage/` | Coverage reports, restored into `sonar-root` (same relative paths) for the SonarQube scan |

The `build` job builds `test-target` with `--output type=local`, publishes the reports, uploads the coverage and fails if `exit-code` is not `0`. The image build that follows uses the same builder and reuses all shared layers. The tests are not in the image as long as the service stage is the **last** stage (the default target) and does not copy from `test`.

```dockerfile
FROM python:3.11-slim AS base
# ... dependencies and application code

FROM base AS test
COPY tests/ ./tests/
# Record the exit code instead of failing the RUN, so the reports are still exported.
RUN mkdir -p /out/reports /out/coverage \
  && { pytest tests/unit --junitxml=/out/reports/junit.xml --cov=. --cov-report=xml:/out/coverage/coverage.xml; \
       echo $? > /out/exit-code; }

FROM scratch AS test-results
COPY --from=test /out /

FROM base AS runtime          # last stage: the image that is pushed
CMD ["uvicorn", "main:app"]
```

```yaml
jobs:
  build:
    uses: shared-github/.github/workflows/build.yaml@main
    permissions:
      contents: read
      checks: write           # publishes the test report
      pull-requests: write    # SonarQube quality gate comment
    with:
      image-name: providus/tenant-api
      app-name: tenant-api
      dockerfile: services/api/Dockerfile
      sonar-root: services/api
      test-target: test-results
      test-report-type: python-xunit
      test-report-name: Unit tests
    secrets:
      cr-pass: ${{ secrets.CR_PASS }}
      sonar-token: ${{ secrets.SONAR_TOKEN }}
```

With `sonar.python.coverage.reportPaths=coverage.xml` in `services/api/sonar-project.properties`. Run the same locally with `docker buildx build --target test-results --output type=local,dest=test-output -f services/api/Dockerfile .`

# Test Workflow (`test.yaml`)

For containerized services, prefer [tests in the Dockerfile](#tests-in-the-dockerfile-test-target). This reusable workflow runs unit tests on the runner, without building an image (libraries, repositories without a Dockerfile), so it can run on pull requests and gate `build.yaml` on pushes (`needs: test`). It works for any stack through `setup-command` / `test-command`; Python, Node.js and Java toolchains are installed on request.

## Main Steps

1. Checks out the repository.
2. For each of `python-version`, `node-version` and `java-version` that is set, installs that toolchain (`actions/setup-python`, `actions/setup-node`, `actions/setup-java`) with a dependency cache. A language whose version is empty gets no setup action; the runner's preinstalled toolchain is used as is.
3. In `working-directory`, runs `setup-command`, then `test-command`. A failing command fails the job.
4. If `coverage-report-path` is set, uploads the coverage report(s) as artifact `coverage-artifact` (kept 1 day), keeping their paths from the repository root, and returns the artifact name for `build.yaml`.
5. If `report-path` is set, publishes the test report with `dorny/test-reporter`, also when tests fail.

### Dependency caches

With a version set, the `*-cache` input picks the cache; `auto` detects it from files in `working-directory` (lockfiles also at the repository root). When nothing matches, the toolchain is installed without a cache instead of failing.

| Language | `auto` detects                                                     | Explicit values             |
|----------|--------------------------------------------------------------------|-----------------------------|
| Python   | `pip` when `requirements*.txt` or `pyproject.toml` exists          | `pip`, `none`               |
| Node.js  | `pnpm-lock.yaml` (only if `pnpm` is installed), `yarn.lock`, `package-lock.json` | `npm`, `yarn`, `pnpm`, `none` |
| Java     | `maven` for `pom.xml`, `gradle` for `*.gradle(.kts)`, `sbt` for `build.sbt` | `maven`, `gradle`, `sbt`, `none` |

## Inputs

| Name                  | Required | Default Value                                 | Description                                      |
|-----------------------|----------|-----------------------------------------------|--------------------------------------------------|
| test-command          | Yes      |                                               | Command that runs the tests, e.g. `pytest tests/unit --junitxml=test-results/junit.xml`, `npm test`, `mvn -B test` |
| setup-command         | No       | (empty)                                       | Command that installs test dependencies, e.g. `pip install -r requirements.txt`, `npm ci` |
| working-directory     | No       | .                                             | Directory where the commands run, relative to the repository root |
| python-version        | No       | (empty)                                       | Python version to install, e.g. `3.11`; empty: no setup action |
| python-cache          | No       | auto                                          | Python dependency cache, see above               |
| node-version          | No       | (empty)                                       | Node.js version to install, e.g. `22`; empty: no setup action |
| node-cache            | No       | auto                                          | Node.js dependency cache, see above              |
| java-version          | No       | (empty)                                       | Java version to install, e.g. `21`; empty: no setup action |
| java-distribution     | No       | temurin                                       | Java distribution for `actions/setup-java`       |
| java-cache            | No       | auto                                          | Java dependency cache, see above                 |
| report-path           | No       | (empty)                                       | Test report relative to `working-directory` (glob allowed); published when set |
| report-type           | No       | (empty)                                       | `dorny/test-reporter` reporter, e.g. `python-xunit`, `jest-junit`, `java-junit` |
| report-name           | No       | Test report                                   | Name of the published report (check run)         |
| coverage-report-path  | No       | (empty)                                       | Coverage report(s) relative to `working-directory`, one path or glob per line, e.g. `coverage.xml`, `coverage/lcov.info`, `**/target/site/jacoco/jacoco.xml` |
| coverage-artifact     | No       | coverage                                      | Artifact name for the coverage report; make it unique when one run tests several services |
| runner-label          | No       | ubuntu-24.04                                  | Runner label                                     |

## Outputs

| Name              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| coverage-artifact | Name of the uploaded coverage artifact (empty without `coverage-report-path`); pass to `build.yaml` |

## Permissions

Publishing the test report creates a check run and needs `checks: write`. If the organization's default `GITHUB_TOKEN` is read-only, grant it on the calling job (see below). A called workflow cannot raise its own permissions.

## Usage

Python tests gating the build, with coverage in SonarQube (monorepo service in `services/api`):

```yaml
jobs:
  test:
    uses: shared-github/.github/workflows/test.yaml@main
    permissions:
      contents: read
      checks: write
    with:
      python-version: "3.11"
      working-directory: services/api
      setup-command: pip install -r requirements.txt
      test-command: pytest tests/unit -q --junitxml=test-results/junit.xml --cov=. --cov-report=xml:coverage.xml
      report-path: test-results/junit.xml
      report-type: python-xunit
      coverage-report-path: coverage.xml
      coverage-artifact: coverage-tenant-api
  build:
    needs: test
    uses: shared-github/.github/workflows/build.yaml@main
    with:
      image-name: providus/tenant-api
      app-name: tenant-api
      dockerfile: services/api/Dockerfile
      sonar-root: services/api
      coverage-artifact: ${{ needs.test.outputs.coverage-artifact }}
    secrets:
      cr-pass: ${{ secrets.CR_PASS }}
      sonar-token: ${{ secrets.SONAR_TOKEN }}
```

Add `sonar.python.coverage.reportPaths=coverage.xml` to `services/api/sonar-project.properties` (paths there are relative to `sonar-root`).

Node.js (Jest) on pull requests; needs the `jest-junit` package for the JUnit report:

```yaml
on: pull_request

jobs:
  test:
    uses: shared-github/.github/workflows/test.yaml@main
    permissions:
      contents: read
      checks: write
    with:
      node-version: "22"
      working-directory: services/gateway
      setup-command: npm ci
      test-command: npx jest --ci --coverage --reporters=default --reporters=jest-junit
      report-path: junit.xml
      report-type: jest-junit
      coverage-report-path: coverage/lcov.info
```

For SonarQube: `sonar.javascript.lcov.reportPaths=coverage/lcov.info`.

Java (Maven, multi-module with JaCoCo):

```yaml
jobs:
  test:
    uses: shared-github/.github/workflows/test.yaml@main
    permissions:
      contents: read
      checks: write
    with:
      java-version: "21"
      test-command: mvn -B verify -DskipITs
      report-path: "**/target/surefire-reports/TEST-*.xml"
      report-type: java-junit
      coverage-report-path: "**/target/site/jacoco/jacoco.xml"
```

For Java, `build.yaml` runs `mvn verify` with the SonarQube plugin itself, which runs the tests again and collects JaCoCo coverage on its own. `test.yaml` is then mainly an early gate and a pull request check; the coverage hand-off is not needed.

# Deploy Workflow (`deploy.yaml`)

This reusable GitHub Actions workflow deploys applications using ArgoCD. It updates the image tag in ArgoCD applications and supports both single-source and multi-source application configurations.

## Main Steps

1. **Deploy**: Downloads the ArgoCD CLI binary and updates the application image tag in ArgoCD.
   - Finds all ArgoCD apps matching `<tenant>--<app-name>--<env-name>*`.
   - Detects if the application has multiple sources and applies the appropriate configuration (`--source-position 1` for multi-source apps).
   - Updates the `image.tag` parameter.
   - Runs in the GitHub environment `env-name`, using the app's first external URL (if any) as the environment URL.

## Inputs

| Name              | Required | Default Value | Description                    |
|-------------------|----------|---------------|--------------------------------|
| app-name          | Yes      |               | Application name               |
| argocd-host       | Yes      |               | ArgoCD hostname                |
| argocd-version    | No       | 2.14.11       | ArgoCD binary version          |
| debug             | No       | false         | Enable debug output            |
| env-name          | No       | dev           | Environment name               |
| image-tag         | Yes      |               | Image tag to deploy            |
| runner-label      | No       | ubuntu-slim   | Runner label                   |
| tenant            | Yes      |               | Tenant name                    |

## Secrets

| Name           | Required | Description       |
|----------------|----------|-------------------|
| argocd-token   | Yes      | ArgoCD token      |

## Usage

Call this workflow from another workflow using `workflow_call`:

```yaml
jobs:
  deploy:
    uses: shared-github/.github/workflows/deploy.yaml@main
    with:
      argocd-host: your-argocd.example.com
      tenant: your-tenant
      app-name: your-app
      image-tag: "1.0.0-abc1234"
    secrets:
      argocd-token: ${{ secrets.ARGOCD_TOKEN }}
```
