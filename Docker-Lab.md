<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># SYS-265 – Docker Containerization Lab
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
</code></pre>
<p>Apply the configuration:</p>
<pre><code class="language-bash">sudo netplan apply
</code></pre>
<p>This ensured the Docker host had a persistent static IP address, correct gateway, and DNS configuration.</p>
<hr>
<h2>Hostname and System Identity Configuration</h2>
<p>Ubuntu cloud images rely on <strong>cloud-init</strong>, which can overwrite hostnames after a reboot. To ensure hostname persistence, several configuration files were updated.</p>
<h3>Steps Performed</h3>
<ol>
<li><strong>Set the system hostname:</strong></li>
</ol>
<pre><code class="language-bash">sudo hostnamectl set-hostname docker01-yourname
</code></pre>
<ol start="2">
<li><strong>Update <code>/etc/hosts</code>:</strong></li>
</ol>
<pre><code>127.0.1.1   docker01-yourname
</code></pre>
<ol start="3">
<li><strong>Update cloud-init configuration in <code>/etc/cloud/cloud.cfg</code>:</strong></li>
</ol>
<pre><code class="language-yaml">preserve_hostname: true
</code></pre>
<p>These steps ensured the hostname remained consistent across system reboots.</p>
<hr>
<h2>Sudo Users and Administrative Groups</h2>
<p>Ubuntu differs from RockyOS/CentOS in how administrative privileges are assigned.</p>
<h3>Differences</h3>
<ul>
<li><strong>Ubuntu</strong> uses the <code>sudo</code> group for administrative users</li>
<li><strong>RockyOS/CentOS</strong> uses the <code>wheel</code> group</li>
</ul>
<p>To verify group membership:</p>
<pre><code class="language-bash">id champuser
</code></pre>
<p>Add the named user to the sudo group:</p>
<pre><code class="language-bash">sudo usermod -aG sudo champuser
</code></pre>
<p>Root access was obtained using:</p>
<pre><code class="language-bash">sudo -i
</code></pre>
<p>Remote root SSH access was disabled for security.</p>
<hr>
<h2>Docker Installation and Common Commands</h2>
<p>Docker and Docker Compose were installed following official documentation.</p>
<h3>Frequently Used Docker Commands</h3>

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


<h3>Docker Run Flags</h3>
<ul>
<li><strong><code>-d</code> (--detach)</strong>: Runs a container in the background</li>
<li><strong><code>-P</code> (--publish-all)</strong>: Maps exposed container ports to random high-numbered host ports</li>
</ul>
<hr>
<h2>Docker Networking and Port Mapping</h2>
<p>Docker automatically configures network address translation (NAT) and packet forwarding on the host system.</p>
<p>Example output from <code>docker ps</code>:</p>
<pre><code>0.0.0.0:32768-&gt;80/tcp
</code></pre>
<p>This indicates:</p>
<ul>
<li>TCP port <strong>32768</strong> on the host is forwarded to port <strong>80</strong> inside the container</li>
<li>External traffic must be allowed to the <strong>host port</strong>, not the container port</li>
</ul>
<p>In this environment, firewall rules were enforced using an external <strong>pfSense</strong> firewall rather than host-based <code>firewalld</code>.</p>
<hr>
<h2>Containers and the Linux Kernel</h2>
<p>While running an Ubuntu container, the kernel version reported inside the container matched the host system kernel.</p>
<h3>Explanation</h3>
<p>Docker containers:</p>
<ul>
<li>Share the <strong>host's kernel</strong></li>
<li>Do <strong>not</strong> run a separate kernel</li>
<li>Use Linux <strong>namespaces</strong> and <strong>cgroups</strong> for isolation</li>
</ul>
<p>This demonstrates that containers are not virtual machines but lightweight isolated processes.</p>
<hr>
<h2>WordPress Deployment with Docker Compose</h2>
<p>Docker Compose was used to deploy a WordPress application consisting of:</p>
<ul>
<li>A WordPress container</li>
<li>A MySQL database container</li>
<li>Persistent storage volumes</li>
</ul>
<p>Using <code>docker-compose.yml</code> allowed:</p>
<ul>
<li>Declarative service definitions</li>
<li>Simplified multi-container orchestration</li>
<li>Consistent and repeatable deployments</li>
</ul>
<p>This approach is more maintainable than managing individual containers with <code>docker run</code>.</p>
<hr>
<h2>Conclusion</h2>
<p>This lab provided hands-on experience with:</p>
<ul>
<li>Ubuntu Server network configuration using Netplan</li>
<li>Docker fundamentals and container management</li>
<li>Multi-container orchestration with Docker Compose</li>
<li>Understanding the relationship between containers and the Linux kernel</li>
<li>Network security considerations when running containerized applications</li>
</ul>
<p>The skills developed in this lab are essential for modern DevOps practices and cloud-native application deployment.</p>
<pre><code></code></pre>
</body></html><!--EndFragment-->
</body>
</html>

