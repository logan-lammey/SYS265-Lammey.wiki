# Lab: Network Management (SNMP)

## Core Concepts

### Simple Network Management Protocol (SNMP)

SNMP is a protocol used to monitor and manage network devices and servers. It allows a monitoring system to query devices for system information such as uptime, CPU usage, memory, and interface stats.

### SNMP Components

- **SNMP Agent** – Runs on the target system (e.g., fw01, web01, ad01) and responds to SNMP requests.
- **SNMP Manager** – The system that sends SNMP queries (e.g., nmon01).
- **MIB (Management Information Base)** – A structured database of objects that SNMP can query.

### Community Strings

Community strings act like a shared password between the SNMP manager and the agent.

- **rocommunity** = read-only access
- In this lab, a community string such as `SYS265` is used.

### SNMP Versions

- **SNMP v2c** – Used in this lab. Sends data and community strings in clear text.
- **SNMP v3** – More secure. Supports authentication and encryption.

### Security Implications

- SNMP v2c traffic is not encrypted.
- Community strings can be captured with packet sniffing tools.
- SNMP access should be restricted by IP and firewall rules.

## Useful Commands

### On nmon01 (SNMP Manager)

**Install SNMP tools:**
```bash
sudo apt install snmp snmp-mibs-downloader -y
```

**Verify DNS resolution:**
```bash
nslookup fw01
nslookup web01
nslookup ad01
```

**Query system information:**
```bash
snmpwalk -v2c -c SYS265 fw01 system
snmpwalk -v2c -c SYS265 web01 system
snmpwalk -v2c -c SYS265 ad01 system
```

**Query all available SNMP data:**
```bash
snmpwalk -v2c -c SYS265 ad01
```
## On web01 (SNMP Agent)

**Install SNMP daemon:**
```bash
sudo apt install snmpd -y
```

**Backup default configuration:**
```bash
sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
```

**Edit SNMP configuration:**
```bash
sudo nano /etc/snmp/snmpd.conf
```

**Example minimal config:**
```
agentAddress udp:161
rocommunity SYS265
sysLocation Server Room
sysContact Your Name
```

**Enable and start SNMP service:**
```bash
sudo systemctl enable snmpd
sudo systemctl start snmpd
```

**Check SNMP service status:**
```bash
sudo systemctl status snmpd
```

**Allow SNMP through firewall:**
```bash
sudo ufw allow 161/udp
```

## On AD01 (Windows)

**Open remote PowerShell session:**
```powershell
Enter-PSSession -ComputerName ad01
```

**Enable remote management firewall rules:**
```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"
```

**Restart SNMP service:**
```powershell
Restart-Service SNMP
```

## Packet Capture (Security Demo)

**Capture SNMP traffic on web01:**
```bash
sudo tcpdump -i eth0 port 161 -c 10 -A
```

**Trigger SNMP traffic from nmon01:**
```bash
snmpwalk -v2c -c SYS265 web01 system
```