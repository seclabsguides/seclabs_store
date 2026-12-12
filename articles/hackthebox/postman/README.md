# ⚡ SecLabs Playbook: Postman

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Postman** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Postman` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Easy |
| **CVE(s)** | CVE-2019-12840 |
| **Initial Entry** | Redis Unauthorized Access + SSH Key Write |
| **Escalation Path** | Webmin 1.910 Authenticated RCE |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Redis Unauthorized Access + SSH Key Write |
| **04** | **Privilege Escalation** | Webmin 1.910 Authenticated RCE |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

---

### Phase 1: Reconnaissance & Port Scanning

El escaneo de puertos revela varios servicios, entre ellos **Redis 4.0.9** en el puerto 6379 sin autenticacion.

![step_01.png](./images/step_01.png)

### Phase 2: Vulnerability Analysis & Attack Surface Mapping

El directorio de configuracion de Redis es `/var/lib/redis`. Al no requerir autenticacion, se puede interactuar directamente con el servicio.

![step_02.png](./images/step_02.png)

### Phase 3: Exploitation & Initial Foothold

Aprovechando el acceso no autenticado a Redis, se escribe una clave publica SSH en el directorio `.ssh` del usuario **redis**, obteniendo acceso al sistema como dicho usuario.

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

Enumerando el sistema, se encuentra un backup de clave privada SSH en `/opt/id_rsa.bak` legible por el usuario redis.

![step_06.png](./images/step_06.png)

Se extrae el hash de la clave con ssh2john y se crackea con john, obteniendo la passphrase: **computer2008**.

![step_07.png](./images/step_07.png)

## Movimiento Lateral

El usuario **Matt** reutiliza la misma contrasena (`computer2008`). Se accede con `su Matt` desde la shell de redis.

![step_08.png](./images/step_08.png)

#### User Proof Flag Verification

![step_09.png](./images/step_09.png)

### Phase 4: Local Privilege Escalation & Host Dominance

Se descubre **Webmin 1.910** corriendo en el puerto 10000 sobre HTTPS, vulnerable to CVE-2019-12840 (Remote Code Execution autenticado).

![step_10.png](./images/step_10.png)

Webmin corre como **root**. Usando las credenciales de Matt en Webmin, se explota la vulnerabilidad CVE-2019-12840 to execute comandos como root y obtener una reverse shell con privilegios maximos.

![step_11.png](./images/step_11.png)

#### Root / System Proof Flag Verification

![step_12.png](./images/step_12.png)

![step_13.png](./images/step_13.png)

[https://github.com/KentVolt/Webmin-1.910-Exploit/blob/master/Webmin 1.910 - Remote Code Execution using BurpSuite](https://github.com/KentVolt/Webmin-1.910-Exploit/blob/master/Webmin%201.910%20-%20Remote%20Code%20Execution%20using%20BurpSuite)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Redis Unauthorized Access + SSH Key Write** | Audit listening sockets via `ss -tulpn`, apply UFW / iptables rules, and patch daemon binaries. | `nmap -p- --open -T4 $TARGET_IP` |
| **Webmin 1.910 Authenticated RCE** | Apply OS kernel security updates and implement centralized secret management. | `uname -r && apt-get -s upgrade | grep -i security` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Redis Unauthorized Access + SSH Key Write) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (Webmin 1.910 Authenticated RCE) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
