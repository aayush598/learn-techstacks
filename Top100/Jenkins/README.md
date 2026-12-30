# Jenkins Interview Questions and Answers

## Q1: What is Jenkins?
**A:** Jenkins is an open-source automation server used to build, test, and deploy software via CI/CD pipelines. It supports hundreds of plugins and runs jobs triggered by commits, schedules, or webhooks.

**Code:**
```bash
java -jar jenkins.war --httpPort=8080
```

## Q2: Why is Jenkins popular?
**A:** It is free, open-source, highly extensible via plugins, widely supported, integrates with most VCS/build/deploy tools, and has a large community.

**Code:**
```text
Git + Maven/Gradle + Docker + Kubernetes + Cloud
```

## Q3: What is a Jenkins job (project)?
**A:** A configured task defining build steps, triggers, and post-build actions. Types include Freestyle, Pipeline, Multibranch Pipeline, Folder, and Maven.

**Code:**
```text
New Item -> Freestyle project / Pipeline
```

## Q4: What is a Jenkins Pipeline?
**A:** A suite of plugins implementing CI/CD as code. The pipeline is defined in a `Jenkinsfile` checked into source control and describes the full build/test/deploy workflow.

**Code:**
```groovy
pipeline { agent any; stages { stage('Build') { steps { sh 'mvn package' } } } }
```

## Q5: Declarative vs Scripted Pipeline?
**A:** Declarative uses a structured, opinionated `pipeline {}` syntax (easier, lintable). Scripted uses full Groovy `node {}` syntax (more flexible/complex).

**Code:**
```groovy
// Declarative
pipeline { agent any; stages { ... } }
// Scripted
node { stage('Build') { sh 'make' } }
```

## Q6: What is a Jenkinsfile?
**A:** A text file containing the Pipeline definition, stored in the repository root so the pipeline is versioned, reviewable, and reproducible.

**Code:**
```text
repo/Jenkinsfile
```

## Q7: What is an agent in Declarative Pipeline?
**A:** Specifies where the pipeline or stage runs (any node, a labeled node, a Docker container, or kubernetes pod).

**Code:**
```groovy
agent { label 'linux' }
```

## Q8: What is a stage?
**A:** A logical phase of a pipeline (e.g., Build, Test, Deploy) used to group steps and visualize progress.

**Code:**
```groovy
stage('Test') { steps { sh 'mvn test' } }
```

## Q9: What is a step?
**A:** A single atomic action in a stage, such as running a shell command, checking out code, or publishing artifacts.

**Code:**
```groovy
steps { checkout scm; sh 'npm test' }
```

## Q10: What are post conditions?
**A:** Blocks in Declarative Pipeline that run after stages based on outcome: always, success, failure, unstable, aborted, changed.

**Code:**
```groovy
post { always { echo 'cleanup' } failure { mail to: 'dev@co.com', subject: 'Failed' } }
```

## Q11: What is `agent any` vs `agent none`?
**A:** `agent any` allocates an executor on any available agent for the whole pipeline. `agent none` requires each stage to declare its own agent.

**Code:**
```groovy
agent none
stage('Build') { agent { label 'mvn' } ... }
```

## Q12: What is a Jenkins agent/node?
**A:** A machine (controller or agent) that executes jobs. Agents offload work from the controller and can be labeled by capability.

**Code:**
```bash
java -jar agent.jar -jnlpUrl http://jenkins/computer/worker1/jenkins-agent.jnlp -secret <secret>
```

## Q13: Controller vs agent?
**A:** The controller manages configuration, scheduling, UI, and orchestration. Agents execute build workloads.

**Code:**
```text
Controller = brain, Agent = muscle
```

## Q14: What is an executor?
**A:** A slot on a node that can run one build at a time. Number of executors limits concurrency on a node.

**Code:**
```text
Manage Jenkins -> Nodes -> # of executors
```

## Q15: What is a label in Jenkins?
**A:** A tag assigned to nodes to constrain where jobs run (e.g., `linux`, `docker`, `arm64`).

**Code:**
```groovy
agent { label 'docker && linux' }
```

## Q16: What is cloud/ephemeral agent provisioning?
**A:** Plugins (Kubernetes, EC2, Azure VM Agents) spin up short-lived agents per build and tear them down afterward for isolation and elasticity.

