# ⚡ SecLabs Playbook: DevOops

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **DevOops** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `DevOops` |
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

> **Assessment Query / Target Milestone:** How many open TCP ports are listening on DevOops?

* **Observed Evidence / Output:** 2

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the name of the Python script responsible for running the website?

* **Observed Evidence / Output:** [feed.py](http://feed.py/)

![step_02.png](./images/step_02.png)

> **Assessment Query / Target Milestone:** What is the relative path on the webserver that allows for submitting files?

* **Observed Evidence / Output:** /upload

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

> **Assessment Query / Target Milestone:** What format of data is accepted for upload?

* **Observed Evidence / Output:** xml

> **Assessment Query / Target Milestone:** Which Python function in the webserver is deserializing Python objects submitted by the user?

* **Observed Evidence / Output:** newpost

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

**Submit the flag located in the roosa user's home directory.**

* **Observed Evidence / Output:** a445b9a482e65ab5ed4462beb1dd0cd7

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What user is the website running as?

* **Observed Evidence / Output:** roosa

> **Assessment Query / Target Milestone:** What source management software is being used for the `blogfeed` project?

* **Observed Evidence / Output:** git

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What is the name of the file that someone accidentally committed an RSA private key?

* **Observed Evidence / Output:** authcredentials.key

```jsx
git log --all --name-only --pretty=format: | sort -u | grep -iE 'id_rsa|\.pem$|\.key$|authorized_keys’
```

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

```jsx
git show d387abf63e05c9628a59195cec9311751bdb283f:resources/integration/authcredentials.key > ~/id3

```

**Submit the flag located in the root user's home directory.**

* **Observed Evidence / Output:** f3e2bdb88dc92d38263b41b055c33656

![step_13.png](./images/step_13.png)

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
