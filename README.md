# 🌍 Multi-Environment Infrastructure Provisioning and Configuration Management Using Terraform & Ansible

## 📌 Project Overview

This project demonstrates an end-to-end **Infrastructure as Code (IaC) and Configuration Management workflow** by integrating **Terraform and Ansible** with AWS EC2.

The main objective is to automate the provisioning and configuration of web servers across three different environments:

- **Development (Dev)**
- **Staging (Stage)**
- **Production (Prod)**

Terraform is responsible for provisioning the AWS infrastructure, while Ansible handles server configuration and application deployment. A Python script dynamically generates the Ansible inventory using Terraform output, connecting both tools in a single deployment workflow.

The project also includes a deployment script (`deploy.sh`) to automate the complete process.

This project provides practical experience with infrastructure automation, environment separation, configuration management, SSH-based server administration, and repeatable deployments.

---

## 🎯 Project Objectives

- Automate AWS EC2 infrastructure provisioning using Terraform.
- Understand how Infrastructure as Code works in real-world environments.
- Configure Linux servers using Ansible.
- Manage Dev, Stage, and Prod environments independently.
- Generate Ansible inventory dynamically using Terraform outputs.
- Automate Nginx installation and web page deployment.
- Integrate Terraform and Ansible into a single deployment workflow.
- Understand how infrastructure provisioning and configuration management work together.

---

## 🏗️ Project Architecture

The project follows a simple automated infrastructure deployment workflow.

```text
                 Developer
                     |
                     |
               deploy.sh
                     |
                     v
              Terraform
                     |
                     v
             AWS Infrastructure
                     |
          -----------------------
          |          |          |
          v          v          v
       DEV EC2    STAGE EC2   PROD EC2
       Instances  Instances   Instances
          |          |          |
          -----------------------
                     |
                     v
             Terraform Outputs
                     |
                     v
          Python Inventory Script
                     |
                     v
             Ansible Inventory
                     |
                     v
             Ansible Playbook
                     |
                     v
          Install and Configure Nginx
                     |
                     v
           Deploy Environment-Specific
                  HTML Pages
                     |
          -----------------------
          |          |          |
          v          v          v
       DEV Web    STAGE Web   PROD Web
       Application Application Application
```

### 🔄 How the Architecture Works

1. The developer starts the deployment using `deploy.sh`.
2. Terraform provisions the required AWS EC2 infrastructure.
3. Terraform outputs provide the public IP addresses of the provisioned instances.
4. A Python script reads the Terraform output and generates an Ansible inventory.
5. Ansible connects to the EC2 instances through SSH.
6. The Ansible playbook installs and configures Nginx.
7. Environment-specific HTML pages are deployed to the corresponding servers.
8. The deployed web pages can be accessed through the EC2 public IP addresses.

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the web servers |
| Terraform | Infrastructure provisioning |
| Ansible | Configuration management |
| Python | Dynamic Ansible inventory generation |
| Nginx | Web server |
| Ubuntu/Linux | Server operating environment |
| SSH | Secure remote server connectivity |
| Git & GitHub | Version control and project hosting |

---

## 📁 Project Structure

```text
multistage_terra_ansible/
│
├── terra-config/
│   ├── main.tf
│   ├── provider.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── output.json
│
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   └── hosts.ini
│   │
│   ├── playbook.yml
│   │
│   └── roles/
│       └── webserver/
│           ├── tasks/
│           │   └── main.yml
│           │
│           └── files/
│               ├── index-dev.html
│               ├── index-stage.html
│               └── index-prod.html
│
├── scripts/
│   └── generate_inventory.py
│
├── deploy.sh
│
└── README.md
```

### 📂 Important File Responsibilities

**Terraform Configuration**

- `main.tf` – Defines the AWS infrastructure resources.
- `provider.tf` – Configures the Terraform AWS provider.
- `variables.tf` – Defines reusable input variables.
- `outputs.tf` – Exposes infrastructure information such as EC2 public IP addresses.
- `output.json` – Stores Terraform output in JSON format for inventory generation.

**Ansible Configuration**

- `ansible.cfg` – Contains Ansible configuration settings.
- `inventory/hosts.ini` – Contains the target EC2 hosts and environment groups.
- `playbook.yml` – Defines the configuration management workflow.
- `roles/webserver/tasks/main.yml` – Contains the web server configuration tasks.
- `roles/webserver/files/` – Contains environment-specific HTML pages.

**Automation Scripts**

- `generate_inventory.py` – Converts Terraform output into an Ansible inventory.
- `deploy.sh` – Automates the Terraform, inventory generation, and Ansible deployment workflow.

---

## ⚙️ How Terraform and Ansible Work Together

Terraform and Ansible solve two different problems in infrastructure automation.

### 1. Terraform – Infrastructure Provisioning

Terraform is used to create and manage AWS infrastructure.

In this project, Terraform provisions EC2 instances for the Dev, Stage, and Prod environments.

Its responsibilities include:

- Configuring the AWS provider.
- Defining infrastructure resources.
- Provisioning EC2 instances.
- Configuring security group access.
- Exposing instance public IP addresses through outputs.

### 2. Ansible – Configuration Management

After Terraform provisions the infrastructure, Ansible configures the EC2 instances.

Its responsibilities include:

- Connecting to remote EC2 instances through SSH.
- Installing Nginx.
- Configuring the web server.
- Deploying the appropriate HTML page.
- Applying configuration to the target environment.

### 3. Python – Dynamic Inventory Generation

The Python inventory-generation script connects the Terraform and Ansible stages.

It reads the Terraform output JSON and generates an Ansible inventory file containing the target server information.

This avoids manually entering EC2 public IP addresses into the inventory after every infrastructure deployment.

