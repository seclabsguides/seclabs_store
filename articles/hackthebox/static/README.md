# ⚡ SecLabs Playbook: Static

![SecLabs](https://img.shields.io/badge/SecLabs-Offensive%20Playbook-0ea5e9?style=flat-square) ![Platform](https://img.shields.io/badge/Lab-Hack%20The%20Box-22c55e?style=flat-square) ![OS](https://img.shields.io/badge/OS-Linux-f97316?style=flat-square) ![Difficulty](https://img.shields.io/badge/Tier-Hard-8b5cf6?style=flat-square)

> **SecLabs Guides Field Runbook** — Step-by-step offensive playbook for **Static** (Hack The Box). Full interactive certification tracks and enterprise runbooks are available on **[seclabs-guides.pages.dev](https://seclabs-guides.pages.dev)**.

---

## 0x01 · Lab Blueprint

| Field | Value |
| :--- | :--- |
| **Machine** | `Static` |
| **Platform** | Hack The Box |
| **OS** | Linux |
| **Tier** | Hard |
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

![step_01.png](./images/step_01.png)

![step_02.png](./images/step_02.png)

![step_03.png](./images/step_03.png)

![step_04.png](./images/step_04.png)

![step_05.png](./images/step_05.png)

![step_06.png](./images/step_06.png)

```jsx
sudo apt -y install p7zip-full                                                         ─╯
7z x -so db.sql.gz > db.sql || true
file db.sql; wc -c db.sql
head -50 db.sql
```

![step_07.png](./images/step_07.png)

![step_08.png](./images/step_08.png)

![step_09.png](./images/step_09.png)

```jsx
#!/usr/bin/env python3
"""
SecLabs Guides · TOTP helper with NTP sync
Requisitos: pip install pyotp ntplib qrcode[pil] (qrcode es opcional)
"""

import argparse
import hashlib
import sys
import time
from datetime import datetime, timezone

import pyotp

try:
    import ntplib
except Exception:  # pragma: no cover
    ntplib = None

def parse_args():
    p = argparse.ArgumentParser(
        description="Generate TOTP codes with NTP sync and extras."
    )
    p.add_argument(
        "-s", "--secret",
        default="orxxi4c7orxwwzlo",
        help="Base32 TOTP secret (default: example from dump)"
    )
    p.add_argument(
        "-n", "--ntp",
        action="append",
        default=["10.10.10.246", "pool.ntp.org", "time.google.com"],
        help="NTP server (can be used multiple times). Default: 10.10.10.246, pool.ntp.org, time.google.com"
    )
    p.add_argument(
        "-w", "--window",
        type=int, default=1,
        help="How many steps before/after to show (default: 1 => prev, current, next)"
    )
    p.add_argument(
        "-p", "--period",
        type=int, default=30,
        help="TOTP time step / period in seconds (default: 30)"
    )
    p.add_argument(
        "-d", "--digits",
        type=int, default=6,
        choices=(6, 7, 8),
        help="Digits in code (default: 6)"
    )
    p.add_argument(
        "-a", "--algo",
        default="SHA1",
        choices=("SHA1", "SHA256", "SHA512"),
        help="HMAC digest algorithm (default: SHA1)"
    )
    p.add_argument(
        "--issuer", default="Zetta",
        help="Issuer for otpauth URI (default: Zetta)"
    )
    p.add_argument(
        "--account", default="admin@zetta",
        help="Account label for otpauth URI (default: admin@zetta)"
    )
    p.add_argument(
        "--uri", action="store_true",
        help="Print otpauth:// URI"
    )
    p.add_argument(
        "--qr", action="store_true",
        help="Render ASCII QR (requires qrcode)"
    )
    p.add_argument(
        "--unix", action="store_true",
        help="Only print the current TOTP (for piping/automation)"
    )
    return p.parse_args()

def get_network_time(servers, timeout=2.0, retries=1):
    """
    Try a list of NTP servers; return (epoch_seconds, source_label).
    Fallback to local time if ntplib not available or all fail.
    """
    if ntplib is None:
        return time.time(), "local-clock"

    c = ntplib.NTPClient()
    last_err = None
    for srv in servers:
        for _ in range(retries + 1):
            try:
                resp = c.request(srv, version=4, timeout=timeout)
                return resp.tx_time, f"ntp:{srv}"
            except Exception as e:  # keep trying others
                last_err = e
                continue
    # fallback
    return time.time(), f"local-clock (ntp failed: {last_err})"

def digest_from_name(name: str):
    name = name.upper()
    if name == "SHA1":
        return hashlib.sha1
    if name == "SHA256":
        return hashlib.sha256
    if name == "SHA512":
        return hashlib.sha512
    raise ValueError(f"Unsupported algo: {name}")

def normalize_b32(secret: str) -> str:
    # Remove spaces, make uppercase; pyotp tolerates padding
    return "".join(secret.split()).upper()

def fmt_iso(ts: float) -> str:
    return datetime.fromtimestamp(ts, tz=timezone.utc).isoformat(timespec="seconds")

def main():
    args = parse_args()

    secret = normalize_b32(args.secret)
    algo = digest_from_name(args.algo)

    # Time sync
    now, source = get_network_time(args.ntp)

    totp = pyotp.TOTP(secret, digits=args.digits, interval=args.period, digest=algo)

    # If only raw code requested
    if args.unix:
        print(totp.at(now))
        return 0

    # Pretty header
    print("── TOTP (SecLabs) ─────────────────────────────────────────")
    print(f"Time source    : {source}")
    print(f"Now (UTC)      : {fmt_iso(now)}")
    rem = args.period - (int(now) % args.period)
    print(f"Period/digits  : {args.period}s / {args.digits} (algo {args.algo})")
    print(f"Valid for      : {rem}s")
    print()

    # Window: previous..current..next
    t0 = int(now // args.period) * args.period
    start_step = -args.window
    end_step = args.window

    print("Step  | Timestamp (UTC)        | Code")
    print("------+-------------------------+----------")
    for offset in range(start_step, end_step + 1):
        ts = t0 + offset * args.period
        code = totp.at(ts)
        mark = "← now" if ts == t0 else ""
        print(f"{offset:+3d}  | {fmt_iso(ts):<23} | {code:<8} {mark}")

    # URI / QR
    if args.uri or args.qr:
        uri = pyotp.totp.TOTP(secret, digits=args.digits, interval=args.period, digest=algo)\
            .provisioning_uri(name=args.account, issuer_name=args.issuer)
        print("\notpauth URI:")
        print(uri)

        if args.qr:
            try:
                import qrcode
                qr = qrcode.QRCode(border=1)
                qr.add_data(uri)
                qr.make(fit=True)
                qr.print_ascii(invert=True)
            except Exception as e:
                print(f"(QR not available: {e})")

    return 0

if __name__ == "__main__":
    try:
        sys.exit(main())
    except KeyboardInterrupt:
        sys.exit(130)

```

![step_10.png](./images/step_10.png)

![step_11.png](./images/step_11.png)

![step_12.png](./images/step_12.png)

![step_13.png](./images/step_13.png)

![step_14.png](./images/step_14.png)

![step_15.png](./images/step_15.png)

![step_16.png](./images/step_16.png)

![step_17.png](./images/step_17.png)

![step_18.png](./images/step_18.png)

7a66bf21c87b3ece73153af305397aa7

![step_19.png](./images/step_19.png)

![step_20.png](./images/step_20.png)

![step_21.png](./images/step_21.png)

![step_22.png](./images/step_22.png)

![step_23.png](./images/step_23.png)

![step_24.png](./images/step_24.png)

![step_25.png](./images/step_25.png)

![step_26.png](./images/step_26.png)

![step_27.png](./images/step_27.png)

![step_28.png](./images/step_28.png)

![step_29.png](./images/step_29.png)

![step_30.png](./images/step_30.png)

![step_31.png](./images/step_31.png)

![step_32.png](./images/step_32.png)

![step_33.png](./images/step_33.png)

![step_34.png](./images/step_34.png)

![step_35.png](./images/step_35.png)

![step_36.png](./images/step_36.png)

![step_37.png](./images/step_37.png)

![step_38.png](./images/step_38.png)

![step_39.png](./images/step_39.png)

![step_40.png](./images/step_40.png)

4f2a465f241fe603624c29869d7e3c3d

![step_41.png](./images/step_41.png)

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
