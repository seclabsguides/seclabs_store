# ⚡ SecLabs Playbook: Nibbles

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Nibbles** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Nibbles` |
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

> **Assessment Query / Target Milestone:** How many open TCP ports are listening on Nibbles?

* **Observed Evidence / Output:** 2

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the relative path on the webserver to a blog?

* **Observed Evidence / Output:** nibbleblog

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What content management system (CMS) is being used by the blog??

* **Observed Evidence / Output:** `Nibbleblog`

> **Assessment Query / Target Milestone:** What is the relative path to an XML file that contains the admin username?

* **Observed Evidence / Output:** /nibbleblog/content/private/users.xml

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the admin user's password to log into the blog?

* **Observed Evidence / Output:** nibbles

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What version of nibble blog is running on the target machine? Do not include the "v".

* **Observed Evidence / Output:** 4.0.3

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** What is the 2015 CVE ID for an authenticated code execution by file upload vulnerability in this version of NibbleBlog.

* **Observed Evidence / Output:** CVE-2015-6967

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** Which user the Nibbleblog instance is running on the target machine?

* **Observed Evidence / Output:** nibbler

![step_08.png](./images/step_08.png)

![step_09.png](./images/step_09.png)

**Submit the flag located in the nibbler user's home directory.**

* **Observed Evidence / Output:** 0250b3bc05dfc02856ef5172482b306a

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** What is the name of the script that nibbler can run as root on Nibbles?

* **Observed Evidence / Output:** monitor.sh

![step_11.png](./images/step_11.png)

**Enter the permission set on** `monitor.sh`**? Use the Linux file permissions format, like** `-rw-rw-r--`**.**

* **Observed Evidence / Output:** -rwxrwxrwx

![step_12.png](./images/step_12.png)

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** f95fabd93167ed40fb18f97427337595

![step_13.png](./images/step_13.png)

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
