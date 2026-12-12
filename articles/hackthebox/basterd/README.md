# ⚡ SecLabs Playbook: Basterd

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Basterd** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Basterd` |
| **Platform** | Hack The Box |
| **OS** | Windows |
| **Tier** | Medium |
| **CVE(s)** | CVE-2015-1701 |
| **Initial Entry** | Drupal 7.54 RCE (Drupalgeddon) |
| **Escalation Path** | CVE-2015-1701 Windows Kernel Exploit (APT28) |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Drupal 7.54 RCE (Drupalgeddon) |
| **04** | **Privilege Escalation** | CVE-2015-1701 Windows Kernel Exploit (APT28) |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

---

### Phase 1: Reconnaissance & Port Scanning

Se identificaron **3 puertos TCP abiertos**. El sitio web corre sobre IIS con el CMS Drupal:

![step_02.png](./images/step_02.png)

### Phase 2: Vulnerability Analysis & Attack Surface Mapping

El CMS identificado es **Drupal**:

![step_02.png](./images/step_02.png)

La version de Drupal es **7.54**, vulnerable to multiples exploits de ejecucion remota de codigo (Drupalgeddon):

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

### Phase 3: Exploitation & Initial Foothold

Al explotar Drupal 7.54, se obtuvo una shell como usuario **iusr** (cuenta de servicio web de IIS):

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

### Phase 4: Local Privilege Escalation & Host Dominance

El sistema **no tiene hotfixes aplicados**, haciendolo vulnerable to multiples exploits de kernel:

![step_09.png](./images/step_09.png)

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

Se utilizo **CVE-2015-1701**, una vulnerabilidad en el kernel de Windows originalmente reportada por FireEye como utilizada por el grupo APT28, que permite escalada a SYSTEM:

![step_12.png](./images/step_12.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

Flag del usuario dimitris: `5cdd6e3d031d49c9a6e652d7a7c5214f`

![step_13.png](./images/step_13.png)

#### Root / System Proof Flag Verification

Flag del administrador: `f160caa8a43ea8eb472fa12dbc66ddc8`

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

![step_16.png](./images/step_16.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Drupal 7.54 RCE (Drupalgeddon)** | Apply zero-trust ingress filtering, patch exposed service to latest vendor release, and mandate MFA. | `powershell -Command "Test-NetConnection -ComputerName $TARGET_IP -Port $EXPOSED_PORT"` |
| **CVE-2015-1701 Windows Kernel Exploit (APT28)** | Implement LAPS for local administrator password rotation and audit token privileges. | `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Drupal 7.54 RCE (Drupalgeddon)) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (CVE-2015-1701 Windows Kernel Exploit (APT28)) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
