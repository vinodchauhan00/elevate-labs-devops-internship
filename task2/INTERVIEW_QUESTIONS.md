# Task 2: Interview Questions and Answers

## 1. What is Jenkins, and how is it used in CI/CD?
Jenkins is a free, open-source automation server. It watches a code repository, and when code changes it automatically builds, tests and deploys the application.

In CI/CD, Jenkins is the engine that runs the pipeline: it pulls the code, runs the tests, builds a Docker image, pushes it to a registry and deploys it. It has a large plugin ecosystem (Git, Docker, credentials, notifications).

## 2. What is a Jenkinsfile?
A Jenkinsfile is a text file that describes the pipeline as code. It is stored in the repository next to the application code.

Benefits:
- The pipeline is versioned in Git like any other code.
- Changes to the pipeline can be reviewed.
- The same pipeline can be recreated anywhere.

In this project, the file is `task2/Jenkinsfile`.

## 3. How do you create and configure Jenkins pipelines?
1. Install Jenkins and the suggested plugins.
2. Add credentials (for example DockerHub) under Manage Jenkins > Credentials.
3. Create a new item of type Pipeline.
4. Set the trigger (for example Poll SCM or a GitHub webhook).
5. Under Pipeline, choose "Pipeline script from SCM", enter the repository URL, the branch and the Script Path (`task2/Jenkinsfile`).
6. Save and click Build Now. Watch the Stage View and Console Output.

## 4. What are some common stages in a Jenkins pipeline?
- **Checkout:** get the code from the repository.
- **Build:** compile or install dependencies.
- **Test:** run unit or integration tests.
- **Package / Docker Build:** create an artifact or an image.
- **Push:** publish the image to a registry.
- **Deploy:** release the application to a server or container.
- **Notify:** send an email or Slack message about the result.

This project uses: Checkout, Build, Test, Docker Build, Push to DockerHub and Deploy.

## 5. What is the difference between a declarative and a scripted Jenkins pipeline?
| Declarative | Scripted |
|---|---|
| Starts with `pipeline { }` | Starts with `node { }` |
| Fixed, simple structure (`agent`, `stages`, `steps`, `post`) | Full Groovy programming, very flexible |
| Easier to read and learn | Harder to learn, easier to make mistakes |
| Built-in syntax checks and `post` blocks | You handle errors yourself with `try/catch` |
| Recommended for most projects | Used for complex custom logic |

This project uses a declarative pipeline.

## Extra questions that are often asked
**How does Jenkins trigger a build on each commit?**
There are two ways. A GitHub webhook pushes a notification to Jenkins instantly (needs a public URL). Poll SCM makes Jenkins check the repo on a schedule. I used Poll SCM because Jenkins runs on my local machine.

**How do you keep passwords safe in Jenkins?**
Store them in Jenkins Credentials and read them with `credentials('id')` in the Jenkinsfile. Jenkins masks them in the console output. Never write them in the Jenkinsfile.

**What happens if a stage fails?**
The pipeline stops, later stages are skipped and the build is marked failed. The `post { failure { } }` block can send a notification.