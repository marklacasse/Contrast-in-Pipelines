# Contrast Security + Jenkins Integration Guide

## Overview

This document covers how to integrate Contrast Security into a Jenkins pipeline, from initial plugin setup through enriched session metadata, automated vulnerability lifecycle management, and auto-verification of fixed findings. The goal is to make Contrast a native part of the build process rather than a manual, disconnected activity.

---

## Prerequisites

- Contrast Organization Admin role (required for all integration setup)
- Jenkins 2.60.3 or later with an existing pipeline configured
- Contrast API key, service key, URL, and Organization ID (found under **User Settings > Profile > Your Keys**)
- Agent version minimums for auto-verification (if used):
  - Java 3.7.3.14895 / .NET Framework 20.4.1 / .NET Core 1.0
  - Node.js 2.11.0 / Python 3.4.0 / Ruby 3.8.4

---

## Step 1: Install and Connect the Contrast Jenkins Plugin

1. In the Jenkins dashboard, go to **Manage Jenkins > Manage Plugins**.
2. Under the **Installed** tab, enable the **Contrast Continuous Application Security** plugin.
3. Navigate to **Manage Jenkins > Configure System** and locate the **Contrast Connections** section.
4. Enter your Contrast credentials:
   - Username (your Contrast account email)
   - API Key, Service Key, Contrast URL, Organization ID
5. Choose how to mark a vulnerable build: `Failure`, `Unstable`, `Success`, `Not_built`, or `Aborted`.
6. Optionally check **Apply this vulnerable build result when Jenkins encounters an error with Contrast** to fail jobs when Contrast is unreachable.
7. Click **Test Contrast Connection** to verify authentication.

