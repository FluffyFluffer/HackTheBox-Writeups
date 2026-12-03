# 🧪 HackTheBox — Writeups

![Platform](https://img.shields.io/badge/HackTheBox-Writeups-9FEF00?style=flat-square&logo=hackthebox&logoColor=black)
![Machines](https://img.shields.io/badge/Machines-14-blue?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Web%20%26%20AD%20Exploitation-informational?style=flat-square)

Personal HackTheBox writeups — part **portfolio**, part **study notes for CWEE prep**.
Each writeup is organized around the machine's original tasks, focusing on the *attack chain* and the tools used.

---

## 📂 Machines

Sorted by **difficulty** first — machine lifecycle (Starting Point / Retired) is secondary.

| Machine | Difficulty | OS | Platform | Key topics |
|---|:---:|:---:|:---:|---|
| [**Archetype**](./HTB-Machines/Archetype/Writeup.md) | 🟢 Very Easy | 🪟 Windows | Starting Point | SMB, MSSQL `xp_cmdshell`, Impacket, PS history, WinRM |
| [**Oopsie**](./HTB-Machines/Oopsie/Writeup.md) | 🟢 Very Easy | 🐧 Linux | Starting Point | IDOR, cookie tampering, file upload, SUID / `$PATH` hijack |
| [**Unified**](./HTB-Machines/Unified/Writeup.md) | 🟢 Very Easy | 🐧 Linux | Starting Point | Log4Shell (CVE-2021-44228), JNDI/LDAP, MongoDB |
| [**Alert**](./HTB-Machines/Alert/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | vhost enum, stored XSS → LFI chain, htpasswd cracking, cron / writable-include privesc |
| [**Cap**](./HTB-Machines/Cap/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | IDOR, PCAP analysis, cleartext FTP creds, password reuse, Linux capabilities (`cap_setuid`) |
| [**BountyHunter**](./HTB-Machines/BountyHunter/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | XXE, PHP filters, credential reuse, `eval()` injection |
| [**Friendzone**](./HTB-Machines/Friendzone/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | DNS zone transfer, SMB, LFI → RCE, credential reuse, Python library hijack |
| [**GoodGames**](./HTB-Machines/GoodGames/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | SQLi (sqlmap), MD5 cracking, vhost enum, SSTI (Jinja2) → RCE, Docker breakout via bind mount, SUID, password reuse |
| [**Headless**](./HTB-Machines/Headless/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | Stored XSS → cookie theft, `User-Agent` injection, ffuf, command injection, `sudo` relative-path hijack |
| [**OpenSource**](./HTB-Machines/OpenSource/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | exposed `.git`, credential leak, `os.path.join` path traversal → arbitrary file write / RCE, Docker pivot, chisel tunneling, Gitea, SSH key, cron `git-sync` + `pre-commit` hook → SUID privesc |
| [**TwoMillion**](./HTB-Machines/TwoMillion/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | JS deobfuscation, API enum, invite-code gen, mass assignment, command injection, `.env` creds, OverlayFS/FUSE privesc (CVE-2023-0386), Looney Tunables (CVE-2023-4911) |
| [**Usage**](./HTB-Machines/Usage/Writeup.md) | 🟩 Easy | 🐧 Linux | Retired | vhost enum, Laravel SQLi (sqlmap), bcrypt cracking, laravel-admin file upload (CVE-2023-24249) → RCE, `.monitrc` creds, password reuse, sudo 7-Zip wildcard / symlink privesc |
| [**Cronos**](./HTB-Machines/Cronos/Writeup.md) | 🟧 Medium | 🐧 Linux | Retired | DNS zone transfer, vhost enum, SQLi, command injection, Laravel cron privesc |
| [**Shibboleth**](./HTB-Machines/Shibboleth/Writeup.md) | 🟧 Medium | 🐧 Linux | Retired | vhost enum, IPMI RAKP hash dump, Zabbix RCE, password reuse, MariaDB `wsrep_provider` (CVE-2021-27928) |

---

## 🛠️ Tools used

`nmap` · `smbclient` · `impacket` · `evil-winrm` · `gobuster` / `ffuf` · `burp suite` · `cyberchef`
`msfvenom` · `metasploit` · `john` · `marshalsec` / `rogue-jndi` · `tcpdump` · `mongo` · `mysql` / `mariadb` · `smbmap` · `dig` · `sqlmap` · `gcc` · `linpeas` · `wireshark` · `jq` · `cyberchef`
`git` · `chisel` · `pspy` · `gitea`

---

## 📑 Writeup structure

Every writeup follows the same layout:

- **TL;DR** — the attack chain in a few bullet points
- **Tags** — techniques and vulnerabilities
- **Walkthrough** — the machine's tasks + commands
- **Flags** — summary

---

<sub>⚠️ For educational purposes. All machines are from <a href="https://www.hackthebox.com/">HackTheBox</a> and solved in a legal, lab environment.</sub>
