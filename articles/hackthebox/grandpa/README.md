# ⚡ SecLabs Playbook: Grandpa

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Windows-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Grandpa** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Grandpa` |
| **Platform** | Hack The Box |
| **OS** | Windows |
| **Tier** | Easy |
| **CVE(s)** | CVE-2017-7269 |
| **Initial Entry** | IIS 6.0 WebDAV ScStoragePathFromUrl Buffer Overflow (iis_webdav_scstoragepathfromurl) |
| **Escalation Path** | local_exploit_suggester + Token Kidnapping |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | IIS 6.0 WebDAV ScStoragePathFromUrl Buffer Overflow (iis_webdav_scstoragepathfromurl) |
| **04** | **Privilege Escalation** | local_exploit_suggester + Token Kidnapping |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

---

### Phase 1: Reconnaissance & Port Scanning

Se identifico **Microsoft IIS version 6.0** corriendo en el puerto TCP 80. Esta version de IIS sobre Windows Server 2003 es conocida por multiples vulnerabilidades criticas en su componente WebDAV:

![step_01.png](./images/step_01.png)

### Phase 2: Vulnerability Analysis & Attack Surface Mapping

IIS 6.0 con WebDAV habilitado es vulnerable to **CVE-2017-7269**, un buffer overflow en la funcion `ScStoragePathFromUrl` que permite a atacantes remotos ejecutar codigo arbitrario:

![step_02.png](./images/step_02.png)

### Phase 3: Exploitation & Initial Foothold

Se utilizo el modulo de Metasploit **exploit/windows/iis/iis_webdav_scstoragepathfromurl** para explotar CVE-2017-7269 y obtener una shell inicial:

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

### Phase 4: Local Privilege Escalation & Host Dominance

Se utilizo **local_exploit_suggester** de Metasploit para identificar exploits de escalada aplicables al sistema. El modulo sugirio vulnerabilidades de token kidnapping que permitieron escalar a NT AUTHORITYSYSTEM:

![step_05.png](./images/step_05.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

Flag del usuario Harry: `bdff5ec67c3cff017f2bedc146a5d869`

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

#### Root / System Proof Flag Verification

Flag del administrador: `9359e905a2c35f861f6a57cecf28bb7b`

![step_09.png](./images/step_09.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **IIS 6.0 WebDAV ScStoragePathFromUrl Buffer Overflow (iis_webdav_scstoragepathfromurl)** | Restrict webroot write permissions, disable script execution in upload directories, and implement WAF filtering. | `powershell -Command "Get-WebConfigurationProperty -Filter 'system.webServer/handlers' -PSPath 'IIS:\Sites\Default Web Site\uploads' -Name 'accessPolicy'"` |
| **local_exploit_suggester + Token Kidnapping** | Implement LAPS for local administrator password rotation and audit token privileges. | `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (IIS 6.0 WebDAV ScStoragePathFromUrl Buffer Overflow (iis_webdav_scstoragepathfromurl)) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (local_exploit_suggester + Token Kidnapping) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
