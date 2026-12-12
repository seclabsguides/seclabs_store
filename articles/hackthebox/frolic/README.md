# ⚡ SecLabs Playbook: Frolic

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Easy-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Frolic** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Frolic` |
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

> **Assessment Query / Target Milestone:** How many TCP ports are open on Frolic?

* **Observed Evidence / Output:** 5

![step_01.png](./images/step_01.png)

> **Assessment Query / Target Milestone:** What is the relative path on the webserver running on TCP port 9999 that returns the path of an instance of PlaySMS?

* **Observed Evidence / Output:** /dev/backup

![step_04.png](./images/step_04.png)

![step_03.png](./images/step_03.png)

> **Assessment Query / Target Milestone:** Which relative path on the website running on port 9999 returns to a login form?

* **Observed Evidence / Output:** /admin

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

> **Assessment Query / Target Milestone:** What password is required to authenticate as the `admin` user on the login panel located at `/admin`?

* **Observed Evidence / Output:** `superduperlooperpassword_lol`

![step_06.png](./images/step_06.png)

![step_07.png](./images/step_07.png)

**In which programming language is the text displayed on the page that appears after authentication on the `/admin` page? Don't forget the trailing punctuation.**

* **Observed Evidence / Output:** Ook!

![step_08.png](./images/step_08.png)

> **Assessment Query / Target Milestone:** What relative path is output by the Ook! program?

* **Observed Evidence / Output:** /asdiSIAJJ0QWE9JAS

![step_09.png](./images/step_09.png)

> **Assessment Query / Target Milestone:** What kind of file can be recovered from the data at `/asdiSIAJJ0QWE9JAS`?

* **Observed Evidence / Output:** zip

![step_10.png](./images/step_10.png)

```jsx
echo 'UEsDBBQACQAIAMOJN00j/lsUsAAAAGkCAAAJABwAaW5kZXgucGhwVVQJAAOFfKdbhXynW3V4CwAB
BAAAAAAEAAAAAF5E5hBKn3OyaIopmhuVUPBuC6m/U3PkAkp3GhHcjuWgNOL22Y9r7nrQEopVyJbs
K1i6f+BQyOES4baHpOrQu+J4XxPATolb/Y2EU6rqOPKD8uIPkUoyU8cqgwNE0I19kzhkVA5RAmve
EMrX4+T7al+fi/kY6ZTAJ3h/Y5DCFt2PdL6yNzVRrAuaigMOlRBrAyw0tdliKb40RrXpBgn/uoTj
lurp78cmcTJviFfUnOM5UEsHCCP+WxSwAAAAaQIAAFBLAQIeAxQACQAIAMOJN00j/lsUsAAAAGkC
AAAJABgAAAAAAAEAAACkgQAAAABpbmRleC5waHBVVAUAA4V8p1t1eAsAAQQAAAAABAAAAABQSwUG
AAAAAAEAAQBPAAAAAwEAAAAA' > encoded.txt

base64 -d encoded.txt > archivo.zip

unzip archivo.zip

Archive:  archivo.zip
[archivo.zip] index.php password: 

zip2john archivo.zip > hash

john hash --wordlist=/usr/share/wordlists/rockyou.txt

unzip archivo.zip
```

> **Assessment Query / Target Milestone:** What is the password retrieved from the file that is obtained from the above subdirectory?

* **Observed Evidence / Output:** idkwhatispass

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

![step_13.png](./images/step_13.png)

![step_14.png](./images/step_14.png)

> **Assessment Query / Target Milestone:** What is the 2017 CVE ID for a remote code execution vulnerability in PlaySMS?

* **Observed Evidence / Output:** CVE-2017-9101

![step_15.png](./images/step_15.png)

> **Assessment Query / Target Milestone:** Submit the flag located in the ayush user's home directory.

* **Observed Evidence / Output:** bd7bf744e1ec61ef57a18ab3f5517d28

![step_16.png](./images/step_16.png)

![step_17.png](./images/step_17.png)

ayush

![step_18.png](./images/step_18.png)

> **Assessment Query / Target Milestone:** What is the full path to the SetUID binary that is owned by root?

* **Observed Evidence / Output:** /home/ayush/.binary/rop

![step_19.png](./images/step_19.png)

**The `rop` executable is vulnerable to a buffer overflow. How many bytes of junk should be put in the user input before the return address to get control over the EIP (the instruction pointer)?**

* **Observed Evidence / Output:** 52

```jsx
PATTERN=$(/usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l 600)
gdb -q --args /tmp/rop "$PATTERN"
(gdb) run
(gdb) i r rip

```

![step_20.png](./images/step_20.png)

**Submit the flag located in root's home directory.**

* **Observed Evidence / Output:** 278adea30dbd2368c0e366c57df18214

![step_21.png](./images/step_21.png)

![step_22.png](./images/step_22.png)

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
