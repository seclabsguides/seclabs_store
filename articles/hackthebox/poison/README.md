# ⚡ SecLabs Playbook: Poison

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Poison** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Poison` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Medium |
| **CVE(s)** | N/A |
| **Initial Entry** | Public-Facing Network Service Exploitation |
| **Escalation Path** | Local Privilege Escalation |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Public-Facing Network Service Exploitation |
| **04** | **Privilege Escalation** | Local Privilege Escalation |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

> **Assessment Query / Target Milestone:** How many TCP ports are accessible on Poison?

* **Observed Evidence / Output:** 2

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the relative path of a PHP script that seems to include other files?

* **Observed Evidence / Output:** /browse.php

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the full path to the Apache access logs on Poison?

* **Observed Evidence / Output:** /var/log/httpd-access.log

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What user is the webserver running as?

* **Observed Evidence / Output:** www

> **Assessment Query / Target Milestone:** What is the password stored in `pwdbackup.txt`?

* **Observed Evidence / Output:** Charix!2#4%6&8(0

![step_04.png](./images/step_04.png)

varias veces descifrar

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What user uses the password from `pwdbackup.txt` as their password on Poison?

* **Observed Evidence / Output:** charix

> **Assessment Query / Target Milestone:** Submit the flag located in the charix user's home directory.

* **Observed Evidence / Output:** eaacdfb2d141b72a589233063604209c

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** What is the password used to decrypt `secret.zip` in the charix user's home directory?

* **Observed Evidence / Output:** Charix!2#4%6&8(0 

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** Which service uses port 5901 as its default port? Given the answer in it's non-abbreviated form.

* **Observed Evidence / Output:** Virtual Network Computing

![step_08.png](./images/step_08.png)

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** Which option is used by `vncviewer` to provide a file as authentication?

* **Observed Evidence / Output:** -passwd

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the root user's home directory.

* **Observed Evidence / Output:** 716d04b188419cf2bb99d891272361f5

![step_11.png](./images/step_11.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Public-Facing Network Service Exploitation** | Audit listening sockets via `ss -tulpn`, apply UFW / iptables rules, and patch daemon binaries. | `nmap -p- --open -T4 $TARGET_IP` |
| **Local Privilege Escalation** | Apply OS kernel security updates and implement centralized secret management. | `uname -r && apt-get -s upgrade | grep -i security` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Public-Facing Network Service Exploitation) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (Local Privilege Escalation) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
