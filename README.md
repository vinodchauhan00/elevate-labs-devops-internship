# Task 1: CI/CD Pipeline with GitHub Actions

## Objective
Automate test, build and push of a Node.js app to DockerHub on every push to `main`.

## Tools Used
GitHub, GitHub Actions, Node.js (Express + Jest), Docker, DockerHub

## Pipeline Flow
Push to main -> Test job (npm ci, npm test) -> Build and Push job (docker build, push to DockerHub)

- `build-and-push` runs only if `test` passes (`needs: test`).
- Image is pushed with two tags: `latest` and the commit SHA.
- Credentials are stored in GitHub Secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`), never in code.

## Project Structure
@'
# Task 1: CI/CD Pipeline with GitHub Actions

## Objective
Automate test, build and push of a Node.js app to DockerHub on every push to `main`.

## Tools Used
GitHub, GitHub Actions, Node.js (Express + Jest), Docker, DockerHub

## Pipeline Flow
Push to main -> Test job (npm ci, npm test) -> Build and Push job (docker build, push to DockerHub)

- `build-and-push` runs only if `test` passes (`needs: test`).
- Image is pushed with two tags: `latest` and the commit SHA.
- Credentials are stored in GitHub Secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`), never in code.

## Project Structure


@'
# Elevate Labs DevOps Internship

| Task | Topic | Folder |
|---|---|---|
| Task 1 | CI/CD with GitHub Actions and Docker | [task1](task1) |
| Task 2 | CI/CD with Jenkins | [task2](task2) |
