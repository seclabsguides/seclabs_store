# ⚡ SecLabs Playbook: Shocker

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Shocker** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Shocker` |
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

> **Assessment Query / Target Milestone:** How many TCP ports are listening on Shocker?

* **Observed Evidence / Output:** 2

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the name of the directory available on the webserver that is a standard name known for running scripts via the Common Gateway Interface?

* **Observed Evidence / Output:** cgi-bin

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the name of the script in the `cgi-bin` directory?

* **Observed Evidence / Output:** user.sh

![step_03.png](./images/step_03.png)

**Optional question: The output from `user.sh` matches the output from what standard Linux command?**

* **Observed Evidence / Output:** uptime

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What 2014 CVE ID describes a remote code execution vulnerability in Bash when invoked through Apache CGI?

* **Observed Evidence / Output:** CVE-2014-6271

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What user is the webserver running as on Shocker?

* **Observed Evidence / Output:** shelly

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

**Submit the flag located in the shelly user's home directory.**

* **Observed Evidence / Output:** 58c2b1644a7e4a9be54d8fc625e99459

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** Which binary can the shelly user can run as root on Shocker?

* **Observed Evidence / Output:** perl

![step_09.png](./images/step_09.png)

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** 37ff04530ca5b434a81f8ba190bbd7ff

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