---

## 🌐 Environment Configuration

The project separates infrastructure into three environments.

| Environment | EC2 Instances | Purpose |
|---|---:|---|
| Dev | 2 | Development and initial testing |
| Stage | 2 | Pre-production validation |
| Prod | 2 | Production-style deployment |
| **Total** | **6** | **Multi-environment infrastructure** |

### 🔹 Development Environment

The Dev environment is used for development and initial testing.

- Deploys a developer-themed web page.
- Provides an environment for testing configuration changes.
- Helps validate the deployment workflow.

### 🔹 Staging Environment

The Stage environment is used for pre-production validation.

- Deploys a staging-themed web page.
- Helps verify the application before production deployment.
- Provides a separate environment for testing.

### 🔹 Production Environment

The Prod environment represents the production-style deployment.

- Deploys a portfolio-themed web page.
- Demonstrates a separate production configuration.
- Helps understand environment-based deployment practices.

---

## 🚀 Project Setup and Execution

### 1. Prerequisites

Before starting, make sure you have:

- An AWS account.
- An Ubuntu/Linux machine or EC2 instance for running the automation.
- AWS CLI configured with appropriate permissions.
- Terraform installed.
- Ansible installed.
- Python 3 installed.
- Git installed.
- An SSH key pair configured for EC2 access.

Verify the installations:

```bash
terraform --version
ansible --version
python3 --version
aws --version
git --version
```

### 2. Clone the Repository

```bash
git clone https://github.com/PranayThombre/multistage_terra_ansible.git

cd multistage_terra_ansible
```

### 3. Configure SSH Access

Generate an SSH key if you do not already have one:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/appKey
```

Configure the corresponding public key in the Terraform EC2 key pair configuration.

Make sure the private key is available to Ansible and has appropriate permissions:

```bash
chmod 400 ~/.ssh/appKey
```

**Important:** Never upload your private SSH key or AWS credentials to GitHub.

### 4. Initialize Terraform

Navigate to the Terraform configuration directory:

```bash
cd terra-config
```

Initialize Terraform:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review the infrastructure changes:

```bash
terraform plan
```

### 5. Provision AWS Infrastructure

Apply the Terraform configuration:

```bash
terraform apply
```

Review the proposed changes and confirm the operation.

After successful provisioning, export the required Terraform output:

```bash
terraform output -json instance_public_ips > output.json
```

This creates a JSON file containing the instance public IP information required by the inventory-generation workflow.

### 6. Generate Dynamic Ansible Inventory

Return to the project root:

```bash
cd ..
```

Run the Python inventory-generation script:

```bash
python3 scripts/generate_inventory.py
```

The script processes the Terraform output and generates the Ansible inventory file.

Expected inventory location:

```text
ansible/inventory/hosts.ini
```

Verify the generated inventory:

```bash
cat ansible/inventory/hosts.ini
```

### 7. Execute the Ansible Playbook

Run the Ansible playbook:

```bash
ansible-playbook -i ansible/inventory/hosts.ini ansible/playbook.yml
```

Ansible connects to the EC2 instances and performs the configured web server setup and deployment tasks.

### 8. Verify the Deployment

Check the generated inventory and obtain the EC2 public IP addresses.

Open the corresponding public IP addresses in a browser:

```text
http://<DEV-PUBLIC-IP>
http://<STAGE-PUBLIC-IP>
http://<PROD-PUBLIC-IP>
```

You should see the corresponding environment-specific web pages.

**Note:** These URLs require the EC2 security group and Nginx configuration to allow HTTP traffic.

---
<p align="center">
  <img src="./screenshots/08-development-environment.png" width="100%">
</p>

<p align="center">
  <img src="./screenshots/09-staging-environment.png" width="100%">
</p>

<p align="center">
  <img src="./screenshots/10-production-environment.png" width="100%">
</p>

## ⚡ One-Click Deployment

The project includes a shell script called `deploy.sh` to automate the complete workflow.

From the project root:

```bash
chmod +x deploy.sh

./deploy.sh
```

The intended automation workflow is:

1. Execute Terraform infrastructure provisioning.
2. Generate Terraform output in JSON format.
3. Generate the Ansible inventory using Python.
4. Execute the Ansible playbook.
5. Configure the EC2 instances and deploy the web pages.

This reduces manual execution steps and makes the deployment process easier to repeat.

---

## 🔐 AWS Security Considerations

Security is an important part of infrastructure automation.

Important considerations for this project:

- Use SSH key-based authentication for EC2 access.
- Avoid exposing SSH access to the entire internet in production.
- Allow HTTP traffic only where required.
- Never commit AWS access keys or private SSH keys to GitHub.
- Use an IAM identity with only the permissions required by Terraform.
- Protect Terraform state files because they may contain sensitive infrastructure information.
- Review security group rules before provisioning resources.

For a production environment, consider restricting SSH access to a trusted IP address or using AWS Systems Manager Session Manager.

---

## 🧪 Testing and Validation

Use the following commands to verify the different stages.

### Terraform Validation

```bash
terraform fmt -check
terraform validate
terraform plan
```

### AWS Infrastructure Verification

```bash
aws ec2 describe-instances
```

### Ansible Inventory Verification

```bash
ansible-inventory -i ansible/inventory/hosts.ini --list
```

### Ansible Connectivity Test

```bash
ansible all -i ansible/inventory/hosts.ini -m ping
```

### Ansible Playbook Execution

```bash
ansible-playbook -i ansible/inventory/hosts.ini ansible/playbook.yml
```

### Nginx Service Verification

Connect to an EC2 instance and run:

```bash
sudo systemctl status nginx
```

---




---

⭐ If you find this project useful, consider giving the repository a star!
