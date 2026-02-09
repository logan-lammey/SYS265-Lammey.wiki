<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># SYS-265 – Docker Containerization Lab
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
</code></pre>
<p>After updating the file:</p>
<pre><code class="language-bash">sudo netplan apply
</code></pre>
<p>This configured the Docker host (docker01) with a persistent static IP, gateway, and DNS settings.</p>
<hr>
<h2>Hostname and System Identity Configuration</h2>
<p>Ubuntu cloud images use <strong>cloud-init</strong>, which can overwrite hostnames on reboot.</p>
<h3>Steps Taken</h3>
<ol>
<li>Updated the hostname:</li>
</ol>
<pre><code class="language-bash">sudo hostnamectl set-hostname docker01-yourname
</code></pre>
<ol start="2">
<li>Updated <code>/etc/hosts</code>:</li>
</ol>
<pre><code>127.0.1.1   docker01-yourname
</code></pre>
<ol start="3">
<li>Modified <code>/etc/cloud/cloud.cfg</code> to preserve the hostname:</li>
</ol>
<pre><code class="language-yaml">preserve_hostname: true
</code></pre>
<p>This ensured the hostname remained persistent across reboots.</p>
<hr>
<h2>Sudo Users and Administrative Groups in Ubuntu</h2>
<p>Ubuntu differs from RockyOS/CentOS in how administrative privileges are assigned.</p>
<h3>Key Difference</h3>
<ul>
<li><strong>Ubuntu</strong> uses the <code>sudo</code> group for administrative access</li>
<li><strong>CentOS/Rocky</strong> uses the <code>wheel</code> group</li>
</ul>
<p>Using the <code>id</code> command:</p>
<pre><code class="language-bash">id champuser
</code></pre>
<p>The named admin user was added to the correct group:</p>
<pre><code class="language-bash">sudo usermod -aG sudo champuser
</code></pre>
<p>Remote root SSH access was disabled, and privilege escalation was performed using:</p>
<pre><code class="language-bash">sudo -i
</code></pre>
<hr>
<h2>Docker Commands and Container Fundamentals</h2>
<p>Throughout the lab, several frequently used Docker commands were introduced.</p>
<h3>Common Docker Commands Used</h3>

Command | Purpose
-- | --
docker ps | List running containers
docker ps -a | List all containers
docker images | List downloaded images
docker run | Create and start a container
docker stop | Stop a running container
docker rm | Remove a container
docker rmi | Remove an image
docker logs | View container logs


<h3>Docker Run Flags</h3>
<ul>
<li><strong><code>-d</code> (--detach)</strong>: Runs the container in the background</li>
<li><strong><code>-P</code> (--publish-all)</strong>: Maps exposed container ports to random high-numbered host ports</li>
</ul>
<hr>
<h2>Docker Networking and Port Mapping</h2>
<p>Docker automatically configures NAT and packet forwarding on the host system.</p>
<p>Example output from <code>docker ps</code>:</p>
<pre><code>0.0.0.0:32768-&gt;80/tcp
</code></pre>
<p>This indicates:</p>
<ul>
<li>Port <strong>32768</strong> on the host is forwarded to port <strong>80</strong> inside the container</li>
<li>External traffic must be allowed to the <strong>host port</strong>, not the container port</li>
</ul>
<p>In this environment, firewall rules were handled externally via <strong>pfSense</strong> rather than host-based <code>firewalld</code>, requiring WAN port forwarding instead of local firewall rules.</p>
<hr>
<h2>Containers and the Linux Kernel</h2>
<p>When running an Ubuntu container inside Docker, the kernel version inside the container matched the host kernel.</p>
<h3>Explanation</h3>
<p>Docker containers:</p>
<ul>
<li>Do <strong>not</strong> run their own kernel</li>
<li>Share the <strong>host's kernel</strong></li>
<li>Isolate processes using <strong>namespaces</strong> and <strong>cgroups</strong></li>
</ul>
<p>This explains why the kernel version inside the container matched the host OS.</p>
<hr>
<h2>WordPress with Docker Compose</h2>
<p>Docker Compose was used to deploy a multi-container WordPress application consisting of:</p>
<ul>
<li>WordPress (Apache + PHP)</li>
<li>MySQL database</li>
<li>Persistent storage volumes</li>
</ul>
<p>Using <code>docker-compose.yml</code> allowed:</p>
<ul>
<li>Declarative configuration</li>
<li>Repeatable deployments</li>
<li>Simplified management of dependent services</li>
</ul>
<p>This approach is significantly more scalable and maintainable than running containers individually with <code>docker run</code>.</p>
<pre><code></code></pre>
</body></html><!--EndFragment-->
</body>
</html>