# Task 3: Infrastructure as Code with Terraform

## Objective
Use Terraform to create a local Docker container (nginx) from code, inspect its state, and destroy it again.

## Tools Used
Terraform, Docker (Docker Desktop), Terraform Docker provider (`kreuzwerker/docker`)

## What the Code Does
`main.tf` defines:
- `docker_image.nginx`: pulls the `nginx:latest` image.
- `docker_container.nginx`: runs a container named `terraform-nginx` from that image and maps host port 8085 to container port 80.
- `outputs`: prints the container name and the URL.

The container uses `docker_image.nginx.image_id`, so Terraform knows the image must be created first (resource dependency).

## Project Structure
```
task3/
  main.tf
  .gitignore
  logs/          (execution logs)
  screenshots/
```

## Commands Used
```
terraform init       # download the Docker provider
terraform validate   # check the syntax
terraform plan       # preview the changes (nothing is created)
terraform apply      # create the image and container
terraform state list # list the resources Terraform manages
terraform state show docker_container.nginx
terraform destroy    # remove everything
```

## Execution Logs
Saved in the `logs/` folder:
- `01-init.log`
- `02-validate.log`
- `03-plan.log`
- `04-apply.log`
- `05-state-list.log`
- `06-state-show.log`
- `07-destroy.log`

## Screenshots

Terraform version:

![Version](screenshots/01-terraform-version.png)

Terraform plan:

![Plan](screenshots/02-plan.png)

Terraform apply:

![Apply](screenshots/03-apply.png)

Container running in Docker:

![Docker ps](screenshots/04-docker-ps.png)

nginx page in the browser (http://localhost:8085):

![Browser](screenshots/05-browser.png)

Terraform state list:

![State](screenshots/06-state-list.png)

Terraform destroy:

![Destroy](screenshots/07-destroy.png)

## Notes
- The state file (`terraform.tfstate`) and the `.terraform/` folder are not committed, because the state can contain sensitive data.
- `terraform plan` was always run before `terraform apply`.

## Interview Questions
Answers are in [INTERVIEW_QUESTIONS.md](INTERVIEW_QUESTIONS.md).

## What I Learned
- How to describe infrastructure as code.
- The Terraform workflow: init, plan, apply, destroy.
- How the state file tracks real resources.
- How resource dependencies are created through references.