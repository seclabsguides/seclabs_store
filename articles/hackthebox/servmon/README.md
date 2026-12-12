# ⚡ SecLabs Playbook: ServMon

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **ServMon** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `ServMon` |
| **Platform** | Hack The Box |
| **OS** | Windows |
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

> **Assessment Query / Target Milestone:** What service runs on port 21?

* **Observed Evidence / Output:** ftp

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** Is anonymous authentication enabled on the FTP service? (The answer is either "Yes" or "No")

* **Observed Evidence / Output:** yes

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the full name of the sensitive file present on Nathans's Desktop?

* **Observed Evidence / Output:** Password.txt

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What is the name of the surveillance application on TCP port 80?

* **Observed Evidence / Output:** nvms-1000

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What 2019 CVE ID describes a vulnerability in NVMS-1000?

* **Observed Evidence / Output:** CVE-2019-20085

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What is the valid password to authenticate over SSH on TCP port 22?

* **Observed Evidence / Output:** L1k3B1gBut7s@W0rk

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** Submit the flag located on the nadine user's desktop.

* **Observed Evidence / Output:** 5ce4a4cabd6372149a635cf6369a268b

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** There's an unusual third part application on the system. What's the name of a very this software?

* **Observed Evidence / Output:** NSClient++

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What's the password for accessing NSClient++?

* **Observed Evidence / Output:** ew2x6SsGTxjRwXOT

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** What version of NSCLient++ is installed?

* **Observed Evidence / Output:** 0.5.2.35

![step_12.png](./images/step_12.png)

We have found a non-default application, we know the version installed and we can access it as an authenticated user. Searching for vulnerabilities affecting this environment reveals a Local Privilege Escalation vulnerability. As what user we get code execution after successfully exploiting this vulnerability?

* **Observed Evidence / Output:** `nt authority\system`

![step_13.png](./images/step_13.png)

> **Assessment Query / Target Milestone:** Submit the flag located on the administrator's desktop.

* **Observed Evidence / Output:** 1ef671aea34fa26d325731faee5803f2

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

![step_16.png](./images/step_16.png)

> [https://github.com/xtizi/NSClient-0.5.2.35---Privilege-Escalation?source=post_page-----b4a26c27708c---------------------------------------](https://github.com/xtizi/NSClient-0.5.2.35---Privilege-Escalation?source=post_page-----b4a26c27708c---------------------------------------)
>

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Public-Facing Network Service Exploitation** | Apply zero-trust ingress filtering, patch exposed service to latest vendor release, and mandate MFA. | `powershell -Command "Test-NetConnection -ComputerName $TARGET_IP -Port $EXPOSED_PORT"` |
| **Local Privilege Escalation** | Implement LAPS for local administrator password rotation and audit token privileges. | `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword` |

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
