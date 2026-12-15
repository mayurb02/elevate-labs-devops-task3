# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
Provision and manage a local Nginx Docker container using Terraform (Infrastructure as Code).

## Tools Used
- **Terraform**
- **Docker Desktop**
- **VS Code**

## Steps Executed
1. **Configured Provider & Resources (`main.tf`):** Defined the `kreuzwerker/docker` provider along with `docker_image` (`nginx:latest`) and `docker_container` (`my-terraform-nginx` mapped to port `8080:80`).
2. **Initialized Terraform:** Ran `terraform init` to download and initialize the Docker provider plugin.
3. **Execution Plan:** Ran `terraform plan` to preview the infrastructure changes before creation.
4. **Provisioned Infrastructure:** Ran `terraform apply -auto-approve` to pull the Nginx image and start the container locally.
5. **Verified State:** Checked managed resources using `terraform state list` and inspected `terraform.tfstate`.
6. **Destroyed Infrastructure:** Ran `terraform destroy -auto-approve` to cleanly remove the container and image.

---

## Interview Questions & Answers

**1. What is IaC (Infrastructure as Code)?**  
IaC is the practice of managing and provisioning infrastructure (servers, containers, networks) through machine-readable configuration files instead of manual setup, making deployments consistent, repeatable, and version-controlled.

**2. How does Terraform work?**  
Terraform reads declarative configuration files (`.tf`), compares the desired state with the current infrastructure recorded in the state file, builds an execution plan, and calls provider APIs (like Docker or AWS) to create, update, or destroy resources.

**3. What is the Terraform state file?**  
The `terraform.tfstate` file stores a mapping between your Terraform configuration and the real-world resources created. Terraform uses it to track resource metadata, detect drift, and determine what changes need to be applied.

**4. Difference between `terraform plan` and `terraform apply`?**  
- `terraform plan` creates a dry-run preview showing what resources will be created, modified, or destroyed without making actual changes.  
- `terraform apply` executes that plan and makes the real changes to the infrastructure.

**5. What are Terraform providers?**  
Providers are plugins (such as `kreuzwerker/docker`, `aws`, or `azurerm`) that allow Terraform to interact with cloud platforms, SaaS providers, and local APIs to manage their resources.

**6. What is resource dependency?**  
Resource dependency defines the order in which Terraform creates or destroys resources. Implicit dependencies occur automatically when one resource references another's attribute (e.g., container referencing `docker_image.nginx.image_id`), while explicit dependencies use the `depends_on` meta-argument.

**7. How do you handle secret variables?**  
Secrets are kept out of `.tf` files and version control by marking variables with `sensitive = true`, passing them via environment variables (`TF_VAR_name`), using a git-ignored `terraform.tfvars` file, or integrating external secret managers like AWS Secrets Manager or HashiCorp Vault.

**8. Explain the benefits of Terraform.**  
Terraform is multi-cloud and platform-agnostic, uses human-readable declarative syntax (HCL), tracks infrastructure changes via state management, previews changes safely with `plan`, and enables reusable modules across teams.
