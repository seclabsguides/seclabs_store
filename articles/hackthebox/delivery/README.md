# ⚡ SecLabs Playbook: Delivery

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Delivery** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Delivery` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Easy |
| **CVE(s)** | N/A |
| **Initial Entry** | osTicket Email Trick + Mattermost Credential Leak |
| **Escalation Path** | Mattermost MySQL DB + Hashcat Rule-Based Cracking (bcrypt) |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | osTicket Email Trick + Mattermost Credential Leak |
| **04** | **Privilege Escalation** | Mattermost MySQL DB + Hashcat Rule-Based Cracking (bcrypt) |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

| Field | Detail |
| --- | --- |
| Name | Delivery |
| OS | Linux (Debian) |
| Difficulty | Easy |
| CVE | N/A |
| Initial Access | osTicket Email Trick + Mattermost Credential Leak |
| Privilege Escalation | Mattermost MySQL DB + Hashcat Rule-Based Cracking |

---

## Reconnaissance

An Nmap scan reveals 3 open TCP ports: SSH (22), HTTP (80), and Mattermost (8065). The web server on port 80 hosts a company page with a link to a helpdesk at `helpdesk.delivery.htb`.

![step_01.png](./images/step_01.png)

## Enumeration

The helpdesk runs osTicket, an open-source support ticket system, at `helpdesk.delivery.htb`. A Mattermost instance is available on port 8065 and requires a `@delivery.htb` email address to register.

![step_02.png](./images/step_02.png)

## Exploitation

Tickets can be created on osTicket without authentication. When a ticket is created, osTicket assigns a ticket-specific email address (e.g., `1234567@delivery.htb`). Any email sent to this address is appended to the ticket thread, which can be viewed without logging in.

![step_03.png](./images/step_03.png)

This means the ticket email address can be used to receive Mattermost's account verification email. The verification link is captured through the ticket update thread, allowing registration on Mattermost with a valid `@delivery.htb` address.

![step_04.png](./images/step_04.png)

Mattermost, an open-source Slack alternative, runs on TCP 8065.

![step_05.png](./images/step_05.png)

Once registered and logged in, the Internal channel reveals messages from the `root` user containing SSH credentials for the `maildeliverer` account.

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

![step_09.png](./images/step_09.png)

![step_10.png](./images/step_10.png)

## Privilege Escalation

The Mattermost configuration file contains MySQL credentials for the `mmuser` database user with the password `Crack_The_MM_Admin_PW`. Connecting to MySQL reveals the Mattermost users table with bcrypt password hashes.

![step_11.png](./images/step_11.png)

The root user's bcrypt hash is extracted from the database. The Internal channel hint mentions that variations of `PleaseSubscribe!` are used as passwords.

![step_12.png](./images/step_12.png)

Using Hashcat with the `best64.rule` ruleset against the base word `PleaseSubscribe!` generates variations. The cracked password is `PleaseSubscribe!21`. Using `su root` with this password grants root access.

```jsx
echo PleaseSubscribe! | hashcat -r /usr/share/hashcat/rules/best64.rule --stdout
john hash --wordlist=word.txt
```

![step_13.png](./images/step_13.png)

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

#### Root / System Proof Flag Verification

![step_16.png](./images/step_16.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **osTicket Email Trick + Mattermost Credential Leak** | Audit listening sockets via `ss -tulpn`, apply UFW / iptables rules, and patch daemon binaries. | `nmap -p- --open -T4 $TARGET_IP` |
| **Mattermost MySQL DB + Hashcat Rule-Based Cracking (bcrypt)** | Apply OS kernel security updates and implement centralized secret management. | `uname -r && apt-get -s upgrade | grep -i security` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (osTicket Email Trick + Mattermost Credential Leak) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (Mattermost MySQL DB + Hashcat Rule-Based Cracking (bcrypt)) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