**Code:**
```groovy
agent { kubernetes { yaml '''...''' } }
```

## Q17: What is the Kubernetes plugin for Jenkins?
**A:** Dynamically provisions Jenkins agents as Kubernetes Pods with containers for tools, then deletes the pod after the build.

**Code:**
```groovy
agent { kubernetes { label 'pod' yamlFile 'pod.yaml' } }
```

## Q18: What is a trigger?
**A:** Event that starts a pipeline/job: SCM polling, webhook (GitHub/GitLab/Bitbucket), upstream job, cron (`cron`), or manual.

**Code:**
```groovy
triggers { pollSCM('H/5 * * * *'); cron('H 2 * * *') }
```

## Q19: What does `H` mean in Jenkins cron?
**A:** Hash — spreads load across the specified range based on job name to avoid many jobs firing at once.

**Code:**
```groovy
cron('H H(0-2) * * 1-5')
```

## Q20: SCM polling vs webhook?
**A:** Polling checks repo periodically (wasteful, delayed). Webhook notifies Jenkins immediately on push (efficient, near-instant).

**Code:**
```text
Prefer webhook for GitHub/GitLab
```

## Q21: What is Multibranch Pipeline?
**A:** Automatically discovers branches (and PRs) in a repository and creates a pipeline job for each branch containing a Jenkinsfile.

**Code:**
```text
New Item -> Multibranch Pipeline -> Branch Sources: Git
```

## Q22: What is GitHub Organization / Bitbucket Team project?
**A:** Scans an entire org for repositories with Jenkinsfiles and creates multibranch jobs automatically.

**Code:**
```groovy
properties([organizationFolder('github')])
```

## Q23: What is `checkout scm`?
**A:** Checks out the source code and revision that triggered the build into the workspace.

**Code:**
```groovy
steps { checkout scm }
```

## Q24: What is a workspace?
**A:** Directory on an agent where a job checks out code and performs build operations.

**Code:**
```groovy
steps { echo "${env.WORKSPACE}" }
```

## Q25: What is `ws` or `dir` step?
**A:** `dir(path)` changes working directory for steps; `ws(path)` allocates/uses a specific workspace path.

**Code:**
```groovy
dir('frontend') { sh 'npm ci' }
```

## Q26: What is `sh` vs `bat` vs `powershell` step?
**A:** `sh` runs shell commands on Unix; `bat`/`powershell` run on Windows.

**Code:**
```groovy
sh 'make test'
bat 'mvn test'
```

## Q27: How to store and use credentials?
**A:** Add secrets in Manage Jenkins -> Credentials, then bind via `credentials()` helper or `withCredentials` step so values are masked.

**Code:**
```groovy
withCredentials([usernamePassword(credentialsId:'dockerhub', usernameVariable:'U', passwordVariable:'P')]) { sh 'docker login -u $U -p $P' }
```

## Q28: What credential types does Jenkins support?
**A:** Username/password, Secret text, Secret file, SSH key, AWS credentials, Certificate, and OAuth/Vault-backed secrets.

**Code:**
```text
Secret text -> API tokens; SSH key -> Git deploy keys
```

## Q29: What is Credentials Binding plugin?
**A:** Provides `withCredentials` to inject credentials into environment variables or files for the duration of a step, masking them in logs.

**Code:**
```groovy
withCredentials([string(credentialsId:'api', variable:'TOKEN')]) { ... }
```

## Q30: How to integrate HashiCorp Vault?
**A:** Use Vault plugin/HashiCorp Vault credentials provider to fetch dynamic secrets at build time instead of storing them in Jenkins.

**Code:**
```groovy
withVault(configuration: [vaultCredentialId:'vault', ...]) { ... }
```

## Q31: What is optional/publish over HTTPS?
**A:** Run Jenkins behind TLS (reverse proxy or built-in HTTPS) so credentials and UI traffic are encrypted.

**Code:**
```bash
java -jar jenkins.war --httpsPort=8443 --httpsKeyStore=/path/keystore.jks
```

## Q32: How to secure Jenkins?
**A:** Enable auth/RBAC, use HTTPS, least privilege, MFA/SSO, keep plugins updated, disable anonymous access, restrict agents, use CSRF protection, and audit logs.

**Code:**
```text
Manage Jenkins -> Security -> Authentication + Authorization
```

