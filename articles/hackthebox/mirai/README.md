# ⚡ SecLabs Playbook: Mirai

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Mirai** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Mirai` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Easy |
| **CVE(s)** | N/A |
| **Initial Entry** | Default Raspberry Pi Credentials (pi:raspberry) via SSH |
| **Escalation Path** | sudo ALL (NOPASSWD) + USB forensics for root flag |
| **Maintainer** | SecLabs Offensive Engineering |

---

## 0x02 · Kill-Chain Breakdown

| Stage | Phase | Focus |
| :---: | :--- | :--- |
| **01** | **Discovery** | Port scanning, daemon fingerprinting, and virtual-host/service mapping |
| **02** | **Enumeration** | Endpoint inspection, banner analysis, and credential/CVE discovery |
| **03** | **Foothold** | Default Raspberry Pi Credentials (pi:raspberry) via SSH |
| **04** | **Privilege Escalation** | sudo ALL (NOPASSWD) + USB forensics for root flag |
| **05** | **Post-Exploitation** | Proof capture, lateral movement checks, and defensive validation |

---

## 0x03 · Execution Log & Evidence

| Field | Detail |
| --- | --- |
| Name | Mirai |
| OS | Linux (Debian/Raspberry Pi) |
| Difficulty | Easy |
| CVE | N/A |
| Initial Access | Default Raspberry Pi Credentials (pi:raspberry) via SSH |
| Privilege Escalation | sudo ALL (pi user has full sudo with no password) |

---

## Reconnaissance

An Nmap scan reveals several open ports including SSH (22), DNS (53 -- dnsmasq), and HTTP (80). The HTTP response header includes an unusual `X-Pi-hole` header, immediately identifying the target as a Raspberry Pi running Pi-hole, a DNS sinkhole used for ad blocking.

The Pi-hole admin dashboard is accessible at `/admin`.

![step_01.png](./images/step_01.png)

## Enumeration

The `X-Pi-hole` header in the HTTP response confirms this is a Raspberry Pi device. Pi-hole is a widely used DNS-level ad blocker typically deployed on Raspberry Pi hardware.

![step_02.png](./images/step_02.png)

The Pi-hole web dashboard is found at `/admin`, providing full visibility into DNS queries and configuration.

![step_03.png](./images/step_03.png)

## Exploitation

Raspberry Pi devices ship with well-known default credentials: `pi:raspberry`. Since this device was never hardened, SSH access is obtained directly using these default credentials. This is a common real-world misconfiguration, especially in IoT environments.

The Mirai botnet (after which this machine is named) famously exploited exactly this type of default credential vulnerability to compromise hundreds of thousands of IoT devices.

![step_04.png](./images/step_04.png)

### Phase 5: Proof of Compromise & Flag Capture

#### User Proof Flag Verification

![step_05.png](./images/step_05.png)

## Privilege Escalation

Running `sudo -l` shows that the `pi` user can execute any command as root without a password (`(ALL : ALL) ALL` with NOPASSWD). This is the default sudo configuration on Raspberry Pi OS. Running `sudo su` grants an immediate root shell.

![step_06.png](./images/step_06.png)

#### Root / System Proof Flag Verification

The `root.txt` file in `/root/` contains a message stating the real flag was moved to a USB stick. The USB device is mounted at `/media/usbstick`, but the flag file has been deleted from the filesystem.

![step_07.png](./images/step_07.png)

The raw USB device is `/dev/sdb`. Since deleted files are not immediately overwritten on disk, the flag can be recovered by reading the raw device data.

![step_08.png](./images/step_08.png)

Using `strings /dev/sdb` or `cat /dev/sdb` reveals the deleted root flag still present in the raw disk data. This demonstrates a fundamental forensics concept: deleting a file only removes the filesystem reference, not the actual data on disk.

![step_09.png](./images/step_09.png)

#### Root / System Proof Flag Verification

![step_10.png](./images/step_10.png)

---

## 0x04 · Hardening & Verification Matrix

| Vector | Remediation Control | Verification Command |
| :--- | :--- | :--- |
| **Default Raspberry Pi Credentials (pi:raspberry) via SSH** | Audit listening sockets via `ss -tulpn`, apply UFW / iptables rules, and patch daemon binaries. | `nmap -p- --open -T4 $TARGET_IP` |
| **sudo ALL (NOPASSWD) + USB forensics for root flag** | Remove unrestricted sudo rules, strip SUID bits (`chmod u-s`), and mandate password re-authentication. | `sudo -l -U target_user 2>&1 | grep -E '(NOPASSWD|ALL)' || echo 'SECURE: No unauthorized sudo privileges'` |

---

## 0x05 · MITRE ATT&CK Reference

| Tactic | Technique ID | Technique Name | Technical Application in Engagement |
| :--- | :--- | :--- | :--- |
| **Reconnaissance** | `T1595.002` | Active Scanning: Vulnerability Scanning | Automated and manual port scanning, banner grabbing, and service discovery |
| **Initial Access** | `T1190` | Exploit Public-Facing Application | Exploitation of exposed network/web service (Default Raspberry Pi Credentials (pi:raspberry) via SSH) |
| **Execution** | `T1059` | Command and Scripting Interpreter | Interactive reverse shell execution and remote command dispatch |
| **Privilege Escalation** | `T1068 / T1548` | Abuse Elevation Control Mechanism / Exploitation | Local elevation to administrative/root privileges (sudo ALL (NOPASSWD) + USB forensics for root flag) |

---

### 🔐 Master Certification Runbooks (SecLabs Guides)

- 🌐 **Interactive Guides Portal:** [https://seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)
- 🛒 **Instant License Store:** [https://seclabs-guides.myshoppex.io](https://seclabs-guides.myshoppex.io)
- 💬 **Telegram Support:** [@seclabs_support](https://t.me/seclabs_support)
