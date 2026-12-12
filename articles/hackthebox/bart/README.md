# ⚡ SecLabs Playbook: Bart

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Bart** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Bart` |
| **Platform** | Hack The Box |
| **OS** | Windows |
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

> **Assessment Query / Target Milestone:** How many open TCP ports are listening on Bart?

* **Observed Evidence / Output:** 1

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the full name of the Bart employee that does not show up on the `/forum` page?

* **Observed Evidence / Output:** `Harvey Potter`

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the relative path on the Bart webserver that provides a login page that says "Please sign in"?

* **Observed Evidence / Output:** /monitor

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What is the harvey user's password on the Server Monitor page?

* **Observed Evidence / Output:** potter 

> **Assessment Query / Target Milestone:** What new subdomain of bart.htb is revealed on the Server Monitor page?

* **Observed Evidence / Output:** internal-01.bart.htb

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the full URL to register a user on the Simple Chat instance on Bart?

* **Observed Evidence / Output:** [http://internal-01.bart.htb/simple_chat/register.php](http://internal-01.bart.htb/simple_chat/register.php)

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** What is the name of the PHP file that's present on Bart that isn't a part of Simple Chat?

* **Observed Evidence / Output:** log.php

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** What GET parameter is used to set the file that's written to?

* **Observed Evidence / Output:** filename

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What is the name of the user that is running the Simple Chat website?

* **Observed Evidence / Output:** iusr

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What is the administrator account's password on Bart?

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** Submit the flag located on the h.potter user's desktop.

* **Observed Evidence / Output:** a6ced64f5931a40206f418e991c0b51c

![step_13.png](./images/step_13.png)

```jsx
$cred = New-Object System.Management.Automation.PSCredential $username,$password
Invoke-Command -ComputerName localhost -Credential $cred -ScriptBlock { type c:\users\h.potter\desktop\user.txt }
```

**Submit the flag located on the administrator user's desktop.**

* **Observed Evidence / Output:** 2cec5bb6733f5f2746a0d0a7d3290af7

![step_14.png](./images/step_14.png)

```jsx
$cred = New-Object System.Management.Automation.PSCredential $username,$password
Invoke-Command -ComputerName localhost -Credential $cred -ScriptBlock { type c:\users\administrator\desktop\root.txt }
```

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
