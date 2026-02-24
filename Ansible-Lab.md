# 🤖 SYS-265 Automation with Ansible Lab
> **Environment:** logan.local | Ubuntu Controller → Rocky Linux + Windows targets

---

## 📋 Table of Contents
1. [Lab Architecture](#lab-architecture)
2. [Part 1: Controller Setup](#part-1-controller-setup-ubuntu--controller01-logan)
3. [Part 2: Managed Node Setup](#part-2-managed-node-setup-rocky-linux)
4. [Part 3: SSH Key Setup](#part-3-ssh-key-setup)
5. [Part 4: Inventory & First Run](#part-4-ansible-directory-structure-and-inventory)
6. [Part 5: Windows Host Preparation](#part-5-windows-host-preparation)
7. [Part 6: Webmin Playbook](#part-6-webmin-playbook)
8. [Part 7: Apache Playbook](#part-7-apache-playbook)
9. [Part 8: Windows Software via Chocolatey](#part-8-windows-software-deployment-via-chocolatey)
10. [Config Files Reference](#config-files-reference)
11. [Deliverables Checklist](#deliverables-checklist)

---

## 🖥️ Lab Architecture

| Machine | IP | OS | Role |
|---|---|---|---|
| fw01-logan | 10.0.5.2 | pfSense | Firewall/Gateway |
| ad01-logan | 10.0.5.5 | Windows Server Core | Domain Controller / DNS |
| mgmt01-logan | 10.0.5.10 | Windows Server 2022 | Management / Ansible Windows Target |
| wks01-logan | 10.0.5.154 (DHCP) | Windows 11 | Workstation / Ansible Windows Target |
| controller01-logan | 10.0.5.90 | Ubuntu | Ansible Controller |
| ansible01-logan | 10.0.5.91 | Rocky Linux | Ansible Managed Node |
| ansible02-logan | 10.0.5.92 | Rocky Linux | Ansible Managed Node (Webmin) |

---

## Part 1: Controller Setup (Ubuntu — controller01-logan)

### Network Configuration
```bash
# Check interface name
ip a

# Edit netplan config
sudo vim /etc/netplan/50-cloud-init.yaml
```

Netplan file content:
```yaml
network:
  ethernets:
    ens18:
      addresses: [10.0.5.90/24]
      nameservers:
        addresses: [10.0.5.5]
        search: [logan.local]
      routes:
        - to: default
          via: 10.0.5.2
  version: 2
```

```bash
# Apply config
sudo netplan apply

# Set hostname
sudo hostnamectl set-hostname controller01-logan
```

### Create User Accounts
```bash
# Create named sudo user
sudo adduser logan
sudo usermod -aG sudo logan

# Create deployer user
sudo adduser deployer
sudo usermod -aG sudo deployer
```

### Configure Passwordless Sudo for Deployer
```bash
sudo vi /etc/sudoers.d/sys265
```
Add this line:
```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

### Install Ansible
```bash
sudo apt install ansible sshpass python3-paramiko -y

# Verify installation
ansible --version
```

### Install Windows Ansible Collection
```bash
ansible-galaxy collection install ansible.windows
```

---

## Part 2: Managed Node Setup (Rocky Linux)

> Run on both **ansible01-logan** and **ansible02-logan**, adjusting IP and hostname as needed.

### Network Configuration
```bash
# ansible01-logan
sudo nmcli con mod ens18 ipv4.addresses 10.0.5.91/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
sudo nmcli con mod ens18 ipv4.dns 10.0.5.5
sudo nmcli con mod ens18 ipv4.method manual
sudo nmcli con up ens18

# ansible02-logan
sudo nmcli con mod ens18 ipv4.addresses 10.0.5.92/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
sudo nmcli con mod ens18 ipv4.dns 10.0.5.5
sudo nmcli con mod ens18 ipv4.method manual
sudo nmcli con up ens18
```

### Set Hostnames
```bash
# On ansible01
sudo hostnamectl set-hostname ansible01-logan

# On ansible02
sudo hostnamectl set-hostname ansible02-logan
```

### Create Deployer User
```bash
sudo useradd -m -G wheel deployer
sudo passwd deployer
```

### Configure Passwordless Sudo
```bash
sudo vi /etc/sudoers.d/sys265
```
Add:
```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

---

## Part 3: SSH Key Setup

> Run these commands on **controller01-logan** as the **deployer** user.

```bash
# Switch to deployer
sudo su - deployer

# Start ssh-agent
eval $(ssh-agent)

# Generate RSA keypair (set a passphrase when prompted)
ssh-keygen -t rsa

# Add key to agent for 4 hours
ssh-add -t 14400 ~/.ssh/id_rsa

# Copy public key to managed nodes
ssh-copy-id deployer@ansible01-logan
ssh-copy-id deployer@ansible02-logan

# Test passwordless SSH
ssh deployer@ansible01-logan
ssh deployer@ansible02-logan
```

> ⚠️ You must re-run `eval $(ssh-agent)` and `ssh-add -t 14400 ~/.ssh/id_rsa` at the start of each session since the key expires after 4 hours.

---

## Part 4: Ansible Directory Structure and Inventory

```bash
# As deployer on controller01-logan
mkdir -p ~/ansible/roles
cd ~/ansible
```

### `inventory.txt`
```ini
ansible01-logan

[webmin]
ansible02-logan

[windows]
mgmt01-logan
wks01-logan

[windows:vars]
ansible_shell_type=powershell
ansible_shell_executable=None
```

### `ansible.cfg`
```ini
[defaults]
host_key_checking = false
```

### First Run — Test Ping
```bash
# Ping all Linux hosts
ansible all -m ping -i inventory.txt

# Ad-hoc command examples
ansible all -a "hostname" -i inventory.txt
ansible all -a "df -h" -i inventory.txt
ansible all -a "uptime" -i inventory.txt
ansible all -a "free -m" -i inventory.txt

# Ping only webmin group
ansible webmin -m ping -i inventory.txt
```

---

## Part 5: Windows Host Preparation

> Run on both **mgmt01-logan** and **wks01-logan** in a **64-bit Administrator PowerShell** (not x86).

### Install and Start OpenSSH Server
```powershell
# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start and enable sshd
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

# Verify
Get-Service sshd
```

### Set PowerShell as Default SSH Shell
> ⚠️ Must be run in **64-bit PowerShell as Administrator**, NOT the x86 version.

```powershell
# Set registry key
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

# Create OpenSSH registry key if it doesn't exist
New-Item -Path "HKLM:\SOFTWARE\OpenSSH" -Force

# Set PowerShell as default shell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

# Clean up sshd_config and insert DefaultShell before Match Group block
Stop-Service sshd

(Get-Content C:\ProgramData\ssh\sshd_config) | Where-Object { $_ -notmatch "DefaultShell" } | Set-Content C:\ProgramData\ssh\sshd_config

$content = Get-Content C:\ProgramData\ssh\sshd_config
$matchIndex = ($content | Select-String "Match Group administrators").LineNumber - 1
$newContent = $content[0..($matchIndex-1)] + "DefaultShell C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" + "" + $content[$matchIndex..($content.Length-1)]
$newContent | Set-Content C:\ProgramData\ssh\sshd_config

# Verify config
Get-Content C:\ProgramData\ssh\sshd_config | Select-String -Pattern "DefaultShell|Match Group"

# Restart sshd
Start-Service sshd
Get-Service sshd
```

### Test Windows Ping from Controller
```bash
ansible windows -i inventory.txt -m ansible.windows.win_ping -u logan.lammey-adm@logan.local --ask-pass
```

---

## Part 6: Webmin Playbook

> The original `semuadmin.webmin` Galaxy role is deprecated — using a custom playbook instead.

### `roles/webmin.yml`
```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true

  tasks:
    - name: Add webmin repository
      yum_repository:
        name: webmin
        description: Webmin Repository
        baseurl: https://download.webmin.com/download/yum
        gpgkey: https://download.webmin.com/jcameron-key.asc
        gpgcheck: yes
        enabled: yes

    - name: Install webmin
      dnf:
        name: webmin
        state: present

    - name: Start and enable webmin service
      systemd:
        name: webmin
        state: started
        enabled: true

    - name: Open port 10000 in firewalld
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
        immediate: true
```

```bash
ansible-playbook -i inventory.txt roles/webmin.yml
```

Access Webmin at `https://ansible02-logan:10000` — login as **root**.

---

## Part 7: Apache Playbook

### `roles/apache.yml`
```yaml
---
- name: Install Apache on ansible01
  hosts: ansible01-logan
  become: true

  tasks:
    - name: Install httpd
      dnf:
        name: httpd
        state: present

    - name: Start and enable httpd
      systemd:
        name: httpd
        state: started
        enabled: true

    - name: Open port 80 in firewalld
      firewalld:
        port: 80/tcp
        permanent: true
        state: enabled
        immediate: true

    - name: Create index.html
      copy:
        content: "<h1>Hello from ansible01-logan!</h1>"
        dest: /var/www/html/index.html
```

```bash
ansible-playbook -i inventory.txt roles/apache.yml
```

Verify by browsing to `http://ansible01-logan` from mgmt01.

---

## Part 8: Windows Software Deployment via Chocolatey

> ⚠️ Chocolatey **requires Administrator elevation**. The most common error is running without admin rights — make sure you connect as `logan.lammey-adm@logan.local`.
>
> ⚠️ Chocolatey rate-limits public connections. If it fails, **wait and try again later** — don't keep retrying.

### `roles/windows_software.yml`
```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

```bash
ansible-playbook -i inventory.txt roles/windows_software.yml -u logan.lammey-adm@logan.local --ask-pass
```

### Verify installed packages on mgmt01
```powershell
choco list
```

---

## Config Files Reference

### `inventory.txt`
```ini
ansible01-logan

[webmin]
ansible02-logan

[windows]
mgmt01-logan
wks01-logan

[windows:vars]
ansible_shell_type=powershell
ansible_shell_executable=None
```

### `ansible.cfg`
```ini
[defaults]
host_key_checking = false
```

### Directory Structure
```
~/ansible/
├── ansible.cfg
├── inventory.txt
└── roles/
    ├── webmin.yml
    ├── apache.yml
    └── windows_software.yml
```

---


---