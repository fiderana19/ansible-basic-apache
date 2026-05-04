# 🐳 Ansible Mini-Project: Apache Docker Deployment

This project automates the deployment of an **Apache container** across multiple client machines using Ansible. It demonstrates the use of custom roles, Jinja2 templates, and multi-node orchestration.

## 🏗️ Project Structure

The project follows a modular Ansible architecture:

```text
.
├── group_vars/           # Global variables 
├── host_vars/            # Host-specific configurations
├── roles/
│   └── basic-apache-container/
│       ├── tasks/        # Logic: setup-centos, install-docker, main tasks
│       ├── templates/    # Dynamic index.html.j2
│       └── vars/         # Role-specific variables
├── deploy-app.yml        # Main execution playbook
├── host.yml              # Inventory file
└── ansible.cfg           # Project configuration
```

## 🚀 Key Features

- **OS Preparation**: Automated setup for CentOS-based clients.
- **Docker Automation**: Automated installation of the Docker engine.
- **Container Orchestration**: Deploying and managing the Apache container lifecycle.
- **Dynamic Content**: Using **Jinja2 templates** to generate unique `index.html` pages for each node.

## 🛠️ Prerequisites

- Ansible installed on the control node.
- SSH access to client machines.
- Root or sudo privileges on clients.

-----

## ⭐️ Star

Don't hesitate to give a star, it will gives me a motivation for my projects and my progress.