> **Note:** A [Job Outcome Policy](https://docs.contrastsecurity.com/en/define-a-job-outcome-policy.html) defined in Contrast overrides any job-level or system-level security controls set in Jenkins.

---

## Integration Points

The following sections describe each point in the Jenkins pipeline where Contrast can be introduced, what it does there, and what you get out of it. See the companion file `contrast-jenkins-pipeline.svg` for a visual overview of how the pipeline stages map to each integration point.

![overview](contrast-jenkins-pipeline.svg)

---

### Integration Point 1: Agent Delivery

**Where it fits:** Before the application runs in any environment where IAST security scanning is needed. This step happens outside the Jenkins pipeline itself in most cases. The pipeline simply needs to result in an instrumented runtime. How the agent gets there depends on your deployment model.

There are three primary delivery approaches. They are not mutually exclusive. Some organizations use the Jenkins plugin in dev and the Kubernetes Operator in QA and production, for example.

---

#### Option A: Jenkins Plugin (`contrastAgent` step)

The Contrast Jenkins plugin can download the agent directly from the Contrast platform at pipeline runtime and place it in the workspace. This is the most tightly Jenkins-coupled approach and works well when the pipeline itself is responsible for building and launching the application in a non-containerized or VM-based environment.

```groovy
stage('Download Contrast Agent') {
    contrastAgent profile: 'ContrastConnection',
                  outputDirectory: env.WORKSPACE,
                  agentType: 'Java'
}
```

| Parameter | Required | Description |
|---|---|---|
| `profile` | Yes | Name of the Contrast connection profile defined in Jenkins |
| `outputDirectory` | Yes | Where to write the agent, typically `env.WORKSPACE` |
| `agentType` | Yes (if no `applicationId`) | `Java`, `.NET`, `.NET_Core`, `Node`, `Ruby`, `Python` |

The agent is then referenced at application startup via the `-javaagent` flag or equivalent (see Integration Point 2).

**Best for:** Pipelines that build and run the application directly on a Jenkins agent or a provisioned VM, where the pipeline has direct control over how the JVM or runtime is launched.

---

#### Option B: Baked into the Docker Image

The agent is added to the container image during the Docker build step in the pipeline. The `Dockerfile` fetches the agent from the Contrast platform (or from an internal artifact repository) and places it at a known path inside the image. The application entrypoint then references it at startup.

```dockerfile
FROM eclipse-temurin:17-jre

ARG CONTRAST_VERSION=latest
RUN curl -L -o /opt/contrast/contrast.jar \
    https://repository.sonatype.org/service/local/artifact/maven/redirect?r=central-proxy&g=com.contrastsecurity&a=contrast-agent&v=${CONTRAST_VERSION}

COPY target/your-application.jar /app/app.jar

ENTRYPOINT ["java", \
  "-javaagent:/opt/contrast/contrast.jar", \
  "-jar", "/app/app.jar"]
```

Session metadata is passed at container startup through environment variables set in the Jenkins pipeline (see Integration Point 2), not baked into the image itself, so the same image can be reused across builds with different metadata.

```groovy
stage('Run Instrumented Container') {
    steps {
        sh """
            docker run -d \
              -e CONTRAST__APPLICATION__SESSION_METADATA="\
buildNumber=${BUILD_NUMBER},\
branchName=${GIT_BRANCH},\
committer=${GIT_COMMITTER_NAME},\
commitHash=${GIT_COMMIT}" \
              your-image:${BUILD_NUMBER}
        """
    }
}
```

**Best for:** Containerized applications where the pipeline produces a Docker image and deploys it to a test environment. Keeps the agent version pinned to the image build, which is predictable but requires a rebuild to update the agent.

---

#### Option C: Kubernetes Operator (Runtime Injection)

The Contrast Agent Operator runs inside the cluster and automatically injects the agent into pods at runtime, with no image changes required. Operator installation and cluster-level configuration is an infrastructure concern outside the pipeline. See the [Contrast Agent Operator documentation](https://docs.contrastsecurity.com/en/agent-operator.html) for setup details.

From the pipeline's perspective, there are two responsibilities:

**1. Label the Deployment to trigger injection.** The `contrast-agent: java` label on the Deployment manifest is all that is needed to opt a workload into instrumentation:

```yaml
# k8s/deployment.yaml
metadata:
  labels:
    app: my-app
    contrast-agent: java    # triggers operator injection
```

**2. Inject session metadata at deploy time.** Build-specific values belong in the pipeline deploy step, not in cluster config. Pass them as `CONTRAST__APPLICATION__SESSION_METADATA` via Kustomize or Helm when the manifest is applied.

**Kustomize** -- base manifest carries the label; the overlay patches in the metadata:

```yaml
# k8s-kustomize/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
namespace: apps
images:
  - name: my-org/my-app
    newTag: "${BUILD_NUMBER}"
patches:
  - patch: |-
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value:
          name: CONTRAST__APPLICATION__SESSION_METADATA
          value: "buildNumber=${BUILD_NUMBER},branchName=${GIT_BRANCH},committer=${GIT_COMMITTER_NAME},commitHash=${GIT_COMMIT}"
    target:
      kind: Deployment
      name: my-app
```

```groovy
stage('Deploy to Kubernetes') {
    steps {
        sh """
            export BUILD_NUMBER=${BUILD_NUMBER}
            export GIT_BRANCH=${GIT_BRANCH}
            export GIT_COMMITTER_NAME=${GIT_COMMITTER_NAME}
            export GIT_COMMIT=${GIT_COMMIT}
            envsubst < k8s-kustomize/overlays/dev/kustomization.yaml | kubectl apply -k -
        """
    }
}
```

**Helm** -- pass metadata as a chart value at deploy time:

```groovy
stage('Deploy to Kubernetes') {
    steps {
        sh """
            helm upgrade --install my-app ./charts/my-app \
              --set contrast.sessionMetadata="\
buildNumber=${BUILD_NUMBER},\
branchName=${GIT_BRANCH},\
committer=${GIT_COMMITTER_NAME},\
commitHash=${GIT_COMMIT}"
        """
    }
}
```

With the deployment template referencing the value:

```yaml
env:
  - name: CONTRAST__APPLICATION__SESSION_METADATA
    value: {{ .Values.contrast.sessionMetadata | quote }}
```

**Best for:** Teams deploying to Kubernetes who want agent injection without modifying application images. The pipeline only needs to label the Deployment and supply session metadata at deploy time.

---

### Integration Point 2: Application Instrumentation with Session Metadata

**Where it fits:** The deploy or startup stage, when the application is launched in its runtime environment (dev, QA, staging).

**What it does:** Attaches the Contrast agent to the running application and stamps each session with contextual metadata pulled directly from Jenkins and Git environment variables. This context is what makes vulnerability tracking meaningful: every finding Contrast reports is tied back to a specific build and the person who committed the code.

Without session metadata, vulnerabilities from different builds and branches accumulate in the console as an undifferentiated list with no way to tell when something appeared, whether it has been fixed in a newer build, or who to route it to.

```groovy
stage('Deploy with Contrast Instrumentation') {
    steps {
        sh """
            java -javaagent:${WORKSPACE}/contrast.jar \
                 -Dcontrast.application.session_metadata="\
buildNumber=${BUILD_NUMBER},\
branchName=${GIT_BRANCH},\
committer=${GIT_COMMITTER_NAME},\
commitHash=${GIT_COMMIT},\
repository=${GIT_URL}" \
                 -jar target/your-application.jar &
            echo \$! > app.pid
        """
    }
}
```

**Available metadata fields:**

| Field | Key | Jenkins/Git Variable |
|---|---|---|
| Build Number | `buildNumber` | `$BUILD_NUMBER` |
| Branch Name | `branchName` | `$GIT_BRANCH` |
| Committer | `committer` | `$GIT_COMMITTER_NAME` |
| Commit Hash | `commitHash` | `$GIT_COMMIT` |
| Repository | `repository` | `$GIT_URL` |
| Git Tag | `gitTag` | (set from your tagging step) |
| Version | `version` | (set from your versioning scheme) |
| Test Run | `testRun` | (optional label for the test suite) |

> **Format requirement:** The metadata string must be RFC 2253 compliant, comma-separated `key=value` pairs. Avoid special characters (`,` `+` `"` `\` `<` `>` `;`) and no leading/trailing spaces or `#`.

**YAML alternative** (if you manage Contrast config via `contrast_security.yaml`):

```yaml
application:
  session_metadata: "buildNumber=${BUILD_NUMBER},branchName=${GIT_BRANCH},committer=${GIT_COMMITTER_NAME}"
```

---

### Integration Point 3: Application Testing

**Where it fits:** After the application is running with the agent attached.

**What it does:** This is where Contrast observes behavior. As the application is exercised through end-to-end tests, integration tests, QA testing, or automated test suites, the agent instruments real data flows and identifies behavioral vulnerabilities like SQL injection, XSS, and insecure deserialization that only manifest at runtime. The broader and more consistent the test coverage, the more Contrast can observe.

This stage represents wherever your team's application testing occurs in the pipeline. The Contrast agent is passive during this phase and simply observes traffic as tests run. No changes to your existing test tooling or process are required.

Consistent, repeatable test coverage across builds is also what makes auto-verification (Integration Point 5) reliable. If a route is exercised in every build, Contrast can confidently confirm when a vulnerability on that route has been fixed.

---

### Integration Point 4: Security Gate (`contrastVerification`)

**Where it fits:** As a post-test stage, before any promotion decision (for example, before merging to main, before deploying to QA, before releasing to production).

**What it does:** Queries Contrast for vulnerabilities found in the current build and fails or flags the Jenkins job if findings exceed defined thresholds. This is how you enforce that high-severity vulnerabilities do not advance through environments.

```groovy
stage('Contrast Security Gate') {
    steps {
        contrastVerification profile: 'ContrastConnection',
                             applicationId: 'your-app-uuid',
                             queryBy: 1,
                             severity: 'High',
                             count: 0
    }
}
```

**`queryBy` options** -- controls how the gate scopes its vulnerability query to the current build:

| Option | Query basis | Notes |
|---|---|---|
| `1` | `applicationId-${BUILD_NUMBER}` | Most common; directly correlates to session metadata `buildNumber` |
| `2` | `applicationId-${JOB_NAME}-${BUILD_NUMBER}` | Useful when multiple jobs instrument the same application |
| `3` | `startDate` (build timestamp) | Simplest to get started; no metadata required |
| `4` | Custom `APPVERSIONTAG` env variable | Most flexible; define your own version tag scheme |

**Additional parameters:**

| Parameter | Required | Description |
|---|---|---|
| `applicationName` + `agentType` | If no `applicationId` | Alternative to using the application UUID |
| `rule` | No | Scope the gate to a specific rule (e.g., `sql-injection`, `xss`) |
| `severity` | No | `Critical`, `High`, `Medium`, `Low`, defaults to All |
| `count` | No | Number of allowed findings before the gate triggers, defaults to 0 |

**Alternative: Direct Contrast API gate (Kubernetes / no Jenkins plugin)**

When deploying to Kubernetes or in environments where the Jenkins plugin is not available, the security gate can be implemented as a shell script using the Contrast REST API directly. This also allows independent thresholds per severity, for example zero tolerance on CRITICAL but allowing a limited number of HIGH findings. This is the approach used in Kubernetes-based pipelines where the plugin's `contrastVerification` step is not in play.

```groovy
stage('Contrast Security Gate') {
    steps {
        withCredentials([
            string(credentialsId: 'contrast-auth-header', variable: 'CONTRAST_AUTH'),
            string(credentialsId: 'contrast-api-key',     variable: 'CONTRAST_API_KEY'),
            string(credentialsId: 'contrast-org-id',      variable: 'CONTRAST_ORG_ID')
        ]) {
            sh '''#!/bin/bash
                set -e
                API_HOST="https://your-contrast-host"
                APP_NAME="my-app"
                BUILD_NUM="${BUILD_NUMBER}"
                CRITICAL_THRESHOLD=0
                HIGH_THRESHOLD=5

                APP_ID=$(curl -s -X GET \
                  "${API_HOST}/Contrast/api/ng/${CONTRAST_ORG_ID}/applications/name?filterText=${APP_NAME}" \
                  -H "Authorization: ${CONTRAST_AUTH}" \
                  -H "API-Key: ${CONTRAST_API_KEY}" \
                  -H "Accept: application/json" \
                  | grep -o '"app_id":"[^"]*"' | head -1 | sed 's/"app_id":"//;s/"//')

                CRITICAL_COUNT=$(curl -s -X GET \
                  "${API_HOST}/Contrast/api/ng/${CONTRAST_ORG_ID}/traces/${APP_ID}/quick?severities=CRITICAL&appVersionTags=${BUILD_NUM}&timestampFilter=FIRST&startDate=0" \
                  -H "Authorization: ${CONTRAST_AUTH}" \
                  -H "API-Key: ${CONTRAST_API_KEY}" \
                  | grep -B2 '"filterType":"OPEN"' | grep '"count"' | grep -o '[0-9]*')
                CRITICAL_COUNT=${CRITICAL_COUNT:-0}

                HIGH_COUNT=$(curl -s -X GET \
                  "${API_HOST}/Contrast/api/ng/${CONTRAST_ORG_ID}/traces/${APP_ID}/quick?severities=HIGH&appVersionTags=${BUILD_NUM}&timestampFilter=FIRST&startDate=0" \
                  -H "Authorization: ${CONTRAST_AUTH}" \
                  -H "API-Key: ${CONTRAST_API_KEY}" \
                  | grep -B2 '"filterType":"OPEN"' | grep '"count"' | grep -o '[0-9]*')
                HIGH_COUNT=${HIGH_COUNT:-0}

                echo "CRITICAL: ${CRITICAL_COUNT} (threshold: ${CRITICAL_THRESHOLD})"
                echo "HIGH:     ${HIGH_COUNT} (threshold: ${HIGH_THRESHOLD})"

                FAIL=""
                [ "$CRITICAL_COUNT" -gt "$CRITICAL_THRESHOLD" ] && FAIL="CRITICAL threshold exceeded. "
                [ "$HIGH_COUNT" -gt "$HIGH_THRESHOLD" ]         && FAIL="${FAIL}HIGH threshold exceeded."

                if [ -n "$FAIL" ]; then
                    echo "FAILED: $FAIL"
                    exit 1
                fi
                echo "PASSED: Security gate cleared."
            '''
        }
    }
}
```

> Note: The `appVersionTags` parameter in the API query corresponds to the `buildNumber` value from session metadata, which is why consistent session metadata (Integration Point 2) is a prerequisite for build-scoped gate queries.

---

### Integration Point 5: Session Close and Auto-Verification

**Where it fits:** At the end of the test stage, after tests complete and before the application shuts down. This is a direct API call to Contrast, not a Jenkins plugin step.

**What it does:** Signals to Contrast that a defined test session is complete. When Contrast receives this signal, it evaluates all vulnerabilities that were open going into the session against what was actually found during it. Any vulnerability that was not re-detected during the session, meaning the code path was exercised and the vulnerability was absent, is automatically moved to **Remediated - Auto-verified** status. If that vulnerability is found again in a future session, Contrast reopens it.

This is the mechanism for automatically closing fixed findings without manual review, and without deleting vulnerabilities (which destroys history and causes new IDs to be created in connected bug trackers).

> **This feature requires consistent, repeatable testing to be effective.** Session-based auto-verification works by confirming the absence of a vulnerability through actual test coverage. Contrast can only auto-verify a finding if the code path that triggered it was exercised during the session. If test coverage is inconsistent or incomplete from build to build, Contrast has no signal that the vulnerability is gone and will not auto-verify it. The value of this feature scales directly with the reliability of your test suite.

**To configure auto-verification in the Contrast platform:**

1. From the user menu, select **Policy management > Vulnerability management > Auto-verification tab**.
2. Select **Add policy** and name the policy.
3. Choose the vulnerability rules (severity levels or specific Assess rules) and applications to scope.
4. Select the environment(s): Development, QA, Production, or All.
5. Under **Trigger**, select **Auto-verify based on session or route**, then choose **Session-based auto-verification (recommended)**.
6. Save the policy.

**Closing the session from the Jenkins pipeline:**

After tests complete, add a pipeline step that calls the Contrast `SBAVRouteSession` API. Contrast credentials should be stored as Jenkins credentials and injected as environment variables.

```groovy
stage('Close Contrast Session') {
    steps {
        withCredentials([
            string(credentialsId: 'contrast-auth-header', variable: 'CONTRAST_AUTH'),
            string(credentialsId: 'contrast-api-key',     variable: 'CONTRAST_API_KEY')
        ]) {
            sh """
                curl --location --request POST \
                  'https://<YOUR-CONTRAST-HOST>/Contrast/api/ng/<ORG-UUID>/agent-sessions/sbav' \
                  --header 'Authorization: ${CONTRAST_AUTH}' \
                  --header 'API-Key: ${CONTRAST_API_KEY}' \
                  --header 'Content-Type: application/json' \
                  --data-raw '{
                      "appId": "<YOUR-APP-UUID>",
                      "metadata": [
                          {"label": "buildNumber", "value": "${BUILD_NUMBER}"},
                          {"label": "branchName", "value": "${GIT_BRANCH}"}
                      ]
                  }'
            """
        }
    }
}
```

**Alternative: close session by session ID and app ID** (simpler if you are not using metadata-based matching):

```json
{
    "sessionId": "0",
    "appId": "5b4960b3-a111-4f2a-bf24-7367be7c8302"
}
```

**Alternative: close by app name and language** (useful when the app UUID is not known at pipeline authoring time):

```json
{
    "appName": "MyJavaApp",
    "appLanguage": "JAVA"
}
```

> **Time-based auto-verification** is a complementary option for situations where session-based auto-verification is not feasible. It marks a vulnerability auto-verified after N days without detection, regardless of session signals. It is useful as a backstop for stale findings but is less precise. Use it alongside session-based verification, not as a replacement. Tune the window per environment: shorter (7-14 days) in dev where builds are frequent; longer or disabled in QA and production where you want explicit confirmation.

---

## Full Pipeline Example

```groovy
pipeline {
    agent any

    environment {
        CONTRAST_PROFILE = 'ContrastConnection'
        APP_ID           = 'your-app-uuid'
        ORG_UUID         = 'your-org-uuid'
        CONTRAST_HOST    = 'your-contrast-host'
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Download Contrast Agent') {
            steps {
                contrastAgent profile: "${CONTRAST_PROFILE}",
                              outputDirectory: env.WORKSPACE,
                              agentType: 'Java'
            }
        }

        stage('Deploy with Contrast Instrumentation') {
            steps {
                sh """
                    java -javaagent:${WORKSPACE}/contrast.jar \
                         -Dcontrast.application.session_metadata="\
buildNumber=${BUILD_NUMBER},\
branchName=${GIT_BRANCH},\
committer=${GIT_COMMITTER_NAME},\
commitHash=${GIT_COMMIT},\
repository=${GIT_URL}" \
                         -jar target/your-application.jar &
                    echo \$! > app.pid
                """
            }
        }

        stage('Application Testing') {
            steps {
                // Run your end-to-end, integration, or QA tests here
            }
        }

        stage('Close Contrast Session') {
            steps {
                withCredentials([
                    string(credentialsId: 'contrast-auth-header', variable: 'CONTRAST_AUTH'),
                    string(credentialsId: 'contrast-api-key',     variable: 'CONTRAST_API_KEY')
                ]) {
                    sh """
                        curl --location --request POST \
                          'https://${CONTRAST_HOST}/Contrast/api/ng/${ORG_UUID}/agent-sessions/sbav' \
                          --header 'Authorization: ${CONTRAST_AUTH}' \
                          --header 'API-Key: ${CONTRAST_API_KEY}' \
                          --header 'Content-Type: application/json' \
                          --data-raw '{
                              "appId": "${APP_ID}",
                              "metadata": [
                                  {"label": "buildNumber", "value": "${BUILD_NUMBER}"},
                                  {"label": "branchName",  "value": "${GIT_BRANCH}"}
                              ]
                          }'
                    """
                }
            }
        }

        stage('Contrast Security Gate') {
            steps {
                contrastVerification profile: "${CONTRAST_PROFILE}",
                                     applicationId: "${APP_ID}",
                                     queryBy: 1,
                                     severity: 'High',
                                     count: 0
            }
        }

        stage('Shutdown App') {
            steps {
                sh 'kill $(cat app.pid) || true'
            }
        }
    }
}
```

> **Note:** The session close step runs before the security gate so that auto-verified findings are already resolved before the gate queries for open vulnerabilities. This avoids false gate failures on findings that were just confirmed fixed.

---

## Vulnerability Status Reference

Understanding these statuses is essential before asking development or QA teams to act on Contrast findings.

| Status | Agent re-detects | When to use |
|---|---|---|
| `Reported` | Updates evidence; restarts timer | Default open state |
| `Remediated` | Reopens the vulnerability | Developer believes it is fixed; Contrast confirms or reopens |
| `Remediated - Auto-verified` | Reopens the vulnerability | Set by auto-verification policy; confirms fix through test coverage |
| `Not a Problem` | Does not reopen | False positive or accepted risk (sub-statuses available) |
| `Fixed` | Does not reopen | Remediated through means Contrast cannot observe (WAF rule, config change, etc.) |

> Avoid deletion. Deleting a vulnerability removes its history and generates a new vulnerability ID if the issue is re-found, creating noise in any connected bug tracker. Use `Remediated` and let auto-verification close it cleanly.

### Vulnerability Approval Workflow

Contrast supports an admin approval workflow for status changes. When enabled, any attempt by a developer to mark a vulnerability `Not a Problem` or `Fixed` triggers a notification to security admins for review before the change takes effect. This is a useful control for ensuring security sign-off on risk acceptance decisions.

---

## Reference Links

- [Contrast Jenkins Integration Overview](https://docs.contrastsecurity.com/en/jenkins.html)
- [Define a Jenkins Connection](https://docs.contrastsecurity.com/en/jenkins-connection.html)
- [Pipeline Security Controls](https://docs.contrastsecurity.com/en/jenkins-pipeline-security-controls.html)
- [Configure Session Metadata](https://docs.contrastsecurity.com/en/configure-session-metadata.html)
- [Set Auto-Verification Policies](https://docs.contrastsecurity.com/en/set-auto-verification-policy.html)
- [Contrast Agent Operator](https://docs.contrastsecurity.com/en/agent-operator.html)
- [Define a Job Outcome Policy](https://docs.contrastsecurity.com/en/define-a-job-outcome-policy.html)