## Q33: RBAC in Jenkins?
**A:** Role-Based Access Control plugin lets you define global and item-level roles and assign them to users/groups.

**Code:**
```text
Roles: Admin, Pipeline-Admin, Developer, Read-only
```

## Q34: What is Matrix-based security?
**A:** Built-in authorization strategy granting per-user/per-group permissions (Overall, Job, Node, View, SCM, Run) via a grid.

**Code:**
```text
Manage Jenkins -> Configure Global Security -> Matrix-based
```

## Q35: What is CSRF protection in Jenkins?
**A:** Prevents cross-site request forgery by requiring a crumb token for state-changing HTTP requests.

**Code:**
```bash
curl -H "Jenkins-Crumb:$CRUMB" -X POST http://jenkins/job/build
```

## Q36: How to backup Jenkins?
**A:** Back up `JENKINS_HOME` (jobs, config.xml, credentials, plugins, secrets) consistently, often with ThinBackup or file-level snapshots.

**Code:**
```text
JENKINS_HOME = /var/lib/jenkins (contains config.xml, jobs/, secrets/, plugins/)
```

## Q37: What is `JENKINS_HOME`?
**A:** Directory holding all Jenkins data: job configs, build history, plugins, credentials, and secrets.

**Code:**
```bash
echo $JENKINS_HOME
```

## Q38: What is Jenkins Configuration as Code (JCasC)?
**A:** Plugin that configures Jenkins (users, credentials, views, agents, security) declaratively from YAML so setup is reproducible.

**Code:**
```yaml
jenkins:
  systemMessage: "Managed by JCasC"
  securityRealm: local
```

## Q39: What is plugin management best practice?
**A:** Install only needed plugins, keep them updated, pin versions where appropriate, test upgrades in staging, and remove unused plugins.

**Code:**
```text
Manage Jenkins -> Plugins -> Installed / Available / Updates
```

## Q40: What is a shared library?
**A:** A reusable Groovy codebase stored externally (Git) and loaded by pipelines via `@Library` to share steps, vars, and classes across teams.

**Code:**
```groovy
@Library('my-shared-lib@main') _
pipeline { stages { ... } }
```

## Q41: Structure of a shared library?
**A:** `vars/` (global variables/steps like `buildApp.groovy`), `src/` (Groovy classes), `resources/` (files), plus `jenkinsfile` conventions.

**Code:**
```text
vars/deploy.groovy -> def call(Map cfg) { ... }
```

## Q42: What is `input` step?
**A:** Pauses pipeline for manual approval/interaction before continuing (e.g., approve production deploy).

**Code:**
```groovy
input message: 'Deploy to prod?', ok: 'Deploy'
```

## Q43: What is `parallel` in pipeline?
**A:** Runs multiple stages/steps concurrently to reduce total build time.

**Code:**
```groovy
parallel { stage('Unit') { ... } stage('Integration') { ... } }
```

## Q44: What is `when` directive?
**A:** Conditionally executes a stage based on branch, expression, environment, changeset, etc.

**Code:**
```groovy
when { branch 'main' }
```

## Q45: What is `environment` directive?
**A:** Defines environment variables for the whole pipeline or a stage.

**Code:**
```groovy
environment { NODE_VERSION = '20' }
```

## Q46: What is `options` directive?
**A:** Configures pipeline behavior like `timestamps()`, `timeout()`, `retry()`, `disableConcurrentBuilds()`, `buildDiscarder()`.

**Code:**
```groovy
options { timeout(time: 30, unit: 'MINUTES'); disableConcurrentBuilds() }
```

## Q47: What is `parameters` directive?
**A:** Defines user-supplied build parameters (string, boolean, choice, password) for parameterized jobs.

**Code:**
```groovy
parameters { choice(name: 'ENV', choices: ['dev','staging','prod'], description: 'Target') }
```

## Q48: How to access parameters in pipeline?
**A:** Use `params.NAME` (and `env.NAME` works for many parameter types).

**Code:**
```groovy
echo "Deploying to ${params.ENV}"
```

## Q49: What is `buildDiscarder`?
**A:** Retention policy to keep only the last N builds or days of artifacts/logs to save disk space.

**Code:**
```groovy
options { buildDiscarder(logRotator(numToKeepStr: '20')) }
```

