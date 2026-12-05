
# Open-Source Enterprise Stack

This Enterprise stack is designed for a self-hosted private data center and is built on open-source software. It is centered on Debian GNU/Linux, and most of its platform components are Debian-based. The exception being OPNsense, which is based on FreeBSD.
  

## The Stack

|Software|DNS Entry|Primary Function|
|---------|-----|----|
|Proxmox VE|pve.mycompany.local|Virtual machines and LXC containers|
|TrueNAS|nas.mycompany.local|Central NAS, SAN and shared storage|
|OPNsense|nfw.mycompany.local|Next gen firewall, Network security, VPN and routing|
|OpenBao||Stores and controls access to secrets, credentials and encryption keys; internal certificate authority|
|Gitea|git.mycompany.local|Git repositories, CI/CD pipelines and container registry|
|Ansible||Infrastructure automation and configuration management|
|Proxmox Datacenter Manager|pdm.mycompany.local|Manages several Proxmox environments from one place|
|Proxmox Backup Server|pbs.mycompany.local|Backup, deduplication and recovery|
|Bookstack|docs.mycompany.local|
|Bitwarden|pass.mycompany.local|
|Zabbix|mon.mycompany.local|Infrastructure monitoring, metrics and dashboards|
|Wazuh|sec.mycompany.local|Threat detection, log analysis, file integrity monitoring, vulnerability detection and compliance|
|GLPI|itsm.mycompany.local|Helpdesk and ticketing, IT asset inventory (CMDB), change and incident management|
|NextCloud|colab.mycompany.local|File sync and sharing, calendar, contacts and office documents|
||mail.mycompany.local|
|Odoo|portal.mycompany.local|ERP, CRM, accounting, inventory and HR|
|OpenVPN|vpn.mycompany.com|


| Infrastructure Layer | Proposed Solution | Primary Function |
| --- | --- | --- |
| Network Switching | NVIDIA Cumulus Linux | Data center switching and network fabric |
| Server Operating System | Debian GNU/Linux | Open-source operating system for servers and workstations |
| Database | PostgreSQL / MariaDB | Relational database shared by the business apps |
| Secrets Management & PKI | OpenBao | Stores and controls access to secrets, credentials and encryption keys; internal certificate authority |
| Identity & Authentication | Samba AD DC + Keycloak | Central directory (LDAP/Kerberos/DNS, AD-compatible) with SSO, OIDC/SAML and MFA |
| Telephony / VoIP | FreePBX | IP phone system (Asterisk-based) |
