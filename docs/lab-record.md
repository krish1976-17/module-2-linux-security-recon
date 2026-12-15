# Module 2 lab record

> Complete this after running the lab. Do not copy anticipated results into the observations section. Remove personal data before sharing.

## Summary

- **Student:** [name or initials]
- **Date/time and timezone:** [fill in]
- **Host OS / Linux shell:** [fill in]
- **Tool versions:** Docker [ ], Nmap [ ], Wireshark [ ], Burp [ ], ZAP [ ]
- **Purpose:** Learn Linux basics and perform bounded reconnaissance of a local training app.

## Scope and authorization

- **Target:** OWASP Juice Shop in the local Compose lab
- **Address/port:** `127.0.0.1:3000` (web); Nmap command restricted to TCP/3000
- **Allowed methods:** Local browser observation, single-port Nmap service identification, Wireshark loopback capture, Burp history review, ZAP Baseline Scan
- **Out of scope:** All other hosts, subnet/range scans, credential guessing, modified attack requests, active vulnerability scans, and collection of personal data
- **Lab started/stopped:** [times]

## Linux practice

Commands used: [list]

What I learned about paths, permissions, users/groups, processes, and listening sockets: [notes]

## Recon and tool observations

| Tool | Exact bounded action | Observation (your own output) | Limitation / confidence |
|---|---|---|---|
| Nmap | `nmap -sV -p 3000 127.0.0.1` | [fill in] | Service identification is a best-effort fingerprint. |
| Wireshark | Loopback capture; `tcp.port == 3000` | [fill in] | Capture only covers traffic visible on the selected interface and time window. |
| Burp | In-scope HTTP history during normal browsing | [fill in] | Only requests made during this session are represented. |
| ZAP | `docker compose run --rm zap-baseline` | [fill in] | Passive scanner alerts require review; no active scan was run. |

## Findings

No findings are pre-filled because results depend on the run and tool versions. For each observation that merits follow-up, use:

### Finding [number]: [short title]

- **Severity / confidence:** [informational, low, medium, high / low, medium, high]
- **Evidence:** [sanitized command/output or screenshot reference]
- **Why it matters:** [measured explanation]
- **Recommendation:** [safe, practical improvement]
- **Validation still needed:** [what would confirm or disprove it]

## Reflection

- What was the clearest difference between passive and active reconnaissance?
- Which permissions or scope controls prevented accidental exposure?
- What would you change in your lab notes to make the work easier to reproduce?

## Evidence hygiene

- Keep `.pcap`, `.pcapng`, `.har`, and raw scan exports out of the public repo unless carefully reviewed and sanitized.
- Never commit passwords, cookies, authorization headers, private keys, tokens, or personal data.
- Use short, redacted excerpts rather than full traffic captures.
