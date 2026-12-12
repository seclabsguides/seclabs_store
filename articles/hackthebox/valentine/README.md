# ⚡ SecLabs Playbook: Valentine

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Valentine** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Valentine` |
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

> **Assessment Query / Target Milestone:** How many TCP ports are open on the remote host?

* **Observed Evidence / Output:** 3

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** Which flag is used with nmap to execute its vulnerability discovery scripts (with the category "vuln") on the target?

* **Observed Evidence / Output:** --script vuln

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the 2014 CVE ID for an information disclosure vulnerability that the service on port 443 is vulnerable to?

* **Observed Evidence / Output:** CVE-2010-0160

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What password can be leaked using HeartBleed (CVE-2014-0160)?

* **Observed Evidence / Output:** heartbleedbelievethehype

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What is the relative path of a folder on the website that contains two interesting files, including `note.txt`?

* **Observed Evidence / Output:** /dev

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** What is the filename of the RSA key found on the website?

* **Observed Evidence / Output:** hype_key

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

![step_09.png](./images/step_09.png)

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

**Submit the flag located in the hype user's home directory.**

* **Observed Evidence / Output:** 80085196eefdcebba43fcbfa4997fd03

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** What is the name of the terminal multiplexing software that the hype user has run previously?

* **Observed Evidence / Output:** tmux

![step_14.png](./images/step_14.png)

> **Assessment Query / Target Milestone:** What is the full path to the socket file used by the `tmux` session?

* **Observed Evidence / Output:** /.devs/dev_sess

![step_14.png](./images/step_14.png)

> **Assessment Query / Target Milestone:** What user is that `tmux` session running as?

* **Observed Evidence / Output:** root

![step_15.png](./images/step_15.png)

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** 9e20dc4eac525911847397f70bd899a1

![step_16.png](./images/step_16.png)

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