## Q50: What is `stash` / `unstash`?
**A:** Saves files from one node/stage to the controller and restores them on another node, useful when stages run on different agents.

**Code:**
```groovy
stash name: 'dist', includes: 'target/*.jar'
unstash 'dist'
```

## Q51: stash vs archiveArtifacts?
**A:** `stash` passes files between stages/agents during a build; `archiveArtifacts` stores output files permanently for download/inspection.

**Code:**
```groovy
archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
```

## Q52: What is `fingerprint`?
**A:** Tracks artifact checksums across builds to record which builds consumed which artifacts, aiding traceability.

**Code:**
```groovy
archiveArtifacts artifacts: 'dist/**', fingerprint: true
```

## Q53: What is `post` always vs success vs failure?
**A:** `always` runs regardless of outcome (cleanup/reporting). `success` only if succeeded. `failure` only if failed. `unstable` if marked unstable.

**Code:**
```groovy
post { always { junit 'reports/*.xml' } failure { slackSend ... } }
```

## Q54: How to publish test reports?
**A:** Use `junit` step to publish JUnit XML so Jenkins renders trends and marks builds unstable on failures.

**Code:**
```groovy
junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
```

## Q55: How to publish code coverage?
**A:** Use plugins like JaCoCo/Cobertura to parse XML coverage reports and trend coverage in the UI.

**Code:**
```groovy
jacoco execPattern: '**/jacoco.exec'
```

## Q56: What is quality gate integration?
**A:** Call SonarQube scanner in pipeline and use `waitForQualityGate` to fail the build if quality thresholds are not met.

**Code:**
```groovy
withSonarQubeEnv('sonar') { sh 'mvn sonar:sonar' }
```

## Q57: What is `currentBuild.result`?
**A:** Sets build status such as `UNSTABLE`, `FAILURE`, `SUCCESS` programmatically.

**Code:**
```groovy
currentBuild.result = 'UNSTABLE'
```

## Q58: What is `error` step?
**A:** Throws an exception to abort the pipeline with failure.

**Code:**
```groovy
error 'Missing required artifact'
```

## Q59: How to handle failures gracefully?
**A:** Use `try/catch/finally`, `catchError`, or `post` blocks for cleanup/notifications and controlled status changes.

**Code:**
```groovy
catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') { sh 'flake8 || true' }
```

## Q60: What is `retry` option?
**A:** Retries a stage/step a number of times if it fails (useful for flaky tests/network calls).

**Code:**
```groovy
options { retry(3) }
```

## Q61: What is `timeout` option/step?
**A:** Aborts a step/stage/pipeline after a set duration to avoid hung builds.

**Code:**
```groovy
timeout(time: 10, unit: 'MINUTES') { sh './long-task' }
```

## Q62: What is Blue Ocean?
**A:** Modern Jenkins UI plugin providing a visual pipeline editor, run visualization, and branch/PR view (now superseded by newer UI efforts).

**Code:**
```text
Manage Jenkins -> Plugins -> Blue Ocean
```

## Q63: What is Jenkins REST API?
**A:** HTTP API to query/trigger jobs, get build info, and automate Jenkins from scripts.

**Code:**
```bash
curl -u user:token -X POST 'http://jenkins/job/myjob/build?token=XYZ'
```

## Q64: What is API token?
**A:** User-generated token used for authenticating CLI/REST calls instead of a password.

**Code:**
```text
User -> Configure -> API Token -> Add new Token
```

## Q65: What is Jenkins CLI?
**A:** Command-line client to interact with Jenkins (create jobs, trigger builds, manage nodes).

**Code:**
```bash
java -jar jenkins-cli.jar -s http://jenkins/ build myjob -f
```

## Q66: What is webhook security?
**A:** Validate webhook signatures/tokens (e.g., GitHub `X-Hub-Signature-256`) so only trusted sources trigger builds.

**Code:**
```text
GitHub plugin secret = shared secret for HMAC validation
```

## Q67: What is PR build / multibranch PR detection?
**A:** Builds pull request changes and reports status back to the Git host before merge.

**Code:**
```groovy
when { changeRequest() }
```

## Q68: What is commit status / build status reporting?
**A:** Plugins report pending/success/failure back to GitHub/GitLab/Bitbucket on the commit/PR.

**Code:**
```text
GitHub Checks / Status API
```

