# ⚡ SecLabs Playbook: Chatterbox

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Chatterbox** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Chatterbox` |
| **Platform** | Hack The Box |
| **OS** | Windows |
| **Tier** | Medium |
| **CVE(s)** | CVE-2015-1578 |
| **Initial Entry** | AChat Buffer Overflow (UDP 9256) |
| **Escalation Path** | Password Reuse (AutoLogon Credentials) |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | AChat Buffer Overflow (UDP 9256) |
| **04** | **Privilege Escalation** | Password Reuse (AutoLogon Credentials) |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

---

### Phase 1: Reconnaissance & Port Scanning

El escaneo completo de puertos revela 2 puertos TCP fuera del top 1000 de nmap: 9255 y 9256.

![step_01.png](./images/step_01.png)

### Phase 2: Vulnerability Analysis & Attack Surface Mapping

En el puerto 9256 corre **AChat**, un servicio de chat LAN para Windows.

![step_02.png](./images/step_02.png)

### Phase 3: Exploitation & Initial Foothold

Existe un buffer overflow conocido en esta version de AChat. El exploit envia el payload al **puerto UDP 9256**, obteniendo ejecucion de codigo remoto.

![step_03.png](./images/step_03.png)

El servicio AChat corre bajo el usuario **alfred**. Se genera un payload con msfvenom y se adapta el exploit en Python para obtener una reverse shell.

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

#### User Proof Flag Verification

![step_09.png](./images/step_09.png)

### Phase 4: Local Privilege Escalation & Host Dominance

Revisando el registro de Windows (AutoLogon), se encuentra la contrasena del administrador: **Welcome1!**. El usuario alfred reutiliza credenciales que permiten acceder como Administrator mediante cambio de permisos en ACLs o ejecutando comandos con las credenciales de admin.

![step_10.png](./images/step_10.png)

#### Root / System Proof Flag Verification

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

![step_13.png](./images/step_13.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **AChat Buffer Overflow (UDP 9256)** | Apply zero-trust ingress filtering, patch exposed service to latest vendor release, and mandate MFA. | `powershell -Command "Test-NetConnection -ComputerName $TARGET_IP -Port $EXPOSED_PORT"` |
| **Password Reuse (AutoLogon Credentials)** | Implement LAPS for local administrator password rotation and audit token privileges. | `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (AChat Buffer Overflow (UDP 9256)) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (Password Reuse (AutoLogon Credentials)) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
