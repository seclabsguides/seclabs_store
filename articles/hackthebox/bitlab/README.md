# ⚡ SecLabs Playbook: BitLab

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **BitLab** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `BitLab` |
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

> **Assessment Query / Target Milestone:** How many open TCP ports are listening on Bitlab?

* **Observed Evidence / Output:** 2

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What online git application is running on TCP port 80?

* **Observed Evidence / Output:** gitlab

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the relative path to the `bookmarks.html` file on the web server?

* **Observed Evidence / Output:** /help/bookmarks.html

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** What is the clave user's password for Gitlab?

* **Observed Evidence / Output:** 11des0081x

![step_04.png](./images/step_04.png)

**The Profiles project seems to be the code for a page available on the website. What is the relative path to that page? Include the trailing `/`.**

* **Observed Evidence / Output:** /profile/

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

> **Assessment Query / Target Milestone:** What user is the webserver running as?

* **Observed Evidence / Output:** www-data

![step_08.png](./images/step_08.png)

![step_09.png](./images/step_09.png)

![step_10.png](./images/step_10.png)

> **Assessment Query / Target Milestone:** What is the password for the profiles user for the PostgreSQL connection created in PHP code in Gitlab?

* **Observed Evidence / Output:** profiles

![step_11.png](./images/step_11.png)

> **Assessment Query / Target Milestone:** What is the clave user's password on Bitlab?

* **Observed Evidence / Output:** c3NoLXN0cjBuZy1wQHNz==

```jsx
php -r '$dsn="pgsql:host=127.0.0.1;port=5432;dbname=profiles";$u="profiles";$p="profiles";
$db=new PDO($dsn,$u,$p);foreach($db->query("SELECT * FROM profiles") as $r){print_r($r);}'
```

![step_12.png](./images/step_12.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the clave user's home directory.

* **Observed Evidence / Output:** e2ca72a9330ed4648013b1f151b54b8f

![step_13.png](./images/step_13.png)

> **Assessment Query / Target Milestone:** What is the name of the Windows executable in clave's home directory?

* **Observed Evidence / Output:** RemoteConnection.exe

![step_14.png](./images/step_14.png)

> **Assessment Query / Target Milestone:** What is the root password on Bitlab?

* **Observed Evidence / Output:** Qf7]8YSV.wDNF*[7d?j&eD4^

![step_15.png](./images/step_15.png)

![step_16.png](./images/step_16.png)

![step_17.png](./images/step_17.png)

![step_18.png](./images/step_18.png)

**Submit the flag located in the root user's home directory.**

* **Observed Evidence / Output:** 013356945de3160795aba7a8a30d676f

![step_19.png](./images/step_19.png)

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
