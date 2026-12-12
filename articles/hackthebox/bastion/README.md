# ⚡ SecLabs Playbook: Bastion

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Bastion** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Bastion` |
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

> **Assessment Query / Target Milestone:** How many TCP ports are open on the remote host?

* **Observed Evidence / Output:** 4

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the name of non-standard SMB share on Blocky?

* **Observed Evidence / Output:** backups

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the file extension of the two most interesting files on the share?

* **Observed Evidence / Output:** vhd

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

**Two files are needed from a Windows machine are needed to dump it's user hashes. One is `SAM`. What is the other?**

* **Observed Evidence / Output:** system

> **Assessment Query / Target Milestone:** What is the password for user L4mpje?

* **Observed Evidence / Output:** bureaulampje

```jsx
sudo mkdir -p /mnt/bastion
sudo mount -t cifs //10.10.10.134/Backups /mnt/bastion \
  -o 'ro,username=guest,password=,vers=2.1,uid='$(id -u)',gid='$(id -g)',nounix,noperm,iocharset=utf8'

sudo apt -y install libguestfs-tools
sudo mkdir -p /mnt/vhd
sudo guestmount --add "/mnt/bastion/WindowsImageBackup/L4mpje-PC/Backup 2019-02-22 124351/9b9cfbc4-369e-11e9-a17c-806e6f6e6963.vhd" --inspector --ro /mnt/vhd
ls /mnt/vhd/Windows/System32/config

```

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** Submit the flag located on the L4mpje user's desktop.

* **Observed Evidence / Output:** 69cebb7feb9b6f6fef640af57af1f77d

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What is the name of the remote connection management tool installed on Bastion?

* **Observed Evidence / Output:** mRemoteNG

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What is the name of the file that mRemoteNG uses to store encrypted user passwords?

* **Observed Evidence / Output:** confCons.xml

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** What is the administrator's password?

* **Observed Evidence / Output:** thXLHM96BeKL0ER2

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** Submit the flag located on the administrator's desktop.

* **Observed Evidence / Output:** 550225c2b7576c86b79bf125f400139f

![step_12.png](./images/step_12.png)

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
