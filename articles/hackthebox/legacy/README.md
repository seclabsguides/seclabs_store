# ⚡ SecLabs Playbook: Legacy

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Legacy** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Legacy` |
| **Platform** | Hack The Box |
| **OS** | Windows |
| **Tier** | Easy |
| **CVE(s)** | CVE-2008-4250, CVE-2017-0143 |
| **Initial Entry** | MS08-067 NetAPI (SMB RCE via ms08_067_netapi) |
| **Escalation Path** | N/A - Direct NT AUTHORITY\SYSTEM Execution from Exploit |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | MS08-067 NetAPI (SMB RCE via ms08_067_netapi) |
| **04** | **Privilege Escalation** | N/A - Direct NT AUTHORITY\SYSTEM Execution from Exploit |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

---

### Phase 1: Reconnaissance & Port Scanning

Se realizo un escaneo de puertos con Nmap identificando **3 puertos TCP abiertos**. Entre ellos se encuentra el servicio SMB, que resulta ser el vector de ataque principal.

![step_01.png](./images/step_01.png)

### Phase 2: Vulnerability Analysis & Attack Surface Mapping

![step_02.png](./images/step_02.png)

### Phase 3: Exploitation & Initial Foothold

Se utilizo el modulo de Metasploit **exploit/windows/smb/ms08_067_netapi** para explotar la vulnerabilidad. Este modulo aprovecha un desbordamiento de buffer en la funcion `NetPathCanonicalize()` del servicio Server para obtener ejecucion remota de codigo:

![step_03.png](./images/step_03.png)

El exploit otorga acceso directo como **NT AUTHORITYSYSTEM**, el nivel de privilegios mas alto en Windows. No se requiere escalada de privilegios adicional ya que el exploit compromete el servicio SMB que corre con privilegios de SYSTEM:

![step_04.png](./images/step_04.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

Con acceso SYSTEM, se navego al escritorio del usuario john para obtener la flag de usuario: `e69af0e4f443de7e36876fda4ec7644f`

![step_05.png](./images/step_05.png)

#### Root / System Proof Flag Verification

La flag del administrador se encontro en el escritorio de Administrator: `993442d258b0e0ec917cae9e695d5713`

![step_06.png](./images/step_06.png)

## Notas Adicionales

Ademas de MS08-067, el servicio SMB de Legacy tambien es vulnerable to **CVE-2017-0143** (MS17-010 / EternalBlue), otra vulnerabilidad critica de ejecucion remota de codigo en SMBv1. Esto demuestra que la maquina tiene multiples vectores de ataque a traves de SMB, ambos explotables para obtener SYSTEM directamente.

![step_07.png](./images/step_07.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **MS08-067 NetAPI (SMB RCE via ms08_067_netapi)** | Disable SMBv1 across all endpoints and enforce SMB signing / encryption via Group Policy Object (GPO). | `powershell -Command "Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol | Select-Object FeatureName, State"` |
| **N/A - Direct NT AUTHORITY\SYSTEM Execution from Exploit** | Implement LAPS for local administrator password rotation and audit token privileges. | `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (MS08-067 NetAPI (SMB RCE via ms08_067_netapi)) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (N/A - Direct NT AUTHORITY\SYSTEM Execution from Exploit) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
