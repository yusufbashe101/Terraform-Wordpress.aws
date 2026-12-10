Terraform WordPress Deployment on AWS

Project Overview

This project uses Terraform to define AWS infrastructure for hosting a WordPress server.

It demonstrates Infrastructure as Code (IaC), automating cloud resource provisioning instead of creating everything manually through the AWS Console.

Components

Component	Purpose
Terraform	Defines and provisions infrastructure
AWS Provider	Connects Terraform to AWS
Amazon EC2	Hosts the server
Ubuntu 22.04	Operating system
Security Group	Controls network traffic
User Data	Automates server configuration
Apache	Web server
PHP	Supports WordPress
MySQL	Database software
WordPress	Website application

Repository Structure

terraform-wordpress/
│
├── main.tf
├── README.md
├── architecture.png
└── .gitignore

GitHub Actions Workflows

The following are proposed workflows for automating the Terraform deployment. They need to be added under .github/workflows/ before they can be run.

Workflow	File	What it does
Terraform plan	terraform-plan.yml	Initialises Terraform, validates the configuration and previews infrastructure changes.
Terraform apply	terraform-apply.yml	Applies the Terraform configuration and provisions AWS infrastructure.
Terraform destroy	terraform-destroy.yml	Destroys the infrastructure when it is no longer required.

Terraform Deployment Commands

Initialise Terraform

terraform init

Validate configuration

terraform validate

Preview changes

terraform plan

Deploy infrastructure

terraform apply

Destroy infrastructure

terraform destroy

Key Concepts

* Infrastructure as Code (IaC).
* Terraform providers, resources and variables.
* AWS EC2 provisioning and security groups.
* Automated server configuration using User Data.

Security Considerations

* Never commit AWS credentials to GitHub.
* Keep Terraform state files out of the public repository.
* Restrict SSH access to trusted IP addresses.
* Destroy unused AWS resources to avoid unnecessary costs.

Project Status

Terraform configuration prepared for AWS infrastructure provisioning. Live deployment and WordPress functionality require verification.

⸻

Technologies: Terraform | AWS | EC2 | Ubuntu | Apache | PHP | MySQL | WordPress
