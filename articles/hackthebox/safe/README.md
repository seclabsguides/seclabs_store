# ⚡ SecLabs Playbook: Safe

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Safe** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Safe` |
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

> **Assessment Query / Target Milestone:** How many TCP ports are listening on Safe?

* **Observed Evidence / Output:** 3

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the path on the webserver that returns an ELF binary?

* **Observed Evidence / Output:** /myapp

![step_02.png](./images/step_02.png)

```jsx
wget 10.10.10.147/myapp
```

![step_03.png](./images/step_03.png)

**Is Data Execution Prevention (DEP) enabled on this binary?**

* **Observed Evidence / Output:** yes

![step_04.png](./images/step_04.png)

pwn cyclic 400 | ./myapp

gdb -q myapp

(gdb) set disassemble-next-line on
(gdb) set follow-fork-mode child
(gdb) run "$(python3 -c 'print("A"*200)')"

run < <(msf-pattern_create -l 400)

x/2gx $rsp

x/16bx $rsp

x/8cb $rsp

msf-pattern_offset -l 400 -q 0x6541316541306541

msf-pattern_offset -l 400 -q 0x4134654133654132

**'We're going to have to reverse engineer this binary. Binary analysis is one of the most intimidating topics in information security and hacking. For help getting started, check out the [Intro to Assembly Language](https://academy.hackthebox.com/module/details/85) and [Stack-Based Buffer Overflows on Linux x86](https://academy.hackthebox.com/module/details/31) modules in Academy. What is the offset in number (decimal) of bytes from the start of the input buffer to what ends up overwriting the return address?**

* **Observed Evidence / Output:** 120 

![step_05.png](./images/step_05.png)

**'We're going to have to reverse engineer this binary. Binary analysis is one of the most intimidating topics in information security and hacking. For help getting started, check out the [Intro to Assembly Language](https://academy.hackthebox.com/module/details/85) and [Stack-Based Buffer Overflows on Linux x86](https://academy.hackthebox.com/module/details/31) modules in Academy. What is the offset in number (decimal) of bytes from the start of the input buffer to what ends up overwriting the return address?**

* **Observed Evidence / Output:** r13

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

Because DEP / NX is enabled, we'll have to use bits of existing code to control the flow of execution. For example, we can find code in the binary that moves a value into r13 and then returns. This little bit of code is called a gadget. What is the three letter acronym for this technique of combining gadgets to get a desired execution?

* **Observed Evidence / Output:** ROP

> **Assessment Query / Target Milestone:** What user is the myapp service running as?

* **Observed Evidence / Output:** user

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the user user's home directory.

* **Observed Evidence / Output:** 37a89ad524ecee26a354e45ac34a6321

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What is the name of the file in user's home directory that is a password safe?

* **Observed Evidence / Output:** MyPasswords.kdbx

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

**KeePass can be configure to use a file along with a password for unlocking access. What is the name of the image file used as part of the key for this database?**

* **Observed Evidence / Output:** IMG_0547.JPG

![step_13.png](./images/step_13.png)

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

> **Assessment Query / Target Milestone:** What is the root password on Safe?

* **Observed Evidence / Output:** u3v2249dl9ptv465cogl3cnpo3fyhk

![step_16.png](./images/step_16.png)

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** 9561f27122903c6438cb67f8eabc7c52

![step_17.png](./images/step_17.png)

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
