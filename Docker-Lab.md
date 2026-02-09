# SYS-265 – Docker Containerization Lab  
**Deliverable 11: Technical Journal Reflection**

## Overview
In this lab, I deployed and configured a Docker host running Ubuntu Server, installed Docker and Docker Compose, and deployed containerized applications including a Python web application and a WordPress stack. The lab emphasized container fundamentals, Ubuntu-specific system administration tasks, and networking considerations when running Docker behind a firewall.

---

## Configuring Networking with Netplan on Ubuntu

Unlike CentOS/Rocky Linux, Ubuntu Server uses **Netplan** to manage network configuration. Static IP configuration is performed via YAML files located in `/etc/netplan/`.

### Key Points Learned
- Netplan configuration files are YAML-based and **strictly indentation-sensitive**
- Spaces must be used instead of tabs
- Changes are applied using `netplan apply`

### Example Static IP Configuration
```yaml
network:
  version: 2
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 10.0.5.12/24
      gateway4: 10.0.5.1
      nameservers:
        addresses:
          - 10.0.5.1
After updating the file:

sudo netplan apply
This configured the Docker host (docker01) with a persistent static IP, gateway, and DNS settings.

Hostname and System Identity Configuration
Ubuntu cloud images use cloud-init, which can overwrite hostnames on reboot.

Steps Taken
Updated the hostname:

sudo hostnamectl set-hostname docker01-yourname
Updated /etc/hosts:

127.0.1.1   docker01-yourname
Modified /etc/cloud/cloud.cfg to preserve the hostname:

preserve_hostname: true
This ensured the hostname remained persistent across reboots.

Sudo Users and Administrative Groups in Ubuntu
Ubuntu differs from RockyOS/CentOS in how administrative privileges are assigned.

Key Difference
Ubuntu uses the sudo group for administrative access

CentOS/Rocky uses the wheel group

Using the id command:

id champuser
The named admin user was added to the correct group:

sudo usermod -aG sudo champuser
Remote root SSH access was disabled, and privilege escalation was performed using:

sudo -i
Docker Commands and Container Fundamentals
Throughout the lab, several frequently used Docker commands were introduced.

Common Docker Commands Used
Command	Purpose
docker ps	List running containers
docker ps -a	List all containers
docker images	List downloaded images
docker run	Create and start a container
docker stop	Stop a running container
docker rm	Remove a container
docker rmi	Remove an image
docker logs	View container logs
Docker Run Flags
-d (--detach): Runs the container in the background

-P (--publish-all): Maps exposed container ports to random high-numbered host ports

Docker Networking and Port Mapping
Docker automatically configures NAT and packet forwarding on the host system.

Example output from docker ps:

0.0.0.0:32768->80/tcp
This indicates:

Port 32768 on the host is forwarded to port 80 inside the container

External traffic must be allowed to the host port, not the container port

In this environment, firewall rules were handled externally via pfSense rather than host-based firewalld, requiring WAN port forwarding instead of local firewall rules.

Containers and the Linux Kernel
When running an Ubuntu container inside Docker, the kernel version inside the container matched the host kernel.

Explanation
Docker containers:

Do not run their own kernel

Share the host’s kernel

Isolate processes using namespaces and cgroups

This explains why the kernel version inside the container matched the host OS.

WordPress with Docker Compose
Docker Compose was used to deploy a multi-container WordPress application consisting of:

WordPress (Apache + PHP)

MySQL database

Persistent storage volumes

Using docker-compose.yml allowed:

Declarative configuration

Repeatable deployments

Simplified management of dependent services

This approach is significantly more scalable and maintainable than running containers individually with docker run.