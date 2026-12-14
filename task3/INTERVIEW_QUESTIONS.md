# Task 3: Interview Questions and Answers

## 1. What is IaC?
Infrastructure as Code means creating and managing infrastructure (servers, networks, containers) with code files instead of clicking in a console. The code is stored in Git, reviewed and reused.

Benefits: repeatable results, fewer manual mistakes, version history, and fast setup of the same environment many times.

## 2. How does Terraform work?
1. You write the desired state in `.tf` files (HCL language).
2. `terraform init` downloads the providers.
3. `terraform plan` compares the code with the state file and the real infrastructure, and shows what will change.
4. `terraform apply` makes those changes through the provider's API.
5. Terraform saves the result in the state file.

Terraform is declarative: you describe what you want, and Terraform works out how to get there.

## 3. What is the Terraform state file?
The state file (`terraform.tfstate`) is where Terraform records the resources it created and their current details. Terraform uses it to know what already exists, so it only changes what is needed.

Important points:
- It can contain sensitive values, so do not commit it to Git.
- In teams, store it in a remote backend (for example S3 or Terraform Cloud) with locking.
- Check it with `terraform state list` and `terraform state show <resource>`.

## 4. What is the difference between apply and plan?
| `terraform plan` | `terraform apply` |
|---|---|
| Shows a preview of the changes | Makes the changes for real |
| Creates, changes and deletes nothing | Creates, changes or deletes resources |
| Safe to run any time | Updates the state file |

Best practice: always run `plan` first and read it, then run `apply`.

## 5. What are Terraform providers?
Providers are plugins that let Terraform talk to a platform, such as AWS, Azure, Kubernetes or Docker. Each provider adds its own resource types.

In this project, the provider is `kreuzwerker/docker`, which gives the resources `docker_image` and `docker_container`. `terraform init` downloads it.

## 6. What is resource dependency?
A dependency means one resource must exist before another. Terraform builds a dependency graph and creates resources in the right order.

- **Implicit:** created automatically when one resource references another. Here, `docker_container.nginx` uses `docker_image.nginx.image_id`, so the image is created first.
- **Explicit:** set manually with `depends_on = [ ... ]` when there is no direct reference.

Resources that do not depend on each other can be created in parallel.

## 7. How do you handle secret variables?
- Mark variables with `sensitive = true` so they are hidden in the plan and output.
- Pass values with environment variables (`TF_VAR_name`) or a `.tfvars` file that is listed in `.gitignore`.
- Never write secrets in `.tf` files or commit them to Git.
- Keep the state file private, because it can contain secrets.
- For real projects, use a secret manager (HashiCorp Vault, AWS Secrets Manager) or CI/CD secrets.

## 8. Explain the benefits of Terraform.
- **Declarative and simple:** describe the end result, not the steps.
- **Multi-cloud:** one tool for AWS, Azure, GCP, Docker, Kubernetes and more.
- **Plan before apply:** you see the changes before they happen.
- **Repeatable and consistent:** the same code gives the same environment.
- **Version control:** infrastructure changes are tracked in Git.
- **Fast cleanup:** `terraform destroy` removes everything.
- **Large community and many providers.**