## Q69: What is artifact repository integration?
**A:** Publishing build outputs to Nexus/Artifactory/Docker registry/ECR for versioned, immutable distribution.

**Code:**
```groovy
sh 'mvn deploy'
```

## Q70: How to build and push Docker images?
**A:** Use Docker/Kaniko/Buildah to build, tag with build number/commit SHA, and push to registry.

**Code:**
```groovy
sh 'docker build -t myapp:${BUILD_NUMBER} . && docker push myapp:${BUILD_NUMBER}'
```

## Q71: What is `docker` agent in pipeline?
**A:** Runs the pipeline/stage inside a specified Docker image, giving an isolated toolchain without installing tools on the agent.

**Code:**
```groovy
agent { docker { image 'maven:3.9-eclipse-temurin-21' } }
```

## Q72: What is sidecar container in Kubernetes pipeline?
**A:** An extra container (e.g., docker:dind, postgres) running alongside the build container in the same pod for shared network/volume.

**Code:**
```yaml
containers:
- name: jnlp
- name: dind
  image: docker:dind
```

## Q73: What is DinD vs DooD?
**A:** Docker-in-Docker runs a Docker daemon inside container (isolated, needs privileged). Docker-out-of-Docker mounts host docker socket (faster, less isolated).

**Code:**
```text
DinD: docker:dind privileged
DooD: -v /var/run/docker.sock:/var/run/docker.sock
```

## Q74: What is deployment strategies in Jenkins?
**A:** Blue/green, rolling, canary, or recreate — implemented via scripts/Helm/Kubectl/IaC invoked from the pipeline.

**Code:**
```bash
kubectl set image deploy/myapp app=myapp:${BUILD_NUMBER}
```

## Q75: How to implement blue/green?
**A:** Deploy new version to inactive environment, run smoke tests, then switch traffic (LB/DNS/Ingress) from blue to green.

**Code:**
```text
Blue = current, Green = new, switch router after verification
```

## Q76: How to implement canary?
**A:** Roll out to small % of users, monitor metrics, then gradually increase or roll back.

**Code:**
```text
5% -> 25% -> 100% with health checks
```

## Q77: What is rollback in Jenkins?
**A:** Re-deploy a known-good artifact/version or revert IaC/config when a release fails.

**Code:**
```bash
kubectl rollout undo deployment/myapp
```

## Q78: How to avoid hardcoded secrets in Jenkinsfile?
**A:** Use Jenkins credentials, Vault, or cloud secret managers; never commit plain secrets to Git.

**Code:**
```text
credentialsId -> injected at runtime, masked in console
```

## Q79: How to prevent command injection in pipelines?
**A:** Avoid interpolating untrusted parameters directly into shell strings; validate/quote inputs and use safe APIs.

**Code:**
```groovy
// avoid: sh "curl $params.URL"
```

## Q80: What is script approval / Groovy sandbox?
**A:** Pipelines run in a Groovy sandbox; privileged methods require admin approval in Script Approvals to limit arbitrary code execution.

**Code:**
```text
Manage Jenkins -> In-process Script Approval
```

## Q81: Why restrict who can edit Jenkinsfiles?
**A:** Jenkinsfiles execute code on agents/controller; anyone who can modify them can run arbitrary commands. Protect branches via code review/permissions.

**Code:**
```text
Require PR review + branch protection
```

## Q82: What is controller/agent security?
**A:** Never run builds on the controller; isolate agents, limit executors, use ephemeral agents, and restrict agent connection/remoting.

**Code:**
```text
Manage Jenkins -> Nodes -> Controller executors = 0
```

## Q83: What is build agent drift?
**A:** Agents with manually installed, inconsistent tool versions cause 'works on my agent' issues. Fix via immutable images/containers and tool version pinning.

**Code:**
```text
Use Docker/Kubernetes agents with pinned image tags
```

## Q84: What is cache in Jenkins pipelines?
**A:** Reusing dependencies (Maven ~/.m2, npm cache) between builds to speed them up, balanced against cache corruption/isolation risks.

**Code:**
```groovy
cache(path: '$HOME/.m2') { sh 'mvn test' }
```

## Q85: How to speed up slow Jenkins pipelines?
**A:** Parallelize stages, use caching, faster/ephemeral agents, avoid unnecessary polling, prune workspaces, and optimize test suites.

