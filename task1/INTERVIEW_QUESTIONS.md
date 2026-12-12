# Task 1: Interview Questions and Answers

## 1. What is CI/CD?
**CI (Continuous Integration)** means developers merge their code often, and every merge is automatically built and tested. This helps find bugs early.

**CD** has two meanings:
- **Continuous Delivery:** code is always ready to release, but a person approves the release.
- **Continuous Deployment:** every change that passes the tests goes live automatically.

CI/CD makes releases faster, safer and less manual.

## 2. How do GitHub Actions work?
GitHub Actions is GitHub's built-in automation tool.
1. You write a **workflow** as a YAML file in `.github/workflows/`.
2. An **event** triggers it (for example a push, a pull request or a schedule).
3. GitHub starts one or more **jobs** on **runners**.
4. Each job runs **steps**, which are shell commands or ready-made **actions** (like `actions/checkout`).

In this project, a push to `main` triggers the test job and then the build-and-push job.

## 3. What are runners?
A runner is the machine (server) that executes a job.
- **GitHub-hosted runners:** managed by GitHub, such as `ubuntu-latest`, `windows-latest` and `macos-latest`. A fresh machine is used for every job.
- **Self-hosted runners:** your own machine or server, useful for special software or private networks.

This project uses `ubuntu-latest`.

## 4. What is the difference between jobs and steps?
| Jobs | Steps |
|---|---|
| A group of steps that runs on one runner | A single task inside a job |
| Run in parallel by default | Always run one after another |
| Use `needs:` to run in order | Run in the order they are written |
| Do not share files with other jobs | Share the same files inside one job |

In this project: `test` and `build-and-push` are jobs. "Checkout code", "Install dependencies" and "Run tests" are steps.

## 5. How to secure secrets in GitHub Actions?
- Store them in **Settings > Secrets and variables > Actions**, never in code or YAML.
- Use them as `${{ secrets.NAME }}`. GitHub hides them as `***` in logs.
- Use **access tokens** instead of real passwords, with minimum permission and an expiry date.
- Use **environment secrets** with required approvals for production.
- Rotate tokens regularly and delete any token that gets exposed.
- Secrets are not passed to workflows triggered from forked pull requests.

In this project: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` are stored as repository secrets.

## 6. How to handle deployment errors?
- **Read the logs** of the failed step to find the exact error.
- Use `needs:` so a failed test stops the deployment.
- **Tag images with the commit SHA** so you can roll back to an older version.
- Add notification steps with `if: failure()` (for example email or Slack).
- Use health checks after deployment.
- Fix the problem, then use **Re-run failed jobs**.

Example from this project: the push failed with `401 insufficient scopes`. I read the error in the logs, created a new Docker token with the correct permission, updated the secret and re-ran the job.

## 7. Explain the Docker build-push workflow.
1. **Checkout** the code.
2. **Log in** to the registry (DockerHub) using secrets.
3. **Build** the image from the Dockerfile.
4. **Tag** the image (`latest` and the commit SHA).
5. **Push** the image to DockerHub.

After that, any server can run `docker pull` and `docker run` to use the image.

## 8. How can you test a CI/CD pipeline locally?
- Use **act** (`nektos/act`). It runs GitHub Actions workflows on your computer using Docker.
- Run each command by hand: `npm ci`, `npm test`, `docker build`, `docker run`.
- Add `workflow_dispatch` to the workflow so you can start it manually from the Actions tab.
- Test changes on a separate branch before merging into `main`.

In this project I ran `npm test`, `docker build` and `docker run` locally before pushing.
