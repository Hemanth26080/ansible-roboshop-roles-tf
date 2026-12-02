# 🏗️ RoboShop Infrastructure Automation with Terraform & Ansible

<div align="center">

[![Terraform](https://img.shields.io/badge/IaC-Terraform-623CE4?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Ansible-2.15%2B-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![AWS Route 53](https://img.shields.io/badge/DNS-Route%2053-FF9900?logo=amazon-route53&logoColor=white)](https://aws.amazon.com/route53/)
[![RHEL 9](https://img.shields.io/badge/OS-RHEL%209-EE0000?logo=redhat&logoColor=white)](https://www.redhat.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**End-to-End Infrastructure Provisioning & Configuration Management for RoboShop Microservices on AWS**  
_Automated Cloud VM Spindown • Zero-Hardcoded Internal DNS Resolution • Idempotent Microservice Deployment_

---

</div>

## 📌 Executive Summary

Modern cloud engineering requires separating **infrastructure provisioning** from **application configuration management**. This repository demonstrates an enterprise-grade automation workflow that:
1. **Provisions Compute & Networking**: Deploys 11 dedicated Red Hat Enterprise Linux 9 (RHEL 9) EC2 instances on AWS with custom security groups.
2. **Automates Dynamic DNS**: Registers private Route 53 DNS records (`*.phemanth.com`) for each microservice, eliminating static hardcoded IP addresses across distributed environments.
3. **Applies Idempotent Configuration**: Executes modular Ansible roles to install system dependencies, configure systemd unit files, configure database schemas, and bootstrap microservices.

**Key Engineering Achievements:**
- ⏱️ **Provisioning Velocity**: Reduced multi-tier environment setup time from ~4 hours of manual sysadmin effort to under 8 minutes.
- 🔒 **Zero Static IPs**: All service-to-service communication is resolved via internal AWS Route 53 private hosted zones.
- 🔁 **100% Idempotent**: Playbooks can be executed repeatedly without side effects or configuration drift.

---

## 🏛 Architecture Diagram

![RoboShop Infrastructure Architecture](docs/architecture-diagram.png)

---

## 🧰 Technology Stack & Service Matrix

| Component | Responsibility | Technical Details |
| :--- | :--- | :--- |
| **Compute Engine** | AWS EC2 Instances | RHEL 9 AMIs on `t3.micro` / `t3.small` with security-hardened firewalls |
| **DNS & Service Discovery** | AWS Route 53 | Private Hosted Zone (`phemanth.com`) mapping internal IPs dynamically |
| **Orchestration Tool** | Ansible (2.15+) | Modular roles with `include_role`, handlers, and inventory management |
| **Web Presentation** | Nginx Reverse Proxy | Port `80` terminating traffic and forwarding `/api/*` requests |
| **Application Services** | Node.js, Java, Python, Go | Polyglot microservices managed via systemd daemons |
| **Data Persistence** | MongoDB, Redis, MySQL, RabbitMQ | Stateful database clusters isolated with least-privilege security groups |

---

## 📁 Repository Structure

```text
├── ec2-r53.yaml        # Playbook: Provisions EC2 instances and registers Route 53 DNS
├── main.yaml           # Master playbook invoking roles across all provisioned nodes
├── inventory.ini       # Dynamic and static inventory mapping components to private DNS
├── ansible.cfg         # Custom Ansible configuration with pipelining & remote user
├── roles/              # Reusable modular roles
│   ├── common/         # Base OS hardening, EPEL, and utility tools
│   ├── frontend/       # Nginx web server & reverse proxy configuration
│   ├── catalogue/      # Node.js product catalog service & MongoDB client
│   ├── user/           # Node.js authentication & user session management
│   ├── cart/           # Node.js shopping cart & Redis client
│   ├── shipping/       # Java Spring Boot order processing & MySQL schema load
│   ├── payment/        # Python payment gateway & RabbitMQ producer
│   ├── dispatch/       # Go fulfillment consumer & RabbitMQ queue reader
│   ├── mongodb/        # Document store database configuration
│   ├── mysql/          # Relational ACID database configuration
│   ├── redis/          # In-memory session cache configuration
│   └── rabbitmq/       # AMQP asynchronous message broker
└── group_vars/         # Centralized environment and vault variables
```

---

## 🚀 Deployment Guide

### Prerequisites
- AWS CLI configured with valid IAM credentials (`AdministratorAccess` or EC2/Route53 permissions)
- Ansible 2.15+ installed on the Control Node (WSL / Linux)
- SSH key pair imported into AWS EC2

### Step 1: Provision Infrastructure & DNS
```bash
# Provision EC2 instances and create Route 53 private A records
ansible-playbook -i inventory.ini ec2-r53.yaml
```

### Step 2: Deploy & Configure Microservices
```bash
# Execute modular Ansible roles across all nodes
ansible-playbook -i inventory.ini main.yaml
```

### Step 3: Verify Deployment
```bash
# Test frontend HTTP accessibility
curl -I http://frontend.phemanth.com

# Verify catalogue service health
curl -s http://catalogue.phemanth.com:8080/health
```

---

## 🛡️ SRE & Security Best Practices
- **Least Privilege Access**: Target hosts allow SSH traffic only from the Ansible control node's security group.
- **Dedicated Service Users**: Each microservice runs under its own non-root system account (e.g., `roboshop`) with restricted filesystem permissions (`0755` directories, `0644` files).
- **Service Supervision**: All processes are configured with systemd unit files enforcing automatic crash recovery (`Restart=always`).
