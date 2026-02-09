# SYS-265 – Docker Containerization Lab

Deliverable 11: Technical Journal

## Overview

In this lab, I deployed and configured a Docker host running Ubuntu Server. The work included configuring networking with Netplan, managing hostnames and users, installing Docker and Docker Compose, and deploying containerized applications including a Python web application and a WordPress stack. The lab focused on container fundamentals, Ubuntu-specific administration, and Docker networking concepts.

## Configuring Networking with Netplan on Ubuntu

Ubuntu Server uses Netplan for network configuration instead of the legacy network scripts used by CentOS/Rocky Linux. Netplan configuration files are stored in /etc/netplan/ and use YAML syntax, which is strictly indentation-sensitive.

Key Takeaways:
- Netplan configuration files use YAML
- Spaces must be used instead of tabs
- Incorrect indentation will cause configuration failures
- Changes are applied using netplan apply

Example Static IP Configuration:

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

Apply the configuration:

sudo netplan apply

This ensured the Docker host had a persistent static IP address, correct gateway, and DNS configuration.

## Hostname and System Identity Configuration

Ubuntu cloud images rely on cloud-init, which can overwrite hostnames after a reboot. To ensure hostname persistence, several configuration files were updated.

Steps Performed:

1. Set the system hostname:

sudo hostnamectl set-hostname docker01-yourname

2. Update /etc/hosts:

127.0.1.1   docker01-yourname

3. Update cloud-init configuration in /etc/cloud/cloud.cfg:

preserve_hostname: true

These steps ensured the hostname remained consistent across system reboots.

## Sudo Users and Administrative Groups

Ubuntu differs from RockyOS/CentOS in how administrative privileges are assigned.

Differences:
- Ubuntu uses the sudo group for administrative users
- RockyOS/CentOS uses the wheel group

To verify group membership:

id champuser

Add the named user to the sudo group:

sudo usermod -aG sudo champuser

Root access was obtained using:

sudo -i

Remote root SSH access was disabled for security.

## Docker Installation and Common Commands

Docker and Docker Compose were installed following official documentation.

Frequently Used Docker Commands:

- docker ps - List running containers
- docker ps -a - List all containers
- docker images - List downloaded images
- docker run - Create and start a container
- docker stop - Stop a container
- docker rm - Remove a container
- docker rmi - Remove an image
- docker logs - View container logs

Docker Run Flags:
- -d (--detach): Runs a container in the background
- -P (--publish-all): Maps exposed container ports to random high-numbered host ports

## Docker Networking and Port Mapping

Docker automatically configures network address translation (NAT) and packet forwarding on the host system.

Example output from docker ps:

0.0.0.0:32768->80/tcp

This indicates:
- TCP port 32768 on the host is forwarded to port 80 inside the container
- External traffic must be allowed to the host port, not the container port

In this environment, firewall rules were enforced using an external pfSense firewall rather than host-based firewalld.

## Containers and the Linux Kernel

While running an Ubuntu container, the kernel version reported inside the container matched the host system kernel.

Explanation:

Docker containers:
- Share the host's kernel
- Do not run a separate kernel
- Use Linux namespaces and cgroups for isolation

This demonstrates that containers are not virtual machines but lightweight isolated processes.

## WordPress Deployment with Docker Compose

Docker Compose was used to deploy a WordPress application consisting of:
- A WordPress container
- A MySQL database container
- Persistent storage volumes

Using docker-compose.yml allowed:
- Declarative service definitions
- Simplified multi-container orchestration
- Consistent and repeatable deployments

This approach is more maintainable than managing individual containers with docker run.