# ⚡ SecLabs Playbook: SwagShop

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **SwagShop** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `SwagShop` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Easy |
| **CVE(s)** | Magento Shoplift (SQLi) |
| **Initial Entry** | Magento 1.9.0.0 Shoplift SQLi + Admin Panel RCE |
| **Escalation Path** | sudo vi (GTFOBins) |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Magento 1.9.0.0 Shoplift SQLi + Admin Panel RCE |
| **04** | **Privilege Escalation** | sudo vi (GTFOBins) |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

---

### Phase 1: Reconnaissance & Port Scanning

Se identificaron **2 puertos TCP abiertos** (SSH y HTTP):

![step_01.png](./images/step_01.png)

### Phase 2: Vulnerability Analysis & Attack Surface Mapping

El sitio web utiliza **Magento**, una plataforma de comercio electronico:

![step_02.png](./images/step_02.png)

La version en uso es **Magento 1.9.0.0**, vulnerable to la conocida vulnerabilidad Shoplift:

![step_03.png](./images/step_03.png)

### Phase 3: Exploitation & Initial Foothold

La vulnerabilidad Magento Shoplift (SQLi) permite modificar las credenciales del usuario **admin**, otorgando acceso al panel de administracion:

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

Desde el panel de administracion de Magento, se obtuvo ejecucion remota de codigo. El servidor web corre como **www-data**:

![step_07.png](./images/step_07.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

Flag del usuario haris: `5fad8e7069f06cf3b596f927fcee35f4`

![step_08.png](./images/step_08.png)

### Phase 4: Local Privilege Escalation & Host Dominance

El usuario www-data puede ejecutar **vi** como root sin contrasena (`sudo -l`). Usando GTFOBins, se escala a root ejecutando `:!/bin/bash` dentro de vi:

![step_09.png](./images/step_09.png)

#### Root / System Proof Flag Verification

Flag de root: `7ecfcf588fcc799dd5a1f5363fd0a166`

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Magento 1.9.0.0 Shoplift SQLi + Admin Panel RCE** | Audit listening sockets via `ss -tulpn`, apply UFW / iptables rules, and patch daemon binaries. | `nmap -p- --open -T4 $TARGET_IP` |
| **sudo vi (GTFOBins)** | Remove unrestricted sudo rules, strip SUID bits (`chmod u-s`), and mandate password re-authentication. | `sudo -l -U target_user 2>&1 | grep -E '(NOPASSWD|ALL)' || echo 'SECURE: No unauthorized sudo privileges'` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Magento 1.9.0.0 Shoplift SQLi + Admin Panel RCE) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (sudo vi (GTFOBins)) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
