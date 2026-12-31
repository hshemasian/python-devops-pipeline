# Python DevOps Pipeline

End-to-end **Python Flask** web application containerized with **Docker**, built and verified through a **Jenkins** declarative CI/CD pipeline running on dynamic **Kubernetes pod agents**, packaged with **Helm**, and continuously delivered via **ArgoCD (GitOps)**.

---

## Architecture & Flow

```text
git push -> Jenkins (K8s Pod Agent + Shared Library)
              ├── 1. Checkout (explicit, skipDefaultCheckout)
              ├── 2. Prepare Tag (build-<N>_<timestamp>)
              ├── 3. Code Quality & Linting (codeQuality)
              ├── 4. Build Docker Image (myLibrary.buildApp)
              ├── 5. Smoke Test (isolated container + HTTP check on :5000)
              ├── 6. Security Scan (securityScan)
              ├── 7. Push to Docker Hub
              └── 8. Render Helm Template (v3.16.1) -> Push YAML to GitOps Repo
                                                            │
                                                            ▼
                                               ArgoCD reconciles cluster
                                            (Local Minikube / AWS EC2 K3s)
```

- **Notifications:** `post.success` and `post.failure` send color-coded Slack alerts to `#new-channel` including the failed stage, error details, image tag, and build URL.
- **Cleanup:** `post.always` runs `myLibrary.cleanup()` and `deleteDir()` regardless of build outcome.

---

## Project Structure

```text
.
├── app.py                   # Main Python Flask application
├── requirements.txt         # Python dependencies
├── Dockerfile               # Docker image definition
├── Jenkinsfile              # Main Kubernetes-agent CI/CD pipeline (GitOps flow)
├── Jenkinsfile.docker       # Alternative Docker-based Jenkinsfile
├── chart/                   # Helm chart (v0.1.0, appVersion: 1.0.0)
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── configmap.yaml
│       ├── deployment.yaml
│       ├── ingress.yaml
│       └── service.yaml
├── static/                  # Frontend assets (CSS, JS, fonts, images)
└── templates/               # Jinja2 HTML templates (9 views)
```

---

## Jenkins Pipeline Details

### Agent & Options
- Uses a dynamic **Kubernetes Pod Agent** (`jenkins/inbound-agent:latest`) with `/var/run/docker.sock` and `/usr/bin/docker` mounted from the host node.
- Loads the external Jenkins Shared Library (`@Library('my-shared-library') _`) sourced from [my-sharded-library](https://github.com/hshemasian/my-sharded-library) for reusable steps (`codeQuality`, `myLibrary.buildApp`, `securityScan`, `myLibrary.cleanup`).
- Disables automatic cloning with `skipDefaultCheckout()` so checkout is executed explicitly inside the first stage.

### Pipeline Parameters

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `APP_NAME` | `python-devops-pipeline` | Application and Docker image name. |
| `DOCKER_USER` | `hillel456` | Docker Hub username. |
| `GITOPS_REPO_PATH` | `github.com/hshemasian/gitops.git` | Target GitOps repository path. |
| `DEPARTMENT` | `hr` | Target department / Kubernetes namespace. |
| `ENV` | `dev` | Target environment (`dev`, `qa`, `prd`). |

### Required Jenkins Credentials & Integrations
- `dockerhub-credentials` — Username/password credentials for pushing images to Docker Hub.
- `github-cred` — Credentials for cloning and pushing rendered manifests to the GitOps repository.
- **Slack Plugin** configured to post build notifications to `#new-channel`.

---

## Pipeline Stages

| # | Stage | Action |
| :--- | :--- | :--- |
| 1 | **Checkout** | Runs `checkout scm` explicitly. |
| 2 | **Prepare Tag** | Generates unique tag: `build-${BUILD_NUMBER}_${yyyy-MM-dd_HH-mm-ss}`. |
| 3 | **Code Quality & Linting** | Executes `codeQuality(type: 'python')` from the shared library. |
| 4 | **Build Docker Image** | Builds `${IMAGE_NAME}:${IMAGE_TAG}` via `myLibrary.buildApp(...)`. |
| 5 | **Smoke Test** | Launches an isolated container (`smoke-${BUILD_NUMBER}`), verifies HTTP response on `http://localhost:5000/` using Python `urllib`, and always removes the container in stage `post.always`. |
| 6 | **Security Scan** | Scans the image via the shared library's `securityScan(...)` step. |
| 7 | **Push to Docker Hub** | Logs in securely via `--password-stdin` and pushes the tagged image. |
| 8 | **Update & Render Helm Chart for ArgoCD** | Clones the GitOps repo, downloads Helm `v3.16.1`, runs `helm template` with `--set image.tag=${IMAGE_TAG}`, writes `systems/${DEPARTMENT}/${ENV}/${APP_NAME}.yaml`, commits, and pushes to `main`. |

---

## Manual Local Commands

### Docker

```bash
docker build -t hillel456/python-devops-pipeline:latest .
docker push hillel456/python-devops-pipeline:latest
```

### Helm & Kubernetes

```bash
# Validate the Helm chart
helm lint chart

# Install or upgrade directly (without GitOps)
helm install python-devops-pipeline chart
helm upgrade python-devops-pipeline chart

# Check deployed resources
kubectl get pods,svc -n hr

# Access the app locally (Service listens on port 5000)
kubectl port-forward svc/python-devops-pipeline -n hr 8081:5000
```

Open `http://localhost:8081` in your browser (or `http://localhost:5000` if forwarding `5000:5000`).

---

## Production Hardening Ideas

- Replace privileged Docker socket mounting with rootless/daemonless builds (e.g., **Kaniko** or **BuildKit**).
- Authenticate Git pushes via SSH deploy keys or `GIT_ASKPASS` instead of embedding credentials in the remote URL.
- Enforce strict exit codes on high/critical vulnerabilities in the container security scan stage.

---

## Related Repositories

- **GitOps Manifests & ArgoCD `ApplicationSet`:** [gitops](https://github.com/hshemasian/gitops)
- **Cloud Infrastructure (Terraform + AWS EC2 + K3s):** [terraform-aws-builder](https://github.com/hshemasian/terraform-aws-builder)
- **Jenkins Shared Library:** [my-sharded-library](https://github.com/hshemasian/my-sharded-library)

---

## Tech Stack

`Python (Flask)` · `Docker` · `Jenkins (Declarative Pipeline & Shared Libraries)` · `Kubernetes` · `Helm 3` · `ArgoCD` · `Slack` · `Git / GitHub`