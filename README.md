# Build & Deploy Reusable Workflow (shared.yaml)

> [!WARNING]
> **`shared.yaml` is deprecated and will be removed in a few months.** It receives no new features; for example, unit tests in the Dockerfile (`build.yaml`'s `test-target`) are not available through it.
> Call the workflows directly instead and chain them with `needs:`:
>
> ```yaml
> jobs:
>   build:
>     uses: providus/shared-github/.github/workflows/build.yaml@<tag>
>     with: { ... }      # same build inputs as shared.yaml, plus e.g. test-target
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

This reusable GitHub Actions workflow builds, scans, and pushes Docker images for containerized applications. Project type is detected from files in `project-root` (default: `build-context`). For a service in a monorepo built from the repository root, set `project-root` to the service's folder, or the root's files decide (e.g. a root `package.json` makes every service "Node.js" with the root's version).

| Type    | Detected via                 | Version source                    | Framework version (`FRAMEWORK_VERSION` build arg) |
|---------|------------------------------|-----------------------------------|---------------------------------------------------|
| .NET    | `*.sln` or `*.csproj`        | `.version` file                   | Highest `<TargetFramework(s)>` in `*.*proj` / `*.props` |
| Node.js | `package*.json`              | `version` in `package.json`       |                                                   |
| Java    | `pom*.xml`                   | `<version>` in `pom.xml`          | `<java.version>` property in `pom.xml`            |
| Python  | `requirements*.txt` or `pyproject.toml` | `.version` file        |                                                   |
| PHP     | `composer*.json`             | `version` in `composer.json`      |                                                   |
| Unknown | anything else (e.g. Go)      | `.version` file                   |                                                   |

When the type's own file has no version, `<project-root>/.version` is used, then `sonar.projectVersion` from `<sonar-root>/sonar-project.properties`; the `version` input overrides all of them. No version at all fails the build, unless the `tag` input is set. A tag that does not change between commits is overwritten, and a deploy of the same tag does not roll the app out. The SonarQube project key is read from `sonar.projectKey` in `<sonar-root>/sonar-project.properties`, or for .NET from `SonarQube.Analysis.xml`.

## Main Steps

1. **build**: Detects the project type, version and Sonar project key (outputs for **scan-code**). If `test-target` is set, runs the tests in the Dockerfile (see [Tests in the Dockerfile](#tests-in-the-dockerfile-test-target)); failing tests stop the job before the image is built. Builds the image with buildx (passing `FRAMEWORK_VERSION` and any `build-args`) and pushes it straight to the registry. With `scan-security`, the image is written to a tar file instead, scanned with Trivy (filesystem: vulnerabilities + secrets; image: vulnerabilities) at the given severities, the findings go to the job summary (cut at 1000 kB; the step's log then has all of them), and then it is pushed. With `push: false` the image is built (and scanned) but not pushed, e.g. for pull requests. One build per app and ref runs at a time.
2. **scan-code**: Runs only when `sonar-token` is provided, after **build** (also when build failed), so it can use coverage from `test-target`. Restores the coverage from `test-target`, sets up Java 21 and runs the SonarQube scan from `sonar-root`:
   - .NET: `dotnet-sonarscanner`
   - Java: `sonar-maven-plugin` via `mvn verify`
   - Others: `sonarqube-scan-action` using `sonar-scanner-version`

   Then fetches and prints the quality gate result and, if `test-report-path` is set, publishes the unit test report to the job summary.

## Inputs

| Name                  | Required | Default Value                                 | Description                                      |
|-----------------------|----------|-----------------------------------------------|--------------------------------------------------|
| app-name              | Yes      |                                               | Application name                                 |
| build-args            | No       |                                               | Additional Docker build args separated by semicolon (or newline), e.g. `ARG1=value1;ARG2=value2` |
| build-context         | No       | .                                             | Build context for docker build                   |
| project-root          | No       | (`build-context`)                             | Where the project type and version are detected; set it for a monorepo service, e.g. `services/api` |
| version               | No       | (detected)                                    | Image version; overrides the detected one        |
| cr-host               | No       | docker.io                                     | Container registry hostname                      |
| cr-login              | No       | providus                                      | Username for container registry                  |
| debug                 | No       | false                                         | Print extra diagnostics (local images, disk usage) |
| tag                   | No       | (`<version>-<short sha>`)                     | Image tag to use instead of the generated one; `tag-suffix` is still added. With it, no version is required |\n| dockerfile            | No       | Dockerfile                                    | Path to Dockerfile                               |
| env-name              | No       | dev                                           | Not used by the build; accepted so callers can pass the same value to build and deploy |
| image-name            | Yes      |                                               | Name of the image, e.g. `quay.io/providus/tenant-service` or `providus/tenant-service` |
| runner-label          | No       | ubuntu-24.04                                  | Runner label                                     |
| scan-security         | No       |                                               | Enable image/code vulnerability scanning by selecting severity levels, e.g. `HIGH,CRITICAL` or `MEDIUM,HIGH,CRITICAL` |
| sonar-host            | No       | https://sonarqube.infra.providus.rs/          | SonarQube server address                         |
| sonar-root            | No       | .                                             | Root directory for Sonar scanner (location of `sonar-project.properties`) |
| sonar-scanner-version | No       | 8.5.0.16571                                   | Sonar scanner version (generic scan only)        |
| push                  | No       | true                                          | Push the image; `false` only builds (and scans) it. `image-tag` is still set |
| tag-suffix            | No       | (empty)                                       | Suffix added to the image tag, e.g. `-SEED` results in: `providus/tenant-service:1.0-abc1234-SEED` |
| test-report-path      | No       | (empty)                                       | Path to test report files; test report is published only when set, e.g. `target/surefire-reports/**/TEST-*.xml` |
| test-report-type      | No       | (empty)                                       | Type of test report files (`dorny/test-reporter` reporter), e.g. `java-junit`; for `test-report-path` and `test-target` |
| test-target           | No       | (empty)                                       | Dockerfile stage with the test results; runs the tests before the image build, see below |
| test-report-name      | No       | Test report                                   | Title of the test report on the run's Summary page, for `test-target` |

## Outputs

| Name      | Description                                |
|-----------|--------------------------------------------|
| image-tag | Built image tag (`tag`, else `<version>-<short sha>`; without `tag-suffix`) |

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

The `build` job builds `test-target` with `--output type=local`, publishes the reports to the job summary (the run's Summary page), uploads the coverage and fails if `exit-code` is not `0`. The image build that follows uses the same builder and reuses all shared layers. The tests are not in the image as long as the service stage is the **last** stage (the default target) and does not copy from `test`.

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

# Deploy Workflow (`deploy.yaml`)

This reusable GitHub Actions workflow deploys applications using ArgoCD. It updates the image tag in ArgoCD applications and supports both single-source and multi-source application configurations.

## Main Steps

1. **Deploy**: Downloads the ArgoCD CLI binary, checks it against the release's `cli_checksums.txt`, and updates the application image tag in ArgoCD.
   - Finds the ArgoCD apps named `<tenant>--<app-name>--<env-name>` or `<tenant>--<app-name>--<env-name>--<suffix>`. **Fails if there is none**, instead of passing without deploying.
   - Detects if the application has multiple sources and applies the appropriate configuration (`--source-position 1` for multi-source apps).
   - Updates the `image.tag` parameter.
   - Waits up to `wait-timeout` seconds for each app to be synced and healthy (`argocd app wait --sync --health`); a timeout fails the job.
   - One deploy per tenant, app and environment runs at a time.
   - Runs in the GitHub environment `env-name`, or `<env-name>/<app-name>` (for example `dev/web`) when `monorepo` is `true`, using the app's first external URL (if any) as the environment URL. GitHub keeps one active deployment per environment: in a repository that deploys several apps to one environment, it would show only the app deployed last, so such repositories should set `monorepo: true`.

## Inputs

| Name              | Required | Default Value | Description                    |
|-------------------|----------|---------------|--------------------------------|
| app-name          | Yes      |               | Application name               |
| argocd-host       | Yes      |               | ArgoCD hostname                |
| argocd-version    | No       | 2.14.11       | ArgoCD binary version          |
| debug             | No       | false         | Enable debug output (shell trace, argocd debug log) |
| env-name          | No       | dev           | Environment name               |
| monorepo          | No       | false         | Several apps in one repository: GitHub environment `<env-name>/<app-name>` instead of `env-name` |
| image-tag         | Yes      |               | Image tag to deploy            |
| runner-label      | No       | ubuntu-slim   | Runner label                   |
| wait-timeout      | No       | 600           | Seconds to wait for sync and health per app; `0` skips the wait |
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
