# Module 2 — Linux, Security Tools & Reconnaissance

A beginner-friendly learning repo and localhost-only reconnaissance lab for Module 2. It covers Linux fundamentals, passive and active reconnaissance, and safe first steps with Nmap, Wireshark, Burp Suite, and ZAP.

## Learning objectives

1. Practice Linux files, directories, permissions, users, groups, processes, and basic security concepts.
2. Explain passive versus active reconnaissance, DNS/domain information, and network enumeration.
3. Use core security tools to observe an authorized lab target.
4. Keep a clear scope and document methods, evidence, limitations, and findings.

## Safety and scope

- The only scan target in this repo is the local OWASP Juice Shop instance at `127.0.0.1:3000`.
- Do not point the commands or tools at a public website, school/work network, or another person's device. Get written authorization and a specific scope before testing any other system.
- The Compose network is internal, and the web app port is published only on the local loopback address.
- ZAP is configured to run its **Baseline Scan**, which performs a time-limited spider and passive checks. This repo does not configure an active scan.
- Use a fresh, anonymous lab session. Do not capture real passwords, tokens, personal data, or traffic from other applications.
- Tool alerts are leads to review, not proof of a vulnerability. Record uncertainty and avoid testing beyond this learning scope.

## Quick start

Prerequisites: Docker Desktop or Docker Engine with Compose, Nmap, Wireshark, and (for the optional proxy observation) Burp Suite Community Edition. Burp and Wireshark can be used on the host; Linux command exercises can be done in a Linux terminal or WSL.

From this folder:

```sh
docker compose up -d juice-shop
```

Open <http://127.0.0.1:3000> and confirm the Juice Shop page loads. Then use the bounded exercises in [`docs/tools-and-lab.md`](docs/tools-and-lab.md). To stop and remove the container:

```sh
docker compose down
```

The first start downloads the intentionally vulnerable training app and the ZAP image. The lab is local to your computer; do not expose its port to your network.

## Repo guide

- [`docs/linux-fundamentals.md`](docs/linux-fundamentals.md) — command reference and practice tasks.
- [`docs/reconnaissance.md`](docs/reconnaissance.md) — passive and active methods, scope, and documentation.
- [`docs/tools-and-lab.md`](docs/tools-and-lab.md) — Nmap, Wireshark, Burp, and ZAP lab steps.
- [`docs/lab-record.md`](docs/lab-record.md) — report structure to complete with your own observations.
- [`LinkedIn-Post.md`](LinkedIn-Post.md) — a post draft describing the repo accurately.

## What counts as evidence

Run the lab on your own machine, then add brief notes or redacted screenshots to your report. Do not present example/expected results as observations. Avoid screenshots containing browser accounts, unrelated tabs, private addresses, or personal information.

## References

- [OWASP Juice Shop project and setup](https://github.com/juice-shop/juice-shop)
- [OWASP Developer Guide: Juice Shop](https://devguide.owasp.org/en/07-training-education/01-vulnerable-apps/01-juice-shop/)
- [Nmap Reference Guide: service and version detection](https://nmap.org/book/man-version-detection.html)
- [IANA: reserved example domains](https://www.iana.org/domains/reserved)
- [Wireshark User’s Guide: display filters](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html)
- [PortSwigger: set the Burp target scope](https://portswigger.net/burp/documentation/desktop/getting-started/setting-target-scope)
- [ZAP: Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/)
