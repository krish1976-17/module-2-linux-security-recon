# Reconnaissance: passive and active

Reconnaissance is the process of collecting information that helps describe a system's exposed assets and behavior. Start with a written scope: target, allowed methods, time window, rate limits, and who approved the work.

## Passive reconnaissance

Passive reconnaissance uses information already available from public or approved sources without directly probing the target system. Examples include reading an organization's published documentation, reviewing a supplied asset inventory, or checking public DNS records for a domain that is explicitly in scope.

Even a DNS lookup sends a query to a resolver and may be logged. Only look up domains that are part of an approved exercise. Do not treat public visibility as permission to scan or test a service.

For learning DNS record types, `example.com` is reserved for documentation examples by IANA. These commands query the configured DNS resolver and show common record types; results can change over time:

```sh
dig example.com A
dig example.com NS
dig example.com MX
```

If `dig` is unavailable, use `nslookup example.com`. For a real organization domain, use these lookups only when it is explicitly included in your exercise scope.

## Active reconnaissance

Active reconnaissance sends requests or probes to the target. Examples include checking whether a host responds, enumerating ports/services with Nmap, browsing a web app through a proxy, or crawling it with a scanner. These actions can create logs and load, so authorization and scope matter.

## A simple workflow

1. **Set scope:** write down the exact host and allowed ports. This lab's target is `127.0.0.1`, TCP port `3000` only.
2. **Collect context:** read the lab app's public documentation and record what the app is intended to be.
3. **Enumerate carefully:** use the single-host, single-port Nmap command in the lab guide.
4. **Observe normal behavior:** browse the local app and inspect its requests with Wireshark or Burp.
5. **Review passively:** run the ZAP baseline against the local app and interpret alerts cautiously.
6. **Document:** record exact commands, versions, times, observations, and limits. Separate confirmed facts from assumptions.
7. **Stop:** close tools and shut down the local container when finished.

## Reporting language

Prefer specific, measured wording: “Nmap reported TCP/3000 open on the local lab host at the recorded time.” Avoid claims like “the server is vulnerable” based only on a scanner label. A useful finding includes evidence, potential impact, confidence, and a safe recommendation. Do not include secrets or other people's data.
