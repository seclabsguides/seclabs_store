# ⚡ SecLabs Playbook: Agent Sudo

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-TryHackMe-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Agent Sudo** (TryHackMe). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Agent Sudo` |
| **Platform** | TryHackMe |
| **OS** | Linux |
| **Tier** | Medium |
| **CVE(s)** | N/A |
| **Initial Entry** | Web Application Exploitation / Default Credentials |
| **Escalation Path** | Abuse of SUID Binaries / Sudo Misconfiguration |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Web Application Exploitation / Default Credentials |
| **04** | **Privilege Escalation** | Abuse of SUID Binaries / Sudo Misconfiguration |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

External Assessment Reference: https://seclabs-guides.pages.dev/view_writeup.php?id=5

> **Assessment Query / Target Milestone:** How many open ports?

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** How you redirect yourself to a secret page?

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the agent name?

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** FTP password

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** Zip file password

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** steg password

![step_09.png](./images/step_09.png)

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** Who is the other agent (in full name)?

> **Assessment Query / Target Milestone:** SSH password

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** What is the user flag?

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** What is the incident of the photo called?

![step_13.png](./images/step_13.png)

> **Assessment Query / Target Milestone:** CVE number for the escalation

(Format: CVE-xxxx-xxxx)

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

> **Assessment Query / Target Milestone:** What is the root flag?

![step_16.png](./images/step_16.png)

> **Assessment Query / Target Milestone:** (Bonus) Who is Agent R?

![step_17.png](./images/step_17.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Web Application Exploitation / Default Credentials** | Deploy vendor security patches, disable PHP execution in static folders, and implement reverse proxy rate limits. | `curl -I -s -o /dev/null -w "HTTP Status: %{http_code}" http://$TARGET_IP/uploads/shell.php` |
| **Abuse of SUID Binaries / Sudo Misconfiguration** | Remove unrestricted sudo rules, strip SUID bits (`chmod u-s`), and mandate password re-authentication. | `sudo -l -U target_user 2>&1 | grep -E '(NOPASSWD|ALL)' || echo 'SECURE: No unauthorized sudo privileges'` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Web Application Exploitation / Default Credentials) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (Abuse of SUID Binaries / Sudo Misconfiguration) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
