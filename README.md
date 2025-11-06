# ☁️ Ansible Multi-OS Automation Project

This project demonstrates how to automate the configuration and deployment of services on multiple EC2 instances running **Linux** and **Ubuntu** using **Ansible**.

---

## 🔧 Project Overview

The main goal of this project is to set up a centralized **Ansible Control Node** (Linux) to manage multiple **Ubuntu target nodes** for installing and configuring applications like:

- **HTTPD (Apache)** – on Web Servers  
- **Tree Utility** – on Utility Servers  
- **MariaDB** – on Database Servers  

---

## 🧠 Key Learning Outcomes

- Configured secure SSH connections using `.pem` key authentication.  
- Created a structured **inventory file (hosts)** with groups:
  - `[web]` – for web servers  
  - `[utility]` – for utility servers  
  - `[database]` – for database servers  
- Automated installation of multiple packages on different servers using **Ansible Playbooks**.  
- Managed **cross-OS automation** between Linux and Ubuntu instances.

---

Linkedin Link: https://www.linkedin.com/posts/i-am-md-faizan_ansible-devops-aws-activity-7392107116288950273-LdcH?utm_source=share&utm_medium=member_desktop&rcm=ACoAADqFwb0B3mY-3tfXzS8MUobP_65azcolSNo