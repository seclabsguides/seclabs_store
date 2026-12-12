# ⚡ SecLabs Playbook: Jewel

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Medium-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Jewel** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Jewel` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Medium |
| **CVE(s)** | CVE-2020-8165 |
| **Initial Entry** | Ruby on Rails Deserialization RCE (CVE-2020-8165) |
| **Escalation Path** | sudo gem + Google Authenticator 2FA bypass |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Ruby on Rails Deserialization RCE (CVE-2020-8165) |
| **04** | **Privilege Escalation** | sudo gem + Google Authenticator 2FA bypass |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

| Field | Detail |
| --- | --- |
| Name | Jewel |
| OS | Linux (Debian) |
| Difficulty | Medium |
| CVE | CVE-2020-8165 |
| Initial Access | Ruby on Rails Deserialization RCE (CVE-2020-8165) |
| Privilege Escalation | sudo gem + Google Authenticator 2FA bypass |

---

## Reconnaissance

An Nmap scan reveals 3 open TCP ports: SSH (22), HTTP (8080 -- Gitweb), and HTTP (8000 -- Blog application).

![step_01.png](./images/step_01.png)

## Enumeration

Port 8080 hosts **Gitweb**, a web interface for browsing Git repositories. Examining the repository reveals the blog application's source code, including its Gemfile.

![step_02.png](./images/step_02.png)

The blog application on port 8000 is written in **Ruby** using Ruby on Rails.

![step_03.png](./images/step_03.png)

## Exploitation

The Gemfile reveals the application uses a version of Rails vulnerable to **CVE-2020-8165**, an insecure deserialization vulnerability in ActiveSupport's `MemCacheStore`. By crafting a malicious serialized Ruby object and injecting it through the user profile update functionality, remote code execution is achieved.

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

The web application runs as the `bill` user.

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

![step_09.png](./images/step_09.png)

## Privilege Escalation

The bill user's password (`spongebob`) is recovered by extracting and cracking the bcrypt hash from the application's database backup.

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

Running `sudo -l` shows bill can run `/usr/bin/gem` as any user, but sudo requires Google Authenticator 2FA verification. The `.google_authenticator` file in bill's home directory contains the TOTP seed. Using this seed to generate a valid OTP allows authenticating with sudo.

![step_13.png](./images/step_13.png)

With sudo access confirmed, `/usr/bin/gem` can be abused via GTFOBins to execute arbitrary Ruby code as root:

```
sudo gem open -e "/bin/bash -c '/bin/bash'" rdoc
```

![step_14.png](./images/step_14.png)

#### Root / System Proof Flag Verification

![step_15.png](./images/step_15.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Ruby on Rails Deserialization RCE (CVE-2020-8165)** | Deploy vendor security patches, disable PHP execution in static folders, and implement reverse proxy rate limits. | `curl -I -s -o /dev/null -w "HTTP Status: %{http_code}" http://$TARGET_IP/uploads/shell.php` |
| **sudo gem + Google Authenticator 2FA bypass** | Remove unrestricted sudo rules, strip SUID bits (`chmod u-s`), and mandate password re-authentication. | `sudo -l -U target_user 2>&1 | grep -E '(NOPASSWD|ALL)' || echo 'SECURE: No unauthorized sudo privileges'` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Ruby on Rails Deserialization RCE (CVE-2020-8165)) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (sudo gem + Google Authenticator 2FA bypass) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
