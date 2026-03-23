# Incident Response — W32/Virut File Infector on Corporate File Server
### Análisis de causa raíz y remediación de infección persistente en red corporativa

**Author:** Alvaro Martinez | IT Infrastructure Specialist  
**Certifications:** Google Cybersecurity · Cisco CyberOps  
**Experience:** ~10 years in IT | 4 years in Infrastructure Administration  
**GitHub:** [github.com/alvarobmp](https://github.com/alvarobmp) · **LinkedIn:** [linkedin.com/in/alvaromrtnz](https://www.linkedin.com/in/alvaromrtnz/)  
**Date:** January–July 2016 (documented March 2026)  
**Category:** Incident Response · Root Cause Analysis · Malware · Windows Security  
**Environment:** DHmont — Corporate network, two branches (Surquillo & Miraflores, Lima, Perú)

---

## 1. Executive Summary

This writeup documents an **incident response case** at DHmont, a company operating two office branches in Lima. A W32/Virut file infector compromised the corporate file server and spread across all workstations on the network. Despite repeated antivirus scans with Bitdefender, workstations continued experiencing Blue Screens of Death (BSOD), random reboots, and performance degradation.

The root cause was never identified by the team's standard remediation procedure — format and reinstall. Each newly formatted PC would reconnect to the infected file server and reinfect within days.

Through manual research and root cause analysis, W32/Virut was identified as the infector. The key insight was that **Virut cannot be cleaned — it must be eradicated via OS reinstallation**, and the file server must be remediated before any workstation, or reinfection will continue indefinitely.

A systematic remediation plan was proposed to management and executed across both branches, eliminating all BSOD reports from the network.

**Impact:** Complete network remediation across two branches. Zero recurring BSOD reports after OS migration. IT team adopted the root cause analysis approach as standard procedure.

---

## 2. Context & Problem Statement

**Organization:** DHmont — two branches (Surquillo and Miraflores, Lima, Perú)  
**Role:** IT Support Technician  
**Period:** January–July 2016  

### The recurring incident

The corporate file server was compromised by a virus. An antivirus license was purchased for the server and the infection appeared contained — temporarily. Within days, workstations across the network began reporting:

- Extreme performance degradation (slowness)
- Random reboots
- Blue Screens of Death (BSOD) — referencing `svchost.exe` / system DLLs
- User complaints across both branches

**Standard remediation applied by the team:**
1. Run Bitdefender antivirus scan on affected PC
2. Format and reinstall Windows if scan failed to resolve
3. Reconnect PC to the network

**Result:** PCs returned to normal for a few days, then the same symptoms reappeared. The cycle repeated indefinitely. Users were frustrated. Management was losing confidence in IT.

---

## 3. Reconnaissance — Root Cause Analysis

### 3.1 Environment

| Component | Detail |
|---|---|
| **Operating System** | Windows XP (primary) |
| **Antivirus** | Bitdefender (licensed on server, free version on workstations) |
| **Network** | Corporate LAN with shared file server — two branches |
| **Symptom** | BSOD, random reboots, severe slowness — recurring after format |
| **Initial fix applied** | Format + reinstall (temporary, ineffective) |

### 3.2 The key observation

After multiple cycles of format → temporary fix → reinfection, a pattern became clear:

> *"Every PC that gets formatted and reconnected to the network gets reinfected within days. The common element is the file server."*

This observation — that the file server was the reinfection source — was the critical insight that redirected the investigation.

### 3.3 Analyzing the BSOD

The Blue Screen of Death referenced `svchost.exe` — a critical Windows system process responsible for hosting multiple system services. This was not a hardware failure.

Research into why `svchost.exe` would cause a BSOD led to a specific finding: certain malware families **infect system executables and DLLs**, corrupting them in the process. When an antivirus attempts to clean an infected `svchost.exe`, it removes the malicious code but leaves the file damaged — causing system instability and BSOD.

### 3.4 Identifying W32/Virut

Further research on malware families known to infect `svchost.exe` and spread via file servers on Windows XP networks pointed conclusively to **W32/Virut** (also known as Win32.Virut):

- Polymorphic file infector — appends malicious code to `.exe` and `.dll` files
- Spreads via shared network drives and file servers
- Corrupts system files when antivirus attempts removal
- Causes BSOD when critical system files like `svchost.exe` are damaged
- Cannot be reliably cleaned — industry consensus was full OS reinstallation

---

## 4. Malware Classification — W32/Virut

### 4.1 Technical profile

| Field | Value |
|---|---|
| **Malware family** | W32/Virut (Win32.Virut) |
| **Type** | Polymorphic file infector |
| **Primary targets** | `.exe` and `.dll` files — including system files |
| **Propagation** | Network shares, file servers, removable media |
| **Key system file affected** | `svchost.exe` and associated DLLs |
| **Antivirus behavior** | Cleaning corrupts the infected file → BSOD |

### 4.2 Why Bitdefender could not solve it

W32/Virut is a **polymorphic infector** — it modifies its own code to evade signature-based detection, and it injects itself into legitimate system executables. When Bitdefender detected and attempted to clean `svchost.exe`:

1. The malicious code was removed from the file
2. The original file structure was damaged in the process
3. Windows attempted to load the damaged `svchost.exe` at startup
4. System services failed → BSOD

This is not a Bitdefender failure — it is the documented behavior of Virut. The industry reached consensus that **no antivirus can reliably clean a Virut infection**. The only valid remediation is OS reinstallation.

### 4.3 The reinfection cycle

The team's standard procedure — format and reinstall, then reconnect to the network — was perpetuating the problem:

```
File server (infected)
        │
        ▼
PC formatted and reinstalled
        │
        ▼
PC reconnects to file server
        │
        ▼
PC accesses shared folder → Virut reinfects via .exe files
        │
        ▼
BSOD returns within days
        │
        └──────────────────────── loop
```

**The root cause:** The file server was never fully remediated. Every formatted PC was reconnecting to the infection source.

### 4.4 MITRE ATT&CK Classification

| Field | Value |
|---|---|
| **Tactic** | Lateral Movement (TA0008) |
| **Technique** | T1080 — Taint Shared Content |
| **Tactic** | Defense Evasion (TA0005) |
| **Technique** | T1027 — Obfuscated Files or Information |
| **Tactic** | Persistence (TA0003) |
| **Technique** | T1554 — Compromise Host Software Binary |

---

## 5. Remediation Plan

The remediation plan was presented to management and approved for execution across both branches.

### 5.1 Correct order of remediation (critical)

> ⚠️ **The file server must be remediated FIRST.** Cleaning workstations before the server guarantees reinfection.

```
Step 1: Isolate file server from network
Step 2: Remediate file server — full OS reinstall
Step 3: Remediate workstations — OS migration to newer Windows version
Step 4: Reconnect workstations only after server is confirmed clean
Step 5: Deploy antivirus with valid licenses on all endpoints
```

### 5.2 OS migration — the permanent fix

Simply reinstalling Windows XP was not sufficient — Virut exploited vulnerabilities specific to Windows XP that Microsoft had ceased patching (Windows XP reached End of Life in April 2014). The decision was made to **migrate all workstations to a newer Windows version**, which:

- Eliminated the exploitable attack surface
- Provided access to current security patches
- Resolved the BSOD issue permanently

### 5.3 Execution

The plan was executed progressively across both branches:

1. File server isolated, wiped, and rebuilt with clean OS
2. Each workstation formatted and migrated to newer Windows version
3. Bitdefender deployed consistently across all endpoints
4. Network monitoring established for anomalous file access patterns

---

## 6. Result

| Metric | Before | After |
|---|---|---|
| BSOD reports | Daily — both branches | Zero after migration |
| Reinfection cycle | Continuous | Eliminated |
| Root cause identified | No | Yes — file server as reinfection source |
| User satisfaction | Low | Restored |

---

## 7. Lessons Learned

**On incident response:**
Repeating the same remediation procedure and expecting different results is the most common failure in IT incident response. The format → reinstall → reinfect cycle continued for weeks because no one stopped to ask: *"Why does this keep coming back?"*

**On root cause analysis:**
The breakthrough came not from a tool but from a question: *"What do all reinfected PCs have in common?"* The answer — the file server — was the pivot point of the entire investigation.

**On W32/Virut specifically:**
Virut is one of the few malware families where the industry explicitly states: do not attempt to clean, reinstall. Any IT professional dealing with persistent BSOD + file infector symptoms on a networked environment should consider Virut and act accordingly — remediate the server first, then the endpoints.

**On antivirus limitations:**
Antivirus is a detection and response tool, not a guarantee. Virut demonstrated that some infections require OS-level remediation rather than file-level cleaning. Understanding these limitations is essential for effective incident response.

---

## 8. Historical Context

W32/Virut was one of the most persistent file infectors of the 2000s and 2010s. It continued causing significant damage in corporate environments running Windows XP well beyond Microsoft's End of Life date (April 2014). In 2013, Polish authorities disrupted part of the Virut botnet infrastructure, but variants continued circulating in networks that had not migrated — exactly the scenario encountered at DHmont in 2016.

The persistence of W32/Virut in 2016 Peruvian corporate environments was a direct consequence of delayed OS migration — a common issue in SME environments across Latin America during that period.

---

## 9. References

- [MITRE ATT&CK T1080 — Taint Shared Content](https://attack.mitre.org/techniques/T1080/)
- [MITRE ATT&CK T1554 — Compromise Host Software Binary](https://attack.mitre.org/techniques/T1554/)
- [Microsoft Windows XP End of Life — April 2014](https://support.microsoft.com/en-us/windows/windows-xp-support-has-ended)

---

## 10. Disclaimer

This writeup documents a real incident handled as part of official IT support duties at DHmont. All actions were performed with full authorization from management. No confidential data is disclosed. Company name (DHmont) is mentioned solely for professional context. Documentation is provided for educational and professional portfolio purposes.

---

*Alvaro Martinez | IT Infrastructure Specialist | Google Cybersecurity · Cisco CyberOps*  
*[github.com/alvarobmp](https://github.com/alvarobmp) · [linkedin.com/in/alvaromrtnz](https://www.linkedin.com/in/alvaromrtnz/)*
