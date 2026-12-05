
# Open-Source Enterprise Stack

This Enterprise stack is designed for a self-hosted private data center and is built on open-source software. It is centered on Debian GNU/Linux, and most of its platform components are Debian-based. The exception being OPNsense, which is based on FreeBSD.
  

## The Stack
| Software | DNS Entry | Primary Function |
|---|---|---|
| Proxmox VE | pve.mycompany.local | Virtual machines and LXC containers |
| TrueNAS | nas.mycompany.local | Central NAS, SAN and shared storage |
| OPNsense | nfw.mycompany.local | Next-generation firewall, network security, VPN and routing |
| OpenTofu | — | Infrastructure as code; declaratively provisions and manages cloud and on-premises resources |
| OpenBao | bao.mycompany.local | Secrets and encryption management, including credentials, keys and PKI certificates |
| Gitea | git.mycompany.local | Git repositories, CI/CD pipelines and container registry |
| Ansible | — | Infrastructure automation, configuration management and application deployment |
| Proxmox Datacenter Manager | pdm.mycompany.local | Manages multiple Proxmox environments from one place |
| Proxmox Backup Server | pbs.mycompany.local | Backup, deduplication and recovery |
| BookStack | docs.mycompany.local | Internal knowledge base and documentation wiki |
| Bitwarden | pass.mycompany.local | Password and secure credential management |
| Zabbix | mon.mycompany.local | Infrastructure monitoring, metrics and dashboards |
| Wazuh | sec.mycompany.local | Threat detection, log analysis, file integrity monitoring, vulnerability detection and compliance |
| GLPI | itsm.mycompany.local | Helpdesk and ticketing, IT asset inventory (CMDB), change and incident management |
| Nextcloud | colab.mycompany.local | File sync and sharing, calendar, contacts and office documents |
| Carbonio | mail.mycompany.local | Business email, calendar, contacts and collaboration |
| Odoo | portal.mycompany.local | ERP, CRM, accounting, inventory and HR |
| OpenVPN | vpn.mycompany.com | Secure remote access VPN |


| Infrastructure Layer | Proposed Solution | Primary Function |
| --- | --- | --- |
| Network Switching | NVIDIA Cumulus Linux | Data center switching and network fabric |
| Server Operating System | Debian GNU/Linux | Open-source operating system for servers and workstations |
| Database | PostgreSQL / MariaDB | Relational database shared by the business apps |
| Identity & Authentication | Samba AD DC + Keycloak | Central directory (LDAP/Kerberos/DNS, AD-compatible) with SSO, OIDC/SAML and MFA |
| Telephony / VoIP | FreePBX | IP phone system (Asterisk-based) |
