# ⚡ SecLabs Playbook: Seal

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Seal** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Seal` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Medium |
| **CVE(s)** | N/A |
| **Initial Entry** | Upload/deserialize en web → RCE |
| **Escalation Path** | sudo misconfig / SUID |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Upload/deserialize en web → RCE |
| **04** | **Privilege Escalation** | sudo misconfig / SUID |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

> **Assessment Query / Target Milestone:** How many open TCP ports are listening on Seal?

* **Observed Evidence / Output:** 3

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the name of the webserver that's running on TCP 443?

* **Observed Evidence / Output:** tomcat

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What application is listening on TCP 8080?

* **Observed Evidence / Output:** GitBucket

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What is the name of the repo containing configuration files for the web application listening on TCP 443?

* **Observed Evidence / Output:** seal_market

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the password for the tomcat user with access to the manager-gui?

* **Observed Evidence / Output:** `42MrHBf*z8{Z%`

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

**The `README.md` mentioned mutual authentication. What is the name of the variable checked in the nginx config to implement this?**

* **Observed Evidence / Output:** `$ssl_client_verify`

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What is the title at the top right of `/admin/dashboard`?

* **Observed Evidence / Output:** [Seal Market Admin Dashboard](https://10.10.10.250/admin;foo=bar/dashboard/index.html)

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What type of file can be uploaded to the "Deploy" section of the Tomcat manager to get execution?

* **Observed Evidence / Output:** WAR

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** What is the full path to the Ansible playbook that's being run every two minutes on Seal?

* **Observed Evidence / Output:** /opt/backups/playbook/run.yml

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** What dangerous option is set to yes in the synchronize task?

* **Observed Evidence / Output:** copy_links

![step_13.png](./images/step_13.png)

**Submit the flag located in the luis user's home directory.**

* **Observed Evidence / Output:** 91674fb0830a8e3612638d0135395b05

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

![step_16.png](./images/step_16.png)

> **Assessment Query / Target Milestone:** What is the full path of the binary that luis can run as root without a password?

* **Observed Evidence / Output:** /usr/bin/ansible-playbook

![step_17.png](./images/step_17.png)

**Submit the flag located in the root user's home directory.**

* **Observed Evidence / Output:** 90001f34963726c189f14c84958fcab7

![step_18.png](./images/step_18.png)

![step_19.png](./images/step_19.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Upload/deserialize en web → RCE** | Deploy vendor security patches, disable PHP execution in static folders, and implement reverse proxy rate limits. | `curl -I -s -o /dev/null -w "HTTP Status: %{http_code}" http://$TARGET_IP/uploads/shell.php` |
| **sudo misconfig / SUID** | Remove unrestricted sudo rules, strip SUID bits (`chmod u-s`), and mandate password re-authentication. | `sudo -l -U target_user 2>&1 | grep -E '(NOPASSWD|ALL)' || echo 'SECURE: No unauthorized sudo privileges'` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Upload/deserialize en web → RCE) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (sudo misconfig / SUID) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
