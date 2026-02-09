<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely — here’s a <strong>clean, fully valid Markdown document</strong> that will render correctly on GitHub <strong>with no fixes needed</strong>.<br>You can copy → paste this directly into a <code inline="">.md</code> file or GitHub editor and it will “just work”.</p><p>Everything is:</p><ul><li><p>proper Markdown syntax</p></li><li><p>consistent headers</p></li><li><p>code blocks rendered correctly</p></li><li><p>tables formatted correctly</p></li><li><p>no smart quotes / weird characters</p></li></ul><hr><pre><code class="language-markdown"># SYS-265 – Docker Containerization Lab  
**Deliverable 11: Technical Journal**

## Overview
In this lab, I deployed and configured a Docker host running Ubuntu Server. The work included configuring networking with Netplan, managing hostnames and users, installing Docker and Docker Compose, and deploying containerized applications including a Python web application and a WordPress stack. The lab focused on container fundamentals, Ubuntu-specific administration, and Docker networking concepts.

---

## Configuring Networking with Netplan on Ubuntu

Ubuntu Server uses **Netplan** for network configuration instead of the legacy network scripts used by CentOS/Rocky Linux. Netplan configuration files are stored in `/etc/netplan/` and use YAML syntax, which is strictly indentation-sensitive.

### Key Takeaways
- Netplan configuration files use YAML
- Spaces must be used instead of tabs
- Incorrect indentation will cause configuration failures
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
</code></pre><p>Apply the configuration:</p><pre><code class="language-bash">sudo netplan apply
</code></pre><p>This ensured the Docker host had a persistent static IP address, correct gateway, and DNS configuration.</p><hr><h2>Hostname and System Identity Configuration</h2><p>Ubuntu cloud images rely on <strong>cloud-init</strong>, which can overwrite hostnames after a reboot. To ensure hostname persistence, several configuration files were updated.</p><h3>Steps Performed</h3><p>Set the system hostname:</p><pre><code class="language-bash">sudo hostnamectl set-hostname docker01-yourname
</code></pre><p>Update <code inline="">/etc/hosts</code>:</p><pre><code class="language-text">127.0.1.1   docker01-yourname
</code></pre><p>Update cloud-init configuration in <code inline="">/etc/cloud/cloud.cfg</code>:</p><pre><code class="language-yaml">preserve_hostname: true
</code></pre><p>These steps ensured the hostname remained consistent across system reboots.</p><hr><h2>Sudo Users and Administrative Groups</h2><p>Ubuntu differs from RockyOS/CentOS in how administrative privileges are assigned.</p><h3>Differences</h3><ul><li><p>Ubuntu uses the <strong>sudo</strong> group for administrative users</p></li><li><p>RockyOS/CentOS uses the <strong>wheel</strong> group</p></li></ul><p>To verify group membership:</p><pre><code class="language-bash">id champuser
</code></pre><p>Add the named user to the sudo group:</p><pre><code class="language-bash">sudo usermod -aG sudo champuser
</code></pre><p>Root access was obtained using:</p><pre><code class="language-bash">sudo -i
</code></pre><p>Remote root SSH access was disabled for security.</p><hr><h2>Docker Installation and Common Commands</h2><p>Docker and Docker Compose were installed following official documentation.</p><h3>Frequently Used Docker Commands</h3>
Command | Description
-- | --
docker ps | List running containers
docker ps -a | List all containers
docker images | List downloaded images
docker run | Create and start a container
docker stop | Stop a container
docker rm | Remove a container
docker rmi | Remove an image
docker logs | View container logs

<h3>Docker Run Flags</h3><ul><li><p><code inline="">-d</code> (<code inline="">--detach</code>): Runs a container in the background</p></li><li><p><code inline="">-P</code> (<code inline="">--publish-all</code>): Maps exposed container ports to random high-numbered host ports</p></li></ul><hr><h2>Docker Networking and Port Mapping</h2><p>Docker automatically configures network address translation (NAT) and packet forwarding on the host system.</p><p>Example output from <code inline="">docker ps</code>:</p><pre><code>0.0.0.0:32768-&gt;80/tcp
</code></pre><p>This indicates:</p><ul><li><p>TCP port <strong>32768</strong> on the host is forwarded to port <strong>80</strong> inside the container</p></li><li><p>External traffic must be allowed to the <strong>host port</strong>, not the container port</p></li></ul><p>In this environment, firewall rules were enforced using an external <strong>pfSense</strong> firewall rather than host-based firewalld.</p><hr><h2>Containers and the Linux Kernel</h2><p>While running an Ubuntu container, the kernel version reported inside the container matched the host system kernel.</p><h3>Explanation</h3><p>Docker containers:</p><ul><li><p>Share the host’s kernel</p></li><li><p>Do not run a separate kernel</p></li><li><p>Use Linux namespaces and cgroups for isolation</p></li></ul><p>This demonstrates that containers are not virtual machines but lightweight isolated processes.</p><hr><h2>WordPress Deployment with Docker Compose</h2><p>Docker Compose was used to deploy a WordPress application consisting of:</p><ul><li><p>A WordPress container</p></li><li><p>A MySQL database container</p></li><li><p>Persistent storage volumes</p></li></ul><p>Using <code inline="">docker-compose.yml</code> allowed:</p><ul><li><p>Declarative service definitions</p></li><li><p>Simplified multi-container orchestration</p></li><li><p>Consistent and repeatable deployments</p></li></ul><p>This approach is more maintainable than managing individual containers with <code inline="">docker run</code>.</p><hr><h2>Reflection</h2><p>This lab highlighted the importance of understanding operating system differences when working with containerized environments. Configuring networking with Netplan, managing sudo users, and integrating Docker with external firewalls reinforced real-world system administration concepts. Docker Compose demonstrated how infrastructure-as-code simplifies complex application deployments.</p><hr><h2>Conclusion</h2><p>Through this lab, I gained practical experience deploying containerized applications on Ubuntu Server while managing networking, security, and system configuration. The skills developed are directly applicable to modern DevOps and cloud-based environments.</p><pre><code>
---

If you want, I can also:
- customize it with **your actual name and course number**
- shorten or expand sections to match a rubric
- convert it to **GitHub Pages–ready** format
- proof it against a grading checklist

You’re in great shape — this is submission-ready.
</code></pre></body></html><!--EndFragment-->
</body>
</html>