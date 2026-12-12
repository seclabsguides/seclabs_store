# ⚡ SecLabs Playbook: Knife

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Knife** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Knife` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Easy |
| **CVE(s)** | CVE-2021-21630 |
| **Initial Entry** | PHP 8.1.0-dev Backdoor (User-Agentt Header RCE) |
| **Escalation Path** | sudo knife exec (Chef Knife) |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | PHP 8.1.0-dev Backdoor (User-Agentt Header RCE) |
| **04** | **Privilege Escalation** | sudo knife exec (Chef Knife) |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

| Field | Detail |
| --- | --- |
| Name | Knife |
| OS | Linux (Ubuntu) |
| Difficulty | Easy |
| CVE | CVE-2021-21630 (PHP 8.1.0-dev Backdoor) |
| Initial Access | PHP 8.1.0-dev Backdoor (User-Agentt Header RCE) |
| Privilege Escalation | sudo knife exec (Chef Knife GTFOBins) |

---

## Reconnaissance

An Nmap scan reveals 2 open TCP ports: SSH (22) and HTTP (80). The web server hosts a simple page with no obvious attack surface at first glance.

![step_01.png](./images/step_01.png)

## Enumeration

Inspecting HTTP response headers reveals the server is running **PHP 8.1.0-dev**. This specific development version of PHP was infamously backdoored in March 2021 when an attacker compromised the PHP Git repository and injected a malicious commit.

![step_02.png](./images/step_02.png)

## Exploitation

The backdoor in PHP 8.1.0-dev listens for a custom HTTP header `User-Agentt` (note the double 't'). When this header starts with `zerodiumsystem`, the rest of the value is executed as a system command. Sending a crafted request with a reverse shell payload in this header provides immediate code execution.

![step_03.png](./images/step_03.png)

The web server runs as the `james` user, granting a user-level shell.

![step_04.png](./images/step_04.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

![step_05.png](./images/step_05.png)

## Privilege Escalation

Running `sudo -l` reveals that `james` can execute `/usr/bin/knife` as root without a password. Knife is Chef's command-line tool, and its `exec` subcommand can run arbitrary Ruby code. Using the GTFOBins technique:

```
sudo knife exec -E 'exec "/bin/bash"'
```

This spawns a root shell.

![step_06.png](./images/step_06.png)

#### Root / System Proof Flag Verification

![step_07.png](./images/step_07.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **PHP 8.1.0-dev Backdoor (User-Agentt Header RCE)** | Audit listening sockets via `ss -tulpn`, apply UFW / iptables rules, and patch daemon binaries. | `nmap -p- --open -T4 $TARGET_IP` |
| **sudo knife exec (Chef Knife)** | Remove unrestricted sudo rules, strip SUID bits (`chmod u-s`), and mandate password re-authentication. | `sudo -l -U target_user 2>&1 | grep -E '(NOPASSWD|ALL)' || echo 'SECURE: No unauthorized sudo privileges'` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (PHP 8.1.0-dev Backdoor (User-Agentt Header RCE)) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (sudo knife exec (Chef Knife)) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
