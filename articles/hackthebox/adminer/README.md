# ⚡ SecLabs Playbook: Adminer

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Adminer** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Adminer` |
| **Platform** | Hack The Box |
| **OS** | Linux |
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

* **Observed Evidence / Output:** 3

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** Which directory is listed as a disallowed entry in "/robots.txt"? (There is no need to include the leading "/" in your answer)

* **Observed Evidence / Output:** `/admin-dir`

![step_02.png](./images/step_02.png)

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the password for the user "ftpuser"?

* **Observed Evidence / Output:** `%n?4Wz}R$tTF7`

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What is the name of the directory that contains `admin_tasks.php`?

* **Observed Evidence / Output:** utility-scripts

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** What is the name of the file that is present on the live server inside "utility-script" but not found inside the backup?

* **Observed Evidence / Output:** adminer.php

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What is the password for the user "waldo" that you can use to authenticate over SSH?

* **Observed Evidence / Output:** &<h5b~yK3F#{PaPB&dA}{H>

![step_09.png](./images/step_09.png)

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

![step_13.png](./images/step_13.png)

> 
> 
> 
> ## **Código explicado**
> 
> ```bash
> bash
> CopiarEditar
> # 1. Actualizar la lista de paquetes
> sudo apt update
> 
> ```
> 
> **Explicación:** Refresca la base de datos local de paquetes para asegurarse de instalar la versión más reciente disponible.
> 
> ---
> 
> ```bash
> bash
> CopiarEditar
> # 2. Instalar MariaDB Server y Client
> sudo apt install -y mariadb-server mariadb-client
> 
> ```
> 
> **Explicación:**
> 
> - `mariadb-server`: Motor de base de datos MariaDB.
> - `mariadb-client`: Herramienta cliente para conectarte y administrar MariaDB desde consola.
> - `y`: Acepta automáticamente las confirmaciones de instalación.
> 
> ---
> 
> ```bash
> bash
> CopiarEditar
> # 3. Habilitar y arrancar MariaDB
> sudo systemctl enable --now mariadb
> 
> ```
> 
> **Explicación:**
> 
> - `enable`: Activa el servicio para que arranque al iniciar el sistema.
> - `-now`: Lo arranca inmediatamente después de habilitarlo.
> 
> ---
> 
> ```bash
> bash
> CopiarEditar
> # 4. Instalar utilidades de seguridad si no están
> sudo apt install mariadb-server-core
> 
> ```
> 
> **Explicación:**
> 
> En algunas versiones de Kali, el comando `mysql_secure_installation` no está incluido en `mariadb-server` y viene dentro de este paquete.
> 
> ---
> 
> ```bash
> bash
> CopiarEditar
> # 5. Ejecutar el script de endurecimiento
> sudo mysql_secure_installation
> 
> ```
> 

**Submit the flag located in the waldo user's home directory.**

* **Observed Evidence / Output:** 6c6c61b1d11f1f6c1ef3ec673985d7ec

![step_14.png](./images/step_14.png)

> **Assessment Query / Target Milestone:** What is the sudo option that allows for path hijack in this scenario?

* **Observed Evidence / Output:** setenv

![step_15.png](./images/step_15.png)

> **Assessment Query / Target Milestone:** What is the python library that you can hijack? (There is no need to include the file extension in your answer)

* **Observed Evidence / Output:** shutil

![step_16.png](./images/step_16.png)

![step_17.png](./images/step_17.png)

> **Assessment Query / Target Milestone:** What is the environment variable that specifies the directories Python will look into for modules?

* **Observed Evidence / Output:** PYTHONPATH

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** 31c68ff461e65273a863e85f60ba9868

![step_18.png](./images/step_18.png)

![step_19.png](./images/step_19.png)

![step_20.png](./images/step_20.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Public-Facing Network Service Exploitation** | Audit listening sockets via `ss -tulpn`, apply UFW / iptables rules, and patch daemon binaries. | `nmap -p- --open -T4 $TARGET_IP` |
| **Local Privilege Escalation** | Apply OS kernel security updates and implement centralized secret management. | `uname -r && apt-get -s upgrade | grep -i security` |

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
