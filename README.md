<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./plate-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./plate-light.svg" />
  <img src="./plate-dark.svg" width="100%" alt="thm-haunting-writeup: TryHackMe Haunting methodology writeup, reconnaissance to privilege escalation, no flags or spoilers" />
</picture>

# thm-haunting-writeup

TryHackMe "Haunting": methodology writeup.

This is the method I used on the room, from reconnaissance to privilege escalation. Flags, credentials
and room-specific exploit details are left out. The web testing phases are aligned to the OWASP Web
Security Testing Guide (WSTG) v4.2.

The commands are generic examples for each phase, with a note on what the output tells you. They are
not a record of my session.

---

## Scope and rules of engagement

- **Target:** a single licensed TryHackMe training lab ("Haunting"), accessed over the platform VPN.
- **Authorization:** testing is confined to the room's assigned target for the duration of the session.
  No system outside that scope was touched.
- **No spoilers.** TryHackMe asks that active rooms not be given away, so paths and working payloads
  are omitted too.
- **Objective:** exercise the full lifecycle, reconnaissance through privilege escalation, and produce
  a report and remediation guidance in the structure a professional assessment report uses.

---

## Methodology

### 1. Reconnaissance

Establish the attack surface before touching the application.

```bash
# Full TCP port sweep first, then a targeted service/version scan on what is open.
nmap -p- --min-rate 1000 -T4 -oA nmap/all-ports $TARGET
nmap -sC -sV -p <open-ports> -oA nmap/services $TARGET
```

`-p-` avoids missing services on non-standard ports; the two-stage approach keeps the slow
version/script scan (`-sC -sV`) focused on ports that are actually open. `-oA` saves all output
formats for the report. The service/version output tells you which application stack and versions you
are dealing with, which drives every later decision.

### 2. Enumeration

Enumerate each exposed service, giving web the most attention.

```bash
nmap -p <web-ports> --script http-title,http-headers $TARGET   # server and framework hints
ffuf -u http://$TARGET/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.txt,.html
```

The page title and response headers hint at the technology, so you can look for stack-specific issues.
Content discovery with `ffuf` surfaces hidden directories, backup files, and admin endpoints; adding
`-recursion` follows nested application trees. Note interesting status codes: `200` and `403` both
indicate something is there.

### 3. Vulnerability identification

Map findings to likely vulnerability classes and confirm manually.

- Proxy the application through **Burp Suite** and walk every input: forms, headers, cookies, and
  query parameters.
- Use **Repeater** to replay and mutate single requests, observing how the response changes. This is
  how you confirm injection, authentication, and access-control behaviour without noise.
- Use **Intruder** for controlled, low-volume fuzzing of a parameter to spot anomalies in response
  length or status. Keep request rates low to respect the lab.
- Cross-reference the fingerprinted versions from enumeration against known issues, and check the OWASP
  WSTG v4.2 checklist for the relevant input types.

### 4. Exploitation

Confirm impact by exploiting the identified web weakness in a controlled way, working the request
through Burp Repeater until behaviour is reproducible. Every finding is validated manually before it is
recorded. Scanner output alone is never enough to claim an exploit. Room-specific payloads are
intentionally not published here.

### 5. Post-exploitation (local enumeration)

Once a foothold on the host is obtained, orient before escalating.

```bash
id; whoami; hostname          # current context
sudo -l                       # commands runnable as another user / root
find / -perm -4000 -type f 2>/dev/null   # SUID binaries
getcap -r / 2>/dev/null       # files with Linux capabilities
```

`sudo -l` reveals mis-scoped sudo rights, one of the most common Linux privesc paths. The `find` SUID
sweep lists binaries running with owner privileges. `getcap` finds capability-based privilege that
`find` alone misses (for example `cap_setuid` on an interpreter).

### 6. Privilege escalation

Turn local access into root using the enumeration output.

Take each candidate from `sudo -l`, the SUID list, and `getcap`, and check whether that binary has a
documented abuse technique for privilege escalation. Then review writable paths, credentials left in
files, and kernel and service versions. Escalation is only pursued along a path that manual enumeration
already identified.

### 7. Reporting

Write findings up as they are confirmed, scoring each with CVSS v3.1 and pairing it with concrete
remediation. The report skeleton is in the section below.

---

## Attack path (abstract)

```mermaid
flowchart LR
    A["External recon"] --> B["Service and content enumeration"]
    B --> C["Web foothold"]
    C --> D["Local enumeration"]
    D --> E["Privilege escalation"]
    E --> F["Root"]
```

---

## Remediation guidance

Vulnerability classes and their standard fixes. References are to the published framework, not to
anything specific to this room.

| Vulnerability class | Impact | Remediation | Reference |
|---|---|---|---|
| SQL injection | Data disclosure, authentication bypass, potential RCE | Parameterised queries / prepared statements; least-privilege DB accounts; input validation | OWASP WSTG v4.2 INPV-05 |
| Cross-site scripting (XSS) | Session theft, client-side code execution | Context-aware output encoding; Content-Security-Policy; framework auto-escaping | OWASP WSTG v4.2 INPV-01, INPV-02 |
| Weak or default credentials | Unauthorized access | Enforce unique, strong passwords (5.2); remove or disable default and vendor accounts (4.7); require MFA on external, remote, and administrative access (6.3–6.5); rate-limit and lock out repeated authentication failures | CIS Controls v8 Safeguards 4.7, 5.2, 6.3–6.5; OWASP WSTG v4.2 ATHN-02, ATHN-03, ATHN-07 |
| Over-permissive SUID binary | Local privilege escalation to root | Remove the SUID bit where not required; restrict to a minimal wrapper; audit with `find -perm -4000` | CIS Linux Benchmark, audit SUID/SGID executables |
| Unpatched service | Exploitation of known CVEs | Patch management process; version inventory; retire end-of-life software | CIS Controls v8 Control 7, Continuous Vulnerability Management |

---

## Reporting template

The skeleton a professional assessment report follows:

1. **Executive summary** — one paragraph, non-technical, business impact and overall posture.
2. **Scope and rules of engagement** — targets, timeframe, authorization, constraints.
3. **Methodology** — the lifecycle phases followed and the OWASP WSTG areas covered (as above).
4. **Findings** — one entry per issue, each containing:
   - Title and affected asset
   - Severity, scored with **CVSS v3.1** and reported in qualitative bands:
     **None (0.0) · Low (0.1–3.9) · Medium (4.0–6.9) · High (7.0–8.9) · Critical (9.0–10.0)**
   - Description, evidence, and reproduction steps
   - Impact and recommended remediation
5. **Remediation summary** — prioritized, owner-assigned action list.
6. **Appendix** — tool output, scan logs, and references.

---

## Skills exercised

- Penetration-testing lifecycle from reconnaissance to privilege escalation.
- Web application security testing aligned to the OWASP WSTG v4.2.
- Network and service enumeration, and web content discovery.
- Manual web exploitation and request analysis with Burp Suite (Repeater, Intruder).
- Linux privilege escalation: `sudo -l`, SUID hunting, Linux capabilities.
- Vulnerability-to-remediation mapping and CVSS v3.1 severity scoring.
- Structured technical reporting.

---

## Legal and ethics

Testing was performed against a licensed TryHackMe training lab, over the platform VPN, and confined
to the assigned target. The techniques described are for defensive learning and authorized assessment
only. Do not use them against systems you do not own or do not have explicit written permission to
test. Unauthorized access is illegal.

Part of [github.com/erfzrezr](https://github.com/erfzrezr)
