# Open-AudIT — Hardware and Software Asset Inventory

> Open-AudIT Community Edition discovers lab devices over SSH, SNMP, and WMI and feeds manufacturer, model, serial, and OS details into the lab's central inventory database.

![Category](https://img.shields.io/badge/category-security_operations-C53030?style=flat-square) ![Open-AudIT](https://img.shields.io/badge/Open--AudIT_CE-5.6-1F6FB2?style=flat-square) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Status](https://img.shields.io/badge/status-production-2F855A?style=flat-square)

## At a Glance

| | |
|---|---|
| **Category** | Security Operations — asset management |
| **Stack** | Open-AudIT Community 5.6 · Apache 2 · PHP 8.3 · MariaDB · Ubuntu 24.04 |
| **Scale** | Scheduled discovery across hypervisors, Linux guests, network devices, workstations, and IoT |
| **Status** | In production since 2025 |
| **Operations guide** | [OPERATIONS.md](./OPERATIONS.md) |

---

## 1 — Overview

You can't secure what you don't know you have. Network scanners tell you an address is alive and what ports it answers on; they don't tell you the serial number, the exact model, or which OS build is installed. Open-AudIT does — by logging in to devices and asking.

I run Open-AudIT Community Edition on a dedicated VM with scheduled discoveries across the lab. Its value isn't as a standalone UI: a sync job pulls its device records into the lab's central inventory database, where they're merged with network-controller, hypervisor, scanner, and vulnerability data into one record per device.

---

## 2 — Architecture

```mermaid
flowchart LR
  subgraph vm["Inventory VM"]
    direction TB
    AP["Apache 2 + PHP 8.3<br/>/open-audit"]:::node --> OA["Open-AudIT CE<br/>discovery engine"]:::focus
    OA --> DB[("MariaDB<br/>asset records")]:::store
  end
  OA -- "SSH · SNMP · WMI" --> T["Hypervisors · Linux guests<br/>network gear · workstations · IoT"]:::node
  SYNC["Inventory sync job<br/>API pull"]:::node --> OA
  SYNC --> CMDB[("Central inventory DB<br/>one record per device")]:::alert
  style vm fill:#F7FAFC,stroke:#CBD5E0,color:#1A202C
  classDef node  fill:#EDF2F7,stroke:#4A5568,color:#1A202C
  classDef focus fill:#EBF4FF,stroke:#2B6CB0,color:#1A202C,stroke-width:2px
  classDef alert fill:#FFF5F5,stroke:#C53030,color:#1A202C,stroke-width:2px
  classDef store fill:#F0FFF4,stroke:#2F855A,color:#1A202C
```

### 2.1 Where it fits

| Source | What it contributes to the central record |
|--------|-------------------------------------------|
| Network controller | Authoritative device name, MAC address, connection |
| Hypervisor cluster | VM and container identity, placement, resources |
| Network scanner | OS fingerprint, services, open ports |
| **Open-AudIT** | **Manufacturer, model, serial, OS version, hostname** |
| Vulnerability scanner | Findings per host |

Open-AudIT's fields are stored in their own namespace on the device record, so they enrich it without overwriting what other sources own (for example, device names come only from the network controller).

---

## 3 — Design Decisions

- **Community Edition.** Discovery and inventory are free; the Enterprise compliance and policy features aren't needed in a lab.
- **Vendor installer, not a container.** Open-AudIT ships as a self-extracting installer that expects to own `/usr/local/open-audit` under Apache. Following the vendor path avoids fighting its assumptions for a single instance.
- **Dedicated VM.** Inventory holds credentials for most of the fleet; isolating it makes it simpler to snapshot, restore, and restrict.
- **One enrichment source among several.** Open-AudIT is trusted for hardware and OS details only. Names, identity, and network data come from sources that own them.

---

## 4 — Quirks & Gotchas

| Gotcha | Notes |
|--------|-------|
| No web server config from the installer | The `.run` installer doesn't create an Apache alias or vhost; add `/etc/apache2/sites-available/open-audit.conf` yourself. |
| Ownership | Files under `/usr/local/open-audit` must stay `www-data:www-data`. |
| Default login | `admin` / `password`, and the UI doesn't force a change. Change it immediately. |
| Trailing slash | `curl -I http://localhost/open-audit` returns a redirect; test `/open-audit/`. |
| Discovery credentials are powerful | The SSH and SNMP credentials Open-AudIT stores can reach most of the fleet. Use a dedicated, least-privilege account, not root. |

---

## 5 — What This Demonstrates

- Asset management as the foundation of a security program
- Credentialed discovery across mixed device types
- Integrating a vendor tool into a multi-source inventory with clear data ownership
- Pragmatic deployment choices: following the vendor-supported path where it's the lower-risk option

---

**Related:** [OpenVAS-Runbook](https://github.com/jared-labs/OpenVAS-Runbook) · [Ansible-Fleet-Management](https://github.com/jared-labs/Ansible-Fleet-Management)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