**Code:**
```text
parallel stages + dependency cache + SSD agents
```

## Q86: What is a hung build and how to handle it?
**A:** A build stuck waiting on a resource/process. Use timeouts, don't leave zombies, inspect thread dumps/logs, and clean up agents.

**Code:**
```groovy
options { timeout(time: 20, unit: 'MINUTES') }
```

## Q87: What is workspace cleanup?
**A:** Cleaning workspace before/after builds (`cleanWs`) to prevent stale files affecting subsequent builds.

**Code:**
```groovy
post { always { cleanWs() } }
```

## Q88: What is `skipDefaultCheckout`?
**A:** Option to disable automatic SCM checkout at pipeline start when you want custom checkout behavior.

**Code:**
```groovy
options { skipDefaultCheckout() }
```

## Q89: What is notifications integration?
**A:** Send build status alerts via Email, Slack, Teams, or webhooks, typically in `post` blocks.

**Code:**
```groovy
post { failure { slackSend channel: '#ci', message: 'Build failed' } }
```

## Q90: What is audit logging/audit trail?
**A:** Recording who changed config, triggered builds, or modified credentials for compliance and forensics (Audit Trail plugin / system logs).

**Code:**
```text
Manage Jenkins -> System Log / Audit Trail plugin
```

## Q91: What is Jenkins LTS?
**A:** Long-Term Support release line with stable, tested updates recommended for production over weekly releases.

**Code:**
```text
Use LTS for production; weekly for early features
```

## Q92: How do you upgrade Jenkins safely?
**A:** Back up JENKINS_HOME, test plugin/core compatibility in staging, upgrade core and plugins incrementally, verify jobs, then roll out.

**Code:**
```text
Backup -> Stage upgrade -> Smoke test -> Production
```

## Q93: What is a Jenkinsfile best practice?
**A:** Keep it declarative, small, version-controlled, use shared libraries for reuse, avoid hardcoded values, secure secrets, set timeouts, and make builds idempotent.

**Code:**
```text
Declarative + Jenkins credentials + timeouts + shared lib
```

## Q94: What is idempotency in deployment pipelines?
**A:** Running the same pipeline multiple times produces the same result without duplicate side effects (e.g., tagged immutable artifacts, declarative apply).

**Code:**
```text
Same version -> same deployed state
```

## Q95: Jenkins vs GitHub Actions?
**A:** Jenkins is self-hosted, plugin-rich, mature, and highly customizable. GitHub Actions is SaaS, YAML-native, tightly integrated with GitHub, with less maintenance.

**Code:**
```text
Jenkins: control/custom; GHA: simplicity/managed
```

## Q96: Jenkins vs GitLab CI?
**A:** GitLab CI is integrated into GitLab with `.gitlab-ci.yml` and managed runners; Jenkins is external and plugin-driven.

**Code:**
```text
GitLab shop -> GitLab CI; heterogeneous tools -> Jenkins
```

## Q97: Jenkins vs Argo CD?
**A:** Jenkins is a CI/build automation server (and can do CD). Argo CD is a declarative GitOps continuous delivery tool for Kubernetes.

**Code:**
```text
Jenkins: build/test; Argo CD: K8s GitOps deploy
```

## Q98: What is GitOps with Jenkins?
**A:** Jenkins can build/test and update a Git repo (image tag/Helm values), while a GitOps controller (Argo CD/Flux) reconciles cluster state from Git.

**Code:**
```text
Jenkins pushes tag -> GitOps operator deploys
```

## Q99: Common Jenkins interview summary?
**A:** Know pipelines (Declarative/Scripted), Jenkinsfile, agents/nodes/executors/labels, credentials & security, triggers/webhooks, shared libraries, artifacts, plugins, and CI/CD practices.

**Code:**
```text
Everything as code + least privilege + reproducible builds
```

## Q100: What is `environment` variable injection from build step?
**A:** `env` can be enriched by tools/plugins (e.g., `BUILD_NUMBER`, `GIT_COMMIT`, `NODE_NAME`, or custom `env.VAR = value` via EnvInject/script step) and consumed in later steps.

**Code:**
```groovy
script { env.IMAGE_TAG = env.BUILD_NUMBER }
echo "Tag: ${env.IMAGE_TAG}"
```
