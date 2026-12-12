# ⚡ SecLabs Playbook: Nest

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Nest** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Nest` |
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

> **Assessment Query / Target Milestone:** What's the name of the service according to nmap listening on port 4386? (Include the version in your answer)

* **Observed Evidence / Output:** Reporting Service V1.2

![step_01.png](./images/step_01.png)

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** It turns out that Guest authentication is enabled on SMB. How many shares is Nest showing on SMB?

* **Observed Evidence / Output:** 6

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the password of the TempUser?

* **Observed Evidence / Output:** welcome2019

![step_05.png](./images/step_05.png)

**Authenticating on SMB as TempUser gives you read access to the share "Secure$". What is the encrypted (and encoded) password for the user c.smith that you uncovered from the files inside that share?**

* **Observed Evidence / Output:** fTEzAfYDoz1YzkqhQkH6GQFYKp1XY5hm7bjOP86yYxE=

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** What's the name of the Visual Basic project that will help you decrypt the password?

* **Observed Evidence / Output:** RUScanner

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** What's the decrypted password for the user c.smith?

* **Observed Evidence / Output:** `xRxRxPANCAK3SxRxRx`

**Submit the flag located on the SMB share.**

R 324cee24643bad7bb158cf6e98aabacc

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What's the name of the alternate data stream on the "Debug Mode Password.txt" file?

* **Observed Evidence / Output:** password

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What's the password that you recovered from the alternate data stream?

* **Observed Evidence / Output:** WBQ201953D8w

![step_10.png](./images/step_10.png)

**Now that you have found a password you start looking at the service listening on port 4386. What command requires the password you just found?**

* **Observed Evidence / Output:** debug

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** What is the encrypted password for the Administrator user?

* **Observed Evidence / Output:** yyEq0Uvvhq2uQOcWG8peLoeRQehqip/fKdeG/kjEVb4=

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** What is the decrypted password for the Administrator user?

* **Observed Evidence / Output:** 1a50db0713d00d22de13f570748c66e7

![step_13.png](./images/step_13.png)

![step_14.png](./images/step_14.png)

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
