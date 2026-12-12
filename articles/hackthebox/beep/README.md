# ⚡ SecLabs Playbook: Beep

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Beep** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Beep` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Easy |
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

> **Assessment Query / Target Milestone:** Which Linux distribution is the target machine running?

* **Observed Evidence / Output:** CentOs

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What version of TLS is the web application on TCP port 443 using?

* **Observed Evidence / Output:** 1.0

> **Assessment Query / Target Milestone:** What is the name of the software that's hosting a webserver on 443?

* **Observed Evidence / Output:** elastix

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** Which Elastix endpoint is vulnerable to a Local File Inclusion?

* **Observed Evidence / Output:** /vtigercrm/graph.php

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the name of the FreePBX configuration file that contains the database configuration?

* **Observed Evidence / Output:** `amportal.conf%00`

![step_04.png](./images/step_04.png)

**What additional flag is needed when attempting to SSH as root to the target machine due to a "no matching key exchange method found" error? It starts with** `-o` **and ends with** `-sha1`**.**

* **Observed Evidence / Output:** -oKexAlgorithms=+diffie-hellman-group1-sha1

**Submit the flag located in the fanis user's home directory.**

* **Observed Evidence / Output:** 48f4497ed9f950906f40057ca08782d4

![step_05.png](./images/step_05.png)

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** 953fbe7d0315fab22cacffe3dee2b893

![step_06.png](./images/step_06.png)

**There are many other ways to root Beep. These questions after the root flag are hints to help identify them. What is the 2012 CVE ID for pre-authentication remote code execution vulnerablity in FreePBX / Elastix?**

* **Observed Evidence / Output:** CVE-2012-4869

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** What password from the PBX config also works to log in as root to the Webmin application listening on TCP 10000?

* **Observed Evidence / Output:** jEhdIekWmdjE

![step_08.png](./images/step_08.png)

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What is the common name for the set of 2014 CVEs where this is a POC exploit: `() { :; };sleep 10`?

* **Observed Evidence / Output:** Shellshock

> **Assessment Query / Target Milestone:** What is the full path to the asterisk user's mail folder on Beep?

* **Observed Evidence / Output:** /var/mail/asterisk

![step_10.png](./images/step_10.png)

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
