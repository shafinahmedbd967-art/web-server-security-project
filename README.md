<div align="center">

<img src="docs/images/banner.webp" alt="Secure Linux Apache Web Server: dashboard and UFW firewall status" width="100%" />

<br />

# Secure Linux-Based Apache Web Server

**Deployment, security hardening and monitoring on Ubuntu Linux**

A mini lab project for **CSE324 Operating Systems Lab**: an Apache web server on Ubuntu (VirtualBox) with two name-based virtual hosts, HTTPS, a UFW firewall, live access-log monitoring and basic hardening. Installation, firewall and monitoring are automated with Bash scripts.

<br />

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Apache](https://img.shields.io/badge/Apache_2.4-D22128?style=for-the-badge&logo=apache&logoColor=white)
![OpenSSL](https://img.shields.io/badge/HTTPS_/_SSL-721412?style=for-the-badge&logo=openssl&logoColor=white)
![UFW](https://img.shields.io/badge/UFW_Firewall-2E7D32?style=for-the-badge&logo=linux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)

![Course](https://img.shields.io/badge/CSE324-Operating_Systems_Lab-0B1020?style=flat-square)
![University](https://img.shields.io/badge/Daffodil_International_University-Spring_2026-0B1020?style=flat-square)
![Status](https://img.shields.io/badge/status-completed-3DDC97?style=flat-square)
![Live demo](https://img.shields.io/badge/live_demo-online-E95420?style=flat-square)

<br />

[![Try the live demo](https://img.shields.io/badge/▶_Try_the_live_demo-Harden_the_server_yourself-E95420?style=for-the-badge)](https://shafinahmedbd967-art.github.io/web-server-security-project/demo/)
[![Dashboard pages](https://img.shields.io/badge/🖥_Dashboard_pages-Open_the_original_site-300A24?style=for-the-badge)](https://shafinahmedbd967-art.github.io/web-server-security-project/)

[Overview](#-overview) · [Live demo](#-live-demo) · [Architecture](#-architecture) · [Proof it works](#-proof-it-works) · [Dashboard](#-web-dashboard) · [Setup guide](#-setup-guide) · [Scripts](#-automation-scripts) · [Results](#-results) · [Team](#-team)

</div>

---

## 📖 Overview

A default Apache install works, but it is not secure: every port is open, traffic is unencrypted, the server advertises its version and nobody is watching the logs. This project takes a fresh Ubuntu machine and turns it into a **secure, multi-site web server**, step by step, then verifies each step from the terminal.

| Layer | What was done |
|---|---|
| 🌐 **Web server** | Apache 2.4 installed, enabled at boot and serving a custom dashboard from `/var/www/html` |
| 🏠 **Virtual hosting** | Two name-based sites, `site1.local` and `site2.local`, on one server, each with its own config |
| 🔐 **HTTPS** | Self-signed certificate created with OpenSSL, `mod_ssl` enabled, HTTPS served on port **443** |
| 🧱 **Firewall** | UFW: deny all incoming traffic by default, allow only **22** (SSH), **80** (HTTP) and **443** (HTTPS) |
| 👀 **Monitoring** | Live request tracking with `tail -f /var/log/apache2/access.log` |
| 🛡️ **Hardening** | Server version hidden (`ServerTokens Prod`), signature off, directory listing disabled |
| ⚙️ **Automation** | Bash scripts for installation, firewall setup and log monitoring |

---

## 🎮 Live demo

**[shafinahmedbd967-art.github.io/web-server-security-project/demo](https://shafinahmedbd967-art.github.io/web-server-security-project/demo/)**

The real project runs on an Ubuntu VM, which a website can't host. So the live demo is an **interactive replay of that VM**: start from a fresh Ubuntu machine, run the six steps, and after each one check what changed from three sides.

<img src="docs/images/live-demo.webp" alt="Live demo with all six steps done: UFW blocks every port except 22, 80 and 443, the browser shows site1.local and the Server header hides the Apache version" />

| Part | What you can do |
|---|---|
| **Hardening steps** | Run each step (or jump to the finished server). The commands type themselves into the terminal, the same ones as in the [setup guide](#-setup-guide) |
| **Network panel** | See which ports the outside world can reach, and run a port scan from "another computer". Start a test app on `:8080` to see why a firewall matters: without UFW it is exposed, with UFW it is `filtered` |
| **Browser** | Open `localhost`, `site1.local`, `site2.local` and `https://localhost`. Each answers only once its step is done. The real dashboard and site pages load inside it. Watch the `Server:` header lose its version after hardening, a folder listing turn into `403 Forbidden`, and the self-signed certificate warning appear on HTTPS |
| **Terminal** | Type `systemctl status apache2`, `apachectl -S`, `sudo ufw status verbose`, `ss -tlnp`, `curl -I http://localhost`, `tail -f` the access log and more. Every page you open in the browser shows up in the log |

<details>
<summary><b>Before and after</b></summary>
<br />

| Fresh Ubuntu | Finished server |
|---|---|
| Nothing listens on 80 or 443; the browser can't connect; a scan shows every port `closed` | Only 80 and 443 answer; everything else is `filtered` by UFW; both virtual hosts work; HTTPS is on; the version is hidden |

<img src="docs/images/live-demo-before.webp" alt="Live demo at the start: no web server, every port closed, browser cannot connect" />

</details>

> The outputs (Apache 2.4.64 on Ubuntu 25.10, the `apachectl -S` and `ufw status` text, the process IDs, the log format) are copied from the project VM's screenshots below. The demo changes no real server.

The original dashboard pages are live too, at **[the project site](https://shafinahmedbd967-art.github.io/web-server-security-project/)**. Their status values are written into the HTML for the demo.

---

## 🏗 Architecture

The system is built in layers inside one Ubuntu virtual machine: the **web server layer** (Apache, virtual hosts, static pages), a **security layer** (SSL/TLS, UFW, hardening), a **monitoring layer** (access log, status checks) and an **automation layer** (shell scripts).

<img src="docs/images/architecture.png" alt="System architecture: browser, Apache web server layer, security layer, monitoring layer, automation scripts and file system inside an Ubuntu VirtualBox environment" />

<sub>System architecture from the project report (Figure 2.1.2, drawn with PlantUML).</sub>

### Request flow

```mermaid
flowchart LR
    U["👤 User<br/>(Browser)"] -->|"HTTP :80 / HTTPS :443"| FW
    subgraph VM["🖥️ Ubuntu Linux (VirtualBox)"]
        FW["🧱 UFW Firewall<br/>allow 22, 80, 443<br/>deny everything else"] --> SSL["🔐 mod_ssl<br/>TLS on :443"]
        SSL --> AP["🌐 Apache 2.4"]
        AP --> D["localhost<br/>/var/www/html<br/>Dashboard"]
        AP --> S1["site1.local<br/>/var/www/site1"]
        AP --> S2["site2.local<br/>/var/www/site2"]
        AP -.-> LOG["📄 /var/log/apache2/<br/>access.log"]
    end
    LOG -.->|"tail -f"| MON["👀 Admin<br/>monitor_logs.sh"]
```

### Project plan

```mermaid
flowchart LR
    P1["1 · Requirements &<br/>VM setup"] --> P2["2 · Apache install<br/>& dashboard"]
    P2 --> P3["3 · Virtual hosting<br/>site1 & site2"]
    P3 --> P4["4 · Security<br/>UFW · HTTPS · hardening"]
    P4 --> P5["5 · Monitoring<br/>logs & status"]
    P5 --> P6["6 · Automation<br/>shell scripts"]
    P6 --> P7["7 · Testing &<br/>integration"]
```

---

## ✅ Proof it works

Screenshots taken on the project VM during testing.

### 1. Apache is running

`sudo systemctl status apache2`: the service is **enabled** and **active (running)**.

<img src="docs/images/apache-status.webp" alt="systemctl status apache2 showing active (running)" />

### 2. Virtual hosts are configured

`ls /etc/apache2/sites-enabled/` and `apachectl -S`: **site1.local** and **site2.local** are name-based virtual hosts on port 80, and `default-ssl` serves port 443.

<img src="docs/images/virtual-hosts.webp" alt="apachectl -S showing site1.local and site2.local name-based virtual hosts" />

Each name opens its own site in the browser on the VM:

<table>
  <tr>
    <td width="50%"><img src="docs/images/vhost-site1-browser.webp" alt="http://site1.local open in Firefox on the VM" /></td>
    <td width="50%"><img src="docs/images/vhost-site2-browser.webp" alt="http://site2.local open in Firefox on the VM" /></td>
  </tr>
  <tr>
    <td align="center"><sub><code>http://site1.local</code></sub></td>
    <td align="center"><sub><code>http://site2.local</code></sub></td>
  </tr>
</table>

### 3. HTTPS is enabled

`a2enmod ssl` is active and Apache is listening on **port 443**. The dashboard opens over `https://localhost`. The browser asks for a security exception because the certificate is self-signed.

<img src="docs/images/https-ssl-module.webp" alt="mod_ssl enabled and apache2 listening on port 443" />
<img src="docs/images/https-browser.webp" alt="Dashboard opened over HTTPS in Firefox" />

### 4. Firewall is active

`sudo ufw status verbose`: **default deny incoming**, only 22, 80 and 443 allowed (IPv4 and IPv6).

<img src="docs/images/firewall-ufw.webp" alt="ufw status verbose showing only ports 22, 80 and 443 allowed" />

### 5. Requests are being monitored

`sudo tail -f /var/log/apache2/access.log`: every page visit appears live with IP, time, request, status code and browser.

<img src="docs/images/access-logs.webp" alt="Live Apache access log with requests to the dashboard pages" />

### 6. Final validation

`apachectl -S` and `ss -tlnp` together: both virtual hosts are mapped, and Apache is listening on **80** and **443**.

<img src="docs/images/final-validation.webp" alt="apachectl -S and ss -tlnp output showing ports 80 and 443 listening" />

---

## 🖥 Web dashboard

A small set of static pages served by Apache, used during the demo to move between the sites and checks.

<table>
  <tr>
    <td width="50%"><img src="docs/images/page-dashboard.webp" alt="OS Web Server Dashboard home page" /><br /><sub><b><code>index.html</code></b>: main dashboard with links to every part of the project</sub></td>
    <td width="50%"><img src="docs/images/page-realsystem.webp" alt="Real System Check page with commands and expected output" /><br /><sub><b><code>realsystem.html</code></b>: the real verification commands with their expected output</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/page-admin.webp" alt="Server Administration Panel" /><br /><sub><b><code>admin.html</code></b>: administration panel overview</sub></td>
    <td><img src="docs/images/page-status.webp" alt="System Status Monitoring Panel" /><br /><sub><b><code>status.html</code></b>: status summary of each service</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/page-site1.webp" alt="Site 1 virtual host page" /><br /><sub><b><code>site1/index.html</code></b>: served at <code>http://site1.local</code></sub></td>
    <td><img src="docs/images/page-site2.webp" alt="Site 2 virtual host page" /><br /><sub><b><code>site2/index.html</code></b>: served at <code>http://site2.local</code></sub></td>
  </tr>
</table>

> The status values on the dashboard pages are written into the HTML for the demo. The live system state is shown by the terminal checks in [Proof it works](#-proof-it-works). `logs.html` shows a sample of the access-log format.

---

## 📂 Project structure

```text
web-server-security-project/
├── demo/
│   ├── index.html            # the interactive live demo (one file, no libraries)
│   └── fonts/                # Ubuntu and Ubuntu Mono, served with the demo
├── server-scripts/
│   ├── install_server.sh     # update system, install + enable + start Apache
│   ├── firewall_setup.sh     # install UFW, allow 22/80/443, enable
│   └── monitor_logs.sh       # follow the Apache access log live
├── site1/index.html          # virtual host 1  → site1.local
├── site2/index.html          # virtual host 2  → site2.local
├── index.html                # main dashboard  → localhost
├── admin.html                # administration panel
├── status.html               # service status summary
├── logs.html                 # access-log sample
├── realsystem.html           # verification commands & expected output
├── docs/images/              # architecture diagram & screenshots used in this README
└── Secure_Linux_Based_Apache_Web_Server_Deployment_with_Security_Hardening.pdf   # project report
```

---

## 🚀 Setup guide

Tested on Ubuntu running in VirtualBox. Run the commands as a user with `sudo`.

### 1. Install Apache

```bash
git clone https://github.com/shafinahmedbd967-art/web-server-security-project.git
cd web-server-security-project
chmod +x server-scripts/*.sh
sudo ./server-scripts/install_server.sh
```

### 2. Publish the dashboard and the two sites

```bash
sudo cp index.html admin.html status.html logs.html realsystem.html /var/www/html/
sudo mkdir -p /var/www/site1 /var/www/site2
sudo cp site1/index.html /var/www/site1/
sudo cp site2/index.html /var/www/site2/
```

### 3. Create the virtual hosts

Create `/etc/apache2/sites-available/site1.conf` (and `site2.conf` the same way, with `site2`):

```apache
<VirtualHost *:80>
    ServerName site1.local
    DocumentRoot /var/www/site1
    ErrorLog ${APACHE_LOG_DIR}/site1_error.log
    CustomLog ${APACHE_LOG_DIR}/site1_access.log combined
</VirtualHost>
```

Enable them and point the names to this machine:

```bash
sudo a2ensite site1.conf site2.conf
echo "127.0.0.1 site1.local site2.local" | sudo tee -a /etc/hosts
sudo systemctl reload apache2
```

### 4. Turn on HTTPS

Create a self-signed certificate (valid for one year):

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt
```

In `/etc/apache2/sites-available/default-ssl.conf`, point Apache to it:

```apache
SSLCertificateFile    /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```

Then enable SSL and the HTTPS site:

```bash
sudo a2enmod ssl
sudo a2ensite default-ssl
sudo systemctl restart apache2
```

### 5. Harden Apache

In `/etc/apache2/conf-available/security.conf` set:

```apache
ServerTokens Prod
ServerSignature Off
```

To stop directory listing, remove `Indexes` from `Options` in the `<Directory /var/www/>` block of `/etc/apache2/apache2.conf`. Then run:

```bash
sudo apachectl configtest && sudo systemctl reload apache2
```

### 6. Enable the firewall

```bash
sudo ./server-scripts/firewall_setup.sh
```

### 7. Open it and watch the logs

| URL | What you should see |
|---|---|
| `http://localhost` | Main dashboard |
| `http://site1.local` | Site 1: virtual host |
| `http://site2.local` | Site 2: virtual host |
| `https://localhost` | Dashboard over HTTPS (accept the self-signed certificate warning) |

```bash
sudo ./server-scripts/monitor_logs.sh   # press Ctrl + C to stop
```

---

## ⚙️ Automation scripts

| Script | What it does |
|---|---|
| [`install_server.sh`](server-scripts/install_server.sh) | `apt update` and `upgrade`, installs `apache2`, enables it at boot, starts it and prints its status |
| [`firewall_setup.sh`](server-scripts/firewall_setup.sh) | Installs UFW, resets old rules, allows **22/tcp, 80/tcp, 443/tcp**, enables the firewall and prints `ufw status verbose` |
| [`monitor_logs.sh`](server-scripts/monitor_logs.sh) | Makes sure Apache is running, checks that the access log exists, then follows it live with `tail -f` |

Port **22** stays open so the server can still be managed over SSH after the firewall is turned on.

<table>
  <tr>
    <td width="50%"><img src="docs/images/script-install.webp" alt="install_server.sh running: apt update, Apache 2.4.64 installed and active" /></td>
    <td width="50%"><img src="docs/images/script-firewall-monitor.webp" alt="firewall_setup.sh enabling UFW with ports 22, 80, 443, then monitor_logs.sh starting" /></td>
  </tr>
  <tr>
    <td align="center"><sub><code>install_server.sh</code>: Apache installed, enabled and running</sub></td>
    <td align="center"><sub><code>firewall_setup.sh</code> then <code>monitor_logs.sh</code></sub></td>
  </tr>
</table>

---

## 🧪 Verification checklist

| Check | Command | Expected result |
|---|---|---|
| Apache running | `sudo systemctl status apache2` | `active (running)` |
| Sites enabled | `ls /etc/apache2/sites-enabled/` | `site1.conf  site2.conf  default-ssl.conf …` |
| Virtual hosts | `sudo apachectl -S` | `namevhost site1.local`, `namevhost site2.local` |
| HTTPS listening | `sudo ss -tlnp \| grep 443` | `LISTEN … *:443 … apache2` |
| Firewall | `sudo ufw status verbose` | `Status: active`, `deny (incoming)`, 22/80/443 allowed |
| Config valid | `sudo apachectl configtest` | `Syntax OK` |
| Live logs | `sudo tail -f /var/log/apache2/access.log` | New lines appear as pages are opened |

---

## 📊 Results

| Area | Outcome |
|---|---|
| **Availability** | Apache stayed `active (running)` for the whole test period and handled every request |
| **Virtual hosting** | `site1.local` and `site2.local` answered independently from one Apache instance, with no slowdown |
| **Firewall** | Only 22, 80 and 443 reachable; filtering added no noticeable delay |
| **HTTPS** | Encrypted connection at `https://localhost` with acceptable response time (self-signed warning expected) |
| **Monitoring** | Every request appeared instantly in `access.log`, even during repeated refreshes |
| **Resources** | CPU and memory stayed stable and low during normal use |

All checks were done with built-in Linux tools (`systemctl`, `apachectl`, `ss`, `ufw`, `tail`) and browser tests.

---

## ⚠️ Limitations & future work

**Limitations**

- Runs in **VirtualBox**, which is not a real cloud or enterprise environment
- No load balancing, clustering or failover
- The **self-signed certificate** encrypts traffic, but browsers still show a warning because no trusted CA signed it
- Monitoring is manual (`tail -f`): there is no central logging, alerting or graphs
- Automation is limited to a few shell scripts: no Ansible, Puppet or Docker for repeatable deployment
- Hardening is basic (firewall rules and Apache settings): no fail2ban, IDS or Web Application Firewall
- Good for academic use, but more work is needed before a real production deployment

**Future work**

- One-command deployment script that configures Apache, virtual hosts, SSL and the firewall together
- Error handling, logging and rollback in the scripts
- Automatic health checks (Apache status, open ports, disk usage) and auto-restart through systemd
- Log analysis that flags suspicious patterns, such as repeated 404/401 responses or brute-force attempts
- Simple Python-based anomaly detection on access logs to spot unusual traffic
- Scheduled backups of `/var/www` and `/etc/apache2` with cron jobs
- Firewall rules that update automatically based on detected threats
- A lightweight web dashboard (PHP/HTML) that shows live server status, logs and virtual hosts
- A trusted certificate from Let's Encrypt on a real domain, with automatic renewal

---

## 👥 Team

**CSE324 Operating Systems Lab**, Mini Lab Project, Daffodil International University<br />
Section 65_A · Group 02 · Submitted April 2026<br />
Supervised by **Husne Mubarak**, Lecturer, Department of CSE

| Member | Contribution |
|---|---|
| **Shafin Ahmed** | HTML dashboard pages, Apache HTTP server configuration, virtual hosting (site1, site2), overall integration |
| Shisita Sarkar Setu | UFW firewall setup (install, enable, allow web traffic), HTML |
| Sakib Ahmed | Access-log monitoring, log observation and real-time log testing |
| Nayeem Siddique Bijoy | Testing, documentation, HTML pages for site 1 and site 2 |
| Habibur Rahman | Apache setup automation with shell scripts |

Documentation and the final report were prepared together by the whole team.

**Maintainer:** Shafin Ahmed<br />
[![GitHub](https://img.shields.io/badge/GitHub-shafinahmedbd967--art-181717?style=flat-square&logo=github)](https://github.com/shafinahmedbd967-art)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shafin_Ahmed-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shafin-ahmed-cse2305184/)

---

<div align="center">
<sub>📌 Built for learning, in a controlled virtual environment. Not intended as a production server configuration.</sub><br />
<sub>The live demo uses the Ubuntu and Ubuntu Mono fonts under the Ubuntu Font Licence (see <code>demo/fonts/</code>).</sub>
</div>
