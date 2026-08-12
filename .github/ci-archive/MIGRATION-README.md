# Jenkins to GitHub Actions Migration Report

This directory archives the original Jenkins pipeline definitions that have been
migrated to GitHub Actions workflows. The archived files are kept for reference
only and are no longer executed.

## 1. Migration Summary

| Original Jenkins file | Pipeline type | New GitHub Actions workflow |
| --- | --- | --- |
| `Jenkinsfile` (repo root) | Scripted (`node('node') { ... }`) | `.github/workflows/nodejs-build-deploy.yml` |
| `sonarqubegradle/Jenkinsfile` | Scripted (`node { ... }`) | `.github/workflows/sonarqube-gradle.yml` |

Archived copies:

- `.github/ci-archive/Jenkinsfile`
- `.github/ci-archive/sonarqubegradle/Jenkinsfile`

No Jenkins shared libraries (`@Library` / `vars/` functions) were referenced by
either pipeline, so no shared library expansion was required.

## 2. Stage Mapping

### `Jenkinsfile` → `nodejs-build-deploy.yml`

| Jenkins stage / step | GitHub Actions equivalent |
| --- | --- |
| `node('node')` | `runs-on: ubuntu-latest` + `actions/setup-node` |
| `stage('Checkout')` / `checkout scm` | `actions/checkout` |
| `stage('Install Dependencies')` (`node -v`, `npm -v`, `npm install`) | `run:` step with `NODE_ENV: development` |
| `stage('Test')` (`npm test`) | `run:` step with `NODE_ENV: test` |
| `publishTestResults testResultsPattern: 'test-results.xml'` | `actions/upload-artifact` (`test-results`), `if: always()` |
| `stage('Build')` (`npm run build`) | `run:` step with `NODE_ENV: production` |
| `archiveArtifacts artifacts: 'dist/**/*'` | `actions/upload-artifact` (`dist`) |
| `stage('Build Docker')` (`docker build`/`docker tag`) | `docker/setup-buildx-action` + `docker/build-push-action` |
| `stage('Deploy')` (`docker push`) | `docker/login-action` + `push: true` on `docker/build-push-action` |
| `stage('Deploy')` (`kubectl set image`) | `run:` step using the `KUBE_CONFIG` secret |
| `stage('Cleanup')` (`npm prune`, `docker system prune`) | `run:` step with `if: always()` |
| `try { } catch (err) { currentBuild.result = "FAILURE"; throw err }` | Implicit — a failing step fails the job by default |

### `sonarqubegradle/Jenkinsfile` → `sonarqube-gradle.yml`

| Jenkins stage / step | GitHub Actions equivalent |
| --- | --- |
| `node` | `runs-on: ubuntu-latest` + `actions/setup-java` + `gradle/actions/setup-gradle` |
| `stage('Checkout')` | `actions/checkout` with `fetch-depth: 0` (required for accurate Sonar analysis) |
| `stage('Build')` (`./gradlew clean build`) | `run:` step |
| `stage('Test')` (`./gradlew test`) | `run:` step |
| `publishTestResults testResultsPattern: 'build/test-results/test/*.xml'` | `actions/upload-artifact` (`gradle-test-results`), `if: always()` |
| `withSonarQubeEnv('SonarQube')` + `./gradlew sonarqube` | `run:` step with `SONAR_HOST_URL` / `SONAR_TOKEN` env from secrets |
| `timeout(time: 10, unit: 'MINUTES') { waitForQualityGate() }` | `SonarSource/sonarqube-quality-gate-action` with `timeout-minutes: 10` |
| `stage('Package')` (`./gradlew bootJar`) | `run:` step |
| `archiveArtifacts artifacts: 'build/libs/*.jar'` | `actions/upload-artifact` (`jars`) |
| `docker.build(...)` + `docker.withRegistry(...)` + `image.push()` | `docker/setup-buildx-action`, `docker/login-action`, `docker/build-push-action` |

## 3. Environment Variable Mapping

| Jenkins | GitHub Actions |
| --- | --- |
| `${BUILD_NUMBER}` | `${{ github.run_number }}` (exposed as `BUILD_NUMBER`) |
| `env.NODE_ENV` (per stage) | Step-level `env: NODE_ENV:` |
| `currentBuild.result` | Native job status / `if: always()`, `if: success()`, `if: failure()` |

## 4. Required Secrets

Configure these under **Settings → Secrets and variables → Actions → Secrets**:

| Secret | Used by | Jenkins origin |
| --- | --- | --- |
| `DOCKER_REGISTRY_USERNAME` | both workflows | `docker-registry-credentials` (username/password credential) |
| `DOCKER_REGISTRY_PASSWORD` | both workflows | `docker-registry-credentials` (username/password credential) |
| `KUBE_CONFIG` | `nodejs-build-deploy.yml` | Jenkins agent-provided `kubectl` configuration (base64-encoded kubeconfig) |
| `SONAR_HOST_URL` | `sonarqube-gradle.yml` | `withSonarQubeEnv('SonarQube')` server configuration |
| `SONAR_TOKEN` | `sonarqube-gradle.yml` | `withSonarQubeEnv('SonarQube')` server credential |

## 5. Required Variables

Configure these under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Default | Description |
| --- | --- | --- |
| `DOCKER_REGISTRY` | none (`registry.example.com` in the Sonar workflow) | Container registry hostname. Must be set for image push to work. |
| `IMAGE_NAME` | `myapp` | Image name used by `nodejs-build-deploy.yml`. |
| `SONAR_APP_IMAGE_NAME` | `my-app` | Image name used by `sonarqube-gradle.yml`. |

## 6. Actions Used

All actions are from verified publishers and pinned to commit SHAs:

| Action | Version |
| --- | --- |
| `actions/checkout` | `v7.0.1` |
| `actions/setup-node` | `v7.0.0` |
| `actions/setup-java` | `v5.7.0` |
| `actions/upload-artifact` | `v7.0.1` |
| `gradle/actions/setup-gradle` | `v6.3.0` |
| `docker/setup-buildx-action` | `v4.2.0` |
| `docker/login-action` | `v4.6.0` |
| `docker/build-push-action` | `v7.3.0` |
| `SonarSource/sonarqube-quality-gate-action` | `v1.2.1` |

## 7. Validation

Both workflows were validated with `actionlint` (v1.7.7) and passed with no
errors.

## 8. Manual Follow-Up

- Create the secrets and variables listed above before the first run.
- Add a `Dockerfile` at the repository root if one is not already present — both
  pipelines assumed one existed on the Jenkins agent.
- Image pushes and the Kubernetes deployment are skipped on `pull_request`
  events; adjust the `if:` conditions if a different policy is required.
- Adjust `node-version` (currently `20`) and `java-version` (currently `17`) to
  match the versions previously provided by the Jenkins agents.
- Consider adding a GitHub Environment with required reviewers for the deploy
  step to replicate any Jenkins approval gates.
