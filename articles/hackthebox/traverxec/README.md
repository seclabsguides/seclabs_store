# ⚡ SecLabs Playbook: Traverxec

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Traverxec** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Traverxec` |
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

![step_01.png](./images/step_01.png)

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the name of the HTTP server software running on port 80?

* **Observed Evidence / Output:** nostromo

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** As which user you can get code execution through Nostromo?

* **Observed Evidence / Output:** www-data

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is full path to the backup archive that contains an SSH key for the david user?

* **Observed Evidence / Output:** /home/david/public_www/protected-file-area/backup-ssh-identity-files.tgz

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What is the password of the SSH key for the user david?

* **Observed Evidence / Output:** hunter

![step_09.png](./images/step_09.png)

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the david user's home directory.

* **Observed Evidence / Output:** ffbfa000c345dd546c93299b1d231c6b

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** What is the name of the binary that david can run as root without a password?

* **Observed Evidence / Output:** journalctl

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** What is the default pager that gets invoked when `journalctl` has more lines of output than will fit on the current terminal?

* **Observed Evidence / Output:** less

![step_13.png](./images/step_13.png)

> **Assessment Query / Target Milestone:** Submit the flag located in root's home directory.

* **Observed Evidence / Output:** f7fbaf2468ea58d72833e730d16ba3e4

![step_14.png](./images/step_14.png)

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
