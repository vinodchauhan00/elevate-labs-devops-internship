# Task 1: CI/CD Pipeline with GitHub Actions

## Objective
Automate test, build and push of a Node.js app to DockerHub on every push to `main`.

## Tools Used
GitHub, GitHub Actions, Node.js (Express + Jest), Docker, DockerHub

## Pipeline Flow
Push to main -> Test job (npm ci, npm test) -> Build and Push job (docker build, push to DockerHub)

- `build-and-push` runs only if `test` passes (`needs: test`).
- The image is pushed with two tags: `latest` and the commit SHA.
- Credentials are stored in GitHub Secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`), never in code.

## Project Structure
```
task1/
  app.js, server.js, app.test.js
  package.json, package-lock.json
  Dockerfile, .dockerignore
  screenshots/
.github/workflows/main.yml
```

## Run Locally
```
cd task1
npm install
npm test
docker build -t nodejs-demo-app .
docker run -p 3000:3000 nodejs-demo-app
```
Open http://localhost:3000

## Screenshots

App running locally:

![App running](screenshots/01-app-running.png)

GitHub Secrets configured:

![Secrets](screenshots/02-secrets.png)

GitHub Actions pipeline success:

![Actions success](screenshots/03-actions-success.png)

Image pushed to DockerHub:

![DockerHub image](screenshots/04-dockerhub-image.png)

Tests passing locally:

![Tests passed](screenshots/05-npm-test.png)

## Interview Questions
Answers to the interview questions for this task are in [INTERVIEW_QUESTIONS.md](INTERVIEW_QUESTIONS.md).

## What I Learned
- How CI/CD automates testing and deployment.
- How GitHub Actions jobs, steps and runners work.
- How to secure credentials with GitHub Secrets.
- The Docker build and push workflow.