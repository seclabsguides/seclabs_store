# ⚡ SecLabs Playbook: Irked

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Irked** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Irked` |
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

> **Assessment Query / Target Milestone:** How many open TCP ports are listening on Irked?

* **Observed Evidence / Output:** 6

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What software is running on TCP 8067?

* **Observed Evidence / Output:** UnrealIRCd

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** In 2010, UnrealIRCd announced there was a backdoor in the software. What version of the software was the backdoor in?

* **Observed Evidence / Output:** 3.2.8.1

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What two characters are sent as the start of a command trigger passing the command to `system()` and thus execution?

* **Observed Evidence / Output:** AB

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the name of the hidden file that contains a "steg backup pw"?

* **Observed Evidence / Output:** .backup

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** What is djmardov's password?

* **Observed Evidence / Output:** Kab6h+m+bbp2J:HG

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the djmardov user's home directory.

* **Observed Evidence / Output:** 710e502a894ff352d85e032d0e170a75

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What is the filename for the SetUID binary that is custom to Irked?

* **Observed Evidence / Output:** viewuser

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** What is the full path of the file that `viewuser` fails to load when it runs?

* **Observed Evidence / Output:** /tmp/listusers

![step_10.png](./images/step_10.png)

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** e8bc087f6203e075902b0db7793ec4e2

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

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
