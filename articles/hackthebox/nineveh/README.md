# ⚡ SecLabs Playbook: Nineveh

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Nineveh** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Nineveh` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Medium |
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

> **Assessment Query / Target Milestone:** How many TCP ports are listening on Nineveh?

* **Observed Evidence / Output:** 2

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the relative path on the HTTPS webserver to a directory with a simple page consisting of a single image?

* **Observed Evidence / Output:** /secure_notes

![step_02.png](./images/step_02.png)

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What user's public and private keys are embedded in the image at `/secure_notes`?

* **Observed Evidence / Output:** amrois

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What is the relative path on the HTTPS webserver to a phpLiteAdmin?

* **Observed Evidence / Output:** /db

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What is the password to access phpLiteAdmin?

* **Observed Evidence / Output:** password123

```jsx
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.10.10.43 https-post-form "/db/index.php:password=^PASS^&remember=yes&login=Log+In&proc_login=true:Incorrect password"

```

![step_06.png](./images/step_06.png)

> **Assessment Query / Target Milestone:** What is the relative path to the login page on the HTTP server?

* **Observed Evidence / Output:** /department

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What is the username for the login at `/department`?

* **Observed Evidence / Output:** admin

```jsx
hydra -L /usr/share/wordlists/SecLists/Usernames/top-usernames-shortlist.txt -P /usr/share/wordlists/rockyou.txt 10.10.10.43 http-post-form '/:username=^USER^&password=^PASS^:F=Invalid Password!'

```

![step_09.png](./images/step_09.png)

```jsx
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.10.10.43 http-post-form '/department/login.php:username=^USER^&password=^PASS^:S=manage.php'

```

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** What is the first item in the menu bar across the top after logging in to `/department`?

* **Observed Evidence / Output:** home

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** What GET parameter in the authenticated site is vulnerable to local file include (LFI)?

* **Observed Evidence / Output:** notes

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** What user is the webserver running as?

www-data

![step_13.png](./images/step_13.png)

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

![step_16.png](./images/step_16.png)

![step_17.png](./images/step_17.png)

> **Assessment Query / Target Milestone:** What port knocking software is running on Nineveh?

* **Observed Evidence / Output:** knockd

![step_18.png](./images/step_18.png)

> **Assessment Query / Target Milestone:** What is the second of three ports that must be knocked to open SSH?

* **Observed Evidence / Output:** 290

![step_19.png](./images/step_19.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the amrois user's home directory.

* **Observed Evidence / Output:** 9a6048f3eaa9afd969d1a938ec6c22eb

![step_20.png](./images/step_20.png)

![step_21.png](./images/step_21.png)

![step_22.png](./images/step_22.png)

> **Assessment Query / Target Milestone:** What is the name of the binary that's meant to check for rootkits that's being running periodically by root?

* **Observed Evidence / Output:** chkrootkit

![step_23.png](./images/step_23.png)

> **Assessment Query / Target Milestone:** What is the full path to the file that chkrootkit runs that doesn't exist on Nineveh?

* **Observed Evidence / Output:** /tmp/update

![step_24.png](./images/step_24.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the root user's home directory.

* **Observed Evidence / Output:** 2ed7c6e87a20962a80d8f06de0da1a8e

![step_25.png](./images/step_25.png)

![step_26.png](./images/step_26.png)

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
