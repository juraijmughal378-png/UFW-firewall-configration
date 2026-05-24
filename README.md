# 🔥 UFW Firewall Configuration — Kali Linux

```
╔══════════════════════════════════════════════════════════════╗
║   ██╗   ██╗███████╗██╗    ██╗    ███████╗███████╗ ██████╗   ║
║   ██║   ██║██╔════╝██║    ██║    ██╔════╝██╔════╝██╔════╝   ║
║   ██║   ██║█████╗  ██║ █╗ ██║    ███████╗█████╗  ██║        ║
║   ██║   ██║██╔══╝  ██║███╗██║    ╚════██║██╔══╝  ██║        ║
║   ╚██████╔╝██║     ╚███╔███╔╝    ███████║███████╗╚██████╗   ║
║    ╚═════╝ ╚═╝      ╚══╝╚══╝     ╚══════╝╚══════╝ ╚═════╝   ║
╚══════════════════════════════════════════════════════════════╝
         UFW Firewall Hardening — Kali Linux Server
```

> **Course:** Cyber Security Fundamentals — Cyberster Plus, Batch 2  
> **Author:** Juraij Sadaqat  
> **Instructor:** Haris Afridi  
> **Week:** 07 — Zero to Hero Cybersecurity Mastery  
> **Date:** 24 May 2026

---

## 📌 Overview

This repository documents the complete **UFW (Uncomplicated Firewall)** reconfiguration of a misconfigured Kali Linux server. The task simulates a real-world IT Administrator scenario where the firewall was found inactive and improperly configured — a critical security gap.

UFW is a host-based firewall built on top of **iptables**, providing a simplified command-line interface for managing packet filtering rules, ensuring only authorized traffic reaches the server.

---

## 🎯 Objectives

| # | Objective | Status |
|---|-----------|--------|
| 1 | Check firewall status | ✅ Done |
| 2 | Activate the firewall | ✅ Done |
| 3 | Allow HTTP (80) & HTTPS (443) | ✅ Done |
| 4 | Allow SSH (22) for remote admin | ✅ Done |
| 5 | Block Telnet (23) — legacy insecure protocol | ✅ Done |
| 6 | Block MySQL (3306) — virtual patch | ✅ Done |

---

## 🛠️ Commands Used

```bash
# ── STEP 1: Check firewall status ──────────────────────────────
sudo ufw status

# ── STEP 2: Enable the firewall ────────────────────────────────
sudo ufw enable

# ── STEP 3: Allow web traffic ──────────────────────────────────
sudo ufw allow 80/tcp       # HTTP  — Standard Web Traffic
sudo ufw allow 443/tcp      # HTTPS — Encrypted Web Traffic

# ── STEP 4: Allow secure remote access ─────────────────────────
sudo ufw allow 22/tcp       # SSH — Secure Remote Administration

# ── STEP 5: Block insecure legacy protocol ─────────────────────
sudo ufw deny 23/tcp        # Telnet — Cleartext Credentials Risk

# ── STEP 6: Virtual patch — database isolation ─────────────────
sudo ufw deny 3306/tcp      # MySQL — Block External DB Access

# ── VERIFY: Confirm all rules are active ───────────────────────
sudo ufw status verbose
```

---

## 🔐 Final Firewall Ruleset

```
Status: active
Default: deny (incoming), allow (outgoing), deny (routed)

To              Action      From
──              ──────      ────
22/tcp          ALLOW IN    Anywhere          ← SSH
443/tcp         ALLOW IN    Anywhere          ← HTTPS
80/tcp          ALLOW IN    Anywhere          ← HTTP
23/tcp          DENY IN     Anywhere          ← Telnet (BLOCKED)
3306/tcp        DENY IN     Anywhere          ← MySQL (BLOCKED)
22/tcp (v6)     ALLOW IN    Anywhere (v6)
443/tcp (v6)    ALLOW IN    Anywhere (v6)
80/tcp (v6)     ALLOW IN    Anywhere (v6)
23/tcp (v6)     DENY IN     Anywhere (v6)
3306/tcp (v6)   DENY IN     Anywhere (v6)
```

---

## 🔎 Security Rationale

### ✅ SSH — Port 22 (ALLOW)
SSH is the **only secure protocol** for remote Linux server administration. It encrypts all communication including credentials. Without this rule, activating UFW would lock the admin out entirely.

### ✅ HTTP/HTTPS — Ports 80 & 443 (ALLOW)
- **Port 80** handles standard web traffic and HTTP → HTTPS redirects.  
- **Port 443** encrypts all web communication, protecting data from interception.  
Both must be open for any web server to function correctly.

### ❌ Telnet — Port 23 (DENY)
Telnet transmits **ALL data in plain cleartext** — including usernames and passwords. Any attacker on the same network can capture credentials using tools like **Wireshark**. It must be explicitly blocked.

### ❌ MySQL — Port 3306 (DENY) — Virtual Patch
**Virtual patching** is a critical incident response technique. When a CVE is disclosed for MySQL but a software patch cannot be immediately deployed, blocking port 3306 at the firewall level **prevents external exploitation**. Database servers must never be directly exposed to the internet — all connections should come only from trusted internal application servers.

---

## 📂 Repository Structure

```
UFW-firewall-configration/
│
├── README.md                          ← You are here
└── UFW Firewall Configration_Report.pdf   ← Full lab report with screenshots
```

---

## 🧠 Key Concepts

| Term | Description |
|------|-------------|
| **UFW** | Uncomplicated Firewall — frontend for iptables |
| **iptables** | Linux kernel-level packet filtering framework |
| **Default-deny policy** | All traffic blocked unless explicitly allowed |
| **Virtual Patching** | Blocking a vulnerability at network level before software patch is available |
| **IPv6 rules** | UFW automatically adds v6 counterparts for each rule |
| **Boot persistence** | `ufw enable` configures auto-start on system reboot |

---

## ⚠️ Disclaimer

> This project was completed in a **controlled academic lab environment** as part of the Cyberster Plus Cybersecurity Mastery program.  
> All configurations were applied to a dedicated virtual machine for educational purposes only.  
> Do **not** apply these rules to production systems without proper change management procedures.

---

## 👤 Author

**Juraij Sadaqat**  
Cyberster Plus — Batch 2 | Zero to Hero Cybersecurity Mastery  
Week 07 — Network Security & Firewall Hardening

---

<div align="center">

```
[ FIREWALL ACTIVE ] [ ALL RULES ENFORCED ] [ SYSTEM SECURED ]
```

*"Security is not a product, but a process." — Bruce Schneier*

</div>
