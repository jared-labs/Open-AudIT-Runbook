# Open-AudIT — Operations Guide

> Install Open-AudIT Community Edition on Ubuntu 24.04 with Apache and PHP, publish it at /open-audit/, and validate first login.

![Category](https://img.shields.io/badge/category-security_operations-C53030?style=flat-square) ![Open-AudIT](https://img.shields.io/badge/Open--AudIT_CE-5.6-1F6FB2?style=flat-square) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Status](https://img.shields.io/badge/status-production-2F855A?style=flat-square)

## At a Glance

| | |
|---|---|
| **VM/CT Name** | `VMINV01` |
| **IP Address** | `<vminv01-ip>` |
| **OS** | Ubuntu Server 24.04 (minimal) · Apache 2 · PHP 8.3 (`libapache2-mod-php`) |
| **vCPU / RAM / Disk** | 2 / 2–4 GB / 20 GB (VirtIO, SSD-backed) |
| **Key Ports** | `80` (Apache/HTTP), `22` (SSH) |
| **Web Path** | `http://<vminv01-ip>/open-audit/` |
| **First Login** | `admin` / `password` (change immediately) |
| **Credentials** | `<from password manager>` |
| **Install Path** | `/usr/local/open-audit` |
| **Depends On** | Proxmox, Ubuntu 24.04 ISO |

---

## Prerequisites

- [ ] Proxmox node with available resources (2 vCPU, 4 GB RAM, 20 GB disk)
- [ ] Network: static IP reserved or DHCP reservation configured
- [ ] Ubuntu Server 24.04 ISO uploaded to Proxmox storage
- [ ] Open-AudIT `.run` installer downloaded (`OAE-Linux-x86_64-release_5.6.5.run`)
- [ ] SSH access to a workstation or jump host for SCP transfer
- [ ] QEMU Guest Agent enabled in VM options

---

## 1 — Create the VM in Proxmox

In the Proxmox web UI: **Node → Create VM**

- **General**
  - Node: (choose homelab node)
  - VM ID: (next free)
  - Name: `VMINV01`
- **OS**
  - Use Ubuntu Server 24.04 ISO.
- **System**
  - Machine: `q35` (if available)
  - BIOS: default
  - Tick **Qemu Agent** = Enabled.
- **Disks**
  - Bus/Device: VirtIO SCSI
  - Disk size: `20G` (or slightly larger)
  - Storage: your main VM datastore.
- **CPU**
  - Cores: `2`
  - Type: `x86-64-v2-AES` (or `host`, consistent with your cluster standard).
- **Memory**
  - RAM: `4096` MB (can drop to 2048 MB if tight).
- **Network**
  - Bridge: `vmbr0`
  - Model: `VirtIO (paravirtualized)`

> After creation, boot the VM from the ISO and run through the Ubuntu installer.

---

## 2 — Base OS Setup (Ubuntu 24.04 Minimal + Guest Agent)

During the Ubuntu Server install:

- Select **Ubuntu Server 24.04**
- Choose **Minimal** install
- Enable **OpenSSH server**
- Partition the 20 GB disk as desired (default is fine)
- Set hostname to `vminv01`
- Create a user (e.g. `ubuntu`) with sudo

After first boot, SSH into the VM and do initial prep:

```bash
sudo apt update
sudo apt -y upgrade
```

Install and enable the QEMU Guest Agent:

```bash
sudo apt -y install qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```

> In Proxmox, verify the guest agent is working: VM → Summary → "QEMU Guest Agent" should show as running.

---

## 3 — Install Apache, PHP, and Tools

```bash
sudo apt -y install apache2 php libapache2-mod-php curl unzip
```

Verify Apache is running:

```bash
sudo systemctl status apache2
```

You should see `active (running)`.

> Ubuntu 24.04 installs PHP 8.3 via `php` and `libapache2-mod-php`. The Apache PHP module is enabled automatically when the package is installed.

---

## 4 — Upload the Open-AudIT Installer

The Open-AudIT installer is distributed as a `.run` file, not a `.deb`. We used:

- `OAE-Linux-x86_64-release_5.6.5.run`

### 4.1 Place the installer on your jump host/workstation

Download the `OAE-Linux-x86_64-release_5.6.5.run` file to your local machine or a jump host (follow vendor instructions / portal).

### 4.2 SCP the installer to vminv01

From your workstation/jump host (replace `<vminv01-ip>` with `vminv01`'s IP if you don't have DNS):

```bash
scp OAE-Linux-x86_64-release_5.6.5.run <user>@vminv01:~/
```

Or:

```bash
scp OAE-Linux-x86_64-release_5.6.5.run <user>@<vminv01-ip>:~/
```

On `vminv01`, confirm the file is there:

```bash
cd /home/ubuntu
ls -lh OAE-Linux-x86_64-release_5.6.5.run
```

---

## 5 — Run the Open-AudIT Installer

Make the installer executable and run it with sudo:

```bash
cd /home/ubuntu
chmod +x OAE-Linux-x86_64-release_5.6.5.run
sudo ./OAE-Linux-x86_64-release_5.6.5.run
```

Follow any on-screen prompts. After install, verify the directory and ownership:

```bash
ls -ld /usr/local/open-audit
ls -l /usr/local/open-audit | head
```

Expected:

- Installed under `/usr/local/open-audit`
- Owned by `www-data:www-data` (user and group)

```text
drwxr-xr-x 9 www-data www-data 4096 Nov 16 02:40 /usr/local/open-audit
```

> At this point, Open-AudIT is installed but **not yet wired into Apache**. Browsing to `/open-audit` will not work until we add a site config.

---

## 6 — Configure Apache Site for `/open-audit`

The installer does **not** create an Apache VirtualHost or alias. We need to manually add one.

### 6.1 Enable required Apache modules

```bash
sudo a2enmod rewrite

sudo systemctl reload apache2
```

> If you run `a2enmod php8.3` and it errors, it likely just means it's already enabled or the module name changed — adjust as needed for future Ubuntu releases.

### 6.2 Create the Open-AudIT site config

Create `/etc/apache2/sites-available/open-audit.conf`:

```bash
sudo tee /etc/apache2/sites-available/open-audit.conf >/dev/null <<'EOF'
Alias /open-audit /usr/local/open-audit/public

<Directory /usr/local/open-audit/public>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
EOF
```

This:

- Serves Open-AudIT under `/open-audit`
- Allows `.htaccess` overrides (needed by the app)
- Grants access to all clients (you can tighten later with firewall / reverse proxy)

### 6.3 Enable the site

```bash
sudo a2ensite open-audit
sudo systemctl reload apache2
```

(Optional) Disable the default site if you want Open-AudIT to be the only app:

```bash
sudo a2dissite 000-default
sudo systemctl reload apache2
```

---

## 7 — Networking & Firewall

If UFW is enabled, allow HTTP traffic:

```bash
sudo ufw allow 80/tcp comment "Open-AudIT Web UI"
sudo ufw status
```

Confirm Apache is listening on port 80:

```bash
sudo ss -tlnp | grep ':80'
```

> Ensure `vmbr0` and any VLANs are correctly configured so your workstation can reach `vminv01`'s IP.

---

## 8 — Validation & First Login

### Check Apache config

```bash
sudo apachectl configtest
```

Expected: `Syntax OK`

### Check Apache logs

```bash
sudo journalctl -u apache2 --since "10 minutes ago"
sudo tail -n 50 /var/log/apache2/error.log
```

### Test locally with curl

```bash
curl -I http://localhost/open-audit
curl -I http://localhost/open-audit/
```

- The first may return a `301` or `302` redirect
- The second should return `200 OK`

### Test from your workstation

In a browser, go to: `http://<vminv01-ip>/open-audit/`

You should see the Open-AudIT login page.

### First login

- **Username:** `admin`
- **Password:** `password`

> Immediately change the default password under the Open-AudIT UI settings once you can log in.

From here you can:

- Configure device discovery
- Add scan credentials
- Integrate with the rest of your homelab inventory

- [ ] Web UI accessible at `http://<vminv01-ip>/open-audit/`
- [ ] `curl -I http://localhost/open-audit/` returns `200 OK`
- [ ] Logs are clean (`sudo tail -n 50 /var/log/apache2/error.log`)

---

## 9 — Post-Install

- [ ] Change default `admin` password in the Open-AudIT UI
- [ ] Add `VMINV01` to Proxmox backup job(s) (vzdump)
- [ ] Store `/etc/apache2/sites-available/open-audit.conf` in version control
- [ ] Add `vminv01` to monitoring stack (Prometheus/node_exporter)
- [ ] Configure log forwarding to Graylog (`vmgray01`) or Cribl
- [ ] Add to OpenVAS scan targets
- [ ] Configure device discovery and scan credentials in Open-AudIT

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| 403 Forbidden at `/open-audit/` | Site config missing or not enabled | Confirm `/etc/apache2/sites-available/open-audit.conf` exists with correct `Alias` and `<Directory>` block; run `sudo a2ensite open-audit && sudo systemctl reload apache2` |
| 403 Forbidden at `/open-audit/` | Permissions on install dir | Ensure `/usr/local/open-audit` and `/usr/local/open-audit/public` are owned by `www-data:www-data` with at least `755` on directories |
| 500 Internal Server Error / blank page | PHP module not installed or disabled | Run `dpkg -l | grep php`; install with `sudo apt -y install php libapache2-mod-php`; enable with `sudo a2enmod php8.3`; restart Apache |
| 500 / PHP errors in logs | Missing PHP extensions | Check `sudo tail -n 100 /var/log/apache2/error.log` for fatal errors; install missing extensions as indicated |
| 404 Not Found at `/open-audit` | Alias path wrong or site not enabled | Verify `/usr/local/open-audit/public` exists; run `sudo a2ensite open-audit && sudo systemctl reload apache2`; check for conflicting Alias definitions |
| Cannot reach from workstation | Firewall blocking port 80 | Confirm `sudo ss -tlnp | grep ':80'`; allow with `sudo ufw allow 80/tcp` |
| Cannot reach from workstation | Proxmox network issue | Ensure `vmbr0` and VLANs are correctly configured for workstation → `vminv01` connectivity |

---

## Quick Reference

```bash
sudo systemctl reload apache2

sudo systemctl restart apache2

sudo systemctl status apache2

sudo apachectl configtest

sudo tail -n 50 /var/log/apache2/error.log

ls -l /etc/apache2/sites-enabled/

sudo a2ensite open-audit
sudo a2dissite open-audit

sudo systemctl status qemu-guest-agent
```

---

**Related:** [README](./README.md) · [OpenVAS-Runbook](https://github.com/jared-labs/OpenVAS-Runbook)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
