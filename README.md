# Docker Deployment with Ansible

This project allows you to install Docker and Docker Compose on Debian 12 and RHEL / AlmaLinux 9 machines using Ansible.

## Prerequisites

- Ansible installed on the control machine
- SSH access to target machines with sudo privileges
- Target machines running Debian 12, RHEL or AlmaLinux 9

## Usage

1. Adapt the `inventory.yml` file with your hosts.

2. Run the playbook

## Features

- Installs Docker on Debian 12, RHEL and AlmaLinux 9
- Installs Docker Compose via the official binary
- Manages EPEL repositories for RHEL/AlmaLinux
- Starts and enables the Docker service