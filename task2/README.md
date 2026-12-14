# Task 2: CI/CD Pipeline with Jenkins

## Objective
Build a Jenkins pipeline that automatically builds, tests and deploys a Node.js app using Docker.

## Tools Used
Jenkins (running in Docker), Docker, DockerHub, Node.js (Express + Jest), GitHub

## Pipeline Flow
Commit to GitHub -> Jenkins polls the repo (Poll SCM) -> Checkout -> Build -> Test -> Docker Build -> Push to DockerHub -> Deploy

| Stage | What it does |
|---|---|
| Checkout | Pulls the latest code from GitHub |
| Build | Installs dependencies with `npm ci` |
| Test | Runs `npm test` (the pipeline stops if tests fail) |
| Docker Build | Builds the image, tagged `latest` and the build number |
| Push to DockerHub | Logs in with Jenkins credentials and pushes both tags |
| Deploy | Replaces the old container and runs the new one on port 3002 |

## Project Structure
```
task2/
  Jenkinsfile
  app.js, server.js, app.test.js
  package.json, package-lock.json
  Dockerfile, .dockerignore
  jenkins/Dockerfile      (Jenkins server image with Docker CLI and Node.js)
  screenshots/
```

## How It Works
- `Jenkinsfile` is a declarative pipeline stored in the repo (pipeline as code).
- `triggers { pollSCM('H/2 * * * *') }` makes Jenkins check GitHub about every 2 minutes and start a build when there is a new commit.
- DockerHub login uses a Jenkins credential with ID `dockerhub-creds`. No password is stored in the code.

## Run Locally
1. Build and start Jenkins:
```
docker build -t jenkins-docker ./task2/jenkins
docker run -d --name jenkins -p 8081:8080 -p 50000:50000 -u root -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins-docker
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
2. Open http://localhost:8081 and finish the setup (suggested plugins, admin user).
3. Add a credential: Kind `Username with password`, ID