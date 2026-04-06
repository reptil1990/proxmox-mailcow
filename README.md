# Mailcow LXC for Proxmox VE

Install [Mailcow](https://mailcow.email/) as a standalone Docker-based mail server in an unprivileged Proxmox LXC container.

## Quick Install

Run this on your **Proxmox host**:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/reptil1990/proxmox-mailcow/main/ct/mailcow.sh)"
```

## What it does

- Creates an unprivileged Debian 13 LXC container (4 CPU, 8GB RAM, 30GB disk)
- Installs Docker and Mailcow with all 18 services (Postfix, Dovecot, SOGo, Rspamd, ClamAV, etc.)
- Prompts for FQDN and branch selection (stable/nightly)
- Applies LXC-specific patches (redis sysctls, dovecot ulimits)
- Removes default Postfix to prevent port 25 conflicts

## Requirements

- Proxmox VE 8+
- Valid FQDN with DNS records (A, MX, SPF, DKIM, DMARC) pointing to the container IP
- Ports 25, 80, 143, 443, 465, 587, 993, 995, 4190 not blocked by firewall

## Default Credentials

- **URL:** `https://<container-ip>`
- **Username:** `admin`
- **Password:** `moohoo`

Change the password immediately after first login!

## Update

Select "Update" when re-running the script, or run inside the container:

```bash
cd /opt/mailcow-dockerized && ./update.sh
```

## License

MIT
