# Infrastructure as Code (IaC) with Terraform

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker. The objective was to provision a local Docker container using Terraform instead of manually creating it through Docker commands.

I used the Docker provider in Terraform to download the Nginx image, create a Docker container, and deploy a simple website locally.

## Technologies Used

- **Terraform** – Infrastructure provisioning using code.
- **Docker** – Containerization platform.
- **Nginx** – Web server to host the website.
- **HTML & CSS** – Website development.
- **PowerShell** – Command-line environment.

## How I Completed This Project

### 1. Created Terraform Configuration

Created a `main.tf` file and configured the Docker provider. Defined the Docker image and container resources using Terraform.

### 2. Initialized Terraform

Executed `terraform init` to initialize the working directory and download the required Docker provider.

### 3. Validated and Planned

Used `terraform fmt`, `terraform validate`, and `terraform plan` to format the configuration, check for errors, and review the infrastructure changes before deployment.

### 4. Provisioned Docker Container

Executed `terraform apply` to download the Nginx image and create a Docker container automatically.

### 5. Deployed the Website

Created a simple website using HTML and CSS and mounted the website directory into the Nginx container.

Accessed the deployed website through `http://localhost:8083`.

### 6. Managed Terraform State

Used Terraform state commands to inspect the resources managed by Terraform.

- `terraform state list`
- `terraform state show`

### 7. Destroyed Infrastructure

Executed `terraform destroy` to remove the Terraform-managed Docker resources after completing the deployment.

## Project Workflow

```text
Terraform Configuration (main.tf)
             |
             v
       Terraform Init
             |
             v
       Terraform Plan
             |
             v
       Terraform Apply
             |
             v
       Docker Image (Nginx)
             |
             v
       Docker Container
             |
             v
       Nginx Website
             |
             v
       localhost:8083
             |
             v
       Terraform Destroy
```

## Project Structure

```text
Terraform-Docker/
│
├── main.tf
├── .terraform.lock.hcl
├── .gitignore
├── README.md
│
└── screenshots/
    ├── terraform-init.png
    ├── terraform-plan.png
    ├── terraform-apply.png
    ├── nginx-website.png
    ├── terraform-state.png
    └── terraform-destroy.png
```

## Screenshots

### 1. Terraform Initialization
<img width="1031" height="457" alt="image" src="https://github.com/user-attachments/assets/6a3149cf-a350-4d97-b83a-5a73039c24f4" />


### 3. Terraform Execution Plan
<img width="1100" height="980" alt="image" src="https://github.com/user-attachments/assets/5449b482-6446-44dd-bf9e-4d60b01e7e46" />


### 4. Terraform Apply
<img width="1020" height="991" alt="image" src="https://github.com/user-attachments/assets/1318ee23-d4a3-4f2b-9de9-9936b95b261d" />

### 6. Website Deployment
<img width="1351" height="640" alt="image" src="https://github.com/user-attachments/assets/545a5be1-1602-4bb7-8156-52b869c5b4d5" />


### 7. Terraform State Management
<img width="835" height="980" alt="image" src="https://github.com/user-attachments/assets/ef04d6eb-cffa-4ab2-9af6-836700de1fec" />


### 8. Terraform Destroy
<img width="1156" height="450" alt="image" src="https://github.com/user-attachments/assets/1c5f9b33-ed50-4359-a032-6c590a70cad9" />


## Key Learnings

- Understood Infrastructure as Code (IaC).
- Learned Terraform providers and resources.
- Practiced Terraform initialization, planning, and applying.
- Provisioned Docker containers using Terraform.
- Understood Terraform state management.
- Learned how to destroy infrastructure using Terraform.

## Author

**Vinay Jonnadula**

Aspiring DevOps Engineer

GitHub: [Vinay Jonnadula](https://github.com/vinayjonnadula11-svg)